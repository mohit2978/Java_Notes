# ☕ Core Java — Deep Dive Notes

Personal study notes covering **49 Core Java topics** with hands-on code examples.
Special focus on **Multithreading & Concurrency** (15 dedicated topics) and **Modern Java (Java 8 to 21) features**.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Commits](https://img.shields.io/badge/Commits-125+-brightgreen?style=flat)
![Topics](https://img.shields.io/badge/Topics-49-blue?style=flat)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

---

## 📚 Topics Covered

### 🔧 Java Fundamentals (001–014)
| # | Topic |
|---|-------|
| 001 | [Introduction to Java & OOP](./001%20intro%20to%20OOPS%20and%20java) |
| 002 | [How Java Works — Architecture & Internal Execution (JVM, JRE, JDK, Bytecode)](./002%20How%20Java%20Works%20Architecture%20and%20Internal%20Execution) |
| 003 | [Variables & Data Types](./003%20variables) |
| 004 | [Methods](./004%20methods) |
| 005 | [Constructor & Memory Management (Stack vs Heap)](./005%20constructor%20and%20memory%20management) |
| 006 | [Classes — Part 1](./006%20classes) |
| 007 | [Classes — Part 2](./007%20classes2) |
| 008 | [Abstract Classes & Interfaces](./008%20abstract%20class%20and%20interfaces) |
| 009 | [Java 8 Interfaces — Default & Static Methods](./009%20java%208%20interfaces) |
| 010 | [Reflections](./010%20refelections) |
| 011 | [Annotations](./011%20annotations) |
| 012 | [Exception Handling](./012%20exception%20handling) |
| 013 | [Operators](./013%20operators) |
| 014 | [Control Flow](./014%20control%20flow) |

### 🗂️ Collections & Streams (015–017)
| # | Topic |
|---|-------|
| 015 | [Collections — Part 1 (List, Set, Queue)](./015%20colllections1) |
| 016 | [Collections — Part 2 (Map, TreeMap, LinkedHashMap)](./016%20collections%202) |
| 017 | [Streams API](./017%20streams) |

### 🧵 Multithreading & Concurrency (018–030)
| # | Topic |
|---|-------|
| 018 | [Multithreading Introduction — Process & Thread Architecture](./018%20Introduction%20to%20Multithreading%20Process%20and%20Thread%20Architecture) |
| 019 | [Thread Creation & Lifecycle Methods](./019%20thread%20creation%20and%20methods) |
| 020 | [Race Conditions & Deadlocks](./020%20threads%20race%20Deadlock) |
| 021 | [Thread Lifecycle, Monitor & Locks](./021%20thread%20lifecycle) |
| 022 | [Producer-Consumer Problem & Daemon Threads](./022%20producer%20consumer%20daemon%20thread) |
| 023 | [Locks — Part 1 (ReentrantLock & ReadWriteLock)](./023%20reentrant%20and%20readWritelock) |
| 024 | [Locks — Part 2 (Semaphore & StampedLock)](./024%20sempahore%20and%20stamp%20lock) |
| 025 | [Lock-Free Concurrency, Volatile & Optimistic vs Pessimistic Locking](./025%20lock%20free%20concurrency%20volatile%20pessimistic%20optimistic) |
| 026 | [Thread Pool & Executors](./026%20threadpool) |
| 027 | [Future & Callable](./027%20future%20callable) |
| 028 | [Other Pools (ForkJoinPool, ScheduledExecutor)](./028%20other%20pools) |
| 029 | [ScheduledThreadPool — shutdown() vs awaitTermination()](./029%20scheduled%20Threadpool%20shutdown%20vs%20await%20termination) |
| 030 | [ThreadLocal & Virtual Threads (Java 21)](./030%20ThreadLocal%20virtual%20thread) |

### 💡 Core Java & Advanced Concepts (031–039)
| # | Topic |
|---|-------|
| 031 | [Lombok](./031%20Lombok) |
| 032 | [Java 21 Sequenced Collections (SequencedCollection, SequencedSet, SequencedMap)](./032%20java%2021%20sequencedCollection%20SequencedSet%20SequencedMap) |
| 034 | [Serialization & Deserialization](./034%20Serilization%20and%20deseriliaztion) |
| 035 | [Optionals (Java 8 to 11)](./035%20optionals%20java%208%20to%2011) |
| 036 | [Method References](./036%20method%20reference) |
| 037 | [Generics & Wildcards](./037%20generics%20and%20wildcard) |
| 038 | [Java 16 Records](./038%20java%2016%20records) |
| 039 | [Marker Interface & transient Keyword](./039%20marker%20interface%20transient%20keyword) |

### ⚙️ Concurrency, Memory & Core Utilities (040–044)
| # | Topic |
|---|-------|
| 040 | [ABA Problem & AtomicStampedReference](./040%20ABA%20problem) |
| 041 | [Java Deadlocks — Production Verification & Prevention Guide](./041%20deadlocks) |
| 042 | [Garbage Collection (GC) — Architecture, Algorithms & Tuning](./042%20GC) |
| 043 | [Java Input Methods (Scanner, BufferedReader, Console)](./043%20input%20methods) |
| 044 | [Java BitSet Data Structure](./044%20Bitset) |

### 🚀 Modern Java Evolution & String Utilities (045–050)
| # | Topic |
|---|-------|
| 045 | [Java 17: Sealed Classes & Interfaces](./045%20java%2017%20sealed%20classes) |
| 046 | [Java 14: Switch Expressions](./046%20%20java%2014%20switch%20expressions) |
| 047 | [Java 16: Pattern Matching for instanceof](./047%20java%2016%20pattern%20matching%20instanceOf) |
| 048 | [Java 21: Pattern Matching for switch](./048%20java%2021%20pattern%20matching%20switch) |
| 049 | [Java 15: Text Blocks](./049%20java%2015%20text%20blocks) |
| 050 | [String.format() & Format Specifiers](./050%20string.format) |

---

## 🔥 Highlights
- **15 topics on Multithreading & Concurrency** — from basics, locks, and thread pools to Lock-Free, ABA Problem, and Virtual Threads (Java 21)
- **Garbage Collection (GC) & Memory** — In-depth JVM architecture, generational GC algorithms & production tuning
- **Java 8+ features** — Streams, Optionals, Method References, default & static interface methods
- **Modern Java (Java 14–21)** — Records, Sealed Classes, Pattern Matching (instanceof & switch), Switch Expressions, Text Blocks, Sequenced Collections & Virtual Threads
- **Core Internals & Utilities** — `String.format()`, `BitSet`, Reflection, Serialization, and I/O methods

---

## 🛠️ Tech Stack
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Java 21](https://img.shields.io/badge/Java_21-Virtual_Threads_&_Pattern_Matching-orange?style=flat)
![Java 17](https://img.shields.io/badge/Java_17-Sealed_Classes-purple?style=flat)
![Java 8](https://img.shields.io/badge/Java_8+-Streams_&_Lambdas-blue?style=flat)

---

## 👨‍💻 About Me
**Mohit Kumar** — Software Engineer @ Samsung SDS
NIT Allahabad M.Tech | GATE 2020 — 98.68 percentile (Top 1%)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/mohit2978)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/mohit2978)

---


- 📨 [EDA-Kafka](https://github.com/mohit2978/EDA-Kafka) — Event Driven Architecture
- 🏗️ [LLD](https://github.com/mohit2978/LLD) — Low Level Design patterns
- 🧪 [Junit-Mockito](https://github.com/mohit2978/Junit-Mockito) — Testing notes
