# Shutting down an ExecutorService & ScheduledThreadPoolExecutor

This page covers two things:

1. **How to stop a pool**: `shutdown()`, `awaitTermination()`, `shutdownNow()`.
2. **How to run tasks later or repeatedly**: `schedule`, `scheduleAtFixedRate`, `scheduleWithFixedDelay`. Each one gets a dry run against a real program run.

> Every class below was compiled and run on Java 20, and the outputs are the real ones.
> Timings can be off by about 0.1s from run to run.

---

## 1. Stopping a pool: `shutdown()` vs `awaitTermination()` vs `shutdownNow()`

A pool's worker threads are **non-daemon threads**. If you never shut the pool down, they keep running and **the JVM never exits**, even after `main` returns.

| Method | New tasks | Queued tasks | Running tasks | Blocks the caller? | Returns |
|---|---|---|---|---|---|
| `shutdown()` | rejected | **still run** | **keep running** | no | `void` |
| `awaitTermination(t, unit)` | — | — | — | **yes**, up to `t` | `true` if terminated, `false` on timeout |
| `shutdownNow()` | rejected | **removed and handed back** | **interrupted** | no | `List<Runnable>` of tasks that never started |

![shutdown vs awaitTermination vs shutdownNow, animated](sc_shutdown_vs_await_vs_shutdownnow_animated.svg)

### 1.1 `shutdown()` + `awaitTermination()`

```java
import java.util.concurrent.*;

public class ShutdownDemo {
    static final long START = System.currentTimeMillis();
    static void log(String msg) {
        System.out.printf("t=%.1fs [%s] %s%n", (System.currentTimeMillis() - START) / 1000.0, Thread.currentThread().getName(), msg);
    }

    public static void main(String[] args) throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(1);
        pool.submit(() -> { sleep(2000); log("task A done"); });
        pool.submit(() -> { sleep(2000); log("task B done (was queued)"); });

        pool.shutdown();                                   // no new tasks; A and B still run
        log("shutdown() returned immediately, isShutdown=" + pool.isShutdown());

        try {
            pool.submit(() -> log("task C"));
        } catch (RejectedExecutionException e) {
            log("task C rejected: " + e.getClass().getSimpleName());
        }

        boolean done = pool.awaitTermination(3, TimeUnit.SECONDS);   // main BLOCKS here
        log("awaitTermination(3s) -> " + done + "  (B still running)");
        done = pool.awaitTermination(3, TimeUnit.SECONDS);
        log("awaitTermination(3s) -> " + done + ", isTerminated=" + pool.isTerminated());
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { log("interrupted!"); Thread.currentThread().interrupt(); }
    }
}
```

Output:

```
t=0.0s [main] shutdown() returned immediately, isShutdown=true
t=0.0s [main] task C rejected: RejectedExecutionException
t=2.0s [pool-1-thread-1] task A done
t=3.0s [main] awaitTermination(3s) -> false  (B still running)
t=4.0s [pool-1-thread-1] task B done (was queued)
t=4.0s [main] awaitTermination(3s) -> true, isTerminated=true
```

Step by step:

| t | main | pool-1-thread-1 | queue |
|---|---|---|---|
| 0.0 | `shutdown()` returns at once. `submit(C)` throws | A running | B |
| 0.0–3.0 | **blocked** in `awaitTermination(3s)` | A finishes at 2.0, then B starts | empty |
| 3.0 | timeout → `false`. The pool is *shut down* but not *terminated* yet | B running | — |
| 4.0 | second wait returns `true` as soon as B ends (it doesn't wait the full 3s) | done, thread exits | — |

### 1.2 `shutdownNow()`

```java
import java.util.List;
import java.util.concurrent.*;

public class ShutdownNowDemo {
    static final long START = System.currentTimeMillis();
    static void log(String msg) {
        System.out.printf("t=%.1fs [%s] %s%n", (System.currentTimeMillis() - START) / 1000.0, Thread.currentThread().getName(), msg);
    }

    public static void main(String[] args) throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(1);
        pool.execute(() -> {
            try {
                Thread.sleep(5000);
                log("task A finished normally");
            } catch (InterruptedException e) {
                log("task A interrupted -> stops early");
            }
        });
        pool.execute(() -> log("task B"));
        pool.execute(() -> log("task C"));

        Thread.sleep(1000);
        List<Runnable> neverStarted = pool.shutdownNow();  // interrupt running + drain queue
        log("shutdownNow() returned " + neverStarted.size() + " queued tasks that never ran");
        log("terminated in time? " + pool.awaitTermination(1, TimeUnit.SECONDS));
    }
}
```

Output:

```
t=1.0s [pool-1-thread-1] task A interrupted -> stops early
t=1.0s [main] shutdownNow() returned 2 queued tasks that never ran
t=1.1s [main] terminated in time? true
```

* `shutdownNow()` only **interrupts**; it can't force a thread to stop. A task that never blocks and never checks `Thread.interrupted()` (for example `while (true) { x++; }`) keeps running, and the pool never terminates.
* B and C never printed anything. They are in the returned list.

### 1.3 The standard shutdown pattern (from the `ExecutorService` javadoc)

```java
void shutdownAndAwaitTermination(ExecutorService pool) {
    pool.shutdown();                                         // 1. stop taking new work
    try {
        if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {  // 2. give running work time to finish
            pool.shutdownNow();                              // 3. then interrupt the rest
            if (!pool.awaitTermination(60, TimeUnit.SECONDS))
                System.err.println("Pool did not terminate");
        }
    } catch (InterruptedException e) {
        pool.shutdownNow();                                  // we were interrupted ourselves
        Thread.currentThread().interrupt();
    }
}
```

Since Java 19, `ExecutorService` is `AutoCloseable`. `try (var pool = Executors.newFixedThreadPool(4)) { ... }` calls `close()`, which runs `shutdown()` and then waits for the tasks to finish.

**Lifecycle:** `RUNNING → SHUTDOWN` (after `shutdown()`) `→ STOP` (after `shutdownNow()`) `→ TIDYING → TERMINATED`.
`isShutdown()` becomes true at SHUTDOWN, but `isTerminated()` is true only once every task has finished and every thread has exited.

---

## 2. ScheduledThreadPoolExecutor

![ScheduledThreadPoolExecutor hierarchy and its 4 methods](sc_scheduled_pool_hierarchy.svg)

* `Executors.newScheduledThreadPool(n)` gives you a `ScheduledThreadPoolExecutor` with **n core threads** and an **unbounded** `DelayedWorkQueue`. Because the queue never fills up, the pool never grows past `n`, and `maximumPoolSize` has no effect.
* `Executors.newSingleThreadScheduledExecutor()` uses a single thread, so its tasks never run at the same time as each other.
* It replaces the old `java.util.Timer`. A `Timer` uses one thread, one failing task kills the whole Timer, and it depends on the system clock.

### 2.1 How it works inside: one queue sorted by time

![DelayedWorkQueue dry run, animated](sc_delayed_work_queue_animated.svg)

1. Each `schedule…` call wraps your task in a `ScheduledFutureTask` that records its **trigger time** (and its period, for repeating tasks).
2. The task goes into the `DelayedWorkQueue`, a **min-heap ordered by trigger time**, so the head is always the task due next.
3. Worker threads call `take()`. One thread (the *leader*) waits exactly until the head's time; the others wait without a timeout. No CPU is wasted polling.
4. When a **periodic** task finishes a run, it calculates its next time and **puts itself back** in the queue:
   * fixed **rate**: `time = time + period`, counted from the **planned** start
   * fixed **delay**: `time = now + delay`, counted from the **actual end**
5. Because the task is back in the queue only *after* its run finishes, **one periodic task never runs twice at the same time**, however many threads the pool has.

### 2.2 One-shot tasks: `schedule(Runnable)` and `schedule(Callable)`

```java
import java.util.concurrent.*;

public class OneShotDemo {
    static final long START = System.currentTimeMillis();
    static void log(String msg) {
        System.out.printf("t=%.1fs [%s] %s%n", (System.currentTimeMillis() - START) / 1000.0, Thread.currentThread().getName(), msg);
    }

    public static void main(String[] args) throws Exception {
        ScheduledExecutorService pool = Executors.newScheduledThreadPool(2);

        pool.schedule(() -> log("Runnable after 2s"), 2, TimeUnit.SECONDS);
        ScheduledFuture<String> f = pool.schedule(() -> "Callable result", 1, TimeUnit.SECONDS);

        log("scheduled both, delay left on callable ~" + f.getDelay(TimeUnit.MILLISECONDS) / 100 * 100 + " ms");
        log("get() blocks until ready -> " + f.get());

        pool.shutdown();                                   // already-scheduled one-shot tasks still run
        pool.awaitTermination(5, TimeUnit.SECONDS);
        log("pool terminated");
    }
}
```

Output:

```
t=0.0s [main] scheduled both, delay left on callable ~900 ms
t=1.0s [main] get() blocks until ready -> Callable result
t=2.0s [pool-1-thread-2] Runnable after 2s
t=2.0s [main] pool terminated
```

`ScheduledFuture` = `Future` + `getDelay()` (time left before it runs). Note that the 2s Runnable **still ran after `shutdown()`**; section 4 explains why.

---

## 3. `scheduleAtFixedRate` vs `scheduleWithFixedDelay`: dry runs

```java
scheduleAtFixedRate   (task, initialDelay, period, unit)  // starts at: init, init+p, init+2p, ...
scheduleWithFixedDelay(task, initialDelay, delay,  unit)  // next start = previous END + delay
```

| | fixed **rate** | fixed **delay** |
|---|---|---|
| the gap is measured | start → start | end → start |
| next run time | planned start + period | actual end + delay |
| if a run is slow | the next run starts **immediately** (late), then the task tries to catch up | the whole schedule shifts later, and the rest gap stays the same |
| start-to-start time | always `period` (when the run is shorter than the period) | `runtime + delay` |
| use it for | things that must happen at a steady rate: metrics every 10s, polling a clock-aligned feed, heartbeats to a server | jobs that must not crowd each other: cleanup, polling a slow API, retry loops, batch jobs that need rest between runs |

Both cases below use **the same program**, started with a different run duration:

```java
import java.util.concurrent.*;

public class RateVsDelay {
    static final long START = System.currentTimeMillis();
    static void log(String msg) {
        System.out.printf("t=%4.1fs  %s%n", (System.currentTimeMillis() - START) / 1000.0, msg);
    }

    static Runnable job(String name, long workMs) {
        int[] run = {0};
        return () -> {
            int n = ++run[0];
            log(name + " run " + n + " START");
            try { Thread.sleep(workMs); } catch (InterruptedException e) { return; }
            log(name + " run " + n + " end");
        };
    }

    public static void main(String[] args) throws InterruptedException {
        long work = Long.parseLong(args[0]);               // how long each run takes
        ScheduledExecutorService pool = Executors.newScheduledThreadPool(2);
        pool.scheduleAtFixedRate(job("RATE ", work), 1000, 3000, TimeUnit.MILLISECONDS);
        pool.scheduleWithFixedDelay(job("DELAY", work), 1000, 3000, TimeUnit.MILLISECONDS);
        Thread.sleep(12_500);
        pool.shutdownNow();
    }
}
```

### 3.1 Case 1: the run (2s) is **shorter** than the period (3s)

![rate vs delay with a fast task, animated](sc_rate_vs_delay_fast_task_animated.svg)

`java RateVsDelay.java 2000`:

```
t= 1.0s  RATE  run 1 START
t= 1.0s  DELAY run 1 START
t= 3.1s  DELAY run 1 end
t= 3.1s  RATE  run 1 end
t= 4.0s  RATE  run 2 START
t= 6.0s  RATE  run 2 end
t= 6.1s  DELAY run 2 START
t= 7.0s  RATE  run 3 START
t= 8.1s  DELAY run 2 end
t= 9.0s  RATE  run 3 end
t=10.0s  RATE  run 4 START
t=11.1s  DELAY run 3 START
t=12.0s  RATE  run 4 end
```

Dry run:

| run | RATE start | how it was computed | DELAY start | how it was computed |
|---|---|---|---|---|
| 1 | 1.0 | initialDelay | 1.0 | initialDelay |
| 2 | 4.0 | 1 + 3 (planned start + period) | 6.1 | 3.1 (end of run 1) + 3 |
| 3 | 7.0 | 4 + 3 | 11.1 | 8.1 + 3 |
| 4 | 10.0 | 7 + 3 | — | — |

RATE keeps a steady **3s** start-to-start rhythm. DELAY's rhythm is **2s of work + 3s of rest = 5s**.
Also notice: fixed delay drifts a little each time (3.1 → 6.1 → 11.1) because any extra time in a run gets added to the schedule. Fixed rate does not drift.

### 3.2 Case 2: the run (4s) is **longer** than the period (3s)

![rate vs delay with a slow task, animated](sc_rate_vs_delay_slow_task_animated.svg)

`java RateVsDelay.java 4000`:

```
t= 1.0s  RATE  run 1 START
t= 1.0s  DELAY run 1 START
t= 5.1s  RATE  run 1 end
t= 5.1s  RATE  run 2 START
t= 5.1s  DELAY run 1 end
t= 8.1s  DELAY run 2 START
t= 9.1s  RATE  run 3 START
t=12.1s  DELAY run 2 end
```

Dry run:

| t | RATE | DELAY |
|---|---|---|
| 1 | run 1 starts | run 1 starts |
| 4 | tick for run 2, but run 1 is still going → **no second copy starts**. Run 2 waits. The pool has 2 threads and the other one is busy with DELAY, but this would hold with 50 idle threads too | — |
| 5.1 | run 1 ends → run 2 starts **at once** (1.1s late) | run 1 ends → 3s countdown starts |
| 8.1 | — | run 2 starts (5.1 + 3) |
| 9.1 | run 2 ends → run 3 starts at once (its tick was 7) | — |

**Fixed rate never overlaps itself.** When runs take longer than the period, it runs them back to back, so the real period becomes the run time (4s). DELAY always leaves its 3s of rest.

> This is exactly what the old "Example 4" here showed (period 3s, task 6s): `"Thread completed the task"` and `"Thread picked the task"` print back to back, with no gap between them.

### 3.3 Case 3: one slow run, and fixed rate **catches up with a burst**

This is the least obvious behaviour, and interviewers like it. Fixed rate never changes its plan: the starts stay at `init + k·period`. If one run is very slow, every start that was due during that run is now **overdue**, and the overdue runs fire **back to back** as soon as it ends.

![fixed rate catch-up burst, animated](sc_fixed_rate_catch_up_animated.svg)

```java
import java.util.concurrent.*;

public class CatchUpDemo {
    static final long START = System.currentTimeMillis();
    static void log(String msg) {
        System.out.printf("t=%4.1fs  %s%n", (System.currentTimeMillis() - START) / 1000.0, msg);
    }

    static Runnable job(String name) {
        int[] run = {0};
        return () -> {
            int n = ++run[0];
            log(name + " run " + n + (n == 1 ? " START (slow: 7s)" : " START"));
            try { Thread.sleep(n == 1 ? 7000 : 200); } catch (InterruptedException e) { return; }
        };
    }

    public static void main(String[] args) throws InterruptedException {
        ScheduledExecutorService pool = Executors.newScheduledThreadPool(2);
        pool.scheduleAtFixedRate(job("RATE "), 1000, 2000, TimeUnit.MILLISECONDS);
        pool.scheduleWithFixedDelay(job("DELAY"), 1000, 2000, TimeUnit.MILLISECONDS);
        Thread.sleep(12_500);
        pool.shutdownNow();
    }
}
```

Output:

```
t= 1.1s  DELAY run 1 START (slow: 7s)
t= 1.1s  RATE  run 1 START (slow: 7s)
t= 8.1s  RATE  run 2 START
t= 8.3s  RATE  run 3 START
t= 8.5s  RATE  run 4 START
t= 9.0s  RATE  run 5 START
t=10.1s  DELAY run 2 START
t=11.0s  RATE  run 6 START
```

Dry run (RATE's plan is 1, 3, 5, 7, 9, 11):

| run | planned | actual | why |
|---|---|---|---|
| 1 | 1 | 1.1 | takes 7s, until 8.1 |
| 2 | 3 | **8.1** | overdue → starts right after run 1 |
| 3 | 5 | **8.3** | still overdue → starts right after run 2 (0.2s) |
| 4 | 7 | **8.5** | still overdue |
| 5 | 9 | 9.0 | on time again, back on the original plan |
| 6 | 11 | 11.0 | on time |

DELAY just waits 2s after the slow run (8.1 + 2 = 10.1) and carries on. Nothing piles up.

When this matters: if a laptop sleeps for an hour, or a GC pause or slow DB stalls a fixed-rate job, the job will fire many times in a row when it wakes up. If running a job twice back to back is harmful or pointless, use **fixed delay**, or make the job skip when it is late (check `System.nanoTime()` against the expected time).

---

## 4. Pitfalls with periodic tasks

![periodic task pitfalls, animated](sc_periodic_pitfalls_animated.svg)

```java
import java.util.concurrent.*;

public class PeriodicPitfalls {
    static final long START = System.currentTimeMillis();
    static void log(String msg) {
        System.out.printf("t=%.1fs %s%n", (System.currentTimeMillis() - START) / 1000.0, msg);
    }

    public static void main(String[] args) throws Exception {
        ScheduledExecutorService pool = Executors.newScheduledThreadPool(1);

        // 1. an exception silently cancels all future runs
        int[] n = {0};
        ScheduledFuture<?> f = pool.scheduleAtFixedRate(() -> {
            n[0]++;
            log("tick " + n[0]);
            if (n[0] == 3) throw new IllegalStateException("boom");
        }, 0, 500, TimeUnit.MILLISECONDS);
        Thread.sleep(2500);
        log("isDone=" + f.isDone() + ", ticks=" + n[0] + "  (no more runs, no stack trace printed)");
        try { f.get(); } catch (ExecutionException e) { log("get() -> " + e.getCause()); }

        // 2. cancel() stops a periodic task
        ScheduledFuture<?> g = pool.scheduleWithFixedDelay(() -> log("heartbeat"), 0, 400, TimeUnit.MILLISECONDS);
        Thread.sleep(900);
        g.cancel(false);
        log("heartbeat cancelled=" + g.isCancelled());

        // 3. shutdown(): pending periodic tasks are dropped, pending one-shot delayed tasks still run
        pool.scheduleAtFixedRate(() -> log("periodic (should never run)"), 1, 1, TimeUnit.SECONDS);
        pool.schedule(() -> log("one-shot delayed task still ran after shutdown"), 1, TimeUnit.SECONDS);
        pool.shutdown();
        pool.awaitTermination(3, TimeUnit.SECONDS);
        log("terminated=" + pool.isTerminated());
    }
}
```

Output:

```
t=0.0s tick 1
t=0.5s tick 2
t=1.0s tick 3
t=2.5s isDone=true, ticks=3  (no more runs, no stack trace printed)
t=2.5s get() -> java.lang.IllegalStateException: boom
t=2.5s heartbeat
t=2.9s heartbeat
t=3.3s heartbeat
t=3.4s heartbeat cancelled=true
t=4.4s one-shot delayed task still ran after shutdown
t=4.4s terminated=true
```

1. **An exception kills the schedule silently.** The task is not rescheduled, nothing is logged, and the thread stays alive. Always wrap the body in try/catch:
   ```java
   pool.scheduleAtFixedRate(() -> {
       try { refreshCache(); }
       catch (Exception e) { log.error("refresh failed", e); }   // the schedule survives
   }, 0, 1, TimeUnit.MINUTES);
   ```
2. **`get()` on a periodic future never returns normally.** It blocks until the task is cancelled (`CancellationException`) or fails (`ExecutionException`).
3. **Stop a periodic task** with `future.cancel(false)`. `cancel(true)` would also interrupt a run that is in progress. A cancelled task stays in the queue until its time comes, unless you call `setRemoveOnCancelPolicy(true)`.
4. **What `shutdown()` does to scheduled work by default:**
   * delayed **one-shot** tasks still run (`getExecuteExistingDelayedTasksAfterShutdownPolicy() == true`)
   * **periodic** tasks are cancelled (`getContinueExistingPeriodicTasksAfterShutdownPolicy() == false`)
   * you can change both with setters on `ScheduledThreadPoolExecutor`.
5. **One thread + a slow task delays everything.** With `newSingleThreadScheduledExecutor()`, a 10s job pushes back every other task that was due during those 10s. Size the pool, or use separate schedulers.
6. **The period is measured with `System.nanoTime()`,** not the wall clock, so changing the system time or daylight saving doesn't affect it. For "every day at 02:00", work out the initial delay yourself, or use a cron-style scheduler (Spring `@Scheduled(cron=...)`, Quartz).

### Spring equivalents

```java
@Scheduled(fixedRate = 3000)       // = scheduleAtFixedRate   (start → start)
@Scheduled(fixedDelay = 3000)      // = scheduleWithFixedDelay (end → start)
@Scheduled(cron = "0 0 2 * * *")   // every day at 02:00
```

Spring's default scheduler has **one thread** (`spring.task.scheduling.pool.size=1`), so pitfall 5 applies.

---

## 5. Interview questions

**Q1. `shutdown()` vs `shutdownNow()`?**
`shutdown()` rejects new tasks but finishes the running and queued ones, and returns immediately. `shutdownNow()` interrupts running tasks, removes the queued ones and returns them as a `List<Runnable>`.

**Q2. Does `shutdown()` wait for tasks to finish?**
No. It only starts the shutdown. Use `awaitTermination(timeout)` to block until the pool terminates or the timeout passes.

**Q3. What does `awaitTermination` return, and when?**
It returns `true` as soon as the pool is terminated (it does not wait out the full timeout), and `false` if the timeout passes first. Calling it without `shutdown()` first only makes sense with a timeout, because the pool never terminates by itself.

**Q4. Does `shutdownNow()` guarantee that tasks stop?**
No. It only interrupts them. A task that ignores interrupts (no blocking calls and no `isInterrupted()` checks) keeps running.

**Q5. What happens if you submit after `shutdown()`?**
The rejection handler runs, and the default `AbortPolicy` throws `RejectedExecutionException`.

**Q6. Why does my program not exit after `main` ends?**
The pool's worker threads are non-daemon threads. Call `shutdown()`, use try-with-resources (Java 19+), or use a `ThreadFactory` that creates daemon threads.

**Q7. `isShutdown()` vs `isTerminated()`?**
`isShutdown()` is true as soon as `shutdown()`/`shutdownNow()` has been called. `isTerminated()` is true only after all tasks have finished and the threads have exited.

**Q8. `scheduleAtFixedRate` vs `scheduleWithFixedDelay`?**
Fixed rate measures start → start (next = planned start + period). Fixed delay measures end → start (next = actual end + delay). See the dry runs in section 3.

**Q9. With fixed rate, what happens if a run takes longer than the period? Can runs overlap?**
They never overlap. The next run starts immediately after the late one ends. The task is put back in the queue only after its run completes, so even a pool of 100 threads won't run it twice at once.

**Q10. What is the catch-up behaviour of fixed rate?**
The planned times never change, so after a long stall every overdue run fires back to back (8.1, 8.3, 8.5 in section 3.3). Fixed delay never piles up runs like this.

**Q11. What happens if a periodic task throws an exception?**
All future runs are cancelled silently. `isDone()` becomes true and `get()` throws an `ExecutionException` with the cause. Wrap the body in try/catch.

**Q12. How do you stop one periodic task without stopping the pool?**
Keep the `ScheduledFuture` and call `cancel(false)`.

**Q13. What happens to scheduled tasks on `shutdown()`?**
By default, delayed one-shot tasks still run and periodic tasks are dropped. Both are configurable with `setExecuteExistingDelayedTasksAfterShutdownPolicy` and `setContinueExistingPeriodicTasksAfterShutdownPolicy`.

**Q14. Why does `maximumPoolSize` not matter for `ScheduledThreadPoolExecutor`?**
Its `DelayedWorkQueue` is unbounded. A pool only grows past core size when the queue is full, and this queue never is.

**Q15. Why use `ScheduledExecutorService` instead of `Timer`?**
`Timer` has a single thread, an uncaught exception kills it for every task, and it depends on wall-clock time. `ScheduledThreadPoolExecutor` has multiple threads, a failure only affects that one task, and it uses `nanoTime`.

**Q16. How would you run a job every day at 2 AM?**
Calculate `initialDelay` as the time until the next 02:00 and use a 24h period with fixed **rate**. Better still, use a cron scheduler (Spring `@Scheduled(cron)`, Quartz), which handles DST and missed runs.

### Predict the output

1. `scheduleAtFixedRate(task, 0, 1, SECONDS)` where the task takes 2.5s. When do runs 1–3 start?
   → **0, 2.5, 5.0**: back to back, with no overlap.
2. The same task with `scheduleWithFixedDelay(task, 0, 1, SECONDS)`?
   → **0, 3.5, 7.0**: 2.5s of work + 1s of rest each time.
3. Fixed rate, period 1s. Run 1 takes 4.2s and the rest take ~0s. When do runs 2–6 start?
   → **4.2, 4.2, 4.2, 4.2, 5.0** (runs 2–5 were due at 1, 2, 3, 4, so they all fire at once; run 6 is on time at 5).
4. `pool.schedule(r, 5, SECONDS); pool.shutdown();`. Does `r` run?
   → **Yes, at 5s.** Delayed one-shot tasks survive `shutdown()` by default.
5. `pool.scheduleAtFixedRate(r, 5, 5, SECONDS); pool.shutdown();`. Does `r` run?
   → **No.** Periodic tasks are cancelled on shutdown by default.
