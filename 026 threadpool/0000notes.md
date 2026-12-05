

## 1. What is a ThreadPool & `java.util.concurrent` Hierarchy

- **What is a ThreadPool?** A collection of pre-managed worker threads available to perform submitted tasks. Once a worker thread finishes a task, it **returns to the pool** and waits for the next task — meaning **threads are reused**.
- If a thread is available, the task is assigned immediately; if not, the task waits in the **Work Queue**, and whenever a thread becomes free, it picks up the next task from the queue.
- **3 Key Advantages:**
  1. **Saves Thread Creation Time:** Creating a thread allocates stack, heap, program counter, etc. Reusing threads avoids this repeated overhead.
  2. **Removes Lifecycle Management Overhead:** Threads go through `Running`, `Waiting`, `Terminated`, etc. ThreadPool abstracts this away (no need to manually wait or terminate threads).
  3. **Increases Performance:** Controlling the number of threads prevents excessive **Context Switching**.

![ThreadPool Concept and java.util.concurrent Hierarchy](01_threadpool_concept_and_hierarchy.svg)

---

## 2. `ThreadPoolExecutor` Parameters, Properties & Rejection Policies

`ThreadPoolExecutor` lets you build a customized ThreadPool:

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    2,                           // corePoolSize
    4,                           // maximumPoolSize
    10, TimeUnit.MINUTES,        // keepAliveTime + TimeUnit
    new ArrayBlockingQueue<>(2), // workQueue (capacity 2)
    new CustomFactory(),         // threadFactory
    new CustomRejectHandler()    // rejectionHandler
);
```

![ThreadPoolExecutor Parameters and Rejection Policies](02_threadpool_parameters_table.svg)

### Key Rules to Remember
- **Core threads** are created **eagerly** as tasks arrive up to `corePoolSize` and stay alive forever by default.
- **`allowCoreThreadTimeOut(true)`** is a **property** (not a constructor parameter; default is `false`). When set to `true`, idle core threads are also terminated after `keepAliveTime`.
- **Bounded Queue (`ArrayBlockingQueue`)** is preferred over Unbounded (`LinkedBlockingQueue`) for full control over queued requests.
- **Queue fills BEFORE extra threads are created**; extra threads (`corePoolSize` → `maximumPoolSize`) are spawned **only when the queue is full**.
- **Rejection happens only when BOTH queue and `maximumPoolSize` are full** (checked strictly in order: Core → Queue → Max Threads → Reject).

---

## 3. Admission Decision Order & Why Queue Comes First

![How ThreadPoolExecutor Decides and Why Queue Comes First](03_threadpool_decision_flowchart.svg)

### Walkthrough Example (`corePoolSize = 3`, `queueSize = 5`, `maxPoolSize = 5`)
1. Tasks 1, 2, 3 arrive at `t = 1, 2, 3` → assigned to core threads `T1, T2, T3`. Now no core thread is free.
2. Tasks 4, 5, 6, 7, 8 arrive → placed into the Queue (`size = 5`). Queue is now completely full.
3. Task 9 arrives → threads busy + queue full → checks `currentThreads < maxPoolSize (5)` → creates `T4`, assigns Task 9.
4. Task 10 arrives → creates `T5`, assigns Task 10.
5. Task 11 arrives → no threads available, queue full, max threads reached → **Task 11 is Rejected!**
6. When `T3` finishes and becomes available → it immediately picks up the next waiting task from the Queue.

### Why Fill the Queue Before Creating Extra Threads?
- Suppose `corePoolSize = 3` (chosen for average load) and `maxPoolSize = 5`.
- If Tasks 4 & 5 immediately spawned `T4` & `T5` instead of using the queue, those extra threads would be created for tiny spikes and then sit **idle most of the time** after the peak passes.
- Using the queue first absorbs short bursts cleanly, spinning up extra threads only when the queue truly overflows.

---

## 4. Animated Dry Runs & Code Walkthrough (`core=2, max=4, queue=2`)

### Complete Code Example (7 Tasks Submitted)

```java
class HelloWorld {
    public static void main(String[] args) {
        ThreadPoolExecutor executor = new ThreadPoolExecutor(
            2, 4, 10, TimeUnit.MINUTES,
            new ArrayBlockingQueue<>(2),
            new CustomFactory(),
            new CustomRejectHandler()
        );

        for (int i = 1; i <= 7; i++) {
            executor.submit(() -> {
                try {
                    Thread.sleep(5000);
                } catch (Exception ex) { }
                System.out.println("task processed by " + Thread.currentThread().getName());
            });
        }
        executor.shutdown();
    }
}

class CustomRejectHandler implements RejectedExecutionHandler {
    @Override
    public void rejectedExecution(Runnable arg0, ThreadPoolExecutor arg1) {
        System.out.println("Task Rejected " + arg0.toString());
        // You can also: log it, save to DB, throw, or put in a dead-letter queue
    }
}

class CustomFactory implements ThreadFactory {
    @Override
    public Thread newThread(Runnable r) {
        Thread th = new Thread(r);
        th.setPriority(Thread.NORM_PRIORITY); // normal priority (5 out of 10)
        th.setDaemon(false);                  // JVM waits for non-daemon threads
        return th;
    }
}
```

### Dry Run A: All 7 Tasks (Slow Transition Across One Live Board)

![Animated Dry Run for 7 Tasks on core=2 max=4 queue=2](04_dry_run_core2_max4_q2_animated.svg)

```text
Task Rejected java.util.concurrent.FutureTask@...  ← Task 7 rejected

task processed by Thread-0   ← Task 1
task processed by Thread-2   ← Task 5 (new thread created for queue overflow)
task processed by Thread-1   ← Task 2
task processed by Thread-3   ← Task 6 (new thread created for queue overflow)
task processed by Thread-0   ← Task 3 (picked from queue after Thread-0 freed)
task processed by Thread-2   ← Task 4 (picked from queue after Thread-2 freed)
```

### Dry Run B: Only 4 Tasks Submitted (Zero Extra Threads Created)

![Animated Dry Run for 4 Tasks Completed by 2 Core Threads](05_dry_run_4tasks_only_animated.svg)

- If only **4 tasks** are submitted, `Task 1` & `Task 2` run on `Thread-0` & `Thread-1`, while `Task 3` & `Task 4` wait in the 2-slot Queue.
- As soon as `Thread-0` & `Thread-1` finish `Task 1` & `Task 2`, they pick `Task 3` & `Task 4` from the Queue — **0 extra threads are ever created**.

### Practice Exercise ("Do It Yourself" )

```java
public class Main {
    public static void main(String args[]) {
        ThreadPoolExecutor poolExecutor = new ThreadPoolExecutor(
            2, 5, 1, TimeUnit.HOURS,
            new ArrayBlockingQueue<>(10),
            new CustomThreadFactor(),
            new CustomRejectedHandler()
        );

        poolExecutor.allowCoreThreadTimeOut(true);

        for (int i = 0; i < 25; i++) {
            poolExecutor.submit(() -> {
                try {
                    Thread.sleep(5000);
                    System.out.println("Thread name: " + Thread.currentThread().getName());
                } catch (Exception e) { }
            });
        }
        poolExecutor.shutdown();
    }
}
```

- Max capacity here = `5` threads + `10` queue slots = **`15` tasks** accepted at once (`i = 0..14`), and the remaining **`10` tasks** (`i = 15..24`) trigger `CustomRejectedHandler` (`"Task denied: ..."`).

---

## 5. Lifecycle of `ThreadPoolExecutor` & Shutdown Methods

![Lifecycle of ThreadPoolExecutor and Shutdown Methods](06_lifecycle_and_shutdown_table.svg)

- **Running:** Executor is active and `submit()` / `execute()` accepts new tasks.
- **Shutdown (`shutdown()`):** Rejects new tasks, **continues processing existing/queued tasks** until finished, then moves to `Terminated`.
- **Stop (`shutdownNow()`):** Rejects new tasks, **forcefully interrupts/stops currently executing tasks**, then moves to `Terminated`.
- **Terminated:** End of life for that `ThreadPoolExecutor`; `isTerminated()` returns `true` once all work is done.

---

## 6. `submit()` vs `execute()`, `Future` & `FutureTask` Internals

![submit vs execute and FutureTask Internals](07_submit_vs_execute_and_future.svg)

### `submit()` with `Runnable` vs `Callable`

```java
// 1. Runnable -> returns Future<?> whose get() returns null
Future<?> future1 = executor.submit(() -> {
    System.out.println("runnable task");
});
Object r1 = future1.get(); // null

// 2. Callable -> returns Future<String> with actual return value
Future<String> future2 = executor.submit(() -> {
    Thread.sleep(2000);
    return "Hello Shrayansh!";
});
String r2 = future2.get(); // "Hello Shrayansh!"
```

### Internal `FutureTask` Wrapping & Exception Handling

```java
// What submit() does internally:
FutureTask<Object> futureTask = new FutureTask<>(runnable, null);
workQueue.offer(futureTask);   // put in queue
return futureTask;             // return immediately as Future<?>
```

```java
Future<?> future = executor.submit(() -> {
    throw new RuntimeException("something went wrong!");
});

// Exception is NOT thrown here — it is captured inside Future
System.out.println("no crash here");

try {
    future.get();   // surfaces here wrapped in ExecutionException
} catch (ExecutionException e) {
    System.out.println("Task failed: " + e.getCause().getMessage());
}
```

### Tracking Multiple `submit()` Tasks

```java
List<Future<String>> futures = new ArrayList<>();

for (int i = 1; i <= 5; i++) {
    int taskId = i;
    futures.add(executor.submit(() -> {
        Thread.sleep(2000);
        return "Task " + taskId + " done by " + Thread.currentThread().getName();
    }));
}

for (Future<String> f : futures) {
    System.out.println(f.get()); // blocks until each task completes
}
```

---

## 7. Interview Question: How to Choose `corePoolSize` & `maximumPoolSize`?

> *"Why did you pick `corePoolSize = 2`, why not `10` or `15`? What's the logic?"*

Pool min and max sizes depend on **5 key factors** (and iterative production monitoring):
1. **CPU Cores** (if `threads > CPU cores`, threads spend significant time **context switching** — e.g., with 2 cores and 4 threads, 2 run in parallel while 2 context-switch).
2. **Task Nature:**
   - **CPU-Intensive** *(Processing Time > Waiting Time)* → keep threads ≈ **number of CPU cores**.
   - **I/O-Intensive** *(Waiting Time > Processing Time)* → can use **more threads**, because while one thread waits on I/O, another can use the CPU.
3. **JVM Memory** (stack memory per thread + heap memory per active request).
4. **Concurrency Requirement** (high, medium, or low concurrency).
5. **Memory Required per Request** & **Throughput**.

![Interview Sizing Guide: CPU/IO Formula and JVM Memory Math](08_threadpool_sizing_cpu_memory.svg)

- **CPU/IO Sizing Formula:**
  `Max Threads = No. of CPU Cores × (1 + Request Waiting Time / Processing Time)`
  - Example 1: `Cores = 4, Wait = 10ms, Proc = 100ms` → `4 × (1 + 0.1) ≈ 4–5` threads.
  - Example 2: `Cores = 64, Wait = 50ms, Proc = 100ms` → `Wait < Proc` (CPU-intensive) → `~64` threads (`64 / 0.15s ≈ 426 tasks/sec` arrival rate).
  - **Limitation:** This formula ignores **JVM Memory**!
- **Memory-Aware Sizing (2 GB JVM Example):**
  - `2000 MB Total = 1000 MB Heap + 128 MB Code Cache + 256 MB JVM Overhead + x (Thread Stacks)` → `x ≈ 500 MB`.
  - At `5 MB` per thread stack → `500 / 5 = 100 threads` max from stack space alone.
  - If 1 request allocates `10 MB` in Heap (e.g., DB data): `100 threads × 10 MB = 1 GB` → **Heap becomes 100% full**!
  - Keeping a **60% Heap safety cap** (`600 MB`): `600 MB / 10 MB = 60` → **`60` is a safe minimum thread count**, and **maximum threads** are refined iteratively through monitoring!
