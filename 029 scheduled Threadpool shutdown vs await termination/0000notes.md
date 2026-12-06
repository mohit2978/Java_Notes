# ExecutorService Shutdown, `awaitTermination` & `ScheduledThreadPoolExecutor`

## 1. `shutdown()`, `awaitTermination()` & `shutdownNow()`

### 1.1 Lifecycle Termination Methods Overview

1. **`shutdown()`:** Initiates an orderly shutdown of the `ExecutorService`. After calling `shutdown()`, new task submissions are rejected, while already submitted and queued tasks continue running to completion without interruption. It does **not** block the calling thread.
2. **`awaitTermination(long timeout, TimeUnit unit)`:** Optional blocking wait called after `shutdown()`. It blocks the calling thread up to `timeout` until all tasks finish after a shutdown request, returning `true` if terminated within the timeout or `false` if work is still running.
3. **`shutdownNow()`:** Best-effort immediate shutdown that interrupts actively executing worker threads, halts queued waiting tasks, and returns a `List<Runnable>` of tasks that never started execution.

![Animated Comparison: shutdown vs awaitTermination vs shutdownNow](diagrams/01_shutdown_vs_await_vs_shutdownnow.svg)

### 1.2 Scenario 1: Task Submission After `shutdown()`

Submitting a new task after calling `shutdown()` throws `java.util.concurrent.RejectedExecutionException`:

```java
public static void main(String[] args) {

    ExecutorService poolObj = Executors.newFixedThreadPool(5);
    poolObj.submit(() -> {
        System.out.println("Thread going to start its work");
    });

    poolObj.shutdown();

    // Throws RejectedExecutionException at runtime:
    poolObj.submit(() -> {
        System.out.println("Thread going to start its work");
    });
}
```

### 1.3 Scenario 2: `shutdown()` Is Non-Blocking & Does Not Interrupt Already Submitted Tasks

```java
public static void main(String[] args) {

    ExecutorService poolExecutorObj = Executors.newFixedThreadPool(5);
    poolExecutorObj.submit(() -> {
        try {
            Thread.sleep(5000);
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        }
        System.out.println("new task");
    });

    poolExecutorObj.shutdown();
    System.out.println("Main thread unblocked and finished processing");
}
```

* `"Main thread unblocked and finished processing"` prints immediately without waiting `5` seconds; the worker thread finishes sleeping and prints `"new task"` afterward.

### 1.4 Scenario 3: Blocking Until Completion With `awaitTermination()`

```java
public static void main(String[] args) {

    ExecutorService poolExecutorObj = Executors.newFixedThreadPool(5);
    poolExecutorObj.submit(() -> {
        try {
            Thread.sleep(6000);
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        }
        System.out.println("new task");
    });

    poolExecutorObj.shutdown();
    try {
        boolean isExecutorTerminated = poolExecutorObj.awaitTermination(3, TimeUnit.SECONDS);
        System.out.println("Main thread, isExecutorTerminated: " + isExecutorTerminated); // false at t=3s
    } catch (Exception e) {
        Thread.currentThread().interrupt();
    }
}
```

* Because the submitted task sleeps `6` seconds and `awaitTermination` waits only `3` seconds, `isExecutorTerminated` evaluates to `false`, while the task still finishes at `t = 6s`.

---

## 2. `ScheduledThreadPoolExecutor`

### 2.1 Class Hierarchy & Core Scheduling Methods

`ScheduledThreadPoolExecutor` extends `ThreadPoolExecutor` to support delayed one-shot and periodic task execution. Its `corePoolSize` equals the parameter provided, and maximum extra threads beyond core size is `0`.

![ScheduledThreadPoolExecutor Hierarchy and 4 Scheduling Methods](diagrams/scheduled-threadpool-hierarchy.svg)

* `schedule(Runnable, delay, unit)` runs a one-time task with no return value.
* `schedule(Callable<V>, delay, unit)` runs a one-time task and returns a `Future<V>`.
* `scheduleAtFixedRate(cmd, initialDelay, period, unit)` repeats periodically relative to schedule ticks; if a slow run exceeds `period`, the next execution waits in queue and starts immediately after completion (zero overlap).
* `scheduleWithFixedDelay(cmd, initialDelay, delay, unit)` starts counting the `delay` cooldown **only after** the previous execution completes.

### 2.2 One-Shot `Runnable` & `Callable` Examples

```java
// Example 1: One-shot Runnable after 5 seconds
public class ExecutorsUtilityExample {
    public static void main(String[] args) {
        ScheduledExecutorService poolObj = Executors.newScheduledThreadPool(5);

        poolObj.schedule(() -> {
            System.out.println("hello");
        }, 5, TimeUnit.SECONDS);
    }
}
```

```java
// Example 2: One-shot Callable returning a Future<String> after 5 seconds
public static void main(String[] args) {
    ScheduledExecutorService poolObj = Executors.newScheduledThreadPool(5);

    Future<String> futureObj = poolObj.schedule(() -> {
        return "hello";
    }, 5, TimeUnit.SECONDS);

    try {
        System.out.println(futureObj.get());
    } catch (Exception e) {
        Thread.currentThread().interrupt();
    }
}
```

### 2.3 Periodic Execution With `scheduleAtFixedRate` (`Example 3` & `Example 4`)

```java
// Example 3: Initial delay 3s, then repeated every 5s period (each task sleeps 6s)
public static void main(String[] args) {
    ScheduledExecutorService poolObj = Executors.newScheduledThreadPool(5);

    Future<?> futureObj = poolObj.scheduleAtFixedRate(() -> {
        try {
            Thread.sleep(6000);
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        }
        System.out.println("hello");
    }, 3, 5, TimeUnit.SECONDS);
}
```

```java
// Example 4: Initial delay 1s, period 3s, while each execution sleeps 6s
public static void main(String[] args) {
    ScheduledExecutorService poolObj = Executors.newScheduledThreadPool(5);

    Future<?> futureObj = poolObj.scheduleAtFixedRate(() -> {
        System.out.println("Thread picked the task");

        try {
            Thread.sleep(6000);
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        }
        System.out.println("Thread completed the task");
    }, 1, 3, TimeUnit.SECONDS);
}
```

### 2.4 Animated Dry Run: `scheduleAtFixedRate` vs `scheduleWithFixedDelay`

1. **`scheduleAtFixedRate(1, 3, SECONDS)` (`Example 4`):** Task 1 starts after `1s` and takes `6s` (`t = 1..7s`). Although Task 2's tick (`1 + 3 = 4s`) arrived earlier, it waits for Task 1 to finish and immediately executes at completion—printing `"Thread completed the task"` and `"Thread picked the task"` back-to-back with no delay gap.
2. **`scheduleWithFixedDelay(1, 3, SECONDS)`:** Once Task 1 finishes, the `3s` fixed delay countdown begins—so Task 2 waits a full `3` seconds after Task 1 completes before starting.

![Animated Dry Run: scheduleAtFixedRate vs scheduleWithFixedDelay](diagrams/02_scheduled_one_shot_and_fixed_rate_vs_delay_animated.svg)
