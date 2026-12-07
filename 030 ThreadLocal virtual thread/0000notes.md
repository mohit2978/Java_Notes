# ThreadLocal and Virtual Threads

Two topics that keep coming up together:

* **ThreadLocal** gives every thread **its own copy** of a variable. There are no locks, because nothing is shared.
* **Virtual threads** (Java 21) are threads so cheap that you can give **every task its own thread**, even a million of them. Because there are so many threads, how you use `ThreadLocal` starts to matter.

> **Running the examples:** every class below was compiled and run. The outputs shown are the real ones.
> The ThreadLocal examples run on any Java 8+.
> This repo uses **Java 20**, where virtual threads are still a preview feature, so they need a flag:
> `java --enable-preview --source 20 VirtualBasics.java`. **On Java 21+ no flag is needed.**

---

# Part A: ThreadLocal

## 1. The problem: one field shared by many threads

A Spring `@Service` or a servlet is a **single object** used by every request thread at the same time.
If you store per-request data in a normal field, one thread overwrites another thread's value.

![Shared field vs ThreadLocal, animated](tl_race_vs_threadlocal_animated.svg)

```java
public class RaceVsThreadLocal {
    static class UserService {                       // shared field: unsafe
        private String userName;
        void process(String name) {
            userName = name;
            sleep(100);                              // another thread overwrites userName meanwhile
            System.out.println("shared field  " + Thread.currentThread().getName() + " -> " + userName);
        }
    }

    static class UserServiceSafe {                   // one ThreadLocal, a value per thread
        private final ThreadLocal<String> userName = new ThreadLocal<>();
        void process(String name) {
            userName.set(name);
            try {
                sleep(100);
                System.out.println("ThreadLocal   " + Thread.currentThread().getName() + " -> " + userName.get());
            } finally {
                userName.remove();
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        UserService unsafe = new UserService();
        Thread a = new Thread(() -> unsafe.process("Alice"), "T1");
        Thread b = new Thread(() -> { sleep(20); unsafe.process("Bob"); }, "T2");
        a.start(); b.start(); a.join(); b.join();

        UserServiceSafe safe = new UserServiceSafe();
        Thread c = new Thread(() -> safe.process("Alice"), "T1");
        Thread d = new Thread(() -> { sleep(20); safe.process("Bob"); }, "T2");
        c.start(); d.start(); c.join(); d.join();
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

Output:

```
shared field  T1 -> Bob
shared field  T2 -> Bob
ThreadLocal   T1 -> Alice
ThreadLocal   T2 -> Bob
```

There are three ways to fix the shared field:

| Fix | Cost |
|---|---|
| pass `name` as a method parameter | best, if you can change every method signature along the way |
| `synchronized` | threads now wait for each other, and it is still wrong: T1 would read Bob after the lock is released |
| `ThreadLocal` | each thread gets its own slot, with no waiting. Good for context that is needed deep in the call stack (user, transaction, trace id) |

---

## 2. The API

| Method | What it does |
|---|---|
| `new ThreadLocal<>()` | creates the **key**. Usually a `static final` field |
| `ThreadLocal.withInitial(() -> v)` | `get()` returns `v` the first time a thread asks, instead of `null` |
| `set(v)` | stores `v` for the **current thread only** |
| `get()` | reads the current thread's value (`null` or the initial value if it was never set) |
| `remove()` | deletes the current thread's entry. **Always do this in `finally`** |

### Dry run: how the values change in each thread

![ThreadLocal per-thread values dry run, animated](tl_per_thread_values_animated.svg)

```java
public class ThreadLocalBasics {
    static final ThreadLocal<String> user = new ThreadLocal<>();
    static final ThreadLocal<Integer> counter = ThreadLocal.withInitial(() -> 0);

    public static void main(String[] args) throws InterruptedException {
        user.set("main-user");                                     // stored in main's map

        Thread t1 = new Thread(() -> {
            System.out.println("T1 before set: " + user.get());     // null: T1's map is empty
            user.set("Alice");
            counter.set(counter.get() + 1);
            counter.set(counter.get() + 1);
            System.out.println("T1 after set : " + user.get() + ", counter=" + counter.get());
            user.remove();
            System.out.println("T1 after remove: " + user.get());
        }, "T1");

        Thread t2 = new Thread(() -> {
            user.set("Bob");
            counter.set(counter.get() + 10);
            System.out.println("T2           : " + user.get() + ", counter=" + counter.get());
        }, "T2");

        t1.start(); t1.join();
        t2.start(); t2.join();

        System.out.println("main         : " + user.get() + ", counter=" + counter.get());  // untouched by T1/T2
        user.remove();
        counter.remove();
    }
}
```

Output:

```
T1 before set: null
T1 after set : Alice, counter=2
T1 after remove: null
T2           : Bob, counter=10
main         : main-user, counter=0
```

What to take from it:

* `main` set `"main-user"`, but T1 still saw `null`. **Values are never shared or copied** between threads.
* `counter` starts at 0 **separately in every thread**: T1 reached 2, T2 reached 10, and main is still 0.
* T1 and T2 ran one after the other and never ran at the same time. Their values are separate anyway, because isolation comes from *which thread* is running, not from timing.

---

## 3. Internals: where is the value actually stored?

Most people assume the ThreadLocal holds a `Map<Thread, Value>`. It is the other way round: **every `Thread` object has a map**, and the `ThreadLocal` is the key into it.

![get() internals and the stale entry leak, animated](tl_internals_and_leak_animated.svg)

```java
// simplified JDK source
public T get() {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = t.threadLocals;              // a field on Thread
    if (map != null) {
        ThreadLocalMap.Entry e = map.getEntry(this);  // this ThreadLocal is the key
        if (e != null) return (T) e.value;
    }
    return setInitialValue();                         // calls initialValue() / withInitial supplier
}

static class Entry extends WeakReference<ThreadLocal<?>> {   // key is WEAK
    Object value;                                            // value is STRONG
}
```

* **No synchronization is needed.** A thread only ever touches its own map.
* The map is a custom open-addressing hash table (linear probing), indexed by `threadLocalHashCode`.
* **Weak key:** if your code no longer references the `ThreadLocal`, the key can be garbage collected.
* **Strong value:** the value is still reachable through `Thread → map → entry → value`, so it is **not** collected while the thread is alive. This is the classic **ThreadLocal memory leak**, and it gets worse in thread pools, where threads live forever.
* The JDK cleans these stale `(null, value)` entries only lazily, during later `get`/`set`/`remove` calls on the same map. The only reliable fix is `remove()`.

---

## 4. InheritableThreadLocal: passing a value to a child thread

![InheritableThreadLocal copy at construction, animated](tl_inheritable_animated.svg)

```java
public class InheritableDemo {
    static final ThreadLocal<String> plain = new ThreadLocal<>();
    static final InheritableThreadLocal<String> inheritable = new InheritableThreadLocal<>();

    public static void main(String[] args) throws InterruptedException {
        plain.set("request-42");
        inheritable.set("request-42");

        Thread child = new Thread(() -> {                                // inheritable values are COPIED here (constructor)
            sleep(100);                                                  // parent changes its value meanwhile
            System.out.println("child plain       = " + plain.get());
            System.out.println("child inheritable = " + inheritable.get());
        });
        child.start();

        inheritable.set("request-99");                                   // later change: not seen by the child
        child.join();
        System.out.println("parent inheritable = " + inheritable.get());
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

Output:

```
child plain       = null
child inheritable = request-42
parent inheritable = request-99
```

* The copy is made **once, in the `Thread` constructor**, into the child's separate `inheritableThreadLocals` map. It is a snapshot, not a live link.
* The copy is shallow: parent and child share the same object reference. If the value is mutable (a `List`, say), both see each other's changes. Override `childValue(parent)` to make a deep copy.
* **It is useless with thread pools.** Pool threads are created once, so they carry whatever value happened to exist back then. That is stale data from the wrong request. Pass the value explicitly, or use a wrapper such as Alibaba's TransmittableThreadLocal.

---

## 5. Thread pools and ThreadLocal: the real-world bug

![Pool thread reuse leak vs remove(), animated](tl_pool_leak_vs_remove_animated.svg)

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class PoolLeakDemo {
    static final ThreadLocal<String> currentUser = new ThreadLocal<>();

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(1);          // ONE reused worker thread

        pool.submit(() -> currentUser.set("Alice")).get();               // request 1: forgets remove()
        pool.submit(() -> System.out.println("request 2 (no remove)  sees: " + currentUser.get())).get();

        pool.submit(() -> {
            try {
                currentUser.set("Carol");                                // request 3: cleans up properly
            } finally {
                currentUser.remove();
            }
        }).get();
        pool.submit(() -> System.out.println("request 4 (after remove) sees: " + currentUser.get())).get();
        pool.shutdown();
    }
}
```

Output:

```
request 2 (no remove)  sees: Alice
request 4 (after remove) sees: null
```

Tomcat request threads are pooled too. The usual pattern sets the value at the edge of the request and clears it in `finally`:

```java
public class UserContextFilter implements Filter {
    private static final ThreadLocal<String> USER = new ThreadLocal<>();

    public static String currentUser() { return USER.get(); }   // used anywhere deep in the call stack

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        USER.set(((HttpServletRequest) req).getHeader("X-User"));
        try {
            chain.doFilter(req, res);
        } finally {
            USER.remove();                                      // the thread goes back to the pool clean
        }
    }
}
```

---

## 6. Where ThreadLocal is used for real

| Use | Example |
|---|---|
| Request / security context | Spring Security `SecurityContextHolder`, Spring `RequestContextHolder` |
| Transactions | Spring `TransactionSynchronizationManager` keeps the current JDBC connection per thread, so every DAO in the same `@Transactional` method uses the same connection |
| Logging correlation | SLF4J/Logback `MDC.put("traceId", id)`: every log line on that thread prints the trace id |
| Non-thread-safe objects, one per thread | `ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"))`. On Java 8+ use the immutable `DateTimeFormatter` instead |
| Per-thread random numbers | `ThreadLocalRandom.current()`, which avoids contention on a shared `Random` |

---

## 7. ThreadLocal interview questions

**Q1. What is ThreadLocal? Does it make an object thread-safe?**
It gives each thread its own independent value behind one shared key. It only gives you *thread confinement*. If you `set()` the same mutable object into two threads, that object is still shared and still unsafe.

**Q2. Where are the values stored?**
In a `ThreadLocalMap` held in the `Thread.threadLocals` field. The key is the `ThreadLocal` (as a weak reference) and the value is held strongly. They are not stored inside the ThreadLocal object.

**Q3. Why is the key weak but the value strong?**
A weak key means an unused `ThreadLocal` can be garbage collected. A strong value means your data can't disappear while you still need it. The downside: after the key is collected, `(null, value)` stays behind until the thread dies or the map cleans it up.

**Q4. How does a ThreadLocal memory leak happen?**
A long-lived thread (from a pool) keeps an entry whose value is large, or whose class belongs to a redeployed webapp, which pins the whole ClassLoader. The thread never dies, so the value is never freed. **Fix:** call `remove()` in `finally`.

**Q5. What happens if you forget `remove()` in a thread pool?**
Two bugs: **data leakage** (the next task on that thread sees the previous user's data, see section 5) and a **memory leak**.

**Q6. `set(null)` vs `remove()`?**
`set(null)` keeps the entry with a null value. `remove()` deletes the entry. Also, with `withInitial`, after `remove()` the next `get()` runs the supplier again and returns the initial value, while after `set(null)` it returns `null`.

**Q7. What does `withInitial` / `initialValue()` do?**
It supplies the value the first time `get()` is called on a thread that has no entry. The supplier runs once per thread (and again after `remove()`).

**Q8. ThreadLocal vs synchronized?**
`synchronized` makes threads **take turns** on one shared value. ThreadLocal gives each thread **its own** value, so they never wait. They solve different problems: shared state vs per-thread state.

**Q9. Does a child thread see the parent's ThreadLocal?**
No. Only `InheritableThreadLocal` values are visible, and they are copied once in the `Thread` constructor. Later changes in the parent are not seen.

**Q10. Why is InheritableThreadLocal broken with thread pools / `CompletableFuture`?**
The worker threads were created long before your request, so they hold an old snapshot or nothing at all. Pass context explicitly, or wrap tasks so they capture and restore it.

**Q11. Why is ThreadLocal usually declared `static final`?**
You need one key per *kind* of data, not one per object instance. A non-static ThreadLocal creates a new key for every instance and makes stale entries more likely.

**Q12. How does ThreadLocal behave with virtual threads?**
It works: each virtual thread has its own map. But with a million virtual threads that's a million copies. Using ThreadLocal as a per-thread *cache* is useless, because every task gets a fresh thread. For passing context, prefer `ScopedValue` (section B6).

---

# Part B: Virtual Threads

## 1. Why we need them

The classic server model is **one thread per request**. A request spends most of its time *waiting* on a database, HTTP calls or files, and the thread is blocked the whole time.

* A platform thread = **an OS thread** with roughly a **1 MB stack reserved**, and it is expensive to create.
* Tomcat's default is 200 threads, so at most 200 requests can be **in progress** at once, even when they are all just waiting.
* The old way around this was reactive programming (WebFlux, `CompletableFuture` chains). It scales, but it is hard to write, read and debug.

**Virtual threads** keep the simple blocking code and drop the limit. While a virtual thread waits, it releases the OS thread.

> Throughput (requests/second) ≈ concurrent requests / time per request. The time per request does not change. Virtual threads raise the number of **concurrent** requests.

---

## 2. Dry run: platform threads vs virtual threads

The scenario: 4 tasks, each doing 1 unit of CPU, then 3 units waiting on I/O, then 1 unit of CPU. The hardware is the same both times: **2 OS threads**.

![Platform vs virtual threads dry run, animated](vt_platform_vs_virtual_dry_run_animated.svg)

| Time | Platform pool (2 threads) | Virtual threads (2 carriers) |
|---|---|---|
| 0 | T1, T2 run on OS-1, OS-2 | VT1, VT2 **mount** on carrier-1, carrier-2 |
| 1 | T1, T2 block on I/O. **The OS threads are stuck**, and T3, T4 wait in the queue | VT1, VT2 **unmount**: their stack frames are copied to the heap. VT3, VT4 mount on the freed carriers |
| 2 | still blocked | VT3, VT4 also park on I/O |
| 4 | I/O done, T1, T2 finish | VT1, VT2 **re-mount on any free carrier** and finish |
| 5 | only now do T3, T4 get a thread | VT3, VT4 finish at 6 ✔ |
| 10 | platform finishes | — |

The terms:

* **Carrier thread**: a platform thread from the JVM's internal `ForkJoinPool`. By default there is one per CPU core.
* **Mount**: the virtual thread's stack is placed on a carrier and runs.
* **Unmount / park**: on a blocking call (socket read, `sleep`, `BlockingQueue.take`, `lock.lock()`…) the JDK saves the stack to the heap and frees the carrier.
* The JDK's blocking APIs were rewritten for this, so **your code doesn't change**. You write normal blocking code.

---

## 3. Creating virtual threads

```java
public class VirtualBasics {
    public static void main(String[] args) throws InterruptedException {
        Thread platform = Thread.ofPlatform().name("platform-1").start(() -> {});
        platform.join();
        System.out.println(platform + " isVirtual=" + platform.isVirtual());

        Thread vt = Thread.ofVirtual().name("vt-1").start(() -> {
            System.out.println("before sleep: " + Thread.currentThread());
            try { Thread.sleep(50); } catch (InterruptedException e) { }
            System.out.println("after  sleep: " + Thread.currentThread());
        });
        vt.join();
        System.out.println("isVirtual=" + vt.isVirtual() + " isDaemon=" + vt.isDaemon());
    }
}
```

Output (Java 20 with `--enable-preview`):

```
Thread[#27,platform-1,5,] isVirtual=false
before sleep: VirtualThread[#28,vt-1]/runnable@ForkJoinPool-1-worker-1
after  sleep: VirtualThread[#28,vt-1]/runnable@ForkJoinPool-1-worker-1
isVirtual=true isDaemon=true
```

`@ForkJoinPool-1-worker-1` is the **carrier** the virtual thread is currently mounted on. After a sleep it may come back on a different worker. Here only one virtual thread exists, so it got the same one.

All the ways to create one:

```java
Thread.startVirtualThread(task);                                   // simplest
Thread.ofVirtual().name("worker-", 0).start(task);                 // named worker-0, worker-1, ...
ThreadFactory f = Thread.ofVirtual().factory();                    // for libraries that take a factory
try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {   // new VT for every task
    ex.submit(task);
}                                                                  // close() waits for all tasks
```

Virtual threads are **always daemon threads**, and `setPriority` is ignored.

---

## 4. How much faster? A real measurement

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.stream.IntStream;

public class ThroughputDemo {
    static void blockingCall() {
        try { Thread.sleep(100); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }  // like a 100 ms DB/HTTP call
    }

    static long run(ExecutorService executor, int tasks) {
        long start = System.nanoTime();
        try (executor) {                                                  // close() waits for all tasks
            IntStream.range(0, tasks).forEach(i -> executor.submit(ThroughputDemo::blockingCall));
        }
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) {
        int tasks = 10_000;
        System.out.println("10,000 tasks, each blocks 100 ms");
        System.out.println("fixed pool of 200 platform threads : " + run(Executors.newFixedThreadPool(200), tasks) + " ms");
        System.out.println("virtual thread per task            : " + run(Executors.newVirtualThreadPerTaskExecutor(), tasks) + " ms");
    }
}
```

Output (timings vary by machine):

```
10,000 tasks, each blocks 100 ms
fixed pool of 200 platform threads : 5564 ms
virtual thread per task            : 328 ms
```

* With 200 threads: 10,000 / 200 = 50 rounds × 100 ms ≈ **5 s**.
* With virtual threads: all 10,000 wait **at the same time**, so it takes ≈ 100 ms plus the cost of creating them.
* If the task were CPU work instead of `sleep`, virtual threads would give **no speed-up**. The CPU cores are the limit either way.

---

## 5. Pinning: when a virtual thread can't unmount

![Pinning with synchronized vs ReentrantLock, animated](vt_pinning_animated.svg)

On **Java 21–23**, a virtual thread that blocks **inside a `synchronized` block** stays stuck to its carrier (it is *pinned*). The carrier is then blocked exactly like a platform thread. If enough virtual threads get pinned, all carriers are taken and the whole application stalls.

```java
import java.util.concurrent.locks.ReentrantLock;

public class PinningDemo {
    static final Object monitor = new Object();
    static final ReentrantLock lock = new ReentrantLock();

    public static void main(String[] args) throws InterruptedException {
        Thread pinned = Thread.ofVirtual().name("vt-synchronized").start(() -> {
            synchronized (monitor) {            // holding a monitor ...
                sleep(50);                      // ... while blocking → pinned (Java 21-23)
            }
        });
        pinned.join();

        Thread free = Thread.ofVirtual().name("vt-reentrantlock").start(() -> {
            lock.lock();
            try { sleep(50); }                  // unmounts normally, nothing reported
            finally { lock.unlock(); }
        });
        free.join();
        System.out.println("done");
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

Run with `-Djdk.tracePinnedThreads=short` (Java 20, `--enable-preview`):

```
Thread[#28,ForkJoinPool-1-worker-1,5,CarrierThreads]
    PinningDemo.lambda$main$0(PinningDemo.java:10) <== monitors:1
done
```

Only the `synchronized` version is reported. The `ReentrantLock` version unmounted normally.

| | Pins? |
|---|---|
| blocking inside `synchronized` | Java 21–23: **yes**. Java 24+: no ([JEP 491](https://openjdk.org/jeps/491)) |
| blocking inside a native method / JNI / FFM call | yes, on every version |
| `ReentrantLock`, `Semaphore`, `BlockingQueue` | no |

Detect it with the JFR event `jdk.VirtualThreadPinned`, or with `-Djdk.tracePinnedThreads` on Java 21–23 (the flag was removed in 24).
Fix on 21–23: use `ReentrantLock` around blocking calls, or keep I/O out of `synchronized` blocks.

---

## 6. Rules and gotchas

1. **Never pool virtual threads.** Pools exist because platform threads are expensive. Virtual threads are cheap, so create one per task and let it die.
2. **Limit load on a resource with a `Semaphore`, not with a small pool.** A million virtual threads can still overwhelm a database that has 50 connections:
   ```java
   Semaphore dbPermits = new Semaphore(50);
   executor.submit(() -> {
       dbPermits.acquire();                 // VT parks cheaply while waiting
       try { return repository.find(id); }
       finally { dbPermits.release(); }
   });
   ```
3. **CPU-bound work gains nothing.** For image processing, crypto or number crunching, use a fixed pool of about `availableProcessors()` threads, or parallel streams.
4. **Avoid long pinning on Java 21–23** (section 5).
5. **Keep ThreadLocal values small**, and don't use ThreadLocal as a cache (Q12). For passing context, `ScopedValue` (final in **Java 25**) is the replacement. It is immutable, bound to a scope, and freed automatically:
   ```java
   static final ScopedValue<String> USER = ScopedValue.newInstance();

   ScopedValue.where(USER, "alice").run(() -> handleRequest());   // bound only inside run()
   // anywhere inside handleRequest(): USER.get() → "alice"; no remove() needed
   ```
6. Virtual threads inherit `InheritableThreadLocal` values by default. Turn this off with `Thread.ofVirtual().inheritInheritableThreadLocals(false)`.
7. The carrier pool size defaults to the number of cores. Override it with `-Djdk.virtualThreadScheduler.parallelism=N`.

---

## 7. Use cases

![Virtual thread use cases, animated](vt_use_cases_animated.svg)

**1. Web servers: one virtual thread per request (Spring Boot 3.2+)**

```properties
spring.threads.virtual.enabled=true
```

Or set it up manually for Tomcat:

```java
@Bean
TomcatProtocolHandlerCustomizer<?> virtualThreadExecutor() {
    return handler -> handler.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
}
```

You keep plain `@RestController` + JDBC/`RestClient` code. The limit becomes the DB connection pool, not the thread count.

**2. Fan-out / aggregation (BFF): call several services in parallel**

```java
try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<User>        user   = ex.submit(() -> userApi.get(id));          // 300 ms
    Future<List<Order>> orders = ex.submit(() -> orderApi.forUser(id));     // 200 ms
    Future<List<Item>>  recs   = ex.submit(() -> recoApi.forUser(id));      // 250 ms
    return new Dashboard(user.get(), orders.get(), recs.get());             // ≈ 300 ms, not 750 ms
}
```

This is simple blocking code with no `thenCompose` chains, and stack traces stay readable.

**3. Batches of blocking calls**: calling an API for each row, sending notifications, crawling, reading many files or S3 objects. See the real 5564 ms → 328 ms measurement in section 4. Remember to cap the concurrency with a `Semaphore`.

**4. Many long-lived, mostly idle connections**: chat, WebSocket, long polling, IoT. Each connection gets a virtual thread that does a blocking `read()`:

```java
try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Connection c : connections) {
        ex.submit(() -> {
            while (c.isOpen()) {
                Message m = c.read();      // parks; no OS thread held while idle
                broadcast(m);
            }
        });
    }
}
```

100k connections means 100k virtual threads using a few hundred MB of heap. As platform threads that would be around 100 GB of reserved stack, and OS thread limits would stop you long before that.

**Not a use case:** CPU-heavy work, or code that spends most of its time inside `synchronized` or native calls on Java 21–23.

---

## 8. Platform vs virtual: summary

![Platform vs virtual threads comparison table](vt_platform_vs_virtual_table.svg)

---

## 9. Virtual thread interview questions

**Q1. What is a virtual thread?**
A `java.lang.Thread` managed by the JVM instead of the OS. Many virtual threads run on a few carrier (platform) threads in an M:N model. When one blocks, it unmounts and frees the carrier.

**Q2. Does a virtual thread make code faster?**
No. One task takes the same time. It raises **throughput** for I/O-bound work, because many more tasks can wait at the same time. CPU-bound work gets no benefit.

**Q3. What are mounting and unmounting?**
Mounting copies the virtual thread's stack frames onto a carrier and runs it. On a blocking operation the JDK saves the frames to the heap (unmount), and the carrier picks up another runnable virtual thread. When the I/O completes, the virtual thread is rescheduled on any free carrier.

**Q4. What is a carrier thread, and how many are there?**
A platform thread in the virtual-thread scheduler's `ForkJoinPool`. By default there is one per CPU core (`jdk.virtualThreadScheduler.parallelism`).

**Q5. What is pinning? How do you detect and fix it?**
The virtual thread can't unmount, so it blocks its carrier. Causes: blocking inside `synchronized` (Java 21–23) and native frames. Detect it with the JFR event `jdk.VirtualThreadPinned` or `-Djdk.tracePinnedThreads`. Fix: `ReentrantLock`, or upgrade to Java 24+.

**Q6. Why shouldn't you pool virtual threads?**
Pools save creation cost and cap the thread count. Virtual threads cost about as much as an object, and capping should be done with a `Semaphore` on the scarce resource. A pool would also reuse ThreadLocals and bring back the leaks from section A5.

**Q7. How do you limit concurrency with virtual threads?**
Use a `Semaphore(n)` around the protected resource (a DB, a rate-limited API). Don't use a fixed pool.

**Q8. Platform vs virtual thread: memory?**
A platform thread reserves its stack up front (about 1 MB by default, `-Xss`). A virtual thread's stack lives on the heap as chunks that grow and shrink, typically a few KB.

**Q9. Are virtual threads daemon threads? Can you set their priority?**
They are always daemon, and the priority is fixed at `NORM_PRIORITY`. The JVM does not wait for them at exit, so `join()` them or use the executor's `close()`.

**Q10. ThreadLocal with virtual threads: problems?**
It works, but every virtual thread has its own copy. A million threads means a million values, and caching inside a ThreadLocal is pointless. Prefer `ScopedValue` (Java 25) for context.

**Q11. When would you NOT use virtual threads?**
For CPU-bound computation, for code that pins heavily on Java 21–23, and when you need thread priorities or a limited set of long-lived workers.

**Q12. How do you enable them in Spring Boot?**
Set `spring.threads.virtual.enabled=true` (Boot 3.2+, Java 21+). Tomcat/Jetty request handling, `@Async` and scheduling then use virtual threads.

**Q13. Virtual threads vs reactive (WebFlux)?**
Both get high I/O concurrency. Virtual threads do it with ordinary blocking, imperative code and normal stack traces. Reactive still makes sense for streaming and backpressure-heavy pipelines.

### Quick "predict the output" drills

1. `ThreadLocal<Integer> tl = ThreadLocal.withInitial(() -> 5); tl.set(7); tl.remove(); System.out.println(tl.get());`
   → **5**. After `remove()` the initial-value supplier runs again.
2. main does `tl.set("x")`, then starts `new Thread(() -> System.out.println(tl.get()))` with a plain `ThreadLocal`.
   → **null**. Values are never copied to new threads.
3. Same as 2, but `tl` is an `InheritableThreadLocal`, and main calls `tl.set("y")` right after `new Thread(...)`, before `start()`.
   → **x**. The copy was taken in the constructor.
4. `newFixedThreadPool(1)`: task 1 sets `"A"` without `remove()`, task 2 prints `get()`.
   → **A**. The same worker thread kept its map.
5. `Thread.ofVirtual().unstarted(r).isDaemon()` → **true**.

---

## Summary rule

> **ThreadLocal** = per-thread context. Make it `static final`, and **`remove()` in `finally`** on any pooled thread.
> **Virtual threads** = one cheap thread per **I/O-bound** task. Don't pool them, limit with a `Semaphore`, and avoid pinning on 21–23.
> **Platform thread pool sized to the CPU cores** = CPU-bound work.
