# 🚀 End-to-End Guide: Troubleshooting Slow APIs in Production

> **Target Audience:** Backend Developers, SDE-2 / Senior Java & Spring Boot Engineers, and System Architects.  
> **Interview Relevance:** This is one of the most frequently asked real-world scenario questions in engineering interviews: *"Our `/checkout` (or `/orders`) API was taking 12 seconds in production. How do you find out and fix it?"*
>
> 🖼️ **Diagrams** live in [`images/`](images/). Each one is an `.svg` (embedded below) plus an editable `.excalidraw` source you can open at [excalidraw.com](https://excalidraw.com) or in the VS Code Excalidraw extension.

---

## 📌 Table of Contents

1. [Executive Summary & Troubleshooting Flowchart](#1-executive-summary--troubleshooting-flowchart)
2. [Phase 1: How Do You Know an API is Slow First? (Detection & Observability)](#2-phase-1-how-do-you-know-an-api-is-slow-first-detection--observability)
   - [2.1 The Lie of Averages: Why Percentiles (p95, p99, p99.9) Matter](#21-the-lie-of-averages-why-percentiles-p95-p99-p999-matter)
   - [2.2 APM Tools & Real-Time Dashboards](#22-apm-tools--real-time-dashboards)
   - [2.3 Alerting & SLO/SLA Breach Alerts](#23-alerting--slosla-breach-alerts)
   - [2.4 Synthetic Probes vs Real User Monitoring (RUM)](#24-synthetic-probes-vs-real-user-monitoring-rum)
   - [2.5 Edge / Gateway Logs & Client-Side Symptoms](#25-edge--gateway-logs--client-side-symptoms)
3. [Phase 2: Immediate Triage & Blast Radius (First 5–10 Minutes)](#3-phase-2-immediate-triage--blast-radius-first-510-minutes)
   - [Triage Checklist: Isolate the Context](#triage-checklist-isolate-the-context)
4. [Phase 3: Systematic 5-Layer Deep Dive (Finding the Root Cause)](#4-phase-3-systematic-5-layer-deep-dive-finding-the-root-cause)
   - [Layer 1: Distributed Tracing (Where is Time Spent?)](#layer-1-distributed-tracing-where-is-time-spent)
   - [Layer 2: Database Layer (The ~75% Culprit)](#layer-2-database-layer-the-75-culprit)
   - [Layer 3: Application & JVM Layer (Code, Memory, Threads)](#layer-3-application--jvm-layer-code-memory-threads)
   - [Layer 4: Downstream Services & 3rd-Party Dependencies](#layer-4-downstream-services--3rd-party-dependencies)
   - [Layer 5: Infrastructure, Network & Container Level](#layer-5-infrastructure-network--container-level)
5. [Phase 4: Remediation & Optimization Strategies](#5-phase-4-remediation--optimization-strategies)
6. [Phase 5: How to Answer This in an SDE-2 / Senior Interview](#6-phase-5-how-to-answer-this-in-an-sde-2--senior-interview)
7. [Cheatsheet: Symptom ➔ Root Cause ➔ Tool ➔ Solution](#7-cheatsheet-symptom--root-cause--tool--solution)

---

# 1. Executive Summary & Troubleshooting Flowchart

Troubleshooting a slow API is never about blindly changing code or guessing. It is a **methodical process of elimination** moving from macro-level observability (metrics, traces) down to micro-level bottlenecks (queries, locks, GC, network).

![Troubleshooting flowchart](images/01_troubleshooting_flow.svg)

---

# 2. Phase 1: How Do You Know an API is Slow First? (Detection & Observability)

Before fixing anything, how does an engineering team find out an API is slow? In a mature production environment, you should know **before your customers report it**.

---

### 2.1 The Lie of Averages: Why Percentiles (p95, p99, p99.9) Matter

![Percentiles vs average](images/02_percentiles_vs_average.svg)

> ⚠️ **Critical Rule:** Never measure API performance using **Average Latency (Mean)**!

#### 🧒 ELI5:
If 99 people order coffee and wait **1 second**, but 1 person waits **101 seconds**:
$$\text{Average} = \frac{(99 \times 1) + 101}{100} = 2.0 \text{ seconds}$$
The average looks great (2 seconds), but **1 out of 100 paying customers was so angry they left!** In a system with 10 million daily requests, a bad p99 means **100,000 customers experienced terrible latency**.

#### Key Latency Percentiles:
- **p50 (Median):** What 50% of your users experience (standard baseline).
- **p95:** 95% of requests are faster than this number; 5% are slower.
- **p99:** The slowest 1% of requests. This reveals heavy database locks, GC pauses, cold starts, and connection pool waits.
- **p99.9:** Extreme edge cases, cascading timeouts, network jitter, or large payloads.

---

### 2.2 APM Tools & Real-Time Dashboards

![Observability pipeline](images/03_observability_pipeline.svg)

Modern microservices use **Application Performance Monitoring (APM)** tools:
- **Datadog / Dynatrace / New Relic / AppDynamics**
- **Prometheus + Grafana** (open-source standard in Kubernetes environments)

#### How it works in Spring Boot:
Spring Boot exposes metrics automatically via **Micrometer** and the **Actuator** endpoint (`/actuator/prometheus`):

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health, metrics, prometheus
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      sla:
        http.server.requests: 200ms, 500ms, 1000ms
```

> 📝 **Note:** since Spring Boot 2.3 the `sla` key is named **`slo`** (`management.metrics.distribution.slo.http.server.requests: 200ms, 500ms, 1000ms`). The old `sla` key is deprecated or removed in newer versions.

Grafana tracks `http_server_requests_seconds_max` and quantile functions:
```promql
# Prometheus Query: 99th percentile response time for /api/v1/orders over the last 5m
histogram_quantile(0.99, sum(rate(http_server_requests_seconds_bucket{uri="/api/v1/orders"}[5m])) by (le))
```

---

### 2.3 Alerting & SLO/SLA Breach Alerts

Production systems define:
- **SLI (Service Level Indicator):** What is measured (e.g., Latency of `GET /orders`).
- **SLO (Service Level Objective):** Target goal (e.g., 99% of requests must complete under `300ms` over 30 days).
- **SLA (Service Level Agreement):** The contractual commitment to customers (violations cost money).

#### How you get alerted:
1. **Threshold Alerts:** Alert fires if `p99 latency > 800ms for 3 consecutive minutes`.
2. **Burn Rate Alerts:** Alert fires if error budgets are being consumed rapidly.
3. **Channels:** **PagerDuty**, OpsGenie, or Slack alerts notify the on-call engineer immediately.

---

### 2.4 Synthetic Probes vs Real User Monitoring (RUM)

| Detection Type | How It Works | Why It's Useful |
| :--- | :--- | :--- |
| **Synthetic Monitoring (Blackbox Probes)** | Automated bots / cron runners ping your endpoints (e.g., Datadog Synthetics, AWS CloudWatch Canaries, Pingdom) every 30s from multiple geographic locations. | Detects outages and slowness **even at 3 AM when traffic is near zero**, before real users arrive. |
| **Real User Monitoring (RUM)** | SDKs injected into web/mobile apps capturing real client-side round-trip times (DNS + TLS + Network + Backend + Render). | Detects when backend says `50ms` but mobile users experience `3000ms` due to huge JSON payloads or cellular network latency. |

---

### 2.5 Edge / Gateway Logs & Client-Side Symptoms

![request_time vs upstream_response_time](images/04_gateway_request_vs_upstream.svg)

1. **API Gateway / Ingress Logs (Nginx, Kong, AWS ALB, Cloudflare):**
   - Ingress access logs record `$request_time` (total time including network) vs `$upstream_response_time` (time backend took).
   - If `$upstream_response_time` is high $\rightarrow$ Backend application is slow.
   - If `$request_time` is high but `$upstream_response_time` is low $\rightarrow$ Client has slow network, large request payload transfer, or TLS renegotiation issues.
2. **504 Gateway Timeout or 408 Request Timeout:**
   - When the reverse proxy (Nginx/ALB) has a default timeout of 30s/60s and the backend service fails to reply in time.
3. **Customer Support Escalations:**
   - The worst way to find out, but common if monitoring and alerts are absent.

---

# 3. Phase 2: Immediate Triage & Blast Radius (First 5–10 Minutes)

When an alert hits, resist the urge to immediately jump into code. Triage first:

![Triage steps](images/05_triage_first_10_minutes.svg)

---

# 4. Phase 3: Systematic 5-Layer Deep Dive (Finding the Root Cause)

Once the blast radius is known, follow this 5-layer systematic investigation:

![5-layer deep dive](images/12_five_layer_deep_dive.svg)

---

## Layer 1: Distributed Tracing (Where is Time Spent?)

Distributed Tracing (**OpenTelemetry, Jaeger, Zipkin, AWS X-Ray**) is the single most powerful diagnostic tool in modern backend architectures.

A single trace breaks an HTTP request down into multiple **spans**:

![Trace waterfall](images/06_trace_waterfall.svg)

### What tracing immediately tells you:
1. Did the slowness happen in **Service A**, **Service B**, **Database**, or **Third-party Payment Gateway**?
2. Did it run queries sequentially that could have run in parallel?
3. Did it make 50 tiny roundtrips instead of 1 bulk call?

---

## Layer 2: Database Layer (The ~75% Culprit)

In 70–80% of backend API performance degradation incidents, the database is the bottleneck.

### 1. Slow Query Logs & Execution Plan (`EXPLAIN ANALYZE`)
Identify queries taking longer than 100ms:

```sql
-- MySQL: Enable slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0.5; -- logs queries taking > 500ms

-- PostgreSQL: Check pg_stat_statements
SELECT query, calls, total_exec_time, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

#### Run `EXPLAIN ANALYZE` on the suspect query:
```sql
EXPLAIN ANALYZE 
SELECT * FROM orders WHERE customer_id = 98451 AND status = 'COMPLETED';
```
- **Red Flag 1:** `Seq Scan` (Postgres) or `type: ALL` (MySQL) $\rightarrow$ Full Table Scan! The DB is scanning millions of rows because an index is missing.
- **Red Flag 2:** Huge disparity between estimated rows and actual rows $\rightarrow$ DB statistics are stale (needs `ANALYZE table_name`).
- **Fix:** Add a composite index on `(customer_id, status)`.

---

### 2. The Hibernate / JPA N+1 Query Problem

![N+1 queries](images/07_n_plus_one.svg)

#### 🧒 ELI5:
You want to read 100 books. Instead of taking all 100 books out of the library at once (1 trip), you take Book 1, walk home, read it, walk back to the library, take Book 2, walk home... You made **101 trips** to the library!

```java
// Anti-pattern: Generates 1 query for Orders + N queries for Customer!
List<Order> orders = orderRepository.findAll(); 
for (Order order : orders) {
    System.out.println(order.getCustomer().getName()); // Triggers separate SELECT per order!
}
```

#### How to detect:
- Hibernate SQL logging: `spring.jpa.show-sql=true` shows hundreds of `SELECT` queries for a single API call.
- Distributed trace shows dozens of tiny identical queries to the database.

#### Solution:
```java
// Fix 1: JOIN FETCH in JPQL
@Query("SELECT o FROM Order o JOIN FETCH o.customer WHERE o.status = :status")
List<Order> findAllWithCustomers(@Param("status") OrderStatus status);

// Fix 2: EntityGraph
@EntityGraph(attributePaths = {"customer", "items"})
List<Order> findByStatus(OrderStatus status);
```

---

### 3. Database Connection Pool Exhaustion (HikariCP)

![Hikari pool starvation](images/08_hikari_pool_starvation.svg)

A fast query can still produce a slow API if all threads are **waiting in line to get a DB connection**.

#### Symptoms:
- API response time spikes from `50ms` to `30,000ms` (30 seconds is the default Hikari connection timeout).
- Logs show: `java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 30000ms`.

#### Check HikariCP Metrics in Prometheus/Grafana:
- `hikaricp_connections_active` vs `hikaricp_connections_max`
- `hikaricp_connections_pending` (threads waiting for a connection)
- `hikaricp_connection_acquire_seconds` (time spent just *waiting* for a connection)

#### Common Causes & Fixes:
1. **Holding DB connection during slow HTTP calls:**
   ```java
   @Transactional // ❌ BAD PRACTICE: DB connection is held open during 5s HTTP call!
   public void completeOrder(OrderRequest request) {
       Order order = orderRepository.findById(request.getId());
       paymentGatewayClient.chargeCreditCard(request); // External call (3-5 seconds)
       order.setStatus(OrderStatus.PAID);
       orderRepository.save(order);
   }
   ```
   *Fix:* Keep `@Transactional` only around the quick DB operations, never around remote HTTP/RPC calls!
2. **Pool size too small:** Increase `maximum-pool-size` (default is 10), but remember: `Pool Size = Tn × (Cm - 1) + 1` or test with database CPU limits.

---

### 4. Row Locks, Deadlocks & Long-Running Transactions

- Long transactions with `SELECT ... FOR UPDATE` hold locks. Other concurrent requests update the same record and block until timeout.
- Check lock status:
  ```sql
  -- MySQL
  SELECT * FROM performance_schema.data_locks;
  SELECT * FROM sys.innodb_lock_waits;

  -- PostgreSQL
  SELECT pid, usename, pg_blocking_pids(pid) AS blocked_by, query 
  FROM pg_stat_activity 
  WHERE cardinality(pg_blocking_pids(pid)) > 0;
  ```

---

## Layer 3: Application & JVM Layer (Code, Memory, Threads)

![JVM diagnosis tree](images/09_jvm_diagnosis_tree.svg)

If tracing shows that the time is spent inside your Spring Boot application (not in DB or external calls), look at the JVM runtime.

### 1. High CPU Utilization vs Thread Starvation
Run `top` or check Grafana node metrics:
- **High CPU (> 85%):** Heavy calculations, JSON serialization of huge objects, infinite loops, regular expression backtracking, or heavy GC thrashing.
- **Low CPU (< 15%) but Slow API:** Threads are **blocked or waiting** (I/O wait, lock contention, thread pool exhausted, or waiting on DB connections).

---

### 2. Thread Dumps & Lock Contention Analysis
When threads are stuck waiting for locks or shared resources, take a thread dump:

```bash
# Capture thread dump
jcmd <pid> Thread.dump_to_file /tmp/thread_dump.tdump
# Or with jstack
jstack -l <pid> > /tmp/thread_dump.txt
```

#### What to look for:
- How many threads are in `BLOCKED`, `WAITING`, or `TIMED_WAITING` state?
- Are multiple threads waiting on the same monitor lock? (`waiting to lock <0x000000076bf12348>`)
- Is Tomcat's worker thread pool (`catalina-exec-*`) exhausted?
  - Default `server.tomcat.threads.max` is 200. If 200 requests are blocked, request #201 waits in the OS queue, causing massive latency.

> 📝 **Note:** in Spring Boot's embedded Tomcat, worker threads are usually named `http-nio-<port>-exec-*` (e.g. `http-nio-8080-exec-12`), so search the dump for that prefix. `jcmd <pid> Thread.dump_to_file` needs **JDK 21+**. On older JDKs use `jcmd <pid> Thread.print > dump.txt` or `jstack`. Take **2–3 dumps ~5–10 s apart**: threads stuck on the same frame in every dump are the real culprits.

---

### 3. Garbage Collection (GC) Pauses & Memory Leaks

If the JVM runs out of Old Generation heap space, it triggers **Stop-The-World (STW) Full GC**, freezing all application threads for hundreds of milliseconds or even seconds!

#### How to detect:
1. Enable GC logging (Java 11+ Unified JVM Logging):
   ```bash
   -Xlog:gc*,gc+phases=debug:file=/var/log/app/gc.log:time,uptime,pid:filecount=5,filesize=50m
   ```
2. Analyze in tools like **GCEasy.io**, **VisualVM**, or Datadog JVM metrics.
3. Check metric: `jvm.gc.pause` (frequency & max pause time).
4. If Old Gen memory steadily climbs and never drops after Full GC $\rightarrow$ **Memory Leak**. Take a Heap Dump:
   ```bash
   jcmd <pid> GC.heap_dump /tmp/heap_dump.hprof
   ```
   Open with **Eclipse MAT (Memory Analyzer Tool)** to find the leak suspect (e.g., unbounded static cache).

---

### 4. Profiling with Flame Graphs (async-profiler / JFR)

When you need to see exactly which line of Java code is burning CPU or allocating memory:
```bash
# Profile CPU for 60 seconds with async-profiler
./profiler.sh -d 60 -f /tmp/flamegraph.html <pid>
```
Open `flamegraph.html` in a browser. The widest plateaus represent where the CPU spends the most time.

---

## Layer 4: Downstream Services & 3rd-Party Dependencies

Modern systems call multiple microservices, payment gateways, CRM systems, and cloud APIs.

![Downstream chain, timeouts and circuit breaker](images/10_timeouts_circuit_breaker.svg)

### Critical Gotchas & Defenses:
1. **Missing Connection & Read Timeouts:**
   - If you use `RestTemplate` or `WebClient` without explicit timeouts, the default is often **infinite** or very high (e.g., 60 seconds)!
   - If downstream hangs, your threads hang. Soon all 200 Tomcat threads are exhausted, and your whole service dies.
   
   ```java
   @Bean
   public RestTemplate restTemplate(RestTemplateBuilder builder) {
       return builder
           .setConnectTimeout(Duration.ofMillis(1000)) // 1 second to connect
           .setReadTimeout(Duration.ofMillis(3000))    // 3 seconds to get response
           .build();
   }
   ```

   > 📝 **Note:** in Spring Boot 3.4+, `setConnectTimeout` / `setReadTimeout` on `RestTemplateBuilder` are deprecated in favour of `connectTimeout(...)` / `readTimeout(...)`. For `RestClient` / `WebClient`, configure timeouts on the underlying HTTP client (e.g. `HttpClient.newBuilder().connectTimeout(...)`, or Reactor Netty `responseTimeout`).

2. **Circuit Breakers (Resilience4j):**
   - If a downstream service is failing or slow, trip the circuit breaker and return a fallback or cached response immediately instead of making users wait 10 seconds.
   ```yaml
   resilience4j.circuitbreaker:
     instances:
       paymentService:
         slidingWindowSize: 20
         slowCallRateThreshold: 50.0 # Trip if 50% calls take > 2s
         slowCallDurationThreshold: 2000ms
   ```

---

## Layer 5: Infrastructure, Network & Container Level

![Kubernetes CPU throttling](images/11_k8s_cpu_throttling.svg)

If code, DB, and downstream are all green, check the environment:

1. **Kubernetes CPU Throttling (CFS Quotas):**
   - If a container reaches its `resources.limits.cpu`, the Linux CFS scheduler throttles the process. The JVM is paused for cycles, ballooning latency without high host CPU usage!
   - Check metric: `container_cpu_cfs_throttled_periods_total`.
   - *Fix:* Increase CPU limit or remove strict CPU limits for latency-sensitive services.
2. **Kubernetes DNS Resolution Latency (`ndots:5` problem):**
   - Default Kubernetes `/etc/resolv.conf` can cause every external call to attempt 4 internal domain suffix resolutions before going to external DNS, adding 50–200ms per DNS lookup!
3. **Network Latency / TLS Handshake:**
   - Are services running across cross-region VPCs?
   - Is HTTP Connection Keep-Alive disabled, causing a brand new TCP + TLS handshake for every single request?

---

# 5. Phase 4: Remediation & Optimization Strategies

Once the bottleneck is proven with data, apply the appropriate remediation:

![Remediation map](images/13_remediation_map.svg)

---

# 6. Phase 5: How to Answer This in an SDE-2 / Senior Interview

If the interviewer asks: **"Our `/orders` API is suddenly slow in production. Walk me through how you troubleshoot it."**

Structure your answer using the **5-Step Battle-Tested Framework**:

### 🗣️ Sample Answer Script:

#### 1. Clarify & Quantify (Don't jump to conclusions)
> *"First, I don't assume anything without metrics. I ask: How are we defining 'slow'? Is it p95 or p99 breaching our SLO? For instance, is p99 jumping from 200ms to 5 seconds? Next, what is the blast radius? Is it only `/orders` or the entire application? Did this start right after a deployment, or during a traffic spike?"*

#### 2. Follow the Request Trace (Distributed Tracing)
> *"I immediately open our APM tool (Datadog/Jaeger) and pull up distributed traces for the slow `/orders` requests. The trace waterfall graph breaks down the 5-second duration: did we spend 4.5 seconds in the Database, inside our JVM application logic, or in an external downstream payment gateway?"*

#### 3. Deep Dive into the Culprit Component
> *"Based on the trace breakdown:*
> - **If it's the Database (most common):** *I check slow query logs and run `EXPLAIN ANALYZE` on SQL queries to look for missing indexes or table scans. I check for JPA N+1 problems. I also inspect HikariCP metrics to see if threads are waiting for connections.*
> - **If it's Application / JVM:** *I check CPU and memory. If CPU is high, I generate a flamegraph with async-profiler or JFR. If CPU is low but response time is high, I take thread dumps using `jcmd` to identify lock contention or exhausted Tomcat worker threads. I also review GC pause metrics.*
> - **If it's Downstream:** *I check whether external HTTP calls have strict connect/read timeouts and whether a Circuit Breaker is configured.*
> - **If it's Infrastructure:** *I check Kubernetes metrics for CPU throttling (CFS quota) and Pod memory limits.*"

#### 4. Mitigate First, Then Permanently Fix
> *"In production, my priority is restoring health (revert bad deployment, scale pods, shed load, or trigger circuit breaker fallback). Once stable, I apply the permanent fix—such as adding a composite index, fixing the transaction boundary, caching in Redis, or offloading heavy work to a Kafka queue."*

#### 5. Post-Mortem & Prevent Recurrence
> *"Finally, we document a post-mortem, add automated integration/load tests in CI/CD, and fine-tune our Grafana alerts so we detect regressions before users do."*

---

# 7. Cheatsheet: Symptom ➔ Root Cause ➔ Tool ➔ Solution

| Symptom | Probable Root Cause | Diagnostic Tool | Immediate Fix |
| :--- | :--- | :--- | :--- |
| **High p99, Normal p50** | Periodic GC pause, lock contention, or slow query on specific user data | APM traces, GC logs (`-Xlog:gc*`), Slow query log | Tune GC (G1/ZGC), fix index for edge queries |
| **Response takes exactly 30s or 60s** | Client or connection pool timeout | Application logs (`SQLTransientConnectionException`) | Increase pool or reduce transaction duration; check downstream HTTP timeout |
| **CPU at 100%** | Regex backtracking, infinite loop, heavy serialization, GC thrashing | `top -H`, `async-profiler`, Flame graphs | Optimize hot code, optimize regex, fix memory leak |
| **CPU at 5%, Latency High** | Thread blocked on DB, locks, or external API | Thread dump (`jcmd Thread.dump_to_file`) | Remove blocking locks, add connection pool capacity, set timeouts |
| **1 query takes 10ms, but API takes 3s** | Hibernate N+1 issue (running 300 queries) | Hibernate SQL logs, APM trace spans | Use `JOIN FETCH` or `@EntityGraph` |
| **Latency climbs slowly over days until crash** | Memory Leak causing frequent Full GCs | Heap dump (`jcmd GC.heap_dump`), Eclipse MAT | Fix static collection leak, unclosed resources |
| **High latency only on Kubernetes** | Container CPU Throttling | Prometheus `container_cpu_cfs_throttled_periods_total` | Increase Pod CPU limit |

---
*(End of Notes — Ready for Interview Prep and Production Reference)*
