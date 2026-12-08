# Java Deadlocks: Reproduce, Detect, Fix (and the Hangs That Aren't Deadlocks)

A **deadlock** is when two or more threads each hold something the other needs, and each waits for the other forever.

It is one of the nastiest production failures because:
* **nothing crashes and no exception is thrown.** The JVM keeps running and the stuck threads use 0% CPU;
* requests just **hang**. Then the web thread pool (Tomcat) and the DB connection pool (HikariCP) fill up, and the whole service starts answering with 503/504.

> Every runnable class below was compiled and run on Java 20. The outputs, including the thread dump, are real.
> Spring/DB snippets are production patterns and need their frameworks to run.

### Contents
1. [Dry run: a deadlock in 2 threads](#1-dry-run-a-deadlock-in-2-threads)
2. [The 4 Coffman conditions](#2-the-4-coffman-conditions)
3. [Detecting a deadlock in production](#3-detecting-a-deadlock-in-production)
4. [Fix 1: global lock ordering](#4-fix-1-global-lock-ordering)
5. [Fix 2: `tryLock` with timeout and back-off](#5-fix-2-trylock-with-timeout-and-back-off)
6. [Hangs that are NOT lock cycles: pool starvation](#6-hangs-that-are-not-lock-cycles-pool-starvation)
7. [Database deadlocks](#7-database-deadlocks)
8. [Where should the lock live? (JVM vs distributed vs DB)](#8-where-should-the-lock-live)
9. [Runbook cheat sheet](#9-runbook-cheat-sheet)
10. [Interview questions & drills](#10-interview-questions--drills)

---

## 1. Dry run: a deadlock in 2 threads

![Deadlock dry run, animated](deadlock_dry_run_animated.svg)

```java
public class DeadlockSimulation {
    private static final Object lockA = new Object();
    private static final Object lockB = new Object();

    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized (lockA) {
                System.out.println("[Worker-1] holding lockA");
                sleep(100);                                   // give Worker-2 time to take lockB
                System.out.println("[Worker-1] waiting for lockB...");
                synchronized (lockB) {
                    System.out.println("[Worker-1] got both");  // never printed
                }
            }
        }, "Worker-1");

        Thread t2 = new Thread(() -> {
            synchronized (lockB) {                            // opposite order
                System.out.println("[Worker-2] holding lockB");
                sleep(100);
                System.out.println("[Worker-2] waiting for lockA...");
                synchronized (lockA) {
                    System.out.println("[Worker-2] got both");
                }
            }
        }, "Worker-2");

        t1.start();
        t2.start();
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

**Output** (then the program hangs forever; the two "waiting" lines can come in either order):
```text
[Worker-1] holding lockA
[Worker-2] holding lockB
[Worker-2] waiting for lockA...
[Worker-1] waiting for lockB...
```

| Time | Worker-1 | Worker-2 |
|---|---|---|
| 0 ms | enters `synchronized(lockA)` | enters `synchronized(lockB)` |
| 0–100 ms | sleeps **while holding A** | sleeps **while holding B** |
| 100 ms | needs B → owned by Worker-2 → **BLOCKED** | needs A → owned by Worker-1 → **BLOCKED** |
| forever | neither can continue, so neither ever releases | same |

The `sleep(100)` only makes the bad timing certain. Without it the same code deadlocks **sometimes**, under load, in production, which is worse.

---

## 2. The 4 Coffman conditions

![The 4 Coffman conditions, animated](coffman_conditions_animated.svg)

A deadlock needs **all four** at once. Make any one impossible and deadlock can't happen:

| # | Condition | In the dry run | How to break it |
|---|---|---|---|
| 1 | **Mutual exclusion** | only one thread can own `lockA` | avoid locks: CAS/atomics, immutable data, `ConcurrentHashMap`; read-write locks let readers share |
| 2 | **Hold and wait** | Worker-1 holds A **while** waiting for B | acquire everything at once, or release what you hold before asking again |
| 3 | **No preemption** | nobody can take A away from Worker-1 | `tryLock(timeout)`: the thread gives up and releases by itself |
| 4 | **Circular wait** | Worker-1 → Worker-2 → Worker-1 | **one global lock order** (e.g. always the lower id first) |

In practice the fixes are **#4 (ordering)** and **#3 (`tryLock`)**, sections 4 and 5.

---

## 3. Detecting a deadlock in production

![Production incident runbook, animated](incident_runbook_animated.svg)

> **Don't restart first.** A restart clears the JVM, and with it the only evidence of which threads and locks were stuck. Take thread dumps (about 1 minute), **then** recover.

### 3.1 Capture thread dumps

Take **3 dumps about 10 s apart**. If the same threads sit on the same lines in all three, they are stuck, not slow.

```bash
# find the PID
jps -l                       # or: ps aux | grep java

# dump with lock details (-l), 3 times
jcmd <pid> Thread.print -l > dump1.txt; sleep 10
jcmd <pid> Thread.print -l > dump2.txt; sleep 10
jcmd <pid> Thread.print -l > dump3.txt
# older equivalent: jstack -l <pid> > dump1.txt

# Docker
docker exec <container> jcmd 1 Thread.print -l > dump.txt
docker kill --signal=QUIT <container>        # kill -3: the dump goes to the container's stdout
docker logs --tail 2000 <container> > dump_from_logs.txt

# Kubernetes
kubectl exec -n prod <pod> -- jcmd 1 Thread.print -l > dump.txt

# Spring Boot Actuator (if exposed)
curl -H "Accept: text/plain" http://localhost:8081/actuator/threaddump > dump.txt
```

> **Virtual threads (Java 21+):** `Thread.print`/`jstack` list only **platform** threads. For virtual threads use `jcmd <pid> Thread.dump_to_file -format=json vthreads.json`.

### 3.2 Read the dump

![Reading a real thread dump, animated](thread_dump_reading_animated.svg)

This is the real dump of `DeadlockSimulation` while it hung (`jstack -l`, JDK 20, unrelated threads removed):

```text
"Worker-1" #21 [30144] prio=5 os_prio=0 cpu=0.00ms elapsed=3.10s tid=0x000002568bd524d0 nid=30144 waiting for monitor entry  [0x000000d1b88fe000]
   java.lang.Thread.State: BLOCKED (on object monitor)
	at DeadlockSimulation.lambda$main$0(DeadlockSimulation.java:12)
	- waiting to lock <0x0000000714772058> (a java.lang.Object)
	- locked <0x0000000714772048> (a java.lang.Object)
	at java.lang.Thread.run(java.base@20.0.1/Thread.java:1623)

"Worker-2" #22 [39380] prio=5 os_prio=0 cpu=0.00ms elapsed=3.10s tid=0x000002568bd56a30 nid=39380 waiting for monitor entry  [0x000000d1b89fe000]
   java.lang.Thread.State: BLOCKED (on object monitor)
	at DeadlockSimulation.lambda$main$1(DeadlockSimulation.java:23)
	- waiting to lock <0x0000000714772048> (a java.lang.Object)
	- locked <0x0000000714772058> (a java.lang.Object)
	at java.lang.Thread.run(java.base@20.0.1/Thread.java:1623)

Found one Java-level deadlock:
=============================
"Worker-1":
  waiting to lock monitor 0x00000256877ca850 (object 0x0000000714772058, a java.lang.Object),
  which is held by "Worker-2"

"Worker-2":
  waiting to lock monitor 0x00000256877ccab0 (object 0x0000000714772048, a java.lang.Object),
  which is held by "Worker-1"

Found 1 deadlock.
```

How to read it:
1. **State `BLOCKED (on object monitor)`** means the thread is waiting to enter a `synchronized` block.
2. **`- locked <…048>`** is what the thread **holds**. **`- waiting to lock <…058>`** is what it **wants**.
3. Match the addresses: Worker-1 holds `…048` and wants `…058`, and Worker-2 is the opposite. That's a cycle.
4. The **line numbers** (`:12`, `:23`) point at the inner `synchronized`, which is where the lock order is wrong.
5. HotSpot checks for cycles by itself and prints **`Found one Java-level deadlock`** at the end. Search for it first.

With `ReentrantLock` the thread shows `WAITING (parking)`, `- parking to wait for <…> (a ReentrantLock$NonfairSync)`, and the held lock is listed under **`Locked ownable synchronizers`** (that's why the `-l` flag matters). HotSpot reports these cycles too.

### 3.3 Detect it from inside the JVM: `ThreadMXBean`

```java
import java.lang.management.*;
import java.util.concurrent.locks.ReentrantLock;

public class DeadlockDetector {
    public static void main(String[] args) throws InterruptedException {
        // deadlock 1: synchronized monitors
        Object a = new Object(), b = new Object();
        daemon("sync-1", () -> { synchronized (a) { sleep(100); synchronized (b) { } } });
        daemon("sync-2", () -> { synchronized (b) { sleep(100); synchronized (a) { } } });

        // deadlock 2: ReentrantLock (an "ownable synchronizer")
        ReentrantLock x = new ReentrantLock(), y = new ReentrantLock();
        daemon("lock-1", () -> { x.lock(); sleep(100); y.lock(); });
        daemon("lock-2", () -> { y.lock(); sleep(100); x.lock(); });

        Thread.sleep(500);
        ThreadMXBean mx = ManagementFactory.getThreadMXBean();
        long[] monitorsOnly = mx.findMonitorDeadlockedThreads();
        long[] all = mx.findDeadlockedThreads();
        System.out.println("findMonitorDeadlockedThreads(): " + (monitorsOnly == null ? 0 : monitorsOnly.length) + " threads");
        System.out.println("findDeadlockedThreads()       : " + (all == null ? 0 : all.length) + " threads");
        for (ThreadInfo ti : mx.getThreadInfo(all, true, true)) {
            System.out.printf("  %-7s %-8s waiting for %s held by %s%n",
                    ti.getThreadName(), ti.getThreadState(), shortName(ti.getLockName()), ti.getLockOwnerName());
        }
    }

    static String shortName(String lock) { return lock.replaceAll("^java\\.util\\.concurrent\\.locks\\.|^java\\.lang\\.", ""); }
    static void daemon(String name, Runnable r) { Thread t = new Thread(r, name); t.setDaemon(true); t.start(); }
    static void sleep(long ms) { try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } }
}
```

**Output** (hash codes vary)
```text
findMonitorDeadlockedThreads(): 2 threads
findDeadlockedThreads()       : 4 threads
  sync-1  BLOCKED  waiting for Object@402bba4f held by sync-2
  sync-2  BLOCKED  waiting for Object@40ef3420 held by sync-1
  lock-1  WAITING  waiting for ReentrantLock$NonfairSync@62150f9e held by lock-2
  lock-2  WAITING  waiting for ReentrantLock$NonfairSync@6c80d78a held by lock-1
```

* `findMonitorDeadlockedThreads()` sees only `synchronized` cycles. **`findDeadlockedThreads()` also sees `ReentrantLock`/`ReentrantReadWriteLock`** cycles. Use that one.
* Neither one sees pool starvation (section 6), and neither sees virtual threads.
* There is no way to "break" a Java deadlock from inside. You can only report it and restart.

**As a Spring Boot health check:**

```java
@Component
public class DeadlockHealthIndicator implements HealthIndicator {
    private final ThreadMXBean mx = ManagementFactory.getThreadMXBean();

    @Override
    public Health health() {
        long[] ids = mx.findDeadlockedThreads();
        if (ids == null) return Health.up().build();

        List<String> threads = Arrays.stream(mx.getThreadInfo(ids, true, true))
                .map(ti -> ti.getThreadName() + " waits for " + ti.getLockName() + " held by " + ti.getLockOwnerName())
                .toList();
        return Health.down().withDetail("deadlockedThreads", threads).build();
    }
}
```

It shows up as the `deadlock` component in `/actuator/health`. It only affects the Kubernetes **liveness** probe if you add it to the liveness group (`management.endpoint.health.group.liveness.include=livenessState,deadlock`). That makes Kubernetes restart the pod, so capture a dump in the same check (log `ThreadInfo`) or you lose the evidence.

### 3.4 What about JFR?

Java Flight Recorder is excellent for **contention**: threads that waited a long time for a lock and *eventually got it*.

```bash
jcmd <pid> JFR.start name=locks settings=profile duration=60s filename=/tmp/locks.jfr
jfr print --events jdk.JavaMonitorEnter /tmp/locks.jfr      # waits for synchronized
jfr print --events jdk.ThreadPark /tmp/locks.jfr            # waits in LockSupport.park (ReentrantLock, pools)
```

A `jdk.JavaMonitorEnter` event is written only **when the monitor is finally acquired**. Threads in a real deadlock never acquire it, so **JFR won't show them**. For a deadlock use thread dumps or `ThreadMXBean`. Use JFR to find the slow, contended locks that turn into incidents.

---

## 4. Fix 1: global lock ordering

![Lock ordering fix, animated](lock_ordering_fix_animated.svg)

The classic bug is a bank transfer that locks `from` then `to`. Two transfers in opposite directions use **opposite orders**. The fix: decide the order from the **data** (lower id first), not from the call.

```java
public class TransferFix {
    static class Account {
        final int id; int balance = 1_000_000;
        Account(int id) { this.id = id; }
    }

    static void transferNaive(Account from, Account to, int amount) {
        synchronized (from) {                      // lock order depends on the CALL
            synchronized (to) {
                from.balance -= amount; to.balance += amount;
            }
        }
    }

    static void transferOrdered(Account from, Account to, int amount) {
        Account first  = from.id < to.id ? from : to;   // lock order depends on the DATA: always lower id first
        Account second = from.id < to.id ? to : from;
        synchronized (first) {
            synchronized (second) {
                from.balance -= amount; to.balance += amount;
            }
        }
    }

    interface Transfer { void run(Account f, Account t, int amt); }

    static String race(String name, Transfer transfer) throws InterruptedException {
        Account acc1 = new Account(1), acc2 = new Account(2);
        Thread a = new Thread(() -> { for (int i = 0; i < 100_000; i++) transfer.run(acc1, acc2, 1); });   // 1 -> 2
        Thread b = new Thread(() -> { for (int i = 0; i < 100_000; i++) transfer.run(acc2, acc1, 1); });   // 2 -> 1
        a.setDaemon(true); b.setDaemon(true);
        long start = System.currentTimeMillis();
        a.start(); b.start();
        a.join(3000); b.join(3000);
        if (a.isAlive() || b.isAlive()) return name + ": STUCK after 3 s -> deadlock";
        return name + ": finished 200,000 transfers in " + (System.currentTimeMillis() - start) + " ms, total = " + (acc1.balance + acc2.balance);
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println(race("naive  ", TransferFix::transferNaive));
        System.out.println(race("ordered", TransferFix::transferOrdered));
    }
}
```

**Output** (the time varies)
```text
naive  : STUCK after 3 s -> deadlock
ordered: finished 200,000 transfers in 14 ms, total = 2000000
```

With ordering, thread B also asks for `acc1` first, so it waits **while holding nothing**, and no cycle can form. Threads still wait for each other, but the program can no longer deadlock.

**No natural id?** Use `System.identityHashCode`, plus **one shared** tie-break lock for the rare case of equal hashes:

```java
private static final Object TIE_LOCK = new Object();    // must be shared: a new Object() per call protects nothing

void lockBoth(Object x, Object y, Runnable work) {
    int hx = System.identityHashCode(x), hy = System.identityHashCode(y);
    if (hx < hy)      { synchronized (x) { synchronized (y) { work.run(); } } }
    else if (hx > hy) { synchronized (y) { synchronized (x) { work.run(); } } }
    else              { synchronized (TIE_LOCK) { synchronized (x) { synchronized (y) { work.run(); } } } }
}
```

The same rule applies to DB rows (section 7): touch rows in id order everywhere.

---

## 5. Fix 2: `tryLock` with timeout and back-off

![tryLock with back-off, animated](trylock_backoff_animated.svg)

When you can't impose an order (locks come from plugins or user input), never wait forever while holding a lock. Try for a short time; if that fails, **release everything**, sleep a **random** moment, and retry.

```java
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.ReentrantLock;

public class TryLockFix {
    static final ReentrantLock lockA = new ReentrantLock(), lockB = new ReentrantLock();
    static final AtomicInteger backoffs = new AtomicInteger();

    // acquire both or neither; on failure release what we hold and retry after a random pause
    static void withBoth(ReentrantLock first, ReentrantLock second, Runnable work) throws InterruptedException {
        while (true) {
            if (first.tryLock(10, TimeUnit.MILLISECONDS)) {
                try {
                    if (second.tryLock(10, TimeUnit.MILLISECONDS)) {
                        try { work.run(); return; }
                        finally { second.unlock(); }
                    }
                } finally {
                    first.unlock();                     // give up what we hold: no hold-and-wait
                }
            }
            backoffs.incrementAndGet();
            Thread.sleep(ThreadLocalRandom.current().nextInt(1, 5));   // jitter avoids livelock
        }
    }

    public static void main(String[] args) throws InterruptedException {
        AtomicInteger done = new AtomicInteger();
        Runnable work = () -> { done.incrementAndGet(); sleep(1); };
        Thread t1 = new Thread(() -> { for (int i = 0; i < 200; i++) run(() -> withBoth(lockA, lockB, work)); });  // A then B
        Thread t2 = new Thread(() -> { for (int i = 0; i < 200; i++) run(() -> withBoth(lockB, lockA, work)); });  // B then A
        t1.start(); t2.start(); t1.join(); t2.join();
        System.out.println("completed " + done.get() + " critical sections, opposite lock orders, no deadlock");
        System.out.println("times a thread backed off and retried: " + backoffs.get() + " (varies per run)");
    }

    interface Action { void run() throws InterruptedException; }
    static void run(Action a) { try { a.run(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } }
    static void sleep(long ms) { try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } }
}
```

**Output**
```text
completed 400 critical sections, opposite lock orders, no deadlock
times a thread backed off and retried: 29 (varies per run)
```

* This breaks **hold-and-wait** and **no-preemption**: a thread never keeps one lock while it gives up on the other.
* The **random** pause matters. With a fixed pause, both threads can retry in lock-step forever. That's a **livelock**: they are busy (CPU > 0) but make no progress.
* `lockInterruptibly()` is the other escape hatch: a thread waiting for the lock can be cancelled with `interrupt()`. `synchronized` offers neither a timeout nor interruption.

---

## 6. Hangs that are NOT lock cycles: pool starvation

![Pool starvation, animated](pool_starvation_animated.svg)

Many "deadlocks" in production are **resource starvation**: every thread holds one unit of a pool and waits for one more. There is no lock cycle, so **`Found one Java-level deadlock` never appears** and `ThreadMXBean` returns `null`.

```java
import java.lang.management.ManagementFactory;
import java.util.concurrent.*;

public class StarvationDeadlock {
    public static void main(String[] args) throws Exception {
        // 1. thread-pool starvation: tasks wait for subtasks that can never get a thread
        ExecutorService pool = Executors.newFixedThreadPool(2);
        Callable<String> parent = () -> {
            Future<String> child = pool.submit(() -> "child result");   // queued behind the parents
            return child.get();                                         // parent blocks forever
        };
        Future<String> p1 = pool.submit(parent), p2 = pool.submit(parent);
        try {
            p1.get(2, TimeUnit.SECONDS);
        } catch (TimeoutException e) {
            System.out.println("pool of 2: both threads wait for children stuck in the queue -> no progress");
        }

        // 2. resource-pool starvation (like a DB connection pool of 2 with REQUIRES_NEW)
        Semaphore connections = new Semaphore(2);
        CountDownLatch bothHoldOne = new CountDownLatch(2);
        Runnable request = () -> {
            try {
                connections.acquire();                       // outer transaction: connection #1
                bothHoldOne.countDown();
                bothHoldOne.await();
                boolean got = connections.tryAcquire(2, TimeUnit.SECONDS);   // inner REQUIRES_NEW: needs #2
                System.out.println(Thread.currentThread().getName() + " second connection: " + (got ? "ok" : "TIMEOUT (pool exhausted)"));
                if (got) connections.release();
                connections.release();
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        };
        Thread r1 = new Thread(request, "request-1"), r2 = new Thread(request, "request-2");
        r1.start(); r2.start(); r1.join(); r2.join();

        long[] found = ManagementFactory.getThreadMXBean().findDeadlockedThreads();
        System.out.println("ThreadMXBean.findDeadlockedThreads() = " + (found == null ? "null: starvation is not a lock cycle (the 2 pool threads above are still stuck)" : found.length));
        pool.shutdownNow();
    }
}
```

**Output** (one real run; sometimes `request-2` prints `ok`, because it gets a connection once `request-1` times out and releases its own)
```text
pool of 2: both threads wait for children stuck in the queue -> no progress
request-1 second connection: TIMEOUT (pool exhausted)
request-2 second connection: TIMEOUT (pool exhausted)
ThreadMXBean.findDeadlockedThreads() = null: starvation is not a lock cycle (the 2 pool threads above are still stuck)
```

### 6.1 The Spring/HikariCP version

```java
@Service
public class OrderService {
    private final AuditService audit;
    OrderService(AuditService audit) { this.audit = audit; }

    @Transactional                                   // borrows connection #1 for the whole method
    public void processOrder(long id) {
        // ... SQL ...
        audit.record(id, "PROCESSED");               // REQUIRES_NEW: needs connection #2 while still holding #1
    }
}

@Service
class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void record(long id, String action) { /* INSERT audit row */ }
}
```

With `maximumPoolSize = 10` and 10 concurrent orders, all 10 connections are held by outer transactions and all 10 threads wait for an 11th. In a thread dump they are all in `HikariPool.getConnection → ConcurrentBag.borrow → LockSupport.parkNanos`. After **`connectionTimeout` (30 s by default)** each one fails with `SQLTransientConnectionException: … Connection is not available, request timed out`.

**Fixes**
* Avoid holding a connection while asking for another: drop `REQUIRES_NEW` where it isn't needed, or run it **after** the outer transaction commits (`@TransactionalEventListener(phase = AFTER_COMMIT)`).
* Size the pool for nested use. HikariCP's own rule: `pool size ≥ maxThreads × (connectionsPerThread − 1) + 1`.
* Fail fast and get told about it:
  ```yaml
  spring:
    datasource:
      hikari:
        maximum-pool-size: 30
        connection-timeout: 10000          # 10 s instead of 30 s
        leak-detection-threshold: 5000     # log a warning if a connection is held > 5 s
  ```
* Executor version: never block a pool thread on a task submitted **to the same bounded pool**. Use a separate pool, or compose with `CompletableFuture` instead of `get()`.

### 6.2 Virtual threads and pinning

On **Java 21–23** a virtual thread that blocks inside `synchronized` stays **pinned** to its carrier thread. If all carriers (one per core) are pinned, every virtual thread in the app stops: starvation again, not a lock cycle.

* Java 21–23: use `ReentrantLock` around blocking calls. Detect pinning with the JFR event `jdk.VirtualThreadPinned` (or `-Djdk.tracePinnedThreads=full`).
* **Java 24+** ([JEP 491](https://openjdk.org/jeps/491)): `synchronized` no longer pins. Native/JNI frames still do. The `tracePinnedThreads` flag was removed; use JFR.
* Virtual threads deadlock exactly like platform threads when they take locks in opposite orders. Find them with `jcmd <pid> Thread.dump_to_file -format=json`, because `ThreadMXBean` and `jstack` only cover platform threads.

---

## 7. Database deadlocks

![Database deadlock and retry, animated](db_deadlock_retry_animated.svg)

The same cycle can happen **inside the database**, between row locks of two transactions:

```sql
-- Tx 1                                          -- Tx 2 (at the same time)
BEGIN;                                           BEGIN;
UPDATE accounts SET balance = balance - 100      UPDATE accounts SET balance = balance - 50
 WHERE id = 1;   -- locks row 1                   WHERE id = 2;   -- locks row 2
UPDATE accounts SET balance = balance + 100      UPDATE accounts SET balance = balance + 50
 WHERE id = 2;   -- waits for row 2               WHERE id = 1;   -- waits for row 1 → cycle
```

Unlike the JVM, **the database detects the cycle and kills one transaction** (the victim). The other one continues:

```text
-- PostgreSQL log (SQLSTATE 40P01)
ERROR:  deadlock detected
DETAIL:  Process 14820 waits for ShareLock on transaction 88921; blocked by process 14821.
         Process 14821 waits for ShareLock on transaction 88920; blocked by process 14820.

-- MySQL / InnoDB: error 1213 "Deadlock found when trying to get lock; try restarting transaction"
-- details:  SHOW ENGINE INNODB STATUS\G   → section "LATEST DETECTED DEADLOCK" … "*** WE ROLL BACK TRANSACTION (1)"
-- live waits in Postgres:  SELECT * FROM pg_locks WHERE NOT granted;   (join pg_stat_activity for the queries)
```

### 7.1 Prevent, and retry what's left

1. **Same order everywhere**: lock or update rows by ascending id.
2. **Short transactions**: no HTTP calls, file I/O or sleeps while rows are locked.
3. **Index the `WHERE` columns**, so the DB locks a few rows instead of scanning and locking many.
4. **Retry the victim**: under real load you can make DB deadlocks rare, but not impossible.

```java
@Service
public class TransferService {

    @Retryable(retryFor = { CannotAcquireLockException.class, PessimisticLockingFailureException.class },
               maxAttempts = 4,
               backoff = @Backoff(delay = 100, multiplier = 2, maxDelay = 1000, random = true))
    @Transactional
    public void transfer(long fromId, long toId, BigDecimal amount) {
        long firstId = Math.min(fromId, toId), secondId = Math.max(fromId, toId);   // rule 1: id order
        Account first  = repo.findByIdForUpdate(firstId);                            // SELECT … FOR UPDATE
        Account second = repo.findByIdForUpdate(secondId);
        Account from = first.getId() == fromId ? first : second;
        Account to   = from == first ? second : first;
        from.debit(amount);
        to.credit(amount);
    }

    @Recover
    void giveUp(CannotAcquireLockException e, long fromId, long toId, BigDecimal amount) {
        // after 4 attempts: alert, or push to a dead-letter queue
    }
}
```

`@Retryable` (spring-retry + `@EnableRetry`) must run **outside** the transaction, so each attempt starts a fresh transaction. A rolled-back transaction can't be reused. The unambiguous way is to put `@Retryable` on a separate bean that calls the `@Transactional` method. If both annotations sit on one method, as above, verify the advice order (for example, check in a test that a second attempt opens a new transaction).

**Keep slow I/O out of the transaction:**

```java
// BAD: holds the row lock (and a connection) for the whole HTTP call
@Transactional
public void checkout(long orderId) {
    Order o = repo.findByIdForUpdate(orderId);
    PaymentResult r = paymentClient.charge(o.total());   // 500–2000 ms with the row locked
    o.markPaid(r.txId());
}

// GOOD: call out first, then a short transaction
public void checkout(long orderId) {
    Order o = repo.findById(orderId).orElseThrow();
    PaymentResult r = paymentClient.charge(o.total());   // no lock held
    orderUpdater.markPaid(orderId, r.txId());            // @Transactional, a few ms
}
```

---

## 8. Where should the lock live?

![synchronized protects only one JVM, animated](multi_pod_lock_scope_animated.svg)

`synchronized` and `ReentrantLock` live in **one JVM's heap**. With 2+ pods behind a load balancer, each pod has its **own** lock. Both pods "acquire the lock" at the same moment, both read the balance, and you get double charges or overselling. **The lock must live where the shared data lives.**

![Lock tiers and decision tree](lock_tiers_decision.svg)

| | JVM lock | Distributed lock | Database lock |
|---|---|---|---|
| tools | `synchronized`, `ReentrantLock`, `StampedLock` | Redis (Redisson), ZooKeeper, ShedLock | `SELECT … FOR UPDATE`, `@Version` |
| scope | one process | all pods | everything that uses the DB |
| cost | nanoseconds | ~1–5 ms (network) | ~5–50 ms (transaction) |
| if the holder dies | lock is gone with the process | expires after its lease/TTL | released on rollback/disconnect |
| use for | in-memory caches, buffers, lazy init | one pod runs a cron job, dedupe work across pods | money, stock, anything the DB is the source of truth for |

### 8.1 JVM lock: correct for state that only this JVM has

```java
public class LocalBatchBuffer<T> {
    private final List<T> buffer = new ArrayList<>();
    private final ReentrantLock lock = new ReentrantLock();

    public void add(T item) {
        lock.lock();                      // only this JVM's threads touch this list
        try {
            buffer.add(item);
            if (buffer.size() >= 100) { flush(new ArrayList<>(buffer)); buffer.clear(); }
        } finally {
            lock.unlock();
        }
    }
    private void flush(List<T> batch) { /* send to broker */ }
}
```

### 8.2 Distributed lock: Redis (Redisson) and ShedLock

```java
public boolean processOrder(String orderId) throws InterruptedException {
    RLock lock = redisson.getLock("lock:order:" + orderId);
    if (!lock.tryLock(2, 10, TimeUnit.SECONDS)) {     // wait up to 2 s; auto-expire after 10 s if this pod dies
        return false;                                 // another pod is on it
    }
    try {
        doProcess(orderId);
        return true;
    } finally {
        if (lock.isHeldByCurrentThread()) lock.unlock();
    }
}

// exactly one pod runs this job; the lock expires after 4 min even if that pod crashes
@Scheduled(cron = "0 */5 * * * *")
@SchedulerLock(name = "dailyReport", lockAtMostFor = "4m", lockAtLeastFor = "30s")
public void dailyReport() { /* ... */ }
```

The **lease/TTL** is what prevents a cluster-wide "deadlock" when the lock holder dies. But if your work can run longer than the lease, a second pod can get the lock while the first is still working. Size the lease generously (or let Redisson's watchdog renew it by omitting `leaseTime`), and keep the operation idempotent.

### 8.3 Database lock: optimistic vs pessimistic

![Optimistic vs pessimistic locking, animated](optimistic_vs_pessimistic_animated.svg)

```java
@Entity
public class Account {
    @Id private Long id;
    private BigDecimal balance;
    @Version private Long version;        // optimistic: UPDATE … SET version = 6 WHERE id = ? AND version = 5
}

public interface AccountRepository extends JpaRepository<Account, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE) // pessimistic: SELECT … FOR UPDATE
    @Query("select a from Account a where a.id = :id")
    Account findByIdForUpdate(@Param("id") Long id);
}
```

* **Optimistic (`@Version`)**: no lock while reading. If someone else committed first, the `UPDATE … WHERE version = 5` matches **0 rows**, Hibernate throws `OptimisticLockException` (Spring: `ObjectOptimisticLockingFailureException`), and you retry. It can't deadlock. Best for low contention.
* **Pessimistic (`FOR UPDATE`)**: others wait for the row lock, so there are no retries for conflicts, but **row locks can deadlock**, so lock rows in id order (section 7). Best for hot rows: balances, stock.

---

## 9. Runbook cheat sheet

| Step | Goal | Command / action |
|---|---|---|
| 1 | find the JVM | `jps -l` · `ps aux \| grep java` · K8s: PID is usually `1` |
| 2 | 3 thread dumps, 10 s apart | `jcmd <pid> Thread.print -l > dumpN.txt` |
| 3 | JVM lock cycle? | `grep -A 30 "Found one Java-level deadlock" dump1.txt` |
| 4 | pool starvation? | many threads in `HikariPool.getConnection` / `FutureTask.get` / `LockSupport.park`, same in all 3 dumps |
| 5 | virtual threads | `jcmd <pid> Thread.dump_to_file -format=json vt.json` |
| 6 | DB locks | Postgres: `SELECT * FROM pg_locks WHERE NOT granted;` · MySQL: `SHOW ENGINE INNODB STATUS\G` |
| 7 | recover | restart / drain the pod, roll back the release |
| 8 | fix | lock order · `tryLock` + jitter · no I/O in transactions · retry DB deadlocks · no nested pool usage |

---

## 10. Interview questions & drills

**Q1. What is a deadlock? How is it different from a livelock and from starvation?**
*Deadlock:* threads wait on each other in a cycle, all blocked, 0% CPU. *Livelock:* threads keep reacting to each other (for example retrying in lock-step) and stay busy but make no progress. *Starvation:* a thread or task never gets a resource it needs (CPU, lock, pool slot) because others keep it busy. Pool starvation (section 6) looks like a deadlock but has no lock cycle.

**Q2. Name the four Coffman conditions and how to break each.**
Mutual exclusion (lock-free/immutable), hold-and-wait (acquire all at once or release first), no preemption (`tryLock` with timeout), circular wait (global lock order).

**Q3. How do you find a deadlock in a running JVM?**
`jcmd <pid> Thread.print -l` or `jstack -l`. Look for `Found one Java-level deadlock`, or match the `locked` / `waiting to lock` addresses. From inside the JVM, use `ThreadMXBean.findDeadlockedThreads()`.

**Q4. `findMonitorDeadlockedThreads` vs `findDeadlockedThreads`?**
The first sees only `synchronized` monitors. The second also sees ownable synchronizers (`ReentrantLock`, `ReentrantReadWriteLock`). In the real run above it found 2 threads vs 4.

**Q5. Can the JVM recover from a deadlock by itself?**
No. Java has no deadlock recovery: threads stuck in `synchronized` can't even be interrupted. You restart, then fix the code. (A database *does* recover by rolling back a victim.)

**Q6. How does lock ordering prevent deadlock?**
If every thread takes locks in the same global order, no thread can hold a "later" lock while waiting for an "earlier" one, so a cycle is impossible.

**Q7. Why add random jitter to `tryLock` retries?**
Without it, two threads can fail and retry at the same moment forever. That's a livelock.

**Q8. Why doesn't `synchronized` protect a balance across 2 pods?**
Each pod has its own heap and therefore its own lock. Use a DB row lock, `@Version`, or a distributed lock.

**Q9. A service hangs, but the thread dump shows no deadlock. What could it be?**
Pool starvation: Hikari connections held while asking for more (`REQUIRES_NEW`), executor tasks waiting on subtasks in the same pool, carriers pinned by virtual threads (Java 21–23), or a slow external call with no timeout.

**Q10. What happens when MySQL/Postgres detect a deadlock, and what should the app do?**
They roll back one transaction (1213 / 40P01). The app should retry it with back-off (`@Retryable` on `CannotAcquireLockException`), and reduce the chance by locking rows in id order and keeping transactions short.

**Q11. Why is a thread blocked in `synchronized` shown as `BLOCKED`, but one waiting on `ReentrantLock` as `WAITING`?**
`synchronized` waits on a JVM monitor (`BLOCKED`). `ReentrantLock` parks the thread via `LockSupport.park` (`WAITING`/`TIMED_WAITING (parking)`).

### Drills

1. Thread A: `synchronized(x) { synchronized(y) {…} }`. Thread B: `synchronized(x) { synchronized(y) {…} }`. Can they deadlock?
   → **No.** Same order, so there's no cycle.
2. Same as 1, but B calls a method that does `synchronized(y)` and then calls back into code that takes `x`.
   → **Yes**, a hidden opposite order. Callbacks and listeners called while holding a lock are a classic source of deadlocks.
3. One thread does `synchronized(x) { synchronized(x) { … } }`. Deadlock?
   → **No.** Monitors are **reentrant**; the owner can enter again.
4. `Executors.newFixedThreadPool(1)`: a task submits another task to the same pool and calls `get()` on it.
   → **Hangs forever.** It's starvation, and `ThreadMXBean` finds nothing.
5. Two `@Transactional` transfers lock account rows in opposite orders on MySQL.
   → One fails with **1213 and is rolled back**; the other commits. Retry the failed one.
