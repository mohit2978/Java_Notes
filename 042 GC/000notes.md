# Java Garbage Collection: Memory, Algorithms, Types of GC & Tuning

> **Scope of this page:** how JVM memory is laid out, how the GC decides what is garbage, the generational idea, minor/major/full GCs and stop-the-world pauses, the core algorithms, the **types of garbage collection** and every HotSpot collector (Serial, Parallel, CMS, G1, ZGC, Shenandoah, Epsilon), how to see and change the active GC, GC logs, and production tuning.
> All demo outputs below come from real runs on JDK 20 (HotSpot).

### Contents
1. [What garbage collection does](#1-what-garbage-collection-does)
2. [JVM memory layout](#2-jvm-memory-layout)
3. [How the GC finds garbage: reachability](#3-how-the-gc-finds-garbage-reachability)
4. [Reference types](#4-reference-types)
5. [Generations and an object's journey](#5-generations-and-an-objects-journey)
6. [When GC runs: minor, major, full](#6-when-gc-runs-minor-major-full)
7. [Stop-the-world pauses and safepoints](#7-stop-the-world-pauses-and-safepoints)
8. [The three core algorithms](#8-the-three-core-algorithms)
9. [Types of garbage collection](#9-types-of-garbage-collection)
10. [The HotSpot collectors](#10-the-hotspot-collectors)
11. [Comparing the collectors](#11-comparing-the-collectors)
12. [Which GC am I running?](#12-which-gc-am-i-running)
13. [Changing the collector](#13-changing-the-collector)
14. [GC logs](#14-gc-logs)
15. [Production tuning](#15-production-tuning)
16. [Choosing a collector](#16-choosing-a-collector)
17. [Interview questions](#17-interview-questions)

---

## 1. What Garbage Collection Does

The **garbage collector** is the part of the JVM that automatically frees heap memory used by objects your program can no longer reach. You never call `free()` or `delete`.

* **Benefits:** no dangling pointers, no double frees, far fewer memory leaks.
* **Costs:** CPU time for the collector, extra memory headroom, and **pauses** when application threads must stop.
* Every collector balances three goals: **throughput** (share of time spent running your code), **latency** (how long pauses are) and **footprint** (memory overhead). No collector wins all three.

---

## 2. JVM Memory Layout

![JVM memory layout](jvm_memory_layout.svg)

| Area | Holds | Managed by | Error when full |
| :--- | :--- | :--- | :--- |
| **Heap: young gen** (Eden + 2 survivor spaces) | newly created objects | GC (frequent, cheap collections) | `OutOfMemoryError: Java heap space` |
| **Heap: old gen** | long-lived objects | GC (rarer, costlier collections) | same |
| **Metaspace** (native memory, Java 8+) | class metadata, method bytecode (replaced PermGen) | freed when a class loader becomes unreachable | `OutOfMemoryError: Metaspace` |
| **Thread stacks** | one per thread: frames, local variables, references | freed when a method returns | `StackOverflowError` |
| Code cache, direct buffers | JIT-compiled code, NIO buffers | JVM / `Cleaner` | `OutOfMemoryError: Direct buffer memory` |

### Stack vs heap

![Stack vs heap](stack_vs_heap.svg)

| | Stack | Heap |
| :--- | :--- | :--- |
| Contains | method frames, primitive locals, **references** | the **objects** themselves (and arrays) |
| Shared? | no, one per thread | yes, by all threads |
| Freed | instantly when the method returns | by the GC, once unreachable |
| Speed | very fast (push/pop) | allocation is fast (pointer bump in a thread-local buffer), reclaiming costs GC work |

---

## 3. How the GC Finds Garbage: Reachability

![GC roots](gc_roots.svg)

The JVM uses **tracing**, not reference counting. It starts from a set of **GC roots** and follows every reference; everything it can reach is **alive**, everything else is **garbage**.

**GC roots include:** local variables and parameters of methods currently running on any thread, static fields of loaded classes, live threads, JNI references, and objects used as monitors (`synchronized`).

Because liveness is about reachability, **cycles are no problem**: two objects that point at each other but that no root reaches are both collected. (Reference counting would keep them alive forever.)

```java
import java.lang.ref.WeakReference;

public class ReachabilityDemo {
    static class Node {
        Node next;
        final String name;
        Node(String name) { this.name = name; }
    }

    public static void main(String[] args) throws InterruptedException {
        Node a = new Node("A");                       // reachable from a local variable (a GC root)
        a.next = new Node("B");

        Node x = new Node("X");                       // X <-> Y: a cycle
        Node y = new Node("Y");
        x.next = y;
        y.next = x;

        WeakReference<Node> watchB = new WeakReference<>(a.next);
        WeakReference<Node> watchX = new WeakReference<>(x);
        WeakReference<Node> watchY = new WeakReference<>(y);

        x = null;                                     // drop the only root references to the cycle
        y = null;

        System.gc();                                  // a hint, used here only to make the demo visible
        Thread.sleep(100);

        System.out.println("B collected? " + (watchB.get() == null) + "   (still reachable via A)");
        System.out.println("X collected? " + (watchX.get() == null) + "   (cycle, but no root reaches it)");
        System.out.println("Y collected? " + (watchY.get() == null));
        System.out.println("A is still " + a.name);  // keep A alive until here
    }
}
```

**Output**
```text
B collected? false   (still reachable via A)
X collected? true   (cycle, but no root reaches it)
Y collected? true
A is still A
```

> **When does an object become eligible?** When nothing reachable refers to it: the variable goes out of scope, is set to `null`, is reassigned, or the only referring object itself becomes unreachable. Eligible does not mean collected *now*; it happens at the next GC that covers that region.

---

## 4. Reference Types

![Reference types](reference_types.svg)

| Type | Class | Collected when | Typical use |
| :--- | :--- | :--- | :--- |
| Strong | normal variable | never, while reachable | everything |
| Soft | `SoftReference<T>` | memory is low; guaranteed cleared before `OutOfMemoryError` | memory-sensitive caches |
| Weak | `WeakReference<T>` | at the next GC once only weakly reachable | `WeakHashMap`, canonicalising maps, listeners |
| Phantom | `PhantomReference<T>` | after collection; `get()` always returns `null`, it's enqueued in a `ReferenceQueue` | post-mortem cleanup (`java.lang.ref.Cleaner`; replaces `finalize()`) |

```java
import java.lang.ref.PhantomReference;
import java.lang.ref.Reference;
import java.lang.ref.ReferenceQueue;
import java.lang.ref.SoftReference;
import java.lang.ref.WeakReference;
import java.util.ArrayList;
import java.util.List;

public class ReferenceTypesDemo {
    public static void main(String[] args) throws InterruptedException {
        byte[] strong = new byte[1024];                                  // strong: never collected while referenced
        SoftReference<byte[]> soft = new SoftReference<>(new byte[1024]); // cleared only under memory pressure
        WeakReference<byte[]> weak = new WeakReference<>(new byte[1024]); // cleared at the next GC
        ReferenceQueue<byte[]> queue = new ReferenceQueue<>();
        PhantomReference<byte[]> phantom = new PhantomReference<>(new byte[1024], queue);

        System.gc();
        Thread.sleep(100);
        System.out.println("after one GC:");
        System.out.println("  strong alive : " + (strong != null));
        System.out.println("  soft alive   : " + (soft.get() != null));
        System.out.println("  weak alive   : " + (weak.get() != null));
        System.out.println("  phantom.get(): " + phantom.get() + " (always null)");
        Reference<? extends byte[]> enqueued = queue.remove(1000);
        System.out.println("  phantom enqueued for cleanup: " + (enqueued == phantom));

        // Fill the heap: before giving up with OutOfMemoryError, the JVM must clear soft references
        List<byte[]> hog = new ArrayList<>();
        try {
            while (true) hog.add(new byte[1024 * 1024]);
        } catch (OutOfMemoryError e) {
            hog.clear();
            System.out.println("heap full -> OutOfMemoryError; soft reference cleared first: " + (soft.get() == null));
        }
    }
}
```

**Output** (run with `java -Xmx64m ReferenceTypesDemo`)
```text
after one GC:
  strong alive : true
  soft alive   : true
  weak alive   : false
  phantom.get(): null (always null)
  phantom enqueued for cleanup: true
heap full -> OutOfMemoryError; soft reference cleared first: true
```

---

## 5. Generations and an Object's Journey

**The weak generational hypothesis:** (1) most objects die young (temporary strings, DTOs, iterators, lambda captures); (2) the few that survive tend to live long (caches, singletons, connection pools). So the heap is split, and the young part is collected often and cheaply.

![Object lifecycle](object_lifecycle.svg)

1. `new` allocates in **Eden** (very fast: each thread bumps a pointer in its own TLAB, *thread-local allocation buffer*).
2. When Eden fills up, a **minor GC** copies live objects from Eden (and the active survivor space) into the **other survivor space** and increments their **age**. Eden is then empty again.
3. Objects bounce between **S0** and **S1**; one survivor space is always empty.
4. When an object's age reaches the **tenuring threshold** (`-XX:MaxTenuringThreshold`, at most 15) it's **promoted** to the **old generation**. Objects are promoted earlier if the survivor space overflows; very large objects may go straight to old (G1 calls them *humongous*).

**Seeing it:** a program that allocates ~195 MB of short-lived arrays in a 64 MB heap triggers frequent, tiny young collections, and the heap drops almost to zero each time:

```java
import java.util.ArrayList;
import java.util.List;

public class AllocationDemo {
    public static void main(String[] args) {
        List<byte[]> longLived = new ArrayList<>();
        long sum = 0;
        for (int i = 0; i < 200_000; i++) {
            byte[] temp = new byte[1024];          // dies immediately: young garbage
            sum += temp.length;
            if (i % 1_000 == 0) {
                longLived.add(new byte[10 * 1024]); // survives: gets promoted to old gen eventually
            }
        }
        System.out.println("allocated " + sum / (1024 * 1024) + " MB of temporary objects, kept " + longLived.size() + " long-lived");
    }
}
```

**Output** (`java -Xms64m -Xmx64m -XX:+UseG1GC -Xlog:gc AllocationDemo`)
```text
[0.014s][info][gc] Using G1
[0.056s][info][gc] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 23M->0M(64M) 1.424ms
[0.063s][info][gc] GC(1) Pause Young (Normal) (G1 Evacuation Pause) 35M->1M(64M) 1.215ms
[0.068s][info][gc] GC(2) Pause Young (Normal) (G1 Evacuation Pause) 37M->1M(64M) 1.195ms
[0.073s][info][gc] GC(3) Pause Young (Normal) (G1 Evacuation Pause) 37M->1M(64M) 0.859ms
allocated 195 MB of temporary objects, kept 200 long-lived
```

`35M->1M` means 34 MB of Eden was garbage and reclaimed in about 1 ms: copying only the survivors is cheap.

---

## 6. When GC Runs: Minor, Major, Full

![GC events](gc_events.svg)

GC runs on JVM threads, **non-deterministically**: you can't predict exactly when.

| Event | Trigger | Collects | Cost |
| :--- | :--- | :--- | :--- |
| **Minor / young GC** | Eden can't satisfy an allocation | young gen | short pause, very frequent |
| **Major / old GC** | old gen filling up (G1: occupancy crosses `InitiatingHeapOccupancyPercent`, default 45%) | old gen | longer; G1/ZGC/Shenandoah do most of it concurrently |
| **Mixed GC** (G1) | after concurrent marking | young + the old regions with most garbage | short pause |
| **Full GC** | old gen or metaspace exhausted, promotion/evacuation failure, `System.gc()` | entire heap (+ metaspace) | longest stop-the-world pause; a warning sign in production |

### `System.gc()`

* It's only a **request**; the JVM may ignore it.
* When honoured it usually triggers a **full GC** (with G1, a full stop-the-world collection).
* Some old libraries call it. Production services often add `-XX:+DisableExplicitGC` to turn it into a no-op. Careful: some direct-buffer-heavy code (old NIO libraries) relied on it to free native memory.

---

## 7. Stop-the-World Pauses and Safepoints

![Stop-the-world](stw_safepoint.svg)

Some GC work needs the object graph to hold still, so all application threads are paused: a **stop-the-world (STW)** pause.

1. The JVM requests a pause.
2. Each thread runs until it reaches a **safepoint** (a spot where its stack and references are in a known state: method returns, loop back-edges, allocation points).
3. GC threads do the STW work (scan roots, copy/evacuate, update references).
4. Threads resume.

Pause length shows up directly as latency spikes (p99, p99.9). Modern collectors move most work to **concurrent** phases that run alongside the application, leaving only short pauses.

---

## 8. The Three Core Algorithms

![GC algorithms](gc_algorithms.svg)

| Algorithm | How | Pros | Cons | Used for |
| :--- | :--- | :--- | :--- | :--- |
| **Mark-Sweep** | mark live objects, put dead space on a free list | no moving | **fragmentation**: free memory split into small holes, large allocations can fail | CMS old gen |
| **Mark-Sweep-Compact** | mark, then slide live objects together | no fragmentation, fast bump allocation afterwards | moving objects means updating every reference to them → longer pauses | Serial/Parallel old gen, full GCs |
| **Mark-Copy** (scavenge) | copy live objects to an empty space, wipe the old one | cost ∝ **live** objects only; no fragmentation | needs spare space | young gen in every collector; G1/ZGC evacuation |

---

## 9. Types of Garbage Collection

![Types of garbage collection](gc_types_taxonomy.svg)

"Type of GC" can mean four different things. Every collector is a combination of one choice from each row:

| Dimension | Options | Meaning |
| :--- | :--- | :--- |
| **1. How garbage is found** | Reference counting | each object counts its references; freed at zero. Simple, but leaks cycles. **Not used by HotSpot** (used by e.g. CPython, Swift) |
| | **Tracing** | mark everything reachable from roots. All JVM collectors |
| **2. Who does the work** | **Serial** | one GC thread; application stopped |
| | **Parallel** | many GC threads at once; application stopped (shorter pause) |
| | **Concurrent** | GC threads run *while* the application runs; only brief pauses |
| | *Incremental* | work split into small slices between app work (old idea; superseded by concurrent) |
| **3. How the heap is organised** | **Generational** | fixed young + old areas (Serial, Parallel, CMS) |
| | **Region-based** | heap cut into many equal regions with changing roles (G1, ZGC, Shenandoah) |
| **4. What happens to survivors** | Non-moving | dead space reused in place (CMS old gen) → fragmentation |
| | **Compacting / copying** | survivors moved together (all current collectors) |

**The other common meaning:** the *event* type, i.e. **minor**, **major**, **mixed** and **full** GC (section 6).

**How the real collectors map**

| Collector | Finding | Threads | Layout | Survivors |
| :--- | :--- | :--- | :--- | :--- |
| Serial | tracing | serial | generational | copy (young), compact (old) |
| Parallel | tracing | parallel | generational | copy, compact |
| CMS (removed) | tracing | parallel young + concurrent old | generational | copy (young), **non-moving** (old) |
| G1 | tracing | parallel + concurrent marking | regions (generational roles) | evacuation (copy) |
| ZGC | tracing | concurrent (incl. relocation) | regions (generational since 21) | concurrent compaction |
| Shenandoah | tracing | concurrent (incl. evacuation) | regions | concurrent compaction |
| Epsilon | none | none | single space | nothing is ever freed |

---

## 10. The HotSpot Collectors

![Collector timeline](gc_timeline.svg)

![How collectors pause the app](collector_pause_patterns.svg)

### 10.1 Serial GC: `-XX:+UseSerialGC`

* One thread does all GC work; the application is stopped during every collection.
* Young gen: mark-copy. Old gen: mark-sweep-compact.
* Smallest overhead and memory footprint, but pauses grow with heap size and it can't use multiple cores.
* **Use for:** tiny heaps (≲100 MB), single-CPU containers, CLI tools. The JVM picks it automatically on machines it doesn't consider "server class" (1 CPU or less than ~1792 MB RAM).
* MXBean names: `Copy`, `MarkSweepCompact`.

### 10.2 Parallel GC (throughput collector): `-XX:+UseParallelGC`

* Same algorithms as Serial, but **many GC threads** in parallel; still fully stop-the-world.
* Optimises **throughput** = app time / (app time + GC time). Tunable with `-XX:GCTimeRatio` and `-XX:MaxGCPauseMillis`.
* Pauses grow with heap size (can reach seconds on large heaps).
* **Use for:** batch jobs, ETL, offline computation where total work matters more than individual pauses. Default up to **Java 8**.
* MXBean names: `PS Scavenge`, `PS MarkSweep`.

### 10.3 CMS (Concurrent Mark Sweep): removed

* The first mostly-concurrent old-gen collector (Java 1.4 era). Deprecated in Java 9, **removed in Java 14**.
* It didn't compact the old gen, so it fragmented over time and eventually hit *concurrent mode failure*, falling back to a long single-threaded full GC.
* Replaced by G1 and ZGC. You'll still see it in Java 8 systems and interviews.

### 10.4 G1 (Garbage-First): `-XX:+UseG1GC`, the default since Java 9

![G1 regions](g1_regions.svg)

* The heap is divided into ~2048 equal **regions** (1–32 MB each). A region can be Eden, Survivor, Old, Humongous (an object of at least half a region, stored in contiguous regions) or Free.
* **Young GCs** evacuate all young regions (parallel, STW, usually a few ms).
* When old-gen occupancy passes **IHOP** (`-XX:InitiatingHeapOccupancyPercent`, default 45%, adaptive), G1 runs **concurrent marking** to measure how much garbage each old region holds.
* **Mixed GCs** then evacuate young regions plus the old regions with the **most garbage first** ("garbage-first"), as many as fit the pause target `-XX:MaxGCPauseMillis` (default **200 ms**, a goal, not a guarantee).
* **Remembered sets** record pointers into each region from other regions, so a region can be collected without scanning the whole heap.
* Evacuating into free regions compacts as it goes, so no fragmentation buildup.
* **Use for:** general-purpose services, roughly 1–64 GB heaps, where pauses of tens of ms are fine.
* MXBean names: `G1 Young Generation`, `G1 Old Generation`, `G1 Concurrent GC` (Java 20+).

### 10.5 ZGC: `-XX:+UseZGC`

![ZGC](zgc_colored_pointers.svg)

* Production-ready in **Java 15**; **generational ZGC** arrived in Java 21 (`-XX:+UseZGC -XX:+ZGenerational`), became the default ZGC mode in **Java 23**, and the old non-generational mode was removed in Java 24.
* **Pauses under 1 ms**, independent of heap size (8 MB to 16 TB), because marking, relocation and compaction all run **concurrently**.
* **Colored pointers:** metadata bits stored in the reference itself say whether it has been marked/remapped.
* **Load barriers:** a few instructions the JIT inserts on every reference load. If the pointer is stale (the object was moved), the barrier finds the new address and fixes the field ("self-healing").
* Trade-offs: some throughput and CPU overhead, and it needs headroom: if the app allocates faster than ZGC can collect, threads hit an **allocation stall**.
* **Use for:** latency-sensitive services, large heaps (trading, gaming, real-time APIs).
* MXBean names: `ZGC Cycles`, `ZGC Pauses` (generational: `ZGC Minor/Major Cycles/Pauses`).

### 10.6 Shenandoah: `-XX:+UseShenandoahGC`

* Developed by Red Hat; in OpenJDK since **Java 12**, production in Java 15 (backported to 11u and 8u by some vendors).
* Also concurrent compaction with very short pauses, using **load-reference barriers** (earlier versions used Brooks forwarding pointers).
* **Not included in Oracle JDK builds** (on this machine's Oracle JDK 20: `Error occurred during initialization of VM`); available in OpenJDK builds such as Temurin, Red Hat, Amazon Corretto.

### 10.7 Epsilon: `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC`

* A **no-op** collector (Java 11): it allocates but **never frees**. When the heap is full the JVM exits with `OutOfMemoryError`.
* **Use for:** measuring an application's raw allocation/performance without GC noise, very short-lived jobs that finish before the heap fills, or garbage-free designs.
* The same `AllocationDemo` that G1 ran easily in 64 MB:

```text
$ java -Xms64m -Xmx64m -XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC AllocationDemo
Terminating due to java.lang.OutOfMemoryError: Java heap space
```

---

## 11. Comparing the Collectors

**The same workload (`AllocationDemo`, 64 MB heap) under each collector:**

```text
-XX:+UseSerialGC
[0.009s][info][gc] Using Serial
[0.047s][info][gc] GC(0) Pause Young (Allocation Failure) 17M->0M(61M) 0.972ms
[0.049s][info][gc] GC(1) Pause Young (Allocation Failure) 17M->0M(61M) 0.605ms

-XX:+UseParallelGC
[0.008s][info][gc] Using Parallel
[0.047s][info][gc] GC(0) Pause Young (Allocation Failure) 16M->0M(61M) 1.367ms
[0.049s][info][gc] GC(1) Pause Young (Allocation Failure) 16M->0M(61M) 0.708ms

-XX:+UseZGC (non-generational, JDK 20)
[0.014s][info][gc] Using The Z Garbage Collector
[0.090s][info][gc] Allocation Stall (main) 12.174ms
[0.090s][info][gc] GC(0) Garbage Collection (Allocation Stall) 64M(100%)->8M(12%)
```

With a tiny heap and almost no live data, the stop-the-world collectors are excellent (sub-ms young pauses). ZGC, which needs headroom to work concurrently, **stalled** the allocating thread for 12 ms: a reminder that low-latency collectors want a roomy heap. Real differences appear with large heaps and lots of live data, where Serial/Parallel full-heap pauses grow to seconds while ZGC stays under a millisecond.

| Collector | Flag | Optimises | Typical pauses | Heap sweet spot | Default |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Serial | `-XX:+UseSerialGC` | footprint | grows with heap (ms → s) | < ~100 MB | small machines |
| Parallel | `-XX:+UseParallelGC` | throughput | grows with heap (100 ms → s) | any, batch | Java ≤ 8 |
| G1 | `-XX:+UseG1GC` | balance | ~10–200 ms (target 200) | 1–64 GB | Java 9+ |
| ZGC | `-XX:+UseZGC` | latency | < 1 ms | 8 MB – 16 TB | no |
| Shenandoah | `-XX:+UseShenandoahGC` | latency | ~1–10 ms | medium–large | no (OpenJDK only) |
| Epsilon | `-XX:+UseEpsilonGC` (experimental) | zero GC overhead | none (never collects) | short runs | no |
| CMS | removed in Java 14 | latency (old) | short, but full-GC fallbacks | — | no |

---

## 12. Which GC Am I Running?

![Diagnostic tools](gc_diagnostic_tools.svg)

**Default by version (ergonomics):** Java 8 → Parallel; Java 9+ → G1; on a machine with 1 CPU or less than ~1792 MB of memory → Serial.

**Before starting**
```bash
java -XX:+PrintCommandLineFlags -version     # look for -XX:+UseG1GC etc.
```

**A running process** (find the PID with `jps -l`)
```bash
jcmd <pid> VM.flags          # contains -XX:+UseG1GC
jcmd <pid> GC.heap_info      # "garbage-first heap ... region size 2048K" or "PSYoungGen ..."
jinfo -flag UseZGC <pid>     # -XX:-UseZGC  (minus = off)
jstat -gc <pid> 1000         # every second: S0U S1U EU OU MU YGC YGCT FGC FGCT GCT
```

`jstat -gc` columns: `EC/EU` eden capacity/used, `S0U/S1U` survivor used, `OC/OU` old capacity/used, `MU` metaspace used, `YGC/YGCT` young GC count/time, `FGC/FGCT` full GC count/time, `GCT` total GC time (seconds).

**Inside the application**
```java
import java.lang.management.GarbageCollectorMXBean;
import java.lang.management.ManagementFactory;

public class DetectActiveGC {
    public static void main(String[] args) {
        for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {
            System.out.println(gc.getName() + "  pools=" + String.join(", ", gc.getMemoryPoolNames()));
        }
        System.out.println("=> " + identify());
    }

    static String identify() {
        for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {
            String n = gc.getName();
            if (n.startsWith("G1")) return "G1 GC";
            if (n.startsWith("ZGC")) return "ZGC";
            if (n.startsWith("Shenandoah")) return "Shenandoah";
            if (n.startsWith("Epsilon")) return "Epsilon";
            if (n.startsWith("PS ")) return "Parallel GC";
            if (n.equals("Copy") || n.equals("MarkSweepCompact")) return "Serial GC";
            if (n.equals("ConcurrentMarkSweep") || n.equals("ParNew")) return "CMS";
        }
        return "unknown";
    }
}
```

**Output with each collector** (real runs):
```text
$ java -XX:+UseSerialGC DetectActiveGC
Copy  pools=Eden Space, Survivor Space
MarkSweepCompact  pools=Eden Space, Survivor Space, Tenured Gen
=> Serial GC

$ java -XX:+UseParallelGC DetectActiveGC
PS MarkSweep  pools=PS Eden Space, PS Survivor Space, PS Old Gen
PS Scavenge  pools=PS Eden Space, PS Survivor Space
=> Parallel GC

$ java -XX:+UseG1GC DetectActiveGC
G1 Young Generation  pools=G1 Eden Space, G1 Survivor Space, G1 Old Gen
G1 Concurrent GC  pools=G1 Old Gen
G1 Old Generation  pools=G1 Eden Space, G1 Survivor Space, G1 Old Gen
=> G1 GC

$ java -XX:+UseZGC DetectActiveGC
ZGC Cycles  pools=ZHeap
ZGC Pauses  pools=ZHeap
=> ZGC

$ java -XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC DetectActiveGC
Epsilon Heap  pools=Epsilon Heap
=> Epsilon
```

**Spring Boot Actuator:** `GET /actuator/metrics/jvm.gc.pause` shows tags like `cause: "G1 Evacuation Pause"`, which also reveals the collector.

---

## 13. Changing the Collector

The collector is chosen **at JVM startup** and can't be switched in a running process; change the flag and restart.

```bash
java -XX:+UseG1GC -jar app.jar                         # G1 (default on Java 9+)
java -XX:+UseZGC -XX:+ZGenerational -jar app.jar       # generational ZGC (Java 21–22; default ZGC mode from 23)
java -XX:+UseShenandoahGC -jar app.jar                 # OpenJDK builds only
java -XX:+UseParallelGC -jar app.jar                   # throughput
java -XX:+UseSerialGC -jar app.jar                     # tiny footprint
java -XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC -jar app.jar   # no-op
```

Specify only **one** `-XX:+Use…GC` flag; conflicting flags make the JVM refuse to start.

**Where to put the flags**

| Environment | How |
| :--- | :--- |
| Script / systemd | `java $JAVA_OPTS -jar app.jar` with `JAVA_OPTS="-Xms4g -Xmx4g -XX:+UseG1GC"` |
| Any JVM (picked up automatically) | `export JAVA_TOOL_OPTIONS="-XX:+UseZGC -Xmx8g"` |
| Docker | `ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+UseG1GC"` |
| Kubernetes | `env: - name: JAVA_TOOL_OPTIONS  value: "-XX:MaxRAMPercentage=75 -XX:+UseG1GC"` |
| Maven Spring Boot plugin | `<jvmArguments>-XX:+UseZGC -Xmx2g</jvmArguments>` |
| Gradle | `tasks.withType<JavaExec> { jvmArgs("-XX:+UseG1GC") }` |

> In containers the JVM reads cgroup limits automatically (container support is on by default since 10 / 8u191). Size the heap with `-XX:MaxRAMPercentage` rather than a fixed `-Xmx`, leaving room for metaspace, thread stacks and native memory.

---

## 14. GC Logs

![GC log anatomy](gc_log_anatomy.svg)

Java 9+ uses **unified logging** (`-Xlog`); the old `-XX:+PrintGCDetails` / `-XX:+PrintGCDateStamps` flags are gone.

```bash
# quick look
java -Xlog:gc -jar app.jar

# production: detailed, timestamped, rotated (5 files × 50 MB)
java -Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=50M -jar app.jar
```

| Part | Meaning |
| :--- | :--- |
| `gc*` | all GC tags (heap, phases, metaspace, ergo…); add `gc+phases=debug` for phase timings |
| `file=…` | write to a file (`%t` / `%p` insert time / pid) |
| `time,uptime,level,tags` | decorations printed on each line |
| `filecount, filesize` | rotation |

Read a line like `GC(3) Pause Young (Normal) (G1 Evacuation Pause) 37M->1M(64M) 0.859ms` as: GC number, pause type, cause, heap before → after (committed), pause duration. Feed long logs into a GC log analyser (GCeasy, GCViewer) to spot trends.

**Warning signs:** frequent `Pause Full`, `to-space exhausted` / `Evacuation Failure` (G1), `Allocation Stall` (ZGC), old gen climbing after every GC (a leak), or GC taking more than a few percent of total time.

---

## 15. Production Tuning

**General**
* **Start with the defaults** and measure (GC logs, `jstat`, APM metrics); tune only for a real problem.
* Set **`-Xms` equal to `-Xmx`** for long-running services: no resizing, predictable footprint (and add `-XX:+AlwaysPreTouch` to commit pages up front).
* **Reduce allocation** first: fewer temporary objects means fewer GCs for every collector.
* Size the heap so live data after a full GC is at most roughly 50–70% of it.
* Capture a heap dump on OOM: `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps`.

**G1 knobs**

| Flag | Default | When to change |
| :--- | :--- | :--- |
| `-XX:MaxGCPauseMillis` | 200 | lower (e.g. 100) for snappier APIs; too low hurts throughput |
| `-XX:InitiatingHeapOccupancyPercent` | 45 (adaptive) | lower if full GCs happen because marking starts too late |
| `-XX:G1ReservePercent` | 10 | raise if you see to-space exhausted |
| `-XX:G1HeapRegionSize` | auto, 1–32 MB | raise if many humongous allocations show in logs |
| `-XX:ParallelGCThreads`, `-XX:ConcGCThreads` | based on CPUs | limit in CPU-constrained containers |

**ZGC knobs**
* Mostly self-tuning: there's **no pause-time target**, pauses are already sub-millisecond.
* Give it **headroom** (`-Xmx` well above live data) and, if needed, `-XX:SoftMaxHeapSize` to keep normal usage lower than the hard max.
* `-XX:ConcGCThreads` if allocation outpaces collection (allocation stalls).

**Memory leaks GC can't fix:** anything still *reachable* stays: static collections that only grow, caches without eviction, listeners never removed, `ThreadLocal`s never cleared in pooled threads, unclosed resources. Find them with a heap dump (`jcmd <pid> GC.heap_dump file.hprof`) and Eclipse MAT or VisualVM.

---

## 16. Choosing a Collector

![Choosing a GC](choose_gc.svg)

* **Batch / throughput:** Parallel.
* **Tiny heap, 1 CPU, CLI:** Serial.
* **Most services:** G1 (the default); tune `MaxGCPauseMillis` if needed.
* **Strict latency (p99 under ~10 ms) or very large heaps:** generational ZGC (Java 21+), or Shenandoah on OpenJDK.
* **Benchmarks / short jobs that never fill the heap:** Epsilon.

---

## 17. Interview Questions

**Q1. What is garbage collection, and how does the JVM decide an object is garbage?**
Automatic reclamation of heap memory. The JVM traces references from GC roots (thread stacks, static fields, JNI refs…); anything unreachable is garbage.

**Q2. Why doesn't Java use reference counting?**
It can't reclaim cycles (A ↔ B), and updating counts on every assignment is expensive and hard to make thread-safe. Tracing handles cycles naturally.

**Q3. What are GC roots?**
Starting points the GC treats as always alive: local variables/parameters in active frames, static fields, live threads, JNI references, monitors held by `synchronized`.

**Q4. Explain the generational hypothesis and the heap generations.**
Most objects die young; survivors tend to live long. So the heap has a young gen (Eden + two survivor spaces), collected often and cheaply by copying, and an old gen for long-lived objects, collected less often.

**Q5. Why are there two survivor spaces?**
Copying needs an empty destination. Each minor GC copies live objects from Eden and the "from" survivor space into the empty "to" space, then the roles swap, so objects are always compacted and Eden is wiped clean.

**Q6. Minor vs major vs full GC?**
Minor: young gen only, frequent and short. Major: old gen (mostly concurrent in G1/ZGC). Full: the whole heap plus metaspace, usually a long stop-the-world pause, often caused by old-gen exhaustion, promotion failure or `System.gc()`.

**Q7. What is a stop-the-world pause? What is a safepoint?**
A pause in which all application threads are suspended so the GC can work safely. Threads stop at safepoints, points where their state (stack, references) is known.

**Q8. Mark-sweep vs mark-compact vs copying?**
Mark-sweep frees in place (fast, fragments). Mark-compact slides survivors together (no fragmentation, more pause time to update references). Copying moves survivors to an empty space (cost proportional to live objects; needs spare space; ideal for the young gen).

**Q9. What are the types of garbage collectors?**
By technique: reference counting vs tracing. By threads: serial, parallel, concurrent. By layout: generational vs region-based. By survivors: non-moving vs compacting. The HotSpot collectors are Serial, Parallel, CMS (removed), G1, ZGC, Shenandoah and Epsilon.

**Q10. Which GC is the default?**
G1 since Java 9 (Parallel in Java 8); Serial on small machines (1 CPU or under ~1792 MB).

**Q11. How does G1 work?**
The heap is split into equal regions with changing roles. Young GCs evacuate young regions; concurrent marking measures garbage per old region; mixed GCs evacuate young regions plus the old regions with the most garbage, sized to meet `MaxGCPauseMillis`. Remembered sets avoid full-heap scans.

**Q12. What's a humongous object in G1?**
An object of at least half a region size. It's allocated directly in contiguous old regions, which is costly; too many suggest a larger `-XX:G1HeapRegionSize`.

**Q13. How does ZGC achieve sub-millisecond pauses?**
It does marking, relocation and compaction concurrently. Colored pointers carry GC state in the reference bits, and load barriers fix up stale references when threads read them. Pauses only handle roots, so they don't grow with heap size.

**Q14. Why was CMS removed?**
It didn't compact the old gen, so fragmentation led to concurrent mode failures and long single-threaded full GCs. It was also complex to maintain. G1 and ZGC replaced it (deprecated in 9, removed in 14).

**Q15. What is Epsilon GC good for?**
Benchmarking without GC interference, very short-lived processes, and garbage-free applications. It never frees memory, so the JVM dies with OOM when the heap fills.

**Q16. Does `System.gc()` force a collection?**
No, it's a hint. When honoured it's usually a full GC; `-XX:+DisableExplicitGC` makes it a no-op.

**Q17. Can you change the GC of a running JVM?**
No. Pick it with a `-XX:+Use…GC` flag at startup; changing it requires a restart.

**Q18. How do you find out which GC a process uses?**
`java -XX:+PrintCommandLineFlags -version`, `jcmd <pid> VM.flags`, `jcmd <pid> GC.heap_info`, `jinfo -flag UseG1GC <pid>`, or `ManagementFactory.getGarbageCollectorMXBeans()` (bean names like `G1 Young Generation`, `PS Scavenge`, `ZGC Cycles`).

**Q19. Strong, soft, weak and phantom references?**
Strong: never collected while reachable. Soft: cleared when memory is low (always before OOM). Weak: cleared at the next GC. Phantom: `get()` is always null; enqueued after collection for cleanup.

**Q20. Can a Java program leak memory despite GC?**
Yes: the GC only frees *unreachable* objects. Ever-growing static collections, caches without eviction, unremoved listeners and uncleared `ThreadLocal`s keep objects reachable. Diagnose with heap dumps.

**Q21. What causes `OutOfMemoryError: Metaspace`?**
Too many loaded classes or class-loader leaks (e.g. repeated redeploys, heavy dynamic proxies/bytecode generation). Limit with `-XX:MaxMetaspaceSize` and fix the leak.

**Q22. Why set `-Xms` equal to `-Xmx`?**
The heap starts at full size, so there's no resizing during load, and memory use is predictable, especially in containers.
