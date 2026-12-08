# Future, Callable & CompletableFuture

> **Scope of this page:** getting results and status back from tasks run on a thread pool: `Future`, `Callable`, `FutureTask`, `submit()` vs `execute()`, `invokeAll` / `invokeAny`, and Java 8's `CompletableFuture` (chaining, combining, error handling, timeouts).
> Thread pools themselves (`ThreadPoolExecutor`, queues, rejection policies) are in **`026 threadpool`**.

### Contents
1. [The problem: fire-and-forget tasks](#1-the-problem-fire-and-forget-tasks)
2. [`Future`](#2-future)
3. [`Callable` vs `Runnable`](#3-callable-vs-runnable)
4. [`execute()` vs the three `submit()` overloads](#4-execute-vs-the-three-submit-overloads)
5. [`FutureTask` internals](#5-futuretask-internals)
6. [Cancelling, timeouts and failures](#6-cancelling-timeouts-and-failures)
7. [`invokeAll` & `invokeAny`](#7-invokeall--invokeany)
8. [Limits of `Future` (+ animated Future vs CompletableFuture)](#8-limits-of-future)
9. [`CompletableFuture` basics](#9-completablefuture-basics)
10. [`thenApply`, `thenAccept`, `thenRun`](#10-thenapply-thenaccept-thenrun)
11. [Which thread runs a stage? (`xxx` vs `xxxAsync`)](#11-which-thread-runs-a-stage)
12. [`thenCompose`](#12-thencompose)
13. [`thenCombine`, `allOf`, `anyOf`](#13-thencombine-allof-anyof)
14. [Exception handling](#14-exception-handling)
15. [Timeouts & manual completion](#15-timeouts--manual-completion)
16. [Real-world example: aggregating three services](#16-real-world-example-aggregating-three-services)
17. [Cheat sheet](#17-cheat-sheet)
18. [Interview questions](#18-interview-questions)
19. [Predict-the-output drills](#19-predict-the-output-drills)

---

## 1. The Problem: Fire-and-Forget Tasks

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(1, 1, 1, TimeUnit.HOURS,
        new ArrayBlockingQueue<>(10), Executors.defaultThreadFactory(),
        new ThreadPoolExecutor.AbortPolicy());

pool.execute(() -> System.out.println("this is the task, which a worker thread will execute"));
// main continues immediately...
```

* The pool runs the task on a **worker thread**. Depending on the pool's state that thread is newly created, reused, or the task waits in the queue first. `submit()`/`execute()` does not always create a thread.
* The caller has no way to ask: *Has it finished? Did it fail? What did it produce?*
* That is what **`Future`** solves: `submit()` returns a `Future`, a handle to the task's eventual result.

---

## 2. `Future`

![Future lifecycle](future_lifecycle.svg)

`java.util.concurrent.Future<V>` (Java 5) represents the result of an asynchronous computation. It lets you check completion, wait for and retrieve the result, see failures, and cancel.

| Method | Purpose |
| :--- | :--- |
| `boolean isDone()` | `true` once the task finished **for any reason**: success, exception or cancellation |
| `V get()` | Waits as long as needed, then returns the result (or throws) |
| `V get(long timeout, TimeUnit unit)` | Waits at most `timeout`; throws `TimeoutException` if still not done |
| `boolean cancel(boolean mayInterruptIfRunning)` | Tries to cancel; `false` if the task already completed or was already cancelled |
| `boolean isCancelled()` | `true` if cancelled before completing normally |
| `V resultNow()` / `Throwable exceptionNow()` / `State state()` | Java 19+: non-blocking access, for tasks you know are done |

`get()` can throw:
* `ExecutionException`: the task threw; the original exception is `getCause()`.
* `CancellationException`: the task was cancelled.
* `InterruptedException`: the **waiting** thread was interrupted.
* `TimeoutException`: only from the timed `get`.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class FutureBasics {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(1);

        Future<?> future = pool.submit(() -> {
            sleep(500);
            System.out.println("task finished on " + Thread.currentThread().getName());
        });

        System.out.println("isDone right after submit: " + future.isDone());   // false
        Object result = future.get();          // main waits here
        System.out.println("get() returned: " + result);                       // null (Runnable)
        System.out.println("isDone after get: " + future.isDone());            // true

        pool.shutdown();
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

**Output**
```text
isDone right after submit: false
task finished on pool-1-thread-1
get() returned: null
isDone after get: true
```

> `Future<?>` uses the wildcard because a `Runnable` produces no value; `get()` just returns `null` when the task completes.

---

## 3. `Callable` vs `Runnable`

![Runnable vs Callable](runnable_vs_callable.svg)

```java
@FunctionalInterface
public interface Runnable {
    void run();
}

@FunctionalInterface
public interface Callable<V> {
    V call() throws Exception;
}
```

* `Callable` can **return a value** and **throw checked exceptions**. Both end up in the `Future`: the value via `get()`, the exception wrapped in `ExecutionException`.
* A lambda becomes a `Callable` if it **returns a value**, otherwise a `Runnable`. `submit(() -> 42)` is a `Callable<Integer>`; `submit(() -> System.out.println())` is a `Runnable`.
* A lambda that throws a checked exception must be a `Callable` (`Runnable.run()` can't throw one).

```java
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class CallableDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(2);

        Callable<Integer> sumTask = () -> {
            int sum = 0;
            for (int i = 1; i <= 100; i++) sum += i;
            return sum;
        };

        Future<Integer> future = pool.submit(sumTask);
        System.out.println("sum = " + future.get());             // sum = 5050

        // A checked exception is fine inside a Callable
        Future<String> file = pool.submit(() -> {
            if (true) throw new java.io.IOException("disk not found");
            return "content";
        });
        try {
            file.get();
        } catch (java.util.concurrent.ExecutionException e) {
            System.out.println("failed: " + e.getCause());        // java.io.IOException: disk not found
        }
        pool.shutdown();
    }
}
```

---

## 4. `execute()` vs the Three `submit()` Overloads

![submit overloads](submit_overloads.svg)

| Call | Returns | `get()` gives | Exception thrown inside the task |
| :--- | :--- | :--- | :--- |
| `execute(Runnable)` | `void` | n/a | Propagates in the worker thread (printed by the uncaught-exception handler); the worker is replaced |
| `submit(Runnable)` | `Future<?>` | `null` | Captured; rethrown by `get()` as `ExecutionException` |
| `submit(Runnable, T result)` | `Future<T>` | the `result` you passed | Captured |
| `submit(Callable<T>)` | `Future<T>` | the value `call()` returned | Captured |

> **Classic trap:** with `submit()`, if you never call `get()` an exception in the task **disappears silently**. With `execute()` it is at least printed.

JDK source (`AbstractExecutorService`):
```java
public Future<?> submit(Runnable task) {
    RunnableFuture<Void> ftask = newTaskFor(task, null);   // result is null
    execute(ftask);
    return ftask;
}

public <T> Future<T> submit(Runnable task, T result) {
    RunnableFuture<T> ftask = newTaskFor(task, result);    // result is what you pass
    execute(ftask);
    return ftask;
}

public <T> Future<T> submit(Callable<T> task) {
    RunnableFuture<T> ftask = newTaskFor(task);
    execute(ftask);
    return ftask;
}

protected <T> RunnableFuture<T> newTaskFor(Runnable runnable, T value) {
    return new FutureTask<T>(runnable, value);
}
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

public class SubmitOverloads {
    public static void main(String[] args) throws Exception {
        ThreadPoolExecutor pool = new ThreadPoolExecutor(3, 3, 1, TimeUnit.HOURS,
                new ArrayBlockingQueue<>(10), Executors.defaultThreadFactory(),
                new ThreadPoolExecutor.AbortPolicy());

        // 1. submit(Runnable): nothing to return
        Future<?> f1 = pool.submit(() -> System.out.println("Task1 with Runnable"));
        System.out.println("f1.get() == null ? " + (f1.get() == null));

        // 2. submit(Runnable, T): Runnable fills an object you hand back as the result
        List<Integer> output = new ArrayList<>();
        Future<List<Integer>> f2 = pool.submit(() -> {
            output.add(100);
            System.out.println("Task2 with Runnable and result object");
        }, output);
        System.out.println("f2.get() = " + f2.get());

        // 3. submit(Callable): the lambda returns, so it is a Callable
        Future<List<Integer>> f3 = pool.submit(() -> {
            System.out.println("Task3 with Callable");
            List<Integer> list = new ArrayList<>();
            list.add(200);
            return list;
        });
        System.out.println("f3.get() = " + f3.get());

        pool.shutdown();
    }
}
```

**Output**
```text
Task1 with Runnable
f1.get() == null ? true
Task2 with Runnable and result object
f2.get() = [100]
Task3 with Callable
f3.get() = [200]
```

---

## 5. `FutureTask` Internals

![Future hierarchy](future_hierarchy.svg)

* `submit()` wraps your task in a **`FutureTask`**, which implements **`RunnableFuture`** = `Runnable` + `Future`.
* Being a `Runnable`, the pool can execute it. Being a `Future`, the same object is handed back to you.
* Inside it holds: the `Callable` (a `Runnable` is adapted with `Executors.callable(runnable, result)`), a `volatile int state`, the outcome (result or exception), the runner thread, and a list of threads waiting in `get()`.
* `run()` calls `call()`, stores the outcome, moves the state forward, and wakes every waiter.

![FutureTask states](futuretask_states.svg)

The same state machine, animated with the 4 outcomes from section 6 (success, exception, `cancel(false)`, `cancel(true)`):

![FutureTask states, animated](futuretask_states_animated.svg)

You can use `FutureTask` without a pool:

```java
import java.util.concurrent.FutureTask;

public class FutureTaskDemo {
    public static void main(String[] args) throws Exception {
        FutureTask<String> task = new FutureTask<>(() -> "computed by " + Thread.currentThread().getName());
        Thread t = new Thread(task, "my-thread");
        t.start();
        System.out.println(task.get());    // computed by my-thread
        task.run();                        // no effect: a FutureTask runs at most once
        System.out.println(task.get());    // computed by my-thread
    }
}
```

---

## 6. Cancelling, Timeouts and Failures

![get with timeout](future_get_timeout.svg)

**Animated dry run of the program below**: the main lane, the worker lane, and the Future's own state:

![Future get with timeout, animated](future_get_timeout_animated.svg)

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;

public class FutureTimeoutDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(1);

        Future<?> future = pool.submit(() -> {
            try {
                Thread.sleep(7000);
                System.out.println("this is the task, which thread will execute");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        System.out.println("is Done: " + future.isDone());
        try {
            future.get(2, TimeUnit.SECONDS);          // gives up after 2 s
        } catch (TimeoutException e) {
            System.out.println("TimeoutException happened (task is still running)");
        }

        future.get();                                 // waits the remaining ~5 s
        System.out.println("is Done: " + future.isDone());
        System.out.println("is Cancelled: " + future.isCancelled());
        pool.shutdown();
    }
}
```

**Output**
```text
is Done: false
TimeoutException happened (task is still running)
this is the task, which thread will execute
is Done: true
is Cancelled: false
```

### 6.1 `cancel(true)` vs `cancel(false)`

* `cancel(false)`: if the task has not started, it will never run. If it is already running, it is left alone.
* `cancel(true)`: additionally **interrupts** the running thread. The task only stops if it reacts to interruption (blocking calls such as `sleep`/`wait` throw `InterruptedException`, or it checks `Thread.currentThread().isInterrupted()`).
* After a successful cancel: `isCancelled()` and `isDone()` are both `true`, and `get()` throws `CancellationException`.
* On a task that already finished, `cancel` returns `false` and changes nothing.

```java
import java.util.concurrent.CancellationException;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class CancelAndFailDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(2);

        Future<?> slow = pool.submit(() -> {
            try {
                Thread.sleep(10_000);
            } catch (InterruptedException e) {
                System.out.println("worker saw the interrupt, stopping");
            }
        });
        Thread.sleep(300);
        System.out.println("cancel(true): " + slow.cancel(true));
        System.out.println("isCancelled: " + slow.isCancelled() + ", isDone: " + slow.isDone());
        try {
            slow.get();
        } catch (CancellationException e) {
            System.out.println("get() -> CancellationException");
        }

        Future<Integer> failing = pool.submit(() -> 10 / 0);
        try {
            failing.get();
        } catch (ExecutionException e) {
            System.out.println("get() -> ExecutionException, cause: " + e.getCause());
        }
        System.out.println("cancel after failure: " + failing.cancel(true));    // false

        pool.shutdown();
    }
}
```

**Output** (the first two lines may swap)
```text
cancel(true): true
worker saw the interrupt, stopping
isCancelled: true, isDone: true
get() -> CancellationException
get() -> ExecutionException, cause: java.lang.ArithmeticException: / by zero
cancel after failure: false
```

---

## 7. `invokeAll` & `invokeAny`

| Method | Waits for | Returns |
| :--- | :--- | :--- |
| `invokeAll(tasks)` | **all** tasks to finish | `List<Future<T>>` in the same order as the tasks, every one already done |
| `invokeAll(tasks, timeout, unit)` | all, or until the timeout (unfinished ones are cancelled) | same |
| `invokeAny(tasks)` | the **first one to succeed** | its result directly (`T`); the rest are cancelled |

```java
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class InvokeAllAnyDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(3);

        List<Callable<String>> tasks = List.of(
                () -> { Thread.sleep(300); return "A"; },
                () -> { Thread.sleep(100); return "B"; },
                () -> { Thread.sleep(200); return "C"; });

        List<Future<String>> all = pool.invokeAll(tasks);     // blocks ~300 ms
        StringBuilder sb = new StringBuilder("invokeAll:");
        for (Future<String> f : all) sb.append(' ').append(f.get());
        System.out.println(sb);                               // invokeAll: A B C  (task order)

        String fastest = pool.invokeAny(tasks);               // blocks ~100 ms
        System.out.println("invokeAny: " + fastest);          // invokeAny: B

        pool.shutdown();
    }
}
```

---

## 8. Limits of `Future`

* **Blocking is the only way to get the result.** `get()` blocks; there is no "call me back when done".
* **No chaining.** "When A finishes, run B with A's result" means blocking on A first.
* **No combining.** "Wait for A and B, then merge" or "take whichever finishes first" must be written by hand.
* **No error pipeline.** No way to attach a fallback for failures.
* **Cannot be completed manually** (for example from a callback-based API).

`CompletableFuture` (Java 8) fixes all of these.

### 8.1 Side by side: `Future` vs `CompletableFuture` on 3 dependent steps

![Future vs CompletableFuture, animated](future_vs_completablefuture_animated.svg)

```java
import java.util.concurrent.*;

public class FutureVsCompletableFuture {
    static long start;
    static void log(String msg) {
        System.out.printf("t=%.1fs [%-15s] %s%n", (System.currentTimeMillis() - start) / 1000.0, Thread.currentThread().getName(), msg);
    }
    static void sleep(long ms) { try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } }

    static String getUser()               { sleep(1000); return "alice"; }      // 3 dependent steps
    static String getOrders(String user)  { sleep(1000); return user + ":3 orders"; }
    static String buildReport(String o)   { sleep(500);  return "report(" + o + ")"; }

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(2);

        System.out.println("--- Future: the caller must get() between steps");
        start = System.currentTimeMillis();
        Future<String> f1 = pool.submit(FutureVsCompletableFuture::getUser);
        String user = f1.get();                                   // main blocks
        log("got " + user);
        Future<String> f2 = pool.submit(() -> getOrders(user));
        String orders = f2.get();                                 // main blocks again
        log("got " + orders);
        Future<String> f3 = pool.submit(() -> buildReport(orders));
        log("result " + f3.get());
        log("main was blocked the whole time");

        System.out.println("--- CompletableFuture: describe the chain, the caller is free");
        start = System.currentTimeMillis();
        CompletableFuture<String> report = CompletableFuture
                .supplyAsync(FutureVsCompletableFuture::getUser, pool)
                .thenApply(u -> { log("got " + u); return getOrders(u); })
                .thenApply(o -> { log("got " + o); return buildReport(o); });
        log("chain built, main is free");
        sleep(300);
        log("main did other work");
        log("result " + report.join());
        pool.shutdown();
    }
}
```

**Output** (timings can vary by about 0.1 s)
```text
--- Future: the caller must get() between steps
t=1.0s [main           ] got alice
t=2.1s [main           ] got alice:3 orders
t=2.6s [main           ] result report(alice:3 orders)
t=2.6s [main           ] main was blocked the whole time
--- CompletableFuture: describe the chain, the caller is free
t=0.0s [main           ] chain built, main is free
t=0.3s [main           ] main did other work
t=1.0s [pool-1-thread-2] got alice
t=2.0s [pool-1-thread-2] got alice:3 orders
t=2.5s [main           ] result report(alice:3 orders)
```

What the timestamps show:
* **With `Future`**, every step needs the previous result, so **main has to `get()` (block), read the value, and `submit` the next step**. Main is a messenger that is parked for 2.6 s and can do nothing else. All of "got alice …" is printed by `main`.
* **With `CompletableFuture`**, main **describes** the whole chain and returns at t=0.0. Each `thenApply` runs **on the worker that finished the previous step** (`pool-1-thread-2` printed "got alice"). Main is free until it actually needs the answer (`join()`).
* The total time is about the same (the work itself takes 2.5 s). The win is **no thread is wasted waiting** between steps, and in a server that means more requests handled with the same threads.

| | `Future` | `CompletableFuture` |
| :--- | :--- | :--- |
| get the result | `get()` only (blocks) | `join()`/`get()` **or** callbacks (`thenApply`, `thenAccept`) |
| chain dependent steps | block, then submit the next | `thenApply` / `thenCompose` |
| combine | by hand | `thenCombine`, `allOf`, `anyOf` |
| errors | `ExecutionException` at `get()` | `exceptionally`, `handle`, `whenComplete` in the chain |
| complete it yourself | no | `complete(v)`, `completeExceptionally(ex)` |
| cancel interrupts the task | `cancel(true)` can interrupt | `cancel` does **not** interrupt the running task |

---

## 9. `CompletableFuture` Basics

* `CompletableFuture<T>` implements **`Future<T>`** (so `get`, `isDone`, `cancel` all work) **and `CompletionStage<T>`**, the API for chaining and combining.
* Think of it as JavaScript's `Promise`: `thenApply` ≈ `.then(x => value)`, `thenCompose` ≈ `.then(x => promise)`, `exceptionally` ≈ `.catch`.

### 9.1 Starting a computation

| Factory | Use |
| :--- | :--- |
| `supplyAsync(Supplier<T>)` | Async task that **returns** a value |
| `supplyAsync(Supplier<T>, Executor)` | Same, on your executor |
| `runAsync(Runnable)` / `runAsync(Runnable, Executor)` | Async task with **no** value (`CompletableFuture<Void>`) |
| `completedFuture(value)` | Already-completed future (tests, caching, short-circuits) |
| `new CompletableFuture<>()` | Empty future you complete yourself (section 15) |

**Default executor:** without an `Executor` argument, async work runs on the shared **`ForkJoinPool.commonPool()`**, sized to roughly `CPU cores - 1`. It is shared by the whole JVM (parallel streams use it too), so **blocking I/O there can starve everything else**. Pass your own executor for I/O.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class SupplyAsyncDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(2);

        CompletableFuture<String> task = CompletableFuture.supplyAsync(() -> {
            return "task completed by " + Thread.currentThread().getName();
        }, pool);

        CompletableFuture<Void> fireAndForget = CompletableFuture.runAsync(
                () -> System.out.println("runAsync on " + Thread.currentThread().getName()), pool);

        System.out.println(task.get());     // Future-style blocking get still works
        fireAndForget.join();               // join(): like get() but throws unchecked exceptions
        pool.shutdown();
    }
}
```

**Output** (order of the first two lines may vary)
```text
runAsync on pool-1-thread-2
task completed by pool-1-thread-1
```

> **`get()` vs `join()`:** same waiting behaviour. `get()` throws checked `ExecutionException`/`InterruptedException`; `join()` throws unchecked `CompletionException`, so it fits inside lambdas and streams.
> **Always `shutdown()` your own executors**: their threads are non-daemon and keep the JVM alive. Common-pool threads are daemons, so a `main` that doesn't `join()` may exit before they finish.

---

## 10. `thenApply`, `thenAccept`, `thenRun`

![CompletableFuture pipeline](completablefuture_pipeline.svg)

| Method | Takes | Returns | Use |
| :--- | :--- | :--- | :--- |
| `thenApply(Function<T, U>)` | the value | `CompletableFuture<U>` | transform the result |
| `thenAccept(Consumer<T>)` | the value | `CompletableFuture<Void>` | consume it (print, save) |
| `thenRun(Runnable)` | nothing | `CompletableFuture<Void>` | "then do this" without needing the value |

Each call returns a **new** `CompletableFuture`, and a stage only starts after the stage before it has completed. So a chain like `supplyAsync → thenApplyAsync → thenApplyAsync` **always runs in order**, even when every step is on a different thread.

> After `thenAccept`/`thenRun` the value is `Void`, so a later `thenApply` receives `null`. Put `thenAccept` at the **end** of the chain.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ThenApplyAcceptRun {
    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(2);

        CompletableFuture<Void> chain = CompletableFuture
                .supplyAsync(() -> "Concept and ", pool)
                .thenApply(s -> s + "Coding")                       // String -> String
                .thenApply(String::length)                          // String -> Integer
                .thenAccept(n -> System.out.println("length = " + n))
                .thenRun(() -> System.out.println("all stages completed"));

        chain.join();
        pool.shutdown();
    }
}
```

**Output**
```text
length = 18
all stages completed
```

---

## 11. Which Thread Runs a Stage?

![Which thread runs a stage](thenapply_threads.svg)

**Animated:** a value flowing through 5 stages, and the thread that runs each one:

![CompletableFuture pipeline threads, animated](cf_pipeline_threads_animated.svg)

```java
import java.util.concurrent.*;

public class PipelineThreads {
    static String t() { return Thread.currentThread().getName(); }

    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(2);
        CompletableFuture<Void> chain = CompletableFuture
                .supplyAsync(() -> { sleep(200); System.out.println("supplyAsync    on " + t() + " -> \"Concept and \""); return "Concept and "; }, pool)
                .thenApply(s -> { System.out.println("thenApply      on " + t() + " -> \"" + s + "Coding\""); return s + "Coding"; })
                .thenApply(s -> { System.out.println("thenApply      on " + t() + " -> " + s.length()); return s.length(); })
                .thenAccept(n -> System.out.println("thenAccept     on " + t() + " prints length = " + n))
                .thenRun(() -> System.out.println("thenRun        on " + t() + " all stages completed"));
        System.out.println("main attached all stages and is free (" + t() + ")");
        chain.join();

        CompletableFuture<String> done = CompletableFuture.completedFuture("x");
        done.thenApply(v -> { System.out.println("thenApply on an ALREADY completed future runs on " + t()); return v; });
        pool.shutdown();
    }

    static void sleep(long ms) { try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } }
}
```

**Output**
```text
main attached all stages and is free (main)
supplyAsync    on pool-1-thread-1 -> "Concept and "
thenApply      on pool-1-thread-1 -> "Concept and Coding"
thenApply      on pool-1-thread-1 -> 18
thenAccept     on pool-1-thread-1 prints length = 18
thenRun        on pool-1-thread-1 all stages completed
thenApply on an ALREADY completed future runs on main
```

Because the supplier sleeps for 200 ms, main attaches every stage **before** the first one completes, so all of them run on `pool-1-thread-1`, the thread that completed the supplier. Without the sleep, the supplier can finish before main attaches `thenApply`, and then `thenApply` runs on `main` (last line). This is why the thread of a non-async stage is **not something to rely on**.

Every chaining method comes in three flavours: `thenApply(fn)`, `thenApplyAsync(fn)`, `thenApplyAsync(fn, executor)` (likewise `thenAccept`, `thenCompose`, `thenCombine`, `handle`, `whenComplete`, …).

* **Non-async (`thenApply`)** has no thread of its own. It runs on **whichever thread completes the previous stage**, or, if the previous stage is **already complete** when you attach it, **immediately on the calling thread** (often `main`).
* **`thenApplyAsync(fn)`** always hands the function to `ForkJoinPool.commonPool()`.
* **`thenApplyAsync(fn, executor)`** hands it to your executor.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class WhichThread {
    static String name() { return Thread.currentThread().getName(); }

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(1);

        // A: previous stage still running -> thenApply runs on the worker that completes it
        CompletableFuture<String> a = CompletableFuture
                .supplyAsync(() -> { sleep(200); return "x"; }, pool)
                .thenApply(v -> "A thenApply on " + name());

        // B: previous stage already done -> thenApply runs right here, on main
        CompletableFuture<String> done = CompletableFuture.completedFuture("x");
        CompletableFuture<String> b = done.thenApply(v -> "B thenApply on " + name());

        // C: Async without executor -> common pool
        CompletableFuture<String> c = done.thenApplyAsync(v -> "C thenApplyAsync on " + name());

        // D: Async with executor -> that executor
        CompletableFuture<String> d = done.thenApplyAsync(v -> "D thenApplyAsync(pool) on " + name(), pool);

        System.out.println(a.join());
        System.out.println(b.join());
        System.out.println(c.join());
        System.out.println(d.join());
        pool.shutdown();
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

**Output** (worker numbers vary)
```text
A thenApply on pool-1-thread-1
B thenApply on main
C thenApplyAsync on ForkJoinPool.commonPool-worker-1
D thenApplyAsync(pool) on pool-1-thread-1
```

> **Rule of thumb:** use plain `thenApply` for quick, non-blocking transformations. Use `xxxAsync(fn, executor)` for anything slow or blocking, so you control where it runs.

---

## 12. `thenCompose`

![thenApply vs thenCompose](thenapply_vs_thencompose.svg)

* Use `thenCompose` when the next step is **itself asynchronous**, i.e. the function returns a `CompletableFuture`.
* `thenApply` with such a function gives a nested `CompletableFuture<CompletableFuture<U>>`. `thenCompose` **flattens** it to `CompletableFuture<U>`.
* It is about **types**, not ordering. Both `thenApply` and `thenCompose` run after the previous stage; `thenCompose` is simply the right tool when step 2 is another async call that needs step 1's result.

```java
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ThenComposeDemo {
    static ExecutorService pool = Executors.newFixedThreadPool(3);

    static CompletableFuture<String> findUserId(String email) {
        return CompletableFuture.supplyAsync(() -> "user-42", pool);
    }

    static CompletableFuture<List<String>> fetchOrders(String userId) {
        return CompletableFuture.supplyAsync(() -> List.of(userId + ":book", userId + ":pen"), pool);
    }

    public static void main(String[] args) {
        // thenApply -> nested type (rarely what you want)
        CompletableFuture<CompletableFuture<List<String>>> nested =
                findUserId("a@b.com").thenApply(ThenComposeDemo::fetchOrders);

        // thenCompose -> flat type
        CompletableFuture<List<String>> orders =
                findUserId("a@b.com").thenCompose(ThenComposeDemo::fetchOrders);

        System.out.println(nested.join().join());   // needs two joins
        System.out.println(orders.join());          // one join

        // Three dependent async steps, strictly one after another
        String greeting = CompletableFuture.supplyAsync(() -> "hello", pool)
                .thenComposeAsync(v -> CompletableFuture.supplyAsync(() -> v + " world", pool))
                .thenComposeAsync(v -> CompletableFuture.supplyAsync(() -> v + "!", pool))
                .join();
        System.out.println(greeting);

        pool.shutdown();
    }
}
```

**Output**
```text
[user-42:book, user-42:pen]
[user-42:book, user-42:pen]
hello world!
```

---

## 13. `thenCombine`, `allOf`, `anyOf`

### 13.1 `thenCombine`: two **independent** tasks, one merged result

![thenCombine](thencombine.svg)

```java
public <U, V> CompletableFuture<V> thenCombine(
        CompletionStage<? extends U> other,
        BiFunction<? super T, ? super U, ? extends V> fn)      // (T, U) -> V
```

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ThenCombineDemo {
    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(2);
        long start = System.currentTimeMillis();

        CompletableFuture<Integer> task1 = CompletableFuture.supplyAsync(() -> { sleep(2000); return 10; }, pool);
        CompletableFuture<String> task2 = CompletableFuture.supplyAsync(() -> { sleep(1000); return "k"; }, pool);

        CompletableFuture<String> combined = task1.thenCombine(task2, (Integer a, String b) -> a + b);

        System.out.println(combined.join());                                    // 10k
        long secs = Math.round((System.currentTimeMillis() - start) / 1000.0);
        System.out.println("took ~" + secs + " s (not 3)");                     // took ~2 s (not 3)
        pool.shutdown();
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

Related: `thenAcceptBoth(other, (a, b) -> ...)` (consume both, no result), `runAfterBoth`, and `applyToEither` / `acceptEither` (use whichever of the two finishes first).

### 13.2 `allOf` and `anyOf`: many futures

![allOf vs anyOf](allof_anyof.svg)

![thenCombine, anyOf and allOf, animated](cf_thencombine_allof_anyof_animated.svg)

* `CompletableFuture.allOf(cf1, cf2, ...)` returns `CompletableFuture<Void>` that completes when **all** complete (exceptionally if any fails). Collect the values with `join()` afterwards; they are already done, so `join()` doesn't wait.
* `CompletableFuture.anyOf(cf1, cf2, ...)` returns `CompletableFuture<Object>` with the result of the **first to complete**, success or failure.

```java
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class AllOfAnyOfDemo {
    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(3);

        CompletableFuture<String> a = CompletableFuture.supplyAsync(() -> { sleep(100); return "A"; }, pool);
        CompletableFuture<String> b = CompletableFuture.supplyAsync(() -> { sleep(300); return "B"; }, pool);
        CompletableFuture<String> c = CompletableFuture.supplyAsync(() -> { sleep(200); return "C"; }, pool);

        Object first = CompletableFuture.anyOf(a, b, c).join();
        System.out.println("anyOf -> " + first);                              // anyOf -> A

        List<CompletableFuture<String>> all = List.of(a, b, c);
        List<String> results = CompletableFuture.allOf(a, b, c)
                .thenApply(v -> all.stream().map(CompletableFuture::join).toList())
                .join();
        System.out.println("allOf -> " + results);                            // allOf -> [A, B, C]

        pool.shutdown();
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

---

## 14. Exception Handling

![Exceptions in a CompletableFuture chain](completablefuture_exceptions.svg)

![Exception flow in a CompletableFuture chain, animated](cf_exception_flow_animated.svg)

When a stage throws, the `CompletableFuture` completes **exceptionally**. Every later normal stage (`thenApply`, `thenAccept`, …) is **skipped** and the exception travels down until a handler deals with it.

| Method | Runs when | Can change the outcome? |
| :--- | :--- | :--- |
| `exceptionally(ex -> fallback)` | only on failure | yes: replaces the failure with a value |
| `handle((result, ex) -> newValue)` | always (one of the two args is `null`) | yes: maps success **or** failure |
| `whenComplete((result, ex) -> ...)` | always | **no**: observes; the original result or exception passes through |
| `exceptionallyCompose(ex -> otherCF)` | only on failure (Java 12) | yes: fall back to another async call |

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.ExecutionException;

public class CFExceptionsDemo {
    public static void main(String[] args) throws Exception {
        // 1. exceptionally: recover; stages after the failure point are skipped until here
        String r1 = CompletableFuture.supplyAsync(() -> {
                    if (true) throw new IllegalStateException("boom");
                    return "data";
                })
                .thenApply(s -> s + " (never runs)")
                .exceptionally(ex -> "fallback because " + ex.getCause().getMessage())
                .join();
        System.out.println(r1);

        // 2. handle: sees both outcomes
        String r2 = CompletableFuture.supplyAsync(() -> 10 / 2)
                .handle((v, ex) -> ex == null ? "ok: " + v : "error: " + ex.getMessage())
                .join();
        System.out.println(r2);

        // 3. whenComplete: logs but does NOT recover
        CompletableFuture<Integer> failing = CompletableFuture.supplyAsync(() -> 10 / 0)
                .whenComplete((v, ex) -> System.out.println("whenComplete saw: " + ex));
        try {
            failing.join();
        } catch (CompletionException e) {
            System.out.println("join()  -> CompletionException, cause: " + e.getCause());
        }
        try {
            failing.get();
        } catch (ExecutionException e) {
            System.out.println("get()   -> ExecutionException, cause: " + e.getCause());
        }
        System.out.println("isCompletedExceptionally: " + failing.isCompletedExceptionally());
    }
}
```

**Output**
```text
fallback because boom
ok: 5
whenComplete saw: java.util.concurrent.CompletionException: java.lang.ArithmeticException: / by zero
join()  -> CompletionException, cause: java.lang.ArithmeticException: / by zero
get()   -> ExecutionException, cause: java.lang.ArithmeticException: / by zero
isCompletedExceptionally: true
```

> Handlers further down the chain usually receive the exception **wrapped in a `CompletionException`**; the real exception is `ex.getCause()`. Write a small `unwrap` helper if you inspect exception types.

---

## 15. Timeouts & Manual Completion

### 15.1 Timeouts (Java 9+)

| Method | On timeout |
| :--- | :--- |
| `orTimeout(time, unit)` | completes exceptionally with `TimeoutException` |
| `completeOnTimeout(value, time, unit)` | completes **normally** with the fallback `value` |

Neither stops the underlying work; they only decide what the future reports.

### 15.2 Completing it yourself

`new CompletableFuture<>()` creates an empty future. Whoever has the result calls `complete(value)` or `completeExceptionally(ex)`. Only the **first** completion counts; later calls return `false`. This is how you adapt callback-based APIs.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.TimeUnit;

public class TimeoutAndManualDemo {
    public static void main(String[] args) {
        // completeOnTimeout -> fallback value
        String price = CompletableFuture.supplyAsync(() -> { sleep(2000); return "live price"; })
                .completeOnTimeout("cached price", 500, TimeUnit.MILLISECONDS)
                .join();
        System.out.println(price);                                        // cached price

        // orTimeout -> TimeoutException
        try {
            CompletableFuture.supplyAsync(() -> { sleep(2000); return "x"; })
                    .orTimeout(500, TimeUnit.MILLISECONDS)
                    .join();
        } catch (CompletionException e) {
            System.out.println("orTimeout -> " + e.getCause().getClass().getSimpleName()); // TimeoutException
        }

        // Manual completion (e.g. from a callback)
        CompletableFuture<String> promise = new CompletableFuture<>();
        new Thread(() -> { sleep(200); promise.complete("value from callback"); }).start();
        System.out.println(promise.join());                               // value from callback
        System.out.println("second complete(): " + promise.complete("ignored")); // false
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

---

## 16. Real-World Example: Aggregating Three Services

A product page needs details, price and stock from three slow services. Call them **in parallel**, give the slowest a fallback, and combine.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class ProductPageAggregator {
    record ProductPage(String name, double price, int stock) {}

    static final ExecutorService io = Executors.newFixedThreadPool(8);

    static CompletableFuture<String> details(int id) {
        return CompletableFuture.supplyAsync(() -> { sleep(300); return "Keyboard #" + id; }, io);
    }

    static CompletableFuture<Double> price(int id) {
        return CompletableFuture.supplyAsync(() -> { sleep(400); return 49.99; }, io);
    }

    static CompletableFuture<Integer> stock(int id) {
        return CompletableFuture.supplyAsync(() -> { sleep(5000); return 12; }, io);   // very slow
    }

    public static void main(String[] args) {
        long start = System.currentTimeMillis();

        CompletableFuture<Integer> safeStock = stock(7)
                .completeOnTimeout(-1, 1, TimeUnit.SECONDS)                    // -1 = unknown
                .exceptionally(ex -> -1);

        ProductPage page = details(7)
                .thenCombine(price(7), (name, p) -> new Object[]{name, p})
                .thenCombine(safeStock, (np, s) -> new ProductPage((String) np[0], (Double) np[1], s))
                .join();

        System.out.println(page);
        long secs = Math.round((System.currentTimeMillis() - start) / 1000.0);
        System.out.println("took ~" + secs + " s");
        io.shutdownNow();
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

**Output**
```text
ProductPage[name=Keyboard #7, price=49.99, stock=-1]
took ~1 s
```

Sequential calls would take 5.7 s; parallel with a timeout takes about 1 s.

---

## 17. Cheat Sheet

| I want to… | Use |
| :--- | :--- |
| Run a task and get its value later | `executor.submit(callable)` → `Future<T>` |
| Wait with a limit | `future.get(timeout, unit)` |
| Run many, wait for all / first success | `invokeAll` / `invokeAny` |
| Start an async computation | `supplyAsync(supplier, executor)` / `runAsync(runnable, executor)` |
| Transform the result | `thenApply` |
| Consume the result | `thenAccept` / `thenRun` |
| Next step is another async call | `thenCompose` |
| Merge two independent results | `thenCombine` |
| Wait for many / first of many | `allOf` / `anyOf` |
| Recover from failure | `exceptionally` / `handle` / `exceptionallyCompose` |
| Log success or failure without changing it | `whenComplete` |
| Time limit | `orTimeout` / `completeOnTimeout` |
| Bridge a callback API | `new CompletableFuture<>()` + `complete()` |
| Get the value | `join()` (unchecked) / `get()` (checked) |

**`Future` vs `CompletableFuture`**

| | `Future` | `CompletableFuture` |
| :--- | :--- | :--- |
| Since | Java 5 | Java 8 |
| Get result | blocking `get()` only | `get`/`join`, or callbacks |
| Chaining | no | `thenApply`, `thenCompose`, … |
| Combining | manual | `thenCombine`, `allOf`, `anyOf` |
| Error handling | `ExecutionException` at `get()` | `exceptionally`, `handle`, `whenComplete` |
| Manual completion | no | `complete`, `completeExceptionally` |
| Timeouts | `get(timeout)` | + `orTimeout`, `completeOnTimeout` |
| `cancel(true)` interrupts? | yes (`FutureTask`) | **no**: just completes it with `CancellationException` |

---

## 18. Interview Questions

### 18.1 `Future` & `Callable`

**Q1. What is a `Future`?**
A handle to the result of an asynchronous task. You can check `isDone()`, block for the value with `get()`, use a timed `get`, and `cancel()` it.

**Q2. `Runnable` vs `Callable`?**
`Runnable.run()` returns nothing and cannot throw checked exceptions. `Callable.call()` returns a value and may throw `Exception`. Only `Runnable` works with `new Thread(...)`; both work with `ExecutorService.submit`.

**Q3. `execute()` vs `submit()`?**
`execute(Runnable)` returns `void`; an exception propagates in the worker thread and is printed. `submit(...)` returns a `Future`; the exception is captured and rethrown by `get()` as `ExecutionException`. If nobody calls `get()`, it is silently lost.

**Q4. What does `submit(Runnable).get()` return?**
`null`. `submit(Runnable, result).get()` returns `result`.

**Q5. What exceptions can `Future.get()` throw?**
`ExecutionException` (task failed; see `getCause()`), `CancellationException`, `InterruptedException` (the waiting thread was interrupted), and `TimeoutException` (timed version).

**Q6. Does `get(timeout)` cancel the task when it times out?**
No. The task keeps running. Call `future.cancel(true)` yourself if you want it stopped.

**Q7. `cancel(true)` vs `cancel(false)`?**
Both prevent a task that hasn't started from ever running. `true` also interrupts a running task; it stops only if the task responds to interruption. Once a task has completed, `cancel` returns `false`.

**Q8. When is `isDone()` true?**
After normal completion, after an exception, **and** after cancellation.

**Q9. What is `FutureTask`?**
The class behind `submit()`. It implements `RunnableFuture` (`Runnable` + `Future`): the pool runs it, and the caller holds it as the `Future`. It stores the outcome in a field guarded by a volatile state and wakes threads blocked in `get()`. It runs at most once.

**Q10. `invokeAll` vs `invokeAny`?**
`invokeAll` waits for every task and returns their futures in input order. `invokeAny` returns the result of the first task that completes **successfully** and cancels the others.

**Q11. What are the limitations of `Future`?**
Only blocking retrieval, no callbacks, no chaining, no combining, no declarative error handling, no manual completion.

### 18.2 `CompletableFuture`

**Q12. What is `CompletableFuture`, and how is it better than `Future`?**
A `Future` that also implements `CompletionStage`. You can attach callbacks (`thenApply`, `thenAccept`), chain dependent async calls (`thenCompose`), combine results (`thenCombine`, `allOf`, `anyOf`), handle errors (`exceptionally`, `handle`), add timeouts, and complete it manually.

**Q13. Which thread pool does `supplyAsync` use by default? Why is that risky?**
`ForkJoinPool.commonPool()`, shared JVM-wide and sized to about the number of cores. Blocking I/O there starves other users (parallel streams, other futures). Pass a dedicated executor for blocking work.

**Q14. `thenApply` vs `thenApplyAsync`?**
`thenApply` runs on the thread that completes the previous stage, or immediately on the caller if that stage is already complete. `thenApplyAsync` always submits to the common pool or the executor you pass.

**Q15. Do chained `thenApplyAsync` calls run in parallel or in order?**
In order. Each stage depends on the previous one's result, so it cannot start earlier, even if they run on different threads. Stages run in parallel only when **several stages are attached to the same parent** independently.

**Q16. `thenApply` vs `thenCompose`?**
`thenApply(fn)` with `fn: T → U` maps the value (like `map`). If `fn` returns a `CompletableFuture`, use `thenCompose`, which flattens `CF<CF<U>>` into `CF<U>` (like `flatMap`).

**Q17. `thenCombine` vs `thenCompose`?**
`thenCompose` is for **dependent** steps (B needs A's result, so they run one after the other). `thenCombine` is for **independent** steps that run in parallel and are merged at the end.

**Q18. `allOf` returns `CompletableFuture<Void>`. How do you get the results?**
After `allOf(...).join()`, call `join()` on each original future (they are already complete), e.g. `futures.stream().map(CompletableFuture::join).toList()`.

**Q19. `exceptionally` vs `handle` vs `whenComplete`?**
`exceptionally` runs only on failure and supplies a fallback. `handle` always runs and can transform either outcome. `whenComplete` always runs but cannot change the outcome (logging, metrics, cleanup).

**Q20. `get()` vs `join()`?**
Same waiting. `get()` throws checked `ExecutionException`/`InterruptedException`; `join()` throws unchecked `CompletionException`. Use `join()` inside lambdas and streams.

**Q21. Why do handlers often receive a `CompletionException` instead of my exception?**
Exceptions thrown inside async stages are wrapped in `CompletionException` as they propagate. The original is `getCause()`.

**Q22. Does `CompletableFuture.cancel(true)` interrupt the running task?**
No. It completes the future with a `CancellationException`, and dependent stages see that, but the thread running the supplier keeps going. This differs from `FutureTask`.

**Q23. How do you add a timeout?**
Java 9+: `orTimeout(t, unit)` (fails with `TimeoutException`) or `completeOnTimeout(fallback, t, unit)` (succeeds with a default). On Java 8, use `get(t, unit)` or race against a scheduled future with `applyToEither`.

**Q24. How do you convert a callback API into a `CompletableFuture`?**
Create `new CompletableFuture<>()`, call `complete(result)` in the success callback and `completeExceptionally(error)` in the failure callback, and return the future immediately.

**Q25. Why didn't my async output print before `main` ended?**
Common-pool threads are daemon threads: when `main` returns, the JVM exits without waiting for them. Call `join()`/`get()`, or use your own executor (non-daemon threads, which then must be `shutdown()`).

---

## 19. Predict-the-Output Drills

**Drill 1**
```java
ExecutorService pool = Executors.newSingleThreadExecutor();
Future<?> f = pool.submit(() -> System.out.println("hi"));
System.out.println(f.get());
pool.shutdown();
```
**Answer:** `hi` then `null`. A `Runnable` produces no value.

**Drill 2**
```java
Future<Integer> f = pool.submit(() -> 42);
f.get();
System.out.println(f.cancel(true) + " " + f.isCancelled() + " " + f.isDone());
```
**Answer:** `false false true`. You cannot cancel a finished task.

**Drill 3**
```java
int r = CompletableFuture.supplyAsync(() -> { if (true) throw new RuntimeException("x"); return 1; })
        .thenApply(x -> x + 1)
        .exceptionally(ex -> -1)
        .thenApply(x -> x * 10)
        .join();
System.out.println(r);
```
**Answer:** `-10`. The first `thenApply` is skipped, `exceptionally` supplies -1, and the last `thenApply` runs on the recovered value.

**Drill 4**
```java
CompletableFuture.supplyAsync(() -> 1 / 0)
        .whenComplete((v, ex) -> System.out.println("logged"))
        .join();
```
**Answer:** prints `logged`, then `join()` throws `CompletionException` (cause `ArithmeticException`). `whenComplete` does not recover.

**Drill 5**
```java
CompletableFuture<String> cf = CompletableFuture.completedFuture("x");
cf.thenApply(v -> { System.out.println(Thread.currentThread().getName()); return v; });
```
**Answer:** `main`. The source is already complete, so a non-async stage runs on the calling thread.

**Drill 6**
```java
CompletableFuture<String> p = new CompletableFuture<>();
System.out.println(p.complete("a") + " " + p.complete("b") + " " + p.join());
```
**Answer:** `true false a`. Only the first completion wins.

**Drill 7**
```java
String s = CompletableFuture.supplyAsync(() -> { sleep(1000); return "slow"; })
        .completeOnTimeout("fast", 100, TimeUnit.MILLISECONDS)
        .join();
System.out.println(s);
```
**Answer:** `fast`.

**Drill 8**
```java
CompletableFuture<Integer> a = CompletableFuture.supplyAsync(() -> 2);
CompletableFuture<Integer> b = CompletableFuture.supplyAsync(() -> 3);
System.out.println(a.thenCombine(b, (x, y) -> x * y).join()
        + a.thenCompose(x -> CompletableFuture.supplyAsync(() -> x + 10)).join());
```
**Answer:** `18`. `6 + 12` is integer addition, because both operands are `Integer`.

**Drill 9**
```java
CompletableFuture<Integer> cf = new CompletableFuture<>();
cf.completeExceptionally(new IllegalStateException("bad"));
System.out.println(cf.exceptionally(ex -> ex.getClass().getSimpleName().length()).join());
```
**Answer:** `21`. Attached directly to a future completed with `completeExceptionally`, `exceptionally` receives the **raw** `IllegalStateException` (21 letters), not a `CompletionException`.

**Drill 10**
```java
CompletableFuture<Integer> cf = CompletableFuture.supplyAsync(() -> { throw new IllegalStateException("bad"); });
System.out.println(cf.exceptionally(ex -> ex.getClass().getSimpleName().length()).join());
```
**Answer:** `19`. An exception thrown inside `supplyAsync` is stored wrapped, so `ex` is a `CompletionException` (19 letters). Use `ex.getCause()` to reach the `IllegalStateException`.
