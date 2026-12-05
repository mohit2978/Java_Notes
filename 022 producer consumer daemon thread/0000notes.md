# Producer-Consumer Problem & Daemon Threads

## 1. Implement Producer-Consumer Problem

**Question:**
Two threads — a **Producer** and a **Consumer** — share a common, fixed-size buffer as a queue.
- The producer generates data and puts it into the buffer.
- The consumer removes and processes data from the buffer.
- **Constraint:** The producer must wait if the buffer is full, and the consumer must wait if the buffer is empty.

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

        // If the buffer is full, the producer must wait.
        while (sharedBuffer.size() == bufferSize) {
            System.out.println(
                    "Buffer is full, Producer is waiting for consumer"
            );

            wait();
        }

        sharedBuffer.add(item);

        System.out.println("Produced: " + item);

        // Notify the consumer because data is now available.
        notify();
    }

    public synchronized int consume()
            throws InterruptedException {

        // If the buffer is empty, the consumer must wait.
        while (sharedBuffer.isEmpty()) {
            System.out.println(
                    "Buffer is empty, Consumer is waiting for producer"
            );

            wait();
        }

        int item = sharedBuffer.poll();

        System.out.println("Consumed: " + item);

        // Notify the producer because space is now available.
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

## 2. Three Dry Runs — What Is Locked & Why Outputs Differ

Both `produce()` and `consume()` are `synchronized` instance methods, so **the `SharedResource` object (`this`) is what gets locked**. Only **one thread** can hold that monitor lock at a time. When a thread calls `wait()`, it moves into the Wait Set and **releases the `SharedResource` lock** so the other thread can acquire it.

Because the OS thread scheduler decides **which thread wins the monitor lock** at startup and after every `notify()`, running the exact same code can produce **different valid outputs**.

### Dry Run 1: Producer Runs First in Batches of 3 (Queue Fills, Then Empties)

![Dry Run 1 Animated: Batch 3-by-3](diagrams/dry_run_1_batch_3_3_animated.svg)

```text
Produced: 1
Produced: 2
Produced: 3
Buffer is full, Producer is waiting for consumer
Consumed: 1
Consumed: 2
Consumed: 3
Buffer is empty, Consumer is waiting for producer
Produced: 4
Produced: 5
Produced: 6
Consumed: 4
Consumed: 5
Consumed: 6
```

### Dry Run 2: Consumer Wins the Lock First at Startup

![Dry Run 2 Animated: Consumer Wins Lock First](diagrams/dry_run_2_consumer_first_animated.svg)

- If `Consumer-Thread` acquires the `SharedResource` lock before `Producer-Thread` produces item `1`, the queue is empty (`0/3`), so Consumer prints `"Buffer is empty, Consumer is waiting for producer"` and calls `wait()`.
- Producer then acquires the lock, produces `1, 2, 3`, hits `Buffer is full`, and waits — after which Consumer wakes up and consumes `1, 2, 3`, waits again, and repeats for `4, 5, 6`.

```text
Buffer is empty, Consumer is waiting for producer
Produced: 1
Produced: 2
Produced: 3
Buffer is full, Producer is waiting for consumer
Consumed: 1
Consumed: 2
Consumed: 3
Buffer is empty, Consumer is waiting for producer
Produced: 4
Produced: 5
Produced: 6
Consumed: 4
Consumed: 5
Consumed: 6
```

### Dry Run 3: Interleaved Lock Racing (Neither Full Nor Empty Wait Triggers)

![Dry Run 3 Animated: Interleaved Lock Race](diagrams/dry_run_3_interleaved_race_animated.svg)

- Every time `Producer` finishes `produce(1)` and exits the `synchronized` method, it releases the `SharedResource` lock.
- If `Consumer` wins the lock race right after `1` is added, it immediately consumes `1`. Here, the queue stays at size `0`, `1`, or `2` and **never reaches `3` or waits on empty**, so `wait()` is never called at all:

```text
Produced: 1
Consumed: 1
Produced: 2
Produced: 3
Consumed: 2
Produced: 4
Consumed: 3
Consumed: 4
Produced: 5
Produced: 6
Consumed: 5
Consumed: 6
```

### `wait()` / `notify()` Handoff Summary

![Producer-Consumer wait()/notify() handoff](diagrams/wait-notify-handoff.svg)

---

## 3. How the Program Works & Why `synchronized` Is Needed

- The shared buffer has `capacity = 3` (holds at most three items at any moment).
- Producer produces numbers `1` to `6` and inserts them at the rear of the queue; Consumer polls `6` times from the front.

![Buffer queue with capacity 3](diagrams/buffer-queue.svg)

- Because Producer and Consumer mutate the **same** queue instance, unsynchronized concurrent access causes race conditions and corrupted state.
- `synchronized` ensures only one thread enters a critical section at a time by acquiring the **monitor lock of the `SharedResource` object**.

![Synchronized monitor lock flow between producer and consumer](diagrams/synchronized-lock-flow.svg)

### When Producer Waits
1. After producing `1`, `2`, and `3`, queue size equals `bufferSize` (`3`).
2. `while (sharedBuffer.size() == bufferSize)` becomes `true`.
3. Producer prints `"Buffer is full, Producer is waiting for consumer"` and calls `wait()`, which puts it into the **WAITING** state and **releases the `SharedResource` lock** so Consumer can run.

### When Consumer Waits
1. After consuming all available items, `sharedBuffer.isEmpty()` becomes `true`.
2. Consumer prints `"Buffer is empty, Consumer is waiting for producer"` and calls `wait()`, entering the **WAITING** state and **releasing the `SharedResource` lock** so Producer can run.

### High-Level Execution Flow

![Producer-consumer high-level execution flow](diagrams/execution-flow.svg)

### Critical Monitor Rule

> `wait()` and `notify()` must be called while holding the **same object's monitor lock** (inside a `synchronized` block or method). Otherwise, Java throws `java.lang.IllegalMonitorStateException`.

---

## 4. Why `while` Instead of `if`?

After a waiting thread wakes up, **`if` does NOT re-evaluate its condition**. Waking up does **not** guarantee the buffer is still ready — another thread could have changed the buffer before the awakened thread re-acquired the lock.

### With `if` (Buggy)
```java
public synchronized int consume() throws InterruptedException {
    if (sharedBuffer.isEmpty()) { // checked ONLY ONCE
        wait();
    }
    int item = sharedBuffer.poll(); // executes immediately after wait() returns!
    return item;
}
```
- When `wait()` returns, execution resumes at the **next line** (`sharedBuffer.poll()`), never re-checking whether the buffer is empty.
- If two consumers `C1` and `C2` were waiting on `Buffer = [10]` and `notifyAll()` wakes both, `C1` consumes `10` first (`Buffer = []`). When `C2` resumes, `poll()` returns `null` (or `remove()` throws `NoSuchElementException`).

### With `while` (Correct)
```java
while (sharedBuffer.isEmpty()) {
    wait();
}
int item = sharedBuffer.poll();
return item;
```
- When `wait()` returns inside a `while` loop, reaching the closing `}` jumps back to re-test `sharedBuffer.isEmpty()`. If `C1` already emptied the buffer, `C2` enters `wait()` again safely.

![if vs while execution comparison](diagrams/if-vs-while-comparison.svg)

![while loop jumps back to re-check condition](diagrams/while-loop-jump-back.svg)

> **Interview rule:** Always wrap `wait()` inside `while (condition)`, never `if (condition)`.

---

## 5. Exception Handling & Thread Interruption (`InterruptedException`)

The `try-catch` block is required because `wait()` and `sleep()` throw the **checked exception** `InterruptedException`.

- `produce()` and `consume()` declare `throws InterruptedException`, so callers must either handle it with `try-catch` or declare it further.
- Inside a `Runnable` lambda, `public void run()` **cannot** declare checked exceptions (`throws InterruptedException` is illegal), so `try-catch` is mandatory inside the lambda.
- **Avoid `catch (Exception e)`:** Always catch the specific `InterruptedException` rather than swallowing unrelated exceptions.

### How Interruption Wakes a Waiting Thread

![Interrupting a thread in the waiting state](diagrams/interrupt-waiting-state.svg)

```java
public class Demo {
    public static void main(String[] args) {
        Thread t = new Thread(() -> {
            try {
                System.out.println("Sleeping...");
                Thread.sleep(10000);
                System.out.println("Completed");
            } catch (InterruptedException e) {
                System.out.println("Thread Interrupted");
            }
        });
        t.start();
        t.interrupt(); // wakes sleeping/waiting thread immediately
    }
}
```

Output:
```text
Sleeping...
Thread Interrupted
```

### Why Restore the Interrupt Flag?
When `InterruptedException` is thrown, Java **clears** the thread's interrupt flag. Restoring it via `Thread.currentThread().interrupt();` preserves the signal so upper layers can detect the interruption and shut down cleanly.

---

## 6. Producer-Consumer Variant: Alternating Odd & Even Printer

Two threads (`T1` for odd numbers, `T2` for even numbers) coordinate using `oddTurn`, `wait()`, and `notify()` to print `1` through `10` in strict order:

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

Output:
```text
1 printed by T1
2 printed by T2
3 printed by T1
4 printed by T2
5 printed by T1
6 printed by T2
7 printed by T1
8 printed by T2
9 printed by T1
10 printed by T2
```

---

## 7. Deprecated Thread Controls, Thread Priority & `join()`

### Why `stop()`, `suspend()`, and `resume()` Are Deprecated
- **`stop()`:** Terminates the thread abruptly without releasing locks or cleaning up resources.
- **`suspend()` / `resume()`:** Suspends a thread temporarily **without releasing any held locks**, which easily causes **deadlock** if another thread needs that lock to call `resume()`.
- Use `wait()` / `notify()` instead: `wait()` **releases all locks** on the monitor before sleeping.

### Thread Priority
- Integer range from **`1` (lowest)** to **`10` (highest)**, set via `setPriority(int priority)`.
- New threads inherit the priority of their parent thread.
- Priority is **only a hint** to the OS thread scheduler — execution order is **never guaranteed**. Never rely on thread priority for correctness.

### `join()`
- Calling `t.join()` blocks the current thread until thread `t` finishes execution — useful for coordinating completion before proceeding.

---

## 8. User Threads vs Daemon Threads

Java has two kinds of threads, differing in **when the JVM decides to shut down**:

![User Thread vs Daemon Thread Comparison](diagrams/user-vs-daemon-table.svg)

### 1. User Thread
Performs core application work (`main` thread, request handlers, DB operations, file downloads). Even if `main()` ends, the **JVM waits** until every user thread completes.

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

Output:
```text
Main finished
1
2
3
4
5
```

![User thread timeline: JVM waits for the worker to finish](diagrams/user-thread-timeline.svg)

### 2. Daemon Thread
A background helper thread (Garbage Collector, JIT compiler, background log flusher, cache cleanup). Create one by calling `t.setDaemon(true)` **before** `t.start()`.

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
        daemon.setDaemon(true); // must be called before start()
        daemon.start();
        Thread.sleep(5000);
        System.out.println("Main finished");
    }
}
```

Output:
```text
Daemon: 1
Daemon: 2
Daemon: 3
Daemon: 4
Daemon: 5
Main finished
```

- Immediately after `"Main finished"`, **no user threads remain**, so the JVM shuts down and terminates all daemon threads even though the `while (true)` loop has not ended.

![Daemon thread timeline and internal JVM shutdown check](diagrams/daemon-thread-timeline.svg)

### Daemon Rules & Edge Cases
- **Cannot change daemon status after `start()`:** Calling `t.setDaemon(true)` after `t.start()` throws `java.lang.IllegalThreadStateException`.
- **Child inheritance:** A thread created by a daemon thread automatically inherits daemon status unless changed before `start()`.

---

## 9. Interview Questions

- **Q1. What happens if only daemon threads remain?**
  The JVM exits immediately and terminates all running daemon threads abruptly.
- **Q2. Is the `main` thread a daemon thread?**
  No. The `main` thread is a **user thread**.
- **Q3. Can a daemon thread prevent JVM shutdown?**
  No. Daemon threads never keep the JVM alive.
- **Q4. Why is the Garbage Collector a daemon thread?**
  Because GC is a background housekeeping service; once all user work finishes, it should not block JVM exit.
- **Q5. When should you use vs avoid daemon threads?**
  Use them for **background services** (cache cleanup, periodic monitoring, metrics, heartbeats). Avoid them for critical tasks that **must complete** (saving user data, processing payments), since they can be killed abruptly on exit.
