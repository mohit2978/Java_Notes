
## 1. Implement Producer-Consumer Problem

### 1.1 Problem Statement
Two threads — a **Producer** and a **Consumer** — share a common, fixed-size queue buffer:
1. The **Producer** generates items (`1..6`) and inserts them into the shared buffer.
2. The **Consumer** removes and processes items from the shared buffer.
3. **Constraint:** The producer must `wait()` when the buffer is full (`size == 3`), and the consumer must `wait()` when the buffer is empty (`isEmpty()`).

### 1.2 Implementation

```java
import java.util.LinkedList;
import java.util.Queue;

class SharedResource {

    private final Queue<Integer> sharedBuffer;
    private final int bufferSize;

    public SharedResource(int bufferSize) {
        sharedBuffer = new LinkedList<>();
        this.bufferSize = bufferSize;
    }

    public synchronized void produce(int item)
            throws InterruptedException {

        // 1. If the buffer is full, release lock and wait for consumer.
        while (sharedBuffer.size() == bufferSize) {
            System.out.println(
                    "Buffer is full, Producer is waiting for consumer"
            );

            wait();
        }

        // 2. Add item to queue once space is guaranteed.
        sharedBuffer.add(item);

        System.out.println("Produced: " + item);

        // 3. Notify consumer that data is now available.
        notify();
    }

    public synchronized int consume()
            throws InterruptedException {

        // 1. If the buffer is empty, release lock and wait for producer.
        while (sharedBuffer.isEmpty()) {
            System.out.println(
                    "Buffer is empty, Consumer is waiting for producer"
            );

            wait();
        }

        // 2. Remove front item once queue is non-empty.
        int item = sharedBuffer.poll();

        System.out.println("Consumed: " + item);

        // 3. Notify producer that buffer space is now free.
        notify();

        return item;
    }
}

public class ProducerConsumerLearning {

    public static void main(String[] args) {

        SharedResource sharedBuffer = new SharedResource(3);

        Thread producerThread = new Thread(() -> {
            try {
                for (int i = 1; i <= 6; i++) {
                    sharedBuffer.produce(i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                System.out.println("Producer thread interrupted");
            }
        }, "Producer-Thread");

        Thread consumerThread = new Thread(() -> {
            try {
                for (int i = 1; i <= 6; i++) {
                    sharedBuffer.consume();
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                System.out.println("Consumer thread interrupted");
            }
        }, "Consumer-Thread");

        producerThread.start();
        consumerThread.start();
    }
}
```

---

## 2. Three Animated Dry Runs — What Is Locked & Why Outputs Differ

Both `produce()` and `consume()` are `synchronized` instance methods, so **the `SharedResource` instance (`this`) is what gets locked**. Only **one thread** can hold that monitor lock at a time. Calling `wait()` moves the thread into the Wait Set and **releases the `SharedResource` lock** so the other thread can enter.

Because the OS scheduler determines **which thread acquires the monitor lock** at startup and after each exit/notification, identical source code produces different valid execution sequences.

### 2.1 Dry Run 1: Producer Runs First in Batches of 3 (Queue Fills, Then Empties)
1. Producer acquires the `SharedResource` lock first and produces `1, 2, 3`.
2. On `produce(4)`, `sharedBuffer.size() == 3` is true, so Producer prints `"Buffer is full, Producer is waiting for consumer"`, calls `wait()`, and releases the lock.
3. Consumer acquires the lock, consumes `1, 2, 3`, hits `sharedBuffer.isEmpty()`, prints `"Buffer is empty, Consumer is waiting for producer"`, calls `wait()`, and hands the lock back.
4. Producer produces `4, 5, 6`, after which Consumer consumes `4, 5, 6`.

![Dry Run 1 Animated: Batch 3-by-3](diagrams/dry_run_1_batch_3_3_animated.svg)

### 2.2 Dry Run 2: Consumer Wins the Lock First at Startup
1. Consumer acquires the `SharedResource` lock before Producer inserts `1`, sees an empty queue (`0/3`), prints `"Buffer is empty, Consumer is waiting for producer"`, and calls `wait()`.
2. Producer takes the freed lock, produces `1, 2, 3`, hits full capacity, and waits — then Consumer wakes, consumes `1, 2, 3`, waits on empty again, and repeats for `4, 5, 6`.

![Dry Run 2 Animated: Consumer Wins Lock First](diagrams/dry_run_2_consumer_first_animated.svg)

### 2.3 Dry Run 3: Interleaved Lock Racing (Neither Full Nor Empty Wait Triggers)
1. After `produce(1)` exits its `synchronized` method, Producer releases the `SharedResource` lock before starting `produce(2)`.
2. When Consumer wins the lock right after an item is added, it drains items while the queue stays at size `0`, `1`, or `2` — so neither `wait()` condition ever triggers.

![Dry Run 3 Animated: Interleaved Lock Race](diagrams/dry_run_3_interleaved_race_animated.svg)

### 2.4 `wait()` / `notify()` Monitor Handoff Summary

![Producer-Consumer wait()/notify() handoff](diagrams/wait-notify-handoff.svg)

---

## 3. How the Program Works & Why `synchronized` Is Needed

### 3.1 Fixed-Capacity Queue Behavior
1. The shared buffer has `capacity = 3` (at most three integers stored at once).
2. Producer inserts `1` through `6` at the rear (`add()`); Consumer removes `6` items from the front (`poll()`).

![Buffer queue with capacity 3](diagrams/buffer-queue.svg)

### 3.2 `synchronized` Monitor Lock Guarantee
1. Because Producer and Consumer mutate the **same** queue instance, unsynchronized access causes race conditions and corrupted structure state.
2. Declaring `produce()` and `consume()` as `synchronized` enforces mutual exclusion via the **monitor lock on `SharedResource` (`this`)**.

![Synchronized monitor lock flow between producer and consumer](diagrams/synchronized-lock-flow.svg)

### 3.3 When Producer Waits
1. After producing `1`, `2`, and `3`, queue size equals `bufferSize` (`3`).
2. `while (sharedBuffer.size() == bufferSize)` evaluates to `true`.
3. Producer prints `"Buffer is full, Producer is waiting for consumer"` and calls `wait()`, entering the **WAITING** state and **releasing the `SharedResource` lock** so Consumer can run.

### 3.4 When Consumer Waits
1. After consuming all available elements, `sharedBuffer.isEmpty()` evaluates to `true`.
2. Consumer prints `"Buffer is empty, Consumer is waiting for producer"` and calls `wait()`, entering the **WAITING** state and **releasing the `SharedResource` lock** so Producer can run.

### 3.5 High-Level Execution Flow (Animated Dry Run)

![Producer-consumer animated high-level execution flow](diagrams/execution-flow.svg)

### 3.6 Critical Monitor Rule

> `wait()` and `notify()` must be called while holding the **same object's monitor lock** (inside a `synchronized` block or method). Otherwise, Java throws `java.lang.IllegalMonitorStateException`.

---

## 4. Why `while` Instead of `if`?

When a waiting thread wakes up, **`if` does NOT re-evaluate the guard condition**. Waking up does **not** guarantee the buffer state is still valid—another thread may mutate the queue before the awakened thread re-acquires the lock.

### 4.1 With `if` (Buggy)
```java
public synchronized int consume() throws InterruptedException {
    if (sharedBuffer.isEmpty()) { // Checked ONLY ONCE before wait()
        wait();
    }
    int item = sharedBuffer.poll(); // Executes immediately after wakeup!
    return item;
}
```
1. After `wait()` returns, execution resumes directly at `sharedBuffer.poll()` without re-testing emptiness.
2. If two consumers `C1` and `C2` were waiting on `Buffer = [10]` and `notifyAll()` wakes both, `C1` consumes `10` first (`Buffer = []`), leaving `C2` to poll `null` (or throw `NoSuchElementException`).

### 4.2 With `while` (Correct)
```java
while (sharedBuffer.isEmpty()) {
    wait();
}
int item = sharedBuffer.poll();
return item;
```
1. After `wait()` returns inside `while`, control loops back to re-test `sharedBuffer.isEmpty()`.
2. If another thread emptied the buffer first, the current thread enters `wait()` again safely.

![if vs while execution comparison](diagrams/if-vs-while-comparison.svg)

![while loop jumps back to re-check condition](diagrams/while-loop-jump-back.svg)

> **Interview Rule:** Always guard `wait()` inside `while (condition)`, never `if (condition)`.

---

## 5. Exception Handling & Thread Interruption (`InterruptedException`)

The `try-catch` block is required because blocking methods (`wait()`, `sleep()`, `join()`) throw the **checked exception** `InterruptedException`.

1. `produce()` and `consume()` propagate `throws InterruptedException`.
2. Inside a `Runnable` lambda, `public void run()` **cannot** declare checked exceptions, so `try-catch (InterruptedException e)` is mandatory there.
3. Always catch `InterruptedException` explicitly rather than catching broad `Exception`.

### 5.1 Interruption Example & Animated Dry Run

```java
public class Demo {
    public static void main(String[] args) {
        Thread t = new Thread(() -> {
            try {
                System.out.println("Sleeping...");
                Thread.sleep(10000);
                System.out.println("Completed"); // Skipped when interrupted
            } catch (InterruptedException e) {
                System.out.println("Thread Interrupted");
            }
        });
        t.start();
        t.interrupt(); // Wakes sleeping/waiting thread immediately
    }
}
```

![Animated Dry Run of Thread Interruption](diagrams/interrupt_dry_run_animated.svg)

![Interrupting a thread in the waiting state](diagrams/interrupt-waiting-state.svg)

### 5.2 Why Restore the Interrupt Flag?
When Java throws `InterruptedException`, it **clears** the thread's interrupt status flag (`false`). Restoring it via `Thread.currentThread().interrupt();` ensures higher-level frameworks and callers can still detect the interruption and exit gracefully.

---

## 6. Producer-Consumer Variant: Alternating Odd & Even Printer

### 6.1 Implementation
Two threads (`T1` for odd integers, `T2` for even integers) share `i` and `oddTurn`, coordinating exclusively via `wait()` and `notify()` on a shared `SharedResource` monitor to print `1` through `10` in strict alternating order:

```java
class SharedResource {
    private int i = 1;
    private boolean oddTurn = true;

    public synchronized void printOdd() throws InterruptedException {
        while (!oddTurn) {
            wait();
        }

        System.out.println(i + " printed by " +
                           Thread.currentThread().getName());

        i++;
        oddTurn = false;
        notify();
    }

    public synchronized void printEven() throws InterruptedException {
        while (oddTurn) {
            wait();
        }

        System.out.println(i + " printed by " +
                           Thread.currentThread().getName());

        i++;
        oddTurn = true;
        notify();
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        SharedResource resource = new SharedResource();

        Thread t1 = new Thread(() -> {
            for (int count = 0; count < 5; count++) {
                try {
                    resource.printOdd();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }
            }
        }, "T1");

        Thread t2 = new Thread(() -> {
            for (int count = 0; count < 5; count++) {
                try {
                    resource.printEven();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }
            }
        }, "T2");

        t1.start();
        t2.start();

        t1.join();
        t2.join();
    }
}
```

### 6.2 Animated Dry Run (`T1` & `T2` Alternating Steps 1–10)
1. Even if `T2` acquires the lock before `T1` at startup, `oddTurn` begins as `true`, so `while (oddTurn)` sends `T2` into `wait()` and releases the monitor lock.
2. `T1` acquires the lock, prints `1`, increments `i` to `2`, sets `oddTurn = false`, and calls `notify()` to wake `T2`.
3. Each thread repeats `5` iterations (`count = 0..4`), producing `1` through `10` deterministically, while `t1.join()` and `t2.join()` ensure `main` waits until both finish.

![Animated Dry Run: Alternating Odd and Even Printer](diagrams/odd_even_dry_run_animated.svg)

---

## 7. Deprecated Thread Controls, Thread Priority & `join()`

### 7.1 Why `stop()`, `suspend()`, and `resume()` Are Deprecated
1. **`stop()`:** Terminates a thread abruptly without releasing locks or leaving shared objects consistent.
2. **`suspend()` / `resume()`:** Freezes a thread **while keeping its held monitor locks**, easily causing deadlock if the thread calling `resume()` needs one of those locks.
3. **`wait()` / `notify()`:** The safe standard replacement because `wait()` **releases all monitor locks** before suspending.

### 7.2 Thread Priority
1. Ranges from **`1` (lowest)** to **`10` (highest)** via `setPriority(int priority)`.
2. Child threads inherit the creator thread's priority by default.
3. Priority is strictly a **scheduler hint**—execution order is never guaranteed.

### 7.3 `join()`
Calling `t.join()` pauses the current thread until target thread `t` finishes execution.

---

## 8. User Threads vs Daemon Threads

### 8.1 Comparison Summary
Java classifies every thread as either a **User thread** or a **Daemon thread**, which governs **when the JVM terminates**:

![User Thread vs Daemon Thread Comparison](diagrams/user-vs-daemon-table.svg)

### 8.2 User Thread Program & Animated Dry Run
A user thread performs core application work (`main` thread, request workers, file/database I/O). Even when `main()` exits early, the **JVM stays alive** until active user threads drop to `0`.

```java
public class UserThreadExample {
    public static void main(String[] args) {
        Thread t = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println(i);
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {}
            }
        });
        t.start();
        System.out.println("Main finished");
    }
}
```

![Animated Dry Run: UserThreadExample](diagrams/user_thread_dry_run_animated.svg)

![User thread timeline: JVM waits for the worker to finish](diagrams/user-thread-timeline.svg)

### 8.3 Daemon Thread Program & Animated Dry Run
A daemon thread is a background service (GC, JIT, background log/cache sweeper). Call `t.setDaemon(true)` **before** `t.start()`. Once every user thread finishes (`main` exits after 5s), the JVM exits immediately and terminates active daemon threads even if inside `while (true)`.

```java
public class DaemonExample {
    public static void main(String[] args) throws Exception {
        Thread daemon = new Thread(() -> {
            int i = 1;
            while (true) {
                System.out.println("Daemon: " + i++);
                try { Thread.sleep(1000); }
                catch (InterruptedException e) {}
            }
        });
        daemon.setDaemon(true); // Must be set before start()
        daemon.start();
        Thread.sleep(5000);
        System.out.println("Main finished");
    }
}
```

![Animated Dry Run: DaemonExample](diagrams/daemon_thread_dry_run_animated.svg)

![Daemon thread timeline and internal JVM shutdown check](diagrams/daemon-thread-timeline.svg)

### 8.4 Daemon Rules & Edge Cases
1. **Cannot set daemon status after `start()`:** Calling `t.setDaemon(true)` on a started thread throws `java.lang.IllegalThreadStateException`.
2. **Thread inheritance:** Threads spawned inside a daemon thread automatically inherit daemon status unless explicitly changed before `start()`.

---

## 9. Interview Questions

1. **What happens if only daemon threads remain?**
   The JVM shuts down immediately and terminates all remaining daemon threads abruptly.
2. **Is the `main` thread a daemon thread?**
   No. The `main` thread is always a **user thread**.
3. **Can a daemon thread keep the JVM alive?**
   No. Only active non-daemon (user) threads keep the JVM running.
4. **Why is the Garbage Collector a daemon thread?**
   GC supports application threads in the background; once all user work completes, GC must never block JVM exit.
5. **When should you use vs avoid daemon threads?**
   Use daemon threads for **background housekeeping** (cache cleanup, metrics, heartbeats). Avoid them for critical tasks that **must complete** (saving user transactions, database writes), because they can be stopped mid-execution on shutdown.
