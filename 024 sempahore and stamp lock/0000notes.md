# `StampedLock`, `Semaphore` & `Condition` in Java

## 1. `StampedLock`: Shared & Exclusive Modes (`readLock()` / `writeLock()`)

### 1.1 Why `StampedLock` Is Needed When `ReentrantLock` & `ReadWriteLock` Already Exist

1. **Why `ReentrantLock` is not enough:** `ReentrantLock` is a strict mutex (`1` thread at a time). On read-heavy workloads (e.g., thousands of reads per second and rare writes), all reader threads serialize unnecessarily behind one another.
2. **Why `ReadWriteLock` (`ReentrantReadWriteLock`) is not always enough:**
   * Even `ReadWriteLock.readLock()` acquires a **real pessimistic shared lock** on every single read (mutating internal reader-count atomic state and per-thread `HoldCounter` bookkeeping).
   * Long-running or continuous shared readers in `ReadWriteLock` block and can **starve waiting writers**.
   * `StampedLock` adds **`tryOptimisticRead()`**, which takes **zero locks** (only reads a `long` version stamp), **never blocks writers**, and only pays locking cost (`readLock()` fallback) in the rare case where `validate(stamp)` catches a concurrent write.
3. **Important Limitation of `StampedLock`:** `StampedLock` is **NOT reentrant** (if a thread holding `writeLock()` calls `writeLock()` again, it deadlocks itself) and **does not support `Condition` (`newCondition()`)**—so keep using `ReentrantLock` or `ReentrantReadWriteLock` when reentrancy or `await()`/`signal()` is required.

### 1.2 Shared `readLock()` & Exclusive `writeLock()` Program

Notice the method names in this snippet: `producer()` actually calls `lock.readLock()` while `consume()` calls `lock.writeLock()`, so execution follows the lock types actually acquired rather than the method names:

```java
import java.util.concurrent.locks.StampedLock;

public class SharedResource {
    boolean isAvailable = false;
    StampedLock lock = new StampedLock();

    public void producer() {
        long stamp = lock.readLock();
        try {
            System.out.println("Read Lock acquired by: " + Thread.currentThread().getName());
            isAvailable = true; // Data-race pitfall: mutating state inside a shared read lock!
            Thread.sleep(6000);
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        } finally {
            lock.unlockRead(stamp);
            System.out.println("Read Lock release by: " + Thread.currentThread().getName());
        }
    }

    public void consume() {
        long stamp = lock.writeLock();
        try {
            System.out.println("Write Lock acquired by: " + Thread.currentThread().getName());
            isAvailable = false;
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        } finally {
            lock.unlockWrite(stamp);
            System.out.println("Write Lock release by: " + Thread.currentThread().getName());
        }
    }
}

public class Main {
    public static void main(String[] args) {
        SharedResource resource = new SharedResource();

        Thread th1 = new Thread(() -> resource.producer());
        Thread th2 = new Thread(() -> resource.producer());
        Thread th3 = new Thread(() -> resource.consume());

        th1.start();
        th2.start();
        th3.start();
    }
}
```

### 1.3 Step-by-Step Animated Dry Run

1. `th1` and `th2` enter `producer()` and acquire shared `readLock()` stamps concurrently (`Read Lock acquired` prints in either order), sleeping `6` seconds.
2. `th3` calls `lock.writeLock()` inside `consume()` and **blocks** because exclusive `writeLock()` requires zero active read locks.
3. After ~6 seconds, both `th1` and `th2` execute `unlockRead(stamp)`, allowing `th3` to acquire and release the exclusive write stamp immediately.

![Animated Dry Run: StampedLock readLock vs writeLock](diagrams/01_stamped_lock_read_write_dry_run_animated.svg)

### 1.4 Data-Race Warning Inside `readLock()`

Assigning `isAvailable = true;` while holding only a shared `readLock()` violates its contract: multiple threads hold shared read locks simultaneously assuming read-only access. Here both threads happen to write `true`, masking corruption, whereas writing thread-specific values under `readLock()` causes silent data corruption.

---

## 2. `StampedLock` — Pessimistic `readLock()` vs `tryOptimisticRead()`

### 2.1 Why Optimistic Locking Exists (Database Version Stamp Analogy)

Traditional locks (`synchronized`, `ReentrantLock`, `ReadWriteLock`) are **pessimistic**—threads register ownership up front and force conflicting threads to wait. **Optimistic locking acquires zero locks up front**, lets readers run immediately, and checks a **`stamp` (version number)** afterward via `lock.validate(stamp)`.

![Optimistic Read vs Pessimistic readLock and Animated Version Trace](diagrams/02_optimistic_read_vs_readlock_and_db_trace_animated.svg)

### 2.2 Safe Pattern: Reading Multi-Field Snapshots (`Point`)

```java
import java.util.concurrent.locks.StampedLock;

class Point {
    private double x, y;
    private final StampedLock lock = new StampedLock();

    double distanceFromOrigin() {
        long stamp = lock.tryOptimisticRead();
        double curX = x, curY = y;   // Read into local copies without acquiring any lock

        if (!lock.validate(stamp)) { // Did a write occur during our optimistic read?
            stamp = lock.readLock(); // Fallback to a real pessimistic read lock
            try {
                curX = x;
                curY = y;
            } finally {
                lock.unlockRead(stamp);
            }
        }
        return Math.sqrt(curX * curX + curY * curY);
    }

    void move(double deltaX, double deltaY) {
        long stamp = lock.writeLock();
        try {
            x += deltaX;
            y += deltaY;
        } finally {
            lock.unlockWrite(stamp);
        }
    }
}
```

### 2.3 Why Fall Back to `readLock()` Instead of Looping Optimistically Forever?

1. **Multi-Field Consistency:** No hardware atomic instruction reads both `x` and `y` together—without `validate()`, `distanceFromOrigin()` could mix an old `x` with a new `y`. Falling back to `readLock()` guarantees a coherent multi-field snapshot.
2. **Bounded Progress (No Livelock):** Under brief write spikes, spinning endlessly on `tryOptimisticRead()` can starve readers; falling back to `readLock()` guarantees completion.
3. **Why Writers Are Never Blocked:** Because `tryOptimisticRead()` never increments any reader counter, `writeLock()` never waits on optimistic readers—eliminating writer starvation completely.

### 2.4 Anti-Pattern: Mutating Shared Fields Speculatively Under Optimistic Read

```java
public class SharedResource {
    int a = 10;
    StampedLock lock = new StampedLock();

    public void producer() {
        long stamp = lock.tryOptimisticRead();
        try {
            System.out.println("Taken optimistic lock");
            a = 11; // UNSAFE: mutating shared field without holding a write lock!
            Thread.sleep(6000);
            if (lock.validate(stamp)) {
                System.out.println("updated a value successfully");
            } else {
                System.out.println("rollback of work");
                a = 10; // Rollback write also races unguarded with consumer()!
            }
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        }
    }

    public void consumer() {
        long stamp = lock.writeLock();
        System.out.println("write lock acquired by : " + Thread.currentThread().getName());
        try {
            System.out.println("performing work");
            a = 9;
        } finally {
            lock.unlockWrite(stamp);
            System.out.println("write lock released by : " + Thread.currentThread().getName());
        }
    }
}
```

![Animated: Safe Point Optimistic Read vs Speculative Write Rollback Race](diagrams/03_optimistic_rollback_and_point_animated.svg)

> [!WARNING]
> **Always keep `tryOptimisticRead()` blocks read-only into local variables.** Mutating shared state inside `tryOptimisticRead()` (even with rollback) creates unguarded data races with concurrent writers because `tryOptimisticRead()` holds no lock at all.

### 2.5 High-Throughput Config Cache Example (`StampedLock` Strength)

```java
class ConfigService {
    private final StampedLock sl = new StampedLock();
    private final Map<String, String> config = new HashMap<>();

    public String get(String key) {
        long stamp = sl.tryOptimisticRead();
        String value = config.get(key);
        if (!sl.validate(stamp)) {
            stamp = sl.readLock();
            try {
                value = config.get(key);
            } finally {
                sl.unlockRead(stamp);
            }
        }
        return value;
    }

    public void update(String key, String value) {
        long stamp = sl.writeLock();
        try {
            config.put(key, value);
        } finally {
            sl.unlockWrite(stamp);
        }
    }
}
```

* When reads happen thousands of times per second and updates are rare, **99.9%** of `get()` calls pay zero lock acquisition overhead (`tryOptimisticRead()` + `validate(stamp)`), unlike `ReentrantLock` (serializes all readers) or `ReadWriteLock` (acquires a shared lock per read).

---

## 3. `Semaphore`: Bounded Permit Counting

### 3.1 Why `Semaphore` Is Needed When `ReentrantLock` & `ReadWriteLock` Already Exist

1. **Why `ReentrantLock` is not enough:** `ReentrantLock` is strictly a mutex (`1` owner thread maximum). It cannot allow `K = 2` or `K = 5` threads inside a bounded resource pool at the same time.
2. **Why `ReadWriteLock` is not enough:** `ReadWriteLock` supports either **unlimited concurrent read-only threads** or **1 exclusive writer**—there is no way to allow **`N` concurrent writers / pool consumers** simultaneously.
3. **`Semaphore(int permits)`:** Controls an exact **permit count `N`** (`acquire()` decrements/blocks at `0`; `release()` increments and unblocks a waiter). Moreover, unlike locks, permits carry no single-thread ownership requirement—any thread can `release()` a permit acquired by another thread.

### 3.2 `Semaphore(2)` Program & Animated Dry Run

```java
import java.util.concurrent.Semaphore;

public class SharedResource {
    boolean isAvailable = false;
    Semaphore lock = new Semaphore(2); // Permits = 2 -> max 2 threads inside CS together

    public void producer() {
        try {
            lock.acquire();
            System.out.println("Lock acquired by: " + Thread.currentThread().getName());
            isAvailable = true;
            Thread.sleep(4000);
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        } finally {
            lock.release();
            System.out.println("Lock release by: " + Thread.currentThread().getName());
        }
    }
}

public class Main {
    public static void main(String[] args) {
        SharedResource resource = new SharedResource();

        Thread th1 = new Thread(() -> resource.producer());
        Thread th2 = new Thread(() -> resource.producer());
        Thread th3 = new Thread(() -> resource.producer());
        Thread th4 = new Thread(() -> resource.producer());

        th1.start();
        th2.start();
        th3.start();
        th4.start();
    }
}
```

![Animated Dry Run: Semaphore(2) Controlling Concurrent Access](diagrams/04_semaphore_permits_dry_run_animated.svg)

### 3.3 Real-World Use Case: Bounded Database Connection Pool

```java
class ConnectionPool {
    private final Semaphore semaphore = new Semaphore(5); // Exactly 5 DB connections
    private final List<Connection> pool = Collections.synchronizedList(getConnections());

    public Connection acquire() throws InterruptedException {
        semaphore.acquire();       // Blocks thread #6 while 0 permits remain
        return pool.remove(0);
    }

    public void release(Connection conn) {
        pool.add(conn);
        semaphore.release();       // Returns 1 permit -> wakes one waiting thread
    }
}
```

---

## 4. Intra-Thread Communication (`Condition` on `Lock`)

### 4.1 Why `Condition` Is Needed Alongside `ReentrantLock` & How It Compares

1. With `synchronized`, waiting and waking use the object's intrinsic monitor (`wait()`, `notify()`).
2. With explicit locks (`ReentrantLock`, `ReentrantReadWriteLock.writeLock()`), calling `obj.wait()` throws `IllegalMonitorStateException` because the lock is **not** an object monitor—so Java provides `Condition condition = lock.newCondition();` with `await()` and `signal()` / `signalAll()`.
3. **Key Advantage Over `synchronized`:** One `ReentrantLock` can create **multiple named `Condition` queues** (e.g., `notFull` and `notEmpty`) so producers signal consumers specifically without waking unrelated waiters.
4. **Lock Compatibility Note:** `ReadWriteLock.readLock().newCondition()` throws `UnsupportedOperationException`, and `StampedLock` does not provide `Condition` at all.

### 4.2 `Condition` Producer-Consumer Program & Animated Dry Run

```java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class SharedResource {
    boolean isAvailable = false;
    ReentrantLock lock = new ReentrantLock();
    Condition condition = lock.newCondition(); // Bound to the ReentrantLock instance

    public void producer() {
        try {
            lock.lock();
            System.out.println("Produce Lock acquired by: " + Thread.currentThread().getName());
            if (isAvailable) {
                System.out.println("Produce thread is waiting: " + Thread.currentThread().getName());
                condition.await(); // Releases `lock` and waits until signalled
            }
            isAvailable = true;
            condition.signal();    // Wakes 1 waiting thread; returns immediately
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        } finally {
            lock.unlock();
            System.out.println("Produce Lock release by: " + Thread.currentThread().getName());
        }
    }

    public void consume() {
        try {
            Thread.sleep(1000);
            lock.lock();
            System.out.println("Consume Lock acquired by: " + Thread.currentThread().getName());
            if (!isAvailable) {
                System.out.println("Consumer thread is waiting: " + Thread.currentThread().getName());
                condition.await();
            }
            isAvailable = false;
            condition.signal();
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        } finally {
            lock.unlock();
            System.out.println("Consume Lock release by: " + Thread.currentThread().getName());
        }
    }
}

public class Main {
    public static void main(String[] args) {
        SharedResource resource = new SharedResource();

        Thread th1 = new Thread(() -> {
            for (int i = 0; i < 2; i++) resource.producer();
        });
        Thread th2 = new Thread(() -> {
            for (int i = 0; i < 2; i++) resource.consume();
        });

        th1.start();
        th2.start();
    }
}
```

![Animated Dry Run: Intra-Thread Condition await and signal](diagrams/05_condition_await_signal_dry_run_animated.svg)

---

## 5. Choosing Between `synchronized`, `ReentrantLock`, `ReadWriteLock`, `StampedLock` & `Semaphore`

### 5.1 Complete Comparison & Decision Guide

![Why Every Lock Exists: Complete Comparison and Decision Guide](diagrams/06_locks_comparison_and_decision_tree.svg)

### 5.2 Quick Real-World Fit Summary

1. **Bank Transfer (`ReentrantLock`):** Needs reentrant helper calls (`transfer()` $\to$ `validateBalance()`), plus control missing from `synchronized` (`tryLock()`, timeout, fairness, `lockInterruptibly()`). `StampedLock` cannot be used because it is non-reentrant; `Semaphore` does not enforce reentrant mutex ownership.
   ```java
   class BankAccount {
       private double balance;
       private final ReentrantLock lock = new ReentrantLock();

       public void transfer(double amount) {
           lock.lock();
           try {
               validateBalance(amount); // Re-enters same lock safely
               balance -= amount;
           } finally {
               lock.unlock();
           }
       }

       private void validateBalance(double amount) {
           lock.lock();
           try {
               if (balance < amount) throw new RuntimeException("Insufficient funds");
           } finally {
               lock.unlock();
           }
       }
   }
   ```
2. **DB Connection Pool / Rate Limiter (`Semaphore`):** Bounds concurrency cleanly to `N` concurrent users (neither `synchronized`, `ReentrantLock`, nor `ReadWriteLock` allows `N` simultaneous resource holders/modifiers).
3. **Read-Heavy Cache (`StampedLock` vs `ReadWriteLock`):** Choose **`StampedLock`** when writes are rare and reads are short, retryable snapshots (`tryOptimisticRead()`); choose **`ReentrantReadWriteLock`** when writes are moderately frequent, read logic cannot safely retry, or readers/writers require reentrancy or lock downgrading.
4. **Golden Rule:** Default to `synchronized`; move to `ReentrantLock` for timeouts/fairness/multiple `Condition`s, `ReadWriteLock` for safe shared/reentrant reads, `Semaphore(N)` for permit pools, and `StampedLock` when profiling confirms read-lock contention.
