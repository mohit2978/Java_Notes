# Thread Constructors, Race Conditions, Synchronization & Deadlocks

> **Scope of this page:** the `Thread` constructors and passing work as a method reference; race conditions and lost updates; fixing them with `synchronized` (method and block), `ReentrantLock` and `AtomicInteger`; `volatile` for visibility; deadlocks (the 4 conditions, lock ordering, `tryLock`, detection); livelock and starvation.
> Thread creation and lifecycle: **`019`, `021`**. `wait`/`notify`: **`022`**. Lock types in depth: **`023`, `024`**. CAS, `volatile` internals, optimistic locking: **`025`**. More deadlock material: **`041`**.

### Contents
1. [Thread constructors](#1-thread-constructors)
2. [Passing work as a method reference](#2-passing-work-as-a-method-reference)
3. [Race conditions](#3-race-conditions)
4. [Fix 1: `synchronized` method](#4-fix-1-synchronized-method)
5. [Fix 2: `synchronized` block](#5-fix-2-synchronized-block)
6. [Fix 3: `ReentrantLock`](#6-fix-3-reentrantlock)
7. [Fix 4: atomic classes](#7-fix-4-atomic-classes)
8. [`volatile`: the visibility problem](#8-volatile-the-visibility-problem)
9. [Which tool when?](#9-which-tool-when)
10. [Deadlocks](#10-deadlocks)
11. [Preventing deadlocks](#11-preventing-deadlocks)
12. [Detecting deadlocks](#12-detecting-deadlocks)
13. [Deadlock vs livelock vs starvation](#13-deadlock-vs-livelock-vs-starvation)
14. [Interview questions](#14-interview-questions)

---

## 1. Thread Constructors

| Constructor | Group | Runnable | Name | Stack size |
| :--- | :---: | :---: | :---: | :---: |
| `Thread()` | | | | |
| `Thread(Runnable target)` | | ✅ | | |
| `Thread(String name)` | | | ✅ | |
| `Thread(Runnable target, String name)` | | ✅ | ✅ | |
| `Thread(ThreadGroup g, Runnable target)` | ✅ | ✅ | | |
| `Thread(ThreadGroup g, String name)` | ✅ | | ✅ | |
| `Thread(ThreadGroup g, Runnable target, String name)` | ✅ | ✅ | ✅ | |
| `Thread(ThreadGroup g, Runnable target, String name, long stackSize)` | ✅ | ✅ | ✅ | ✅ |

* **Default name:** `Thread-0`, `Thread-1`, … in creation order.
* **Default group:** the creating thread's group. (Thread groups are legacy; you rarely need them.)
* **Stack size:** a hint in bytes; the JVM may ignore it.
* A thread created without a `Runnable` does nothing when started, unless you subclass `Thread` and override `run()`.
* **Java 21:** builders are the modern style: `Thread.ofPlatform().name("worker").start(task)` and `Thread.ofVirtual().start(task)` (see `030`).

```java
public class ConstructorDemo {
    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> System.out.println("running in " + Thread.currentThread().getName());

        Thread t1 = new Thread(task);                       // default name
        Thread t2 = new Thread(task, "worker-1");           // custom name
        Thread t3 = new Thread("empty");                    // no task: run() does nothing
        // Java 21+: Thread t4 = Thread.ofPlatform().name("built").unstarted(task);

        for (Thread t : new Thread[]{t1, t2, t3}) { t.start(); t.join(); }
        System.out.println(t3.getName() + " finished without printing anything");
    }
}
```

**Output**
```text
running in Thread-0
running in worker-1
empty finished without printing anything
```

---

## 2. Passing Work as a Method Reference

`Runnable` is a functional interface (`void run()`). Any method that takes no arguments and returns `void` matches it, so you can pass `obj::method` (or `ClassName::staticMethod`) wherever a `Runnable` is expected.

```java
class MyClass {
    void t1() { System.out.println("Thread 1 running: " + Thread.currentThread().getName()); }
    void t2() { System.out.println("Thread 2 running: " + Thread.currentThread().getName()); }
    static void hello() { System.out.println("static method on " + Thread.currentThread().getName()); }
}

public class MethodRefDemo {
    public static void main(String[] args) throws InterruptedException {
        MyClass obj = new MyClass();

        Thread a = new Thread(obj::t1, "Thread-One");     // same as () -> obj.t1()
        Thread b = new Thread(obj::t2, "Thread-Two");
        Thread c = new Thread(MyClass::hello, "Thread-Static");

        a.start(); a.join();
        b.start(); b.join();
        c.start(); c.join();
    }
}
```

**Output**
```text
Thread 1 running: Thread-One
Thread 2 running: Thread-Two
static method on Thread-Static
```

> Without the `join()` calls the three lines could appear in any order: thread scheduling is up to the OS.

---

## 3. Race Conditions

A **race condition** happens when several threads access **shared mutable data** and at least one of them writes, so the result depends on the unpredictable timing of the threads.

### 3.1 Check-then-act

![Race condition](race_condition.svg)

```java
class BankAccount {
    private int balance = 1000;

    public void withdraw(int amount) {
        if (balance >= amount) {                                   // check
            System.out.println(Thread.currentThread().getName() + " is withdrawing " + amount);
            sleep(100);                                            // e.g. a DB call
            balance -= amount;                                     // act
            System.out.println(Thread.currentThread().getName() + " done. Remaining balance: " + balance);
        } else {
            System.out.println(Thread.currentThread().getName() + " - Insufficient balance!");
        }
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}

public class RaceDemo {
    public static void main(String[] args) throws InterruptedException {
        BankAccount account = new BankAccount();
        Thread a = new Thread(() -> account.withdraw(1000), "Person-A");
        Thread b = new Thread(() -> account.withdraw(1000), "Person-B");
        a.start(); b.start();
        a.join(); b.join();
    }
}
```

**Output** (a typical run; the order of lines can vary)
```text
Person-A is withdrawing 1000
Person-B is withdrawing 1000
Person-A done. Remaining balance: 0
Person-B done. Remaining balance: -1000
```

Both threads passed the `if` before either one deducted, so the account went negative.

### 3.2 Lost updates: `count++` is not one step

![Lost update](lost_update.svg)

```java
import java.util.concurrent.atomic.AtomicInteger;

public class LostUpdateDemo {
    static int unsafeCount = 0;
    static AtomicInteger safeCount = new AtomicInteger();

    public static void main(String[] args) throws InterruptedException {
        Runnable work = () -> {
            for (int i = 0; i < 100_000; i++) {
                unsafeCount++;                       // READ, ADD, WRITE: can interleave
                safeCount.incrementAndGet();         // one atomic step
            }
        };
        Thread t1 = new Thread(work);
        Thread t2 = new Thread(work);
        t1.start(); t2.start();
        t1.join(); t2.join();

        System.out.println("expected: 200000");
        System.out.println("unsafe:   " + unsafeCount);
        System.out.println("atomic:   " + safeCount.get());
    }
}
```

**Output** (the unsafe number changes every run)
```text
expected: 200000
unsafe:   191532
atomic:   200000
```

**Critical section:** the part of the code that touches shared data and must not be run by two threads at once. Every fix below makes the critical section **atomic** (all-or-nothing, as seen by other threads).

---

## 4. Fix 1: `synchronized` Method

![Monitor lock](monitor_lock.svg)

* Every Java object has a built-in **monitor** (intrinsic) lock.
* A `synchronized` instance method acquires the monitor of `this` before running and releases it afterwards, **even if an exception is thrown**.
* While one thread holds it, other threads calling **any** `synchronized` method on the **same object** block.
* `static synchronized` methods lock the `Class` object (`BankAccount.class`) instead, so they don't block instance-level `synchronized` methods.
* Monitors are **reentrant**: the owning thread can call another `synchronized` method on the same object without deadlocking itself.

```java
class SafeAccount {
    private int balance = 1000;

    public synchronized void withdraw(int amount) {
        if (balance >= amount) {
            System.out.println(Thread.currentThread().getName() + " is withdrawing " + amount);
            sleep(100);
            balance -= amount;
            System.out.println(Thread.currentThread().getName() + " done. Remaining balance: " + balance);
        } else {
            System.out.println(Thread.currentThread().getName() + " - Insufficient balance! Balance: " + balance);
        }
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}

public class SyncMethodDemo {
    public static void main(String[] args) throws InterruptedException {
        SafeAccount account = new SafeAccount();
        Thread a = new Thread(() -> account.withdraw(1000), "Person-A");
        Thread b = new Thread(() -> account.withdraw(1000), "Person-B");
        a.start(); b.start();
        a.join(); b.join();
    }
}
```

**Output** (whichever thread gets the lock first withdraws)
```text
Person-A is withdrawing 1000
Person-A done. Remaining balance: 0
Person-B - Insufficient balance! Balance: 0
```

---

## 5. Fix 2: `synchronized` Block

![Method vs block](sync_method_vs_block.svg)

Lock only the critical section, so the rest of the method runs in parallel.

```java
class BlockAccount {
    private int balance = 1000;
    private final Object lock = new Object();      // private lock: outside code can't grab it

    public void withdraw(int amount) {
        System.out.println(Thread.currentThread().getName() + " preparing withdrawal...");   // not locked

        synchronized (lock) {                      // only this part is exclusive
            if (balance >= amount) {
                sleep(100);
                balance -= amount;
                System.out.println(Thread.currentThread().getName() + " done. Balance: " + balance);
            } else {
                System.out.println(Thread.currentThread().getName() + " - Insufficient! Balance: " + balance);
            }
        }
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}

public class SyncBlockDemo {
    public static void main(String[] args) throws InterruptedException {
        BlockAccount account = new BlockAccount();
        Thread a = new Thread(() -> account.withdraw(1000), "Person-A");
        Thread b = new Thread(() -> account.withdraw(1000), "Person-B");
        a.start(); b.start();
        a.join(); b.join();
    }
}
```

**Output** (order of the first two lines varies)
```text
Person-A preparing withdrawal...
Person-B preparing withdrawal...
Person-A done. Balance: 0
Person-B - Insufficient! Balance: 0
```

| `synchronized (…)` on | Locks |
| :--- | :--- |
| `this` | the current object (same as a synchronized instance method) |
| a `private final Object lock` | a dedicated lock: **preferred**, nobody else can lock it by accident |
| `SomeClass.class` | the class-level lock (same as a `static synchronized` method) |

> **Don't** synchronize on objects that may be shared or swapped: string literals (interned, shared JVM-wide), boxed values like `Integer` (cached), or a non-final field that gets reassigned.

---

## 6. Fix 3: `ReentrantLock`

An explicit lock from `java.util.concurrent.locks` with features `synchronized` lacks. **Always unlock in `finally`.**

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

class LockAccount {
    private int balance = 1000;
    private final ReentrantLock lock = new ReentrantLock();

    public void withdraw(int amount) {
        lock.lock();
        try {
            if (balance >= amount) {
                balance -= amount;
                System.out.println(Thread.currentThread().getName() + " done. Balance: " + balance);
            } else {
                System.out.println(Thread.currentThread().getName() + " - Insufficient! Balance: " + balance);
            }
        } finally {
            lock.unlock();                         // released even if an exception is thrown
        }
    }

    public boolean tryWithdraw(int amount) throws InterruptedException {
        if (!lock.tryLock(500, TimeUnit.MILLISECONDS)) {   // don't wait forever
            System.out.println("busy, try later");
            return false;
        }
        try {
            balance -= amount;
            return true;
        } finally {
            lock.unlock();
        }
    }
}

public class ReentrantLockDemo {
    public static void main(String[] args) throws InterruptedException {
        LockAccount account = new LockAccount();
        Thread a = new Thread(() -> account.withdraw(1000), "Person-A");
        Thread b = new Thread(() -> account.withdraw(1000), "Person-B");
        a.start(); b.start();
        a.join(); b.join();
    }
}
```

**Output**
```text
Person-A done. Balance: 0
Person-B - Insufficient! Balance: 0
```

| Feature | `synchronized` | `ReentrantLock` |
| :--- | :--- | :--- |
| Acquire / release | automatic | manual `lock()` / `unlock()` in `finally` |
| Try without blocking | no | `tryLock()` |
| Timeout | no | `tryLock(time, unit)` |
| Interruptible wait | no | `lockInterruptibly()` |
| Fairness (FIFO) | no | `new ReentrantLock(true)` |
| Multiple wait conditions | one (`wait`/`notify`) | many `Condition`s |
| Lock across methods | no (block-scoped) | yes |
| Inspect | no | `isLocked()`, `getHoldCount()`, `getQueueLength()` |

---

## 7. Fix 4: Atomic Classes

For a **single variable** read-modify-write (counters, flags, references), `AtomicInteger`, `AtomicLong`, `AtomicBoolean` and `AtomicReference` are lock-free and faster than a lock. They use CAS (compare-and-swap) internally; see **`025`**.

```java
AtomicInteger hits = new AtomicInteger();
hits.incrementAndGet();                 // ++hits, atomic
hits.addAndGet(5);
hits.compareAndSet(6, 100);             // set to 100 only if it's currently 6
```

> Atomics protect **one** variable. If two variables must change together (debit one account, credit another), you still need a lock.

---

## 8. `volatile`: the Visibility Problem

Even without lost updates, a thread can keep seeing an **old value** of a variable written by another thread: values may be cached in registers/CPU caches, and the JIT may hoist a read out of a loop. `volatile` guarantees that every read sees the most recent write.

```java
public class VolatileFlagDemo {
    private static volatile boolean running = true;     // try removing volatile

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            long loops = 0;
            while (running) {                            // re-reads the field each time because it's volatile
                loops++;
            }
            System.out.println("worker stopped");
        });
        worker.start();

        Thread.sleep(500);
        running = false;                                 // main thread signals stop
        System.out.println("stop signal sent");
        worker.join(2000);
        System.out.println("worker alive? " + worker.isAlive());
    }
}
```

**Output** (the first two lines can appear in either order)
```text
worker stopped
stop signal sent
worker alive? false
```

> Without `volatile` the JIT is allowed to read `running` once and loop forever (on many JVMs it actually does). `volatile` fixes **visibility only**: `volatile int count; count++` still loses updates. Use it for flags written by one thread and read by others.

---

## 9. Which Tool When?

| Tool | Solves | Blocking? | Use for |
| :--- | :--- | :--- | :--- |
| `synchronized` method | atomicity + visibility | yes | simple: the whole method is the critical section |
| `synchronized` block | atomicity + visibility | yes | only part of the method is critical |
| `ReentrantLock` | atomicity + visibility | yes (or `tryLock`) | timeouts, fairness, interruptible waits, multiple conditions |
| `AtomicInteger` & co. | atomicity of ONE variable | no (CAS) | counters, flags, single references |
| `volatile` | visibility only | no | stop flags, one writer / many readers |
| Immutable objects | nothing to protect | no | shared config, values |

**Golden rules**
1. Keep critical sections as **small** as possible.
2. Release explicit locks in `finally`.
3. Don't call slow or unknown code (I/O, callbacks) while holding a lock.
4. Prefer atomics for single counters/flags.
5. Prefer higher-level tools (`ConcurrentHashMap`, executors, `BlockingQueue`) over hand-written locking.

---

## 10. Deadlocks

![Deadlock cycle](deadlock_cycle.svg)

A **deadlock** happens when threads each hold a lock and wait for a lock another one holds, forming a cycle. Nobody can proceed: no exception is thrown, the program just hangs.

> Person-A holds the **pen** and needs the **notebook**; Person-B holds the **notebook** and needs the **pen**.

```java
public class DeadlockDemo {
    private static final Object lockA = new Object();
    private static final Object lockB = new Object();

    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> {
            synchronized (lockA) {
                System.out.println("Thread-1: holding Lock-A, waiting for Lock-B...");
                sleep(100);
                synchronized (lockB) { System.out.println("Thread-1: got both"); }
            }
        }, "Thread-1");

        Thread t2 = new Thread(() -> {
            synchronized (lockB) {
                System.out.println("Thread-2: holding Lock-B, waiting for Lock-A...");
                sleep(100);
                synchronized (lockA) { System.out.println("Thread-2: got both"); }
            }
        }, "Thread-2");

        t1.setDaemon(true); t2.setDaemon(true);    // only so this demo can exit
        t1.start(); t2.start();
        t1.join(1000);
        System.out.println("after 1 s: t1 " + t1.getState() + ", t2 " + t2.getState());
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

**Output** (the first two lines can swap)
```text
Thread-1: holding Lock-A, waiting for Lock-B...
Thread-2: holding Lock-B, waiting for Lock-A...
after 1 s: t1 BLOCKED, t2 BLOCKED
```

### The 4 conditions (Coffman conditions)

![Four conditions](deadlock_conditions.svg)

All four must hold at the same time; break **any one** and deadlock can't happen.

| Condition | Meaning | How to break it |
| :--- | :--- | :--- |
| Mutual exclusion | a lock is held by one thread at a time | use lock-free structures / immutable data where possible |
| Hold and wait | a thread holds one lock while waiting for another | acquire all locks at once, or `tryLock` and release on failure |
| No preemption | a held lock can't be taken away | `tryLock(timeout)`: the thread gives it up voluntarily |
| Circular wait | T1 waits for T2 waits for T1 | **lock ordering**: everyone takes locks in the same order |

---

## 11. Preventing Deadlocks

### 11.1 Lock ordering (simplest, most common)

![Lock ordering](lock_ordering.svg)

If every thread acquires `lockA` before `lockB`, a cycle is impossible: a thread that can't get `lockA` simply waits while holding nothing.

**Real example: bank transfers.** `alice.transferTo(bob)` and `bob.transferTo(alice)` lock in opposite orders and can deadlock. Fix: always lock the account with the smaller id first.

```java
class Account {
    private static int nextId = 1;
    final int id = nextId++;
    final String name;
    double balance;

    Account(String name, double balance) { this.name = name; this.balance = balance; }

    void transferTo(Account target, double amount) {
        Account first = this.id < target.id ? this : target;     // fixed global order
        Account second = this.id < target.id ? target : this;

        synchronized (first) {
            sleep(50);                                            // widen the window: still safe
            synchronized (second) {
                this.balance -= amount;
                target.balance += amount;
                System.out.println("Transferred " + amount + " from " + name + " to " + target.name);
            }
        }
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}

public class TransferDemo {
    public static void main(String[] args) throws InterruptedException {
        Account alice = new Account("Alice", 5000);
        Account bob = new Account("Bob", 3000);

        Thread t1 = new Thread(() -> alice.transferTo(bob, 1000));
        Thread t2 = new Thread(() -> bob.transferTo(alice, 500));
        t1.start(); t2.start();
        t1.join(); t2.join();
        System.out.println("Alice=" + alice.balance + " Bob=" + bob.balance);
    }
}
```

**Output** (the two transfer lines can appear in either order)
```text
Transferred 1000.0 from Alice to Bob
Transferred 500.0 from Bob to Alice
Alice=4500.0 Bob=3500.0
```

### 11.2 `tryLock` with timeout and back-off

![tryLock back-off](trylock_backoff.svg)

```java
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

public class TryLockDemo {
    static final ReentrantLock lockA = new ReentrantLock();
    static final ReentrantLock lockB = new ReentrantLock();

    static void work(ReentrantLock first, ReentrantLock second, String name) {
        while (true) {
            try {
                if (first.tryLock(50, TimeUnit.MILLISECONDS)) {
                    try {
                        Thread.sleep(50);
                        if (second.tryLock(50, TimeUnit.MILLISECONDS)) {
                            try {
                                System.out.println(name + ": got both locks, working");
                                return;
                            } finally {
                                second.unlock();
                            }
                        }
                        System.out.println(name + ": couldn't get second lock, backing off");
                    } finally {
                        first.unlock();                                  // give the first lock back
                    }
                }
                Thread.sleep(ThreadLocalRandom.current().nextInt(20, 80)); // random back-off avoids livelock
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> work(lockA, lockB, "Thread-1"));
        Thread t2 = new Thread(() -> work(lockB, lockA, "Thread-2"));   // opposite order on purpose
        t1.start(); t2.start();
        t1.join(); t2.join();
        System.out.println("both finished: no deadlock");
    }
}
```

**Output** (varies; the back-off lines may appear zero or more times)
```text
Thread-1: couldn't get second lock, backing off
Thread-2: couldn't get second lock, backing off
Thread-1: couldn't get second lock, backing off
Thread-2: got both locks, working
Thread-1: got both locks, working
both finished: no deadlock
```

### 11.3 Other strategies

* **Shrink lock scope:** do slow work (DB calls, HTTP calls) **outside** the lock; lock only the few lines that touch shared state.
* **Use one lock** for resources that are always used together.
* **Don't call alien methods** (callbacks, listeners, overridable methods) while holding a lock; you can't know which locks they take.
* **Use higher-level concurrency utilities** (`ConcurrentHashMap`, `BlockingQueue`, executors) that are already deadlock-free.

---

## 12. Detecting Deadlocks

* **Thread dump:** `jstack <pid>`, `jcmd <pid> Thread.print`, VisualVM, or Ctrl+Break (Windows) / `kill -3` (Linux) in the console. The JVM prints `Found one Java-level deadlock:` with the threads and locks involved.
* **Programmatically:** `ThreadMXBean.findDeadlockedThreads()`.

```java
import java.lang.management.ManagementFactory;
import java.lang.management.ThreadInfo;
import java.lang.management.ThreadMXBean;

public class DeadlockDetector {
    public static void main(String[] args) throws InterruptedException {
        Object lockA = new Object();
        Object lockB = new Object();

        Thread t1 = new Thread(() -> {
            synchronized (lockA) { pause(); synchronized (lockB) { } }
        }, "worker-1");
        Thread t2 = new Thread(() -> {
            synchronized (lockB) { pause(); synchronized (lockA) { } }
        }, "worker-2");
        t1.setDaemon(true); t2.setDaemon(true);
        t1.start(); t2.start();

        Thread.sleep(500);                                       // let the deadlock form
        ThreadMXBean bean = ManagementFactory.getThreadMXBean();
        long[] ids = bean.findDeadlockedThreads();
        if (ids == null) {
            System.out.println("No deadlock detected.");
            return;
        }
        System.out.println("DEADLOCK DETECTED between " + ids.length + " threads:");
        for (ThreadInfo info : bean.getThreadInfo(ids)) {
            System.out.println("  " + info.getThreadName() + " waiting for lock held by " + info.getLockOwnerName());
        }
    }

    static void pause() {
        try { Thread.sleep(100); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

**Output** (thread order varies)
```text
DEADLOCK DETECTED between 2 threads:
  worker-2 waiting for lock held by worker-1
  worker-1 waiting for lock held by worker-2
```

---

## 13. Deadlock vs Livelock vs Starvation

![Deadlock, livelock, starvation](deadlock_livelock_starvation.svg)

| | Deadlock | Livelock | Starvation |
| :--- | :--- | :--- | :--- |
| What happens | threads block, waiting on each other | threads keep reacting to each other without progress | one thread never gets the lock/CPU |
| Thread state | `BLOCKED` / `WAITING` | `RUNNABLE` (busy) | waiting while others run |
| Analogy | two cars nose to nose on a one-lane bridge | two people stepping aside in a hallway, again and again | a polite person who never gets served at a crowded counter |
| Fix | lock ordering, `tryLock` | random back-off | fair locks (`new ReentrantLock(true)`), avoid holding locks long |

---

## 14. Interview Questions

**Q1. What is a race condition?**
Two or more threads access shared mutable data, at least one writes, and there's no synchronization, so the result depends on timing. Examples: check-then-act (`if (balance >= x) balance -= x`) and read-modify-write (`count++`).

**Q2. Why isn't `count++` thread-safe?**
It compiles to read, add, write. Two threads can both read the same value and both write back value+1, losing an update.

**Q3. What does `synchronized` guarantee?**
Mutual exclusion (only one thread in the critical section per lock) and visibility (changes made before releasing the lock are visible to the next thread that acquires it: a happens-before relation).

**Q4. What does a `synchronized` instance method lock? A `static synchronized` method?**
The instance method locks `this`; the static method locks the `Class` object. They are different locks, so they don't block each other.

**Q5. If thread A is in one synchronized method of an object, can thread B enter another synchronized method of the same object?**
No, both need the same monitor. It can enter non-synchronized methods, or synchronized methods of a different object.

**Q6. Synchronized method vs block?**
A block can lock just the critical section and can use a private lock object, which gives better concurrency and encapsulation.

**Q7. What does "reentrant" mean?**
A thread that already holds a lock can acquire it again (e.g. one synchronized method calling another on the same object) without blocking itself. Both `synchronized` and `ReentrantLock` are reentrant.

**Q8. `synchronized` vs `ReentrantLock`?**
`ReentrantLock` adds `tryLock`, timeouts, interruptible waits, fairness and multiple `Condition`s, but you must unlock in `finally`. `synchronized` is simpler and releases automatically.

**Q9. `volatile` vs `synchronized`?**
`volatile` gives visibility (and ordering) for one variable but no mutual exclusion, so compound actions like `count++` are still unsafe. `synchronized` gives both mutual exclusion and visibility.

**Q10. When are atomic classes enough?**
When the shared state is a single variable updated with one operation (increment, compare-and-set). For multiple variables that must change together, use a lock.

**Q11. What is a deadlock? Name the four necessary conditions.**
A cycle of threads each holding a lock and waiting for one held by another. Conditions: mutual exclusion, hold and wait, no preemption, circular wait.

**Q12. How do you prevent deadlocks?**
Lock ordering (breaks circular wait), `tryLock` with timeout and back-off (breaks hold-and-wait / no-preemption), smaller lock scope, one lock for related resources, no alien calls under a lock.

**Q13. How do you detect a deadlock in production?**
Take a thread dump (`jstack`, `jcmd Thread.print`, VisualVM). The JVM reports Java-level deadlocks explicitly. Programmatically: `ThreadMXBean.findDeadlockedThreads()`.

**Q14. Deadlock vs livelock vs starvation?**
Deadlock: blocked forever, no progress. Livelock: active but no progress (threads keep yielding to each other). Starvation: some threads progress while one never gets the resource.

**Q15. Can a single thread deadlock?**
Not with reentrant locks on itself. It can with non-reentrant constructs (e.g. waiting on its own `Future` from inside the only pool thread, or `join()` on itself, which waits forever).

**Q16. Why shouldn't you synchronize on a String literal or an Integer?**
Literals are interned and small Integers are cached, so unrelated code elsewhere may lock the same object, causing unexpected contention or deadlocks.
