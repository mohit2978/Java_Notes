# `ThreadLocal` & Virtual Threads (Platform vs Virtual)

---

## 1. `ThreadLocal`: Thread-Confined Variables

### 1.1 What Is `ThreadLocal` & What Problem Does It Solve?

`ThreadLocal` gives each thread its **own private, independent copy** of a variable through a single shared `ThreadLocal` handle—threads never see or overwrite one another's values.

Without `ThreadLocal`, sharing a single object (`UserService`) with an instance field (`private String userName;`) across threads causes race conditions where `Thread-2` overwrites `Thread-1`'s value mid-execution:

```java
// Problem without ThreadLocal: shared mutable field across threads
class UserService {
    private String userName;

    public void processRace(String name) {
        userName = name; // Context switch allows another thread to overwrite this!
        try { Thread.sleep(100); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        System.out.println(Thread.currentThread().getName() + " -> " + userName);
    }
}
```

Switching to a single `ThreadLocal<String>` fixes the race completely—only **one** `ThreadLocal` instance is created and initialized once, yet each thread isolates its own copy automatically:

```java
class UserServiceSafe {
    private final ThreadLocal<String> userName = new ThreadLocal<>();

    public void process(String name) {
        userName.set(name); // Automatically detects Thread.currentThread()
        try {
            Thread.sleep(100);
            System.out.println(Thread.currentThread().getName() + " -> " + userName.get());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            userName.remove(); // Mandatory cleanup in pooled environments
        }
    }
}
```

![Animated: Shared Instance Field Race vs ThreadLocal Per-Thread Isolation](diagrams/01_threadlocal_problem_vs_solution_animated.svg)

### 1.2 Basic API, `main` vs Worker Example & `ThreadLocal.withInitial()`

* Only one `ThreadLocal` instance is needed; `set()` and `get()` automatically inspect `Thread.currentThread()` without requiring explicit thread references:

```java
public class ThreadLocalBasicDemo {
    public static void main(String[] args) throws InterruptedException {
        ThreadLocal<String> threadLocalObj = new ThreadLocal<>();

        // Sets "main" inside the main thread's internal map
        threadLocalObj.set(Thread.currentThread().getName());

        Thread thread1 = new Thread(() -> {
            // Detects Thread-1 automatically and stores inside Thread-1's map
            threadLocalObj.set(Thread.currentThread().getName());
            System.out.println("Task1 finished: " + threadLocalObj.get());
            threadLocalObj.remove();
        }, "Thread-1");

        thread1.start();
        Thread.sleep(200);

        // Fetches from main thread's own map -> prints "Main thread: main"
        System.out.println("Main thread: " + threadLocalObj.get());
        threadLocalObj.remove();
    }
}
```

* **`ThreadLocal.withInitial(Supplier<T>)`:** Provides an automatic default value instead of `null` when a thread first calls `get()`:

```java
ThreadLocal<Integer> counter = ThreadLocal.withInitial(() -> 0);

Runnable task = () -> {
    counter.set(counter.get() + 1);
    counter.set(counter.get() + 1);
    System.out.println(Thread.currentThread().getName() + " : " + counter.get()); // Each prints 2
    counter.remove();
};

new Thread(task, "T1").start(); // Output: T1 : 2
new Thread(task, "T2").start(); // Output: T2 : 2
```

### 1.3 How `ThreadLocal` Works Internally, `Synchronization` vs `ThreadLocal` & `InheritableThreadLocal`

* **Internal Storage (`Thread.threadLocals`):** Values are **not** stored inside the `ThreadLocal` instance—they live inside each `Thread` object's own `ThreadLocalMap`, keyed by the `ThreadLocal` object (`currentThread.threadLocals.put(userContext, value)`).
* **`ThreadLocal` vs Synchronization:** Use `synchronized` / `Lock` / `AtomicInteger` when multiple threads must safely share the **same** state (e.g., bank balance). Use `ThreadLocal` when every thread needs its **own independent** data (e.g., user context, correlation ID).
* **`InheritableThreadLocal`:** Standard `ThreadLocal` returns `null` inside child threads; `InheritableThreadLocal` copies the parent thread's value to newly spawned child threads at thread creation.

![ThreadLocal API, Internal ThreadLocalMap, Synchronization vs ThreadLocal, and Inheritance](diagrams/02_threadlocal_api_internal_map_and_inheritable.svg)

### 1.4 Real-World `ThreadLocal` Use Cases

1. **Web Request User Context (`UserContextHolder`):** Store the authenticated user once in an HTTP filter (`UserContextHolder.setUser(user)`), read it cleanly across `Controller -> Service -> Repository -> Audit/Logger` without cluttering every method signature, and clear it in a `finally` block (`UserContextHolder.clear()`).
   ```java
   class UserContextHolder {
       private static final ThreadLocal<String> currentUser = new ThreadLocal<>();

       public static void setUser(String user) { currentUser.set(user); }
       public static String getUser()          { return currentUser.get(); }
       public static void clear()              { currentUser.remove(); }
   }
   ```
2. **Thread-Safe `SimpleDateFormat` Wrapper (Legacy Java):**
   ```java
   static final ThreadLocal<SimpleDateFormat> SDF =
           ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));
   ```
3. **Per-Thread JDBC Connection Holder:** Holds a transaction connection per worker thread without contention (`ThreadLocal.withInitial(() -> DriverManager.getConnection(...))`).

### 1.5 Thread Pool Reuse Pitfall & Why `remove()` Is Mandatory

When servers (Tomcat, Spring Boot, `Executors.newFixedThreadPool(5)`) reuse pooled worker threads, failing to call `remove()` leaves the previous task's value attached to that thread's `ThreadLocalMap`.

```java
// Unsafe without remove(): task 1 leaks "pool-1-thread-1" to subsequent tasks on that worker
ExecutorService poolObj = Executors.newFixedThreadPool(5);
ThreadLocal<String> threadLocalObj = new ThreadLocal<>();

poolObj.submit(() -> {
    try {
        threadLocalObj.set(Thread.currentThread().getName());
        // Perform request work...
    } finally {
        threadLocalObj.remove(); // Mandatory cleanup even if exceptions occur!
    }
});

for (int i = 1; i < 15; i++) {
    poolObj.submit(() -> System.out.println(threadLocalObj.get())); // Cleanly prints null
}
```

![Animated Dry Run: Thread Pool Reuse and Mandatory remove Cleanup](diagrams/03_thread_pool_reuse_leak_vs_remove_animated.svg)

---

## 2. Virtual Threads vs Platform Threads (JDK 19 Preview / JDK 21 LTS)

### 2.1 Primary Goal: Higher Throughput (Not Lower Single-Task Latency)

* **Latency** measures how fast one task completes; **Throughput** measures how many tasks complete per second.
* Virtual threads exist to deliver **massively higher I/O throughput** (handling millions of concurrent tasks) without forcing reactive callback rewrites.

### 2.2 Platform Thread (`1:1`) Limitations vs Virtual Thread (`M:N`) Architecture

1. **Platform Threads (`new Thread()`):** Maintain a strict **1:1 mapping** to Native OS threads created via expensive OS system calls (`~1 MB` stack each). Creating `10,000` platform threads fails or thrashes RAM/OS schedulers, and whenever a platform thread blocks on DB/HTTP I/O, its **OS thread sits idle and blocked**.
2. **Virtual Threads (JDK 21+):** Cheap heap-allocated tasks managed **entirely by the JVM** in an **M:N mapping** over a small pool of OS carrier threads.
   * When a virtual thread hits a blocking I/O call (DB query, HTTP request, file read), the JVM automatically **detaches (unmounts)** the waiting virtual thread from its OS carrier thread and immediately mounts another runnable virtual thread onto that OS thread. Once I/O completes, the waiting virtual thread remounts onto any available carrier thread.

```java
// Way 1: Fire-and-forget virtual thread
Thread vt = Thread.ofVirtual().start(() -> doBlockingIoWork());

// Way 2: Virtual-thread-per-task ExecutorService (Never pool virtual threads!)
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> doBlockingIoWork());
}
```

![Animated: Platform Thread 1:1 Blocking vs Virtual Thread M:N Unmounting](diagrams/04_platform_vs_virtual_thread_mounting_animated.svg)

### 2.3 Full Comparison & When NOT to Use Virtual Threads

* **Important Trade-Offs (When to Stick to Platform Threads):**
  1. **CPU-Intensive Work** (sorting, encryption, video encoding): Zero I/O wait means detaching never helps—size a platform pool to CPU cores.
  2. **Thread Pinning (`synchronized` / JNI):** Entering a `synchronized` block or native call pins a virtual thread to its carrier OS thread on JDK 21 (prefer `ReentrantLock` for long I/O sections inside locks).
  3. **Heavy `ThreadLocal` Allocation:** Spawning millions of unpooled virtual threads where each stores large objects in `ThreadLocal` multiplies heap pressure (prefer Java's modern `ScopedValue` where applicable).

![Platform Thread vs Virtual Thread Full Comparison and Anti-Use-Cases](diagrams/05_platform_vs_virtual_comparison_table.svg)

### 2.4 Real-World Production Scale Scenarios

![Animated: Real-World Production Scale — Native Thread Pool vs Virtual Threads](diagrams/06_virtual_threads_real_world_scale_animated.svg)

1. **Web Servers & Spring Boot 3.2+ (`spring.threads.virtual.enabled=true`):**
   ```java
   // Option A (application.properties): spring.threads.virtual.enabled=true
   // Option B (Tomcat customizer):
   @Bean
   public TomcatProtocolHandlerCustomizer<?> protocolHandlerVirtualThreadExecutorCustomizer() {
       return protocolHandler ->
               protocolHandler.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
   }
   ```
   Eliminates the `200`-thread Tomcat accept queue exhaustion so `10,000+` concurrent HTTP requests execute using standard `@RestController` + blocking JDBC code.

2. **Microservice BFF Aggregation (Parallel Without Callback Complexity):**
   ```java
   try (ExecutorService vte = Executors.newVirtualThreadPerTaskExecutor()) {
       Future<String> payment      = vte.submit(() -> callPaymentService(orderId));
       Future<String> inventory    = vte.submit(() -> callInventoryService(orderId));
       Future<String> notification = vte.submit(() -> callNotificationService(orderId));

       // Runs all 3 network calls in parallel (~200ms max instead of 450ms sum)
       String payResult   = payment.get();
       String invResult   = inventory.get();
       String notifResult = notification.get();
   }
   ```
   Achieves parallel latency equal to `max(call times)` across `10+` downstream BFF calls without `CompletableFuture` callback chains, lost stack traces, or `CompletionException` wrapping.

3. **Database Queries (`10,000` Concurrent Reads), File I/O (`50,000` Reads) & ETL Pipelines (`1M` Records):**
   ```java
   try (ExecutorService vte = Executors.newVirtualThreadPerTaskExecutor()) {
       List<Future<User>> futures = new ArrayList<>();
       for (int id = 1; id <= 10_000; id++) {
           int userId = id;
           futures.add(vte.submit(() -> userRepository.findById(userId)));
       }
   }
   ```
   * Eliminates `50`-batch (`10s`) DB waits and `100`-batch (`1,000ms`) file waits down to single-round I/O duration (`~200ms` / `~10ms`) while eliminating the `99.3%` OS thread idle waste inside `fetch -> transform -> save` ETL pipelines.

4. **Chat / Long-Lived Connections (`100,000` Active Users):**
   ```java
   try (ExecutorService chatExecutor = Executors.newVirtualThreadPerTaskExecutor()) {
       for (UserConnection conn : activeConnections) {
           chatExecutor.submit(() -> {
               while (conn.isOpen()) {
                   Message msg = conn.receiveMessage(); // Parks cheaply with zero OS thread held
                   broadcastToRoom(msg, conn.getRoomId());
               }
           });
       }
   }
   ```
   Replaces `~100 GB` of OS thread stacks or complex NIO `Selector` loops with simple blocking reads occupying only a few hundred MB of Java heap.

---

## 3. Quick Summary Rule

> Use **`ThreadLocal`** for clean thread-confined context (and **always call `remove()` inside `finally`** in thread pools). Use **Virtual Threads** for high-concurrency **I/O-bound** workloads (`Executors.newVirtualThreadPerTaskExecutor()`), and **Platform Thread Pools** sized to CPU cores for **CPU-bound** computation.
