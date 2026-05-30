# JVM GC Tuning

## What It Does

Tuning garbage collection settings to achieve predictable latency targets or maximize throughput. The JVM runs in cycles: allocate in Young Gen, survive Minor GC, promote to Old Gen, eventually collect Old Gen.

## When to Use

- P99 latency spikes from GC "Stop-the-World" pauses
- Throughput collapse under heavy batch load
- Memory pressure in containerized environments
-Latency-critical services (trading, gaming, real-time)

## Diagnosing GC Problems

### GC Logs — Enable First

```bash
# JVM arguments for GC logging
-Xlog:gc*:file=/var/log/gc.log:time,uptime,level,tags
# Or older JDK format
-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:/var/log/gc.log
```

### Parse with GCLogAnalysis / GCEasy

```bash
# Upload to https://gceasy.io or use命令行 tool
java -jar gc-log-visualizer.jar /var/log/gc.log
```

### Key Metrics from GC Logs

```
[C21.531s][info][gc] GC(12) Pause Young (Normal) 4096M->4096M(8192M) 327.0ms
   ↑                          ↑ Young Gen: before->after (total)  ↑ pause time
```

### jmap / jcmd for Live Analysis

```bash
# Heap histogram — live objects
jmap -histo:live <pid> | head -50

# Heap dump for analysis
jmap -dump:format=b,file=heap.hprof <pid>

# Trigger Force GC before histogram (DO NOT use in production)
jcmd <pid> GC.heap_dump /tmp/heap.hprof

# View VM flags
jcmd <pid> VM.flags
```

## GC Algorithm Decision Tree

```mermaid
flowchart TB
    Start["What's your priority?"]
    Start --> Throughput{"Throughput?<br/>(> 500ms pause tolerable)"}
    Start --> Latency{"Balanced Latency?<br/>(pause < 200ms)"}
    Start --> UltraLow{"Ultra-Low Latency?<br/>(< 10ms pause)"}
    Start --> Small{"Very Small Heap?<br/>(< 4GB)"}

    Throughput --> P[Parallel GC<br/>-XX:+UseParallelGC]
    Latency --> G[G1 GC<br/>-XX:+UseG1GC<br/>Default since Java 9]
    UltraLow --> Z[ZGC<br/>-XX:+UseZGC]
    UltraLow --> SH[Shenandoah<br/>-XX:+UseShenandoahGC]
    Small --> Z2[ZGC or Shenandoah<br/>minimal overhead]

    style Throughput fill:#e3f2fd
    style Latency fill:#c8e6c9
    style UltraLow fill:#c8e6c9
    style Small fill:#c8e6c9
```

## ZGC — Sub-Millisecond Pauses

ZGC runs concurrently with application threads, achieving pause times < 1ms regardless of heap size.

```bash
# ZGC configuration
-XX:+UseZGC
-XX:MaxGCPauseMillis=1
-Xms4g -Xmx4g
```

### ZGC-Specific Tuning

```java
// ZGC: Set number of GC threads based on CPU cores
// Auto-detected, but can override:
-XX:ConcGCThreads=8

// ZGC supports class unloading (Java 15+)
-XX:+ClassUnloading

// ZGC doesn't support StringDeduplication
// Use -XX:+UseStringDeduplication only with G1/Parallel
```

### ZGC Throughput Consideration

ZGC trades ~10-15% throughput for low pauses. If throughput is the bottleneck and pauses < 200ms are acceptable, **G1 with tuning** often outperforms ZGC.

## G1 GC — Tunable Pause Target

G1 (Garbage First) is the default since Java 9. It partitions heap into equal-sized regions and allows you to set a maximum pause time goal.

```bash
# G1 base configuration
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200          # Target max pause (not guaranteed)
-XX:G1HeapRegionSize=16M         # Power of 2 between 1MB-32MB

# Advanced tuning
-XX:G1HeapRegionSize=16M                   # Default auto-computed
-XX:G1ReservePercent=10                    # Reserve for promo/GC safety
-XX:InitiatingHeapOccupancyPercent=45      # When to start Concurrent GC
```

### G1 Region Anatomy

```
Heap G1 Regions:
[Eden regions] [Survivor S] [Old regions] [Humongous regions]
↑ Young Gen (fraction of heap)
```

### G1 Troubleshooting

```bash
# Common G1 issues solved
# If Old Gen too full → increase heap or tune -XX:InitiatingHeapOccupancyPercent
# If survivor space too small → adjust -XX:G1NewSizePercent
# If humongous allocations (big objects) → increase region size or reduce object size

# Problem: Frequent GC with no progress (fragmentation)
# Solution: -XX:G1HeapRegionSize=32M (larger regions = fewer humongous)

# Problem: Consistent long pauses
# Solution: -XX:MaxGCPauseMillis=100 -XX:G1HeapRegionSize=8M
```

## Parallel GC — Throughput King

```bash
# Parallel GC for maximum throughput
-XX:+UseParallelGC
-XX:+UseParallelOldGC          # Also use parallel for Old Gen compactions
-Xms8g -Xmx8g                   # Larger heap compensates for STW

-XX:ParallelGCThreads=8         # Default: CPU cores
-XX:ParallelCMSThreads=8        # For CMS (deprecated)
```

## Comparison: All GC Algorithms

| Algorithm | Pause Behavior | Throughput | Heap Size | Java Version |
|-----------|---------------|------------|-----------|--------------|
| Serial | STW, single thread | Lowest | Any | All |
| Parallel (Throughput) | STW, multi-thread | **Highest** | Any | All |
| CMS | Short STW, mostly concurrent | Medium | Medium (~~4GB) | Deprecated |
| G1 | Configurable target | High | **Any** | 9+ default |
| ZGC | **< 1ms**, concurrent | 85-90% | **Any size** | 11+ |
| Shenandoah | **< 1ms**, concurrent | 85-90% | **Any size** | 12+ |

## Container Memory Tuning

```bash
# Critical for containerized environments
# Container-aware JVM (Java 10+):
# -XX:+UseContainerSupport
# -XX:MaxRAMPercentage=75.0     # Tune to cgroup limits
# -XX:MinRAMPercentage=50.0

# Override hardcoded heap
-Xms2g -Xmx2g
-XX:+UseZGC
-XX:MaxRAMPercentage=75.0

# If using large pages with ZGC
-XX:+UseLargePages -XX:+UseZGC
```

## Real-World GC Tuning Scenarios

### Scenario 1: Low-Latency Trading Service

```bash
# Target: < 5ms pause, 99.99% uptime
-XX:+UseZGC
-XX:MaxGCPauseMillis=1
-Xms16g -Xmx16g
-XX:+UseStringDeduplication
-XX:+AlwaysPreTouch           # Commit all memory at startup
-XX:+UseLargePages
-XX:-ZProactive              # Disable proactive GC (ZGC only)

# Monitoring
# jstat -gc -t <pid> 1000ms
# Zing does /metrics/pauses endpoint
```

### Scenario 2: High-Throughput Batch Processor

```bash
# Target: Maximum throughput, pause acceptable
-XX:+UseParallelGC
-XX:+UseParallelOldGC
-Xms16g -Xmx16g
-XX:ParallelGCThreads=16
-XX:MaxGCPauseMillis=1000    # Intentional high — don't tune for latency

# Batching for object allocation control
-Djava.security.egd=file:/dev./urandom
```

### Scenario 3: Containerized Microservice (8GB RAM limit)

```bash
# Kubernetes pod with 8GB memory limit
# JVM detects container limits via cgroup
-XX:+UseG1GC
-Xms2g -Xmx2g                 # Don't use full container RAM
-XX:MaxRAMPercentage=75.0    # Leave headroom for non-heap + OS
-XX:MaxGCPauseMillis=100
-XX:+UseStringDeduplication
-XX:+PrintGCDetails

# Key: Always set explicit Xms/Xmx not just %
# The % is applied to detected container memory
```

## Heap Memory Leak Detection Checklist

```bash
# 1. Baseline: Get heap histogram
jmap -histo:live <pid> | sort -k 2 -n -r | head -30

# 2. Check for growing collections
# Run twice, 1 hour apart, compare sizes

# 3. Common causes:
# - Unbounded caches (Map with no eviction)
# - Listeners/observers not deregistered
# - ThreadLocal not cleared
# - WeakReference/SoftReference cleared too slowly
# - Large logs accumulated in memory (logging buffer)

# 4. Tools
# - async-profiler: Allocation profiling
# - Java Flight Recorder (JFR): Continuous profiling
# - Eclipse MAT: Heap dump analysis
# - YourKit: GUI profiler
```

## Key Insight

> **Tune for your latency target, not absolute performance.** G1 with `-XX:MaxGCPauseMillis=10` may actually **_reduce_** throughput vs stock settings because it initiates GC more frequently to stay under the target. The right tuning depends on your SLA, not benchmarks.

## Common Mistakes

| Mistake | Why It's Bad | Correct Approach |
|---------|-------------|------------------|
| `-Xms == -Xmx` (no growth) | Prevents ergonomics from tuning | Let heap grow; use `%` limits |
| `-XX:+UseSerialGC` in production | Order-of-magnitude slower | Use G1/ZGC |
| Leaving PrintGCDetails on | Performance overhead | Use only when diagnosing |
| `jmap -histo:live` in prod | Forces Full GC | `jmap -histo` without `:live` |
| Ignoring Metaspace | Can cause OOM in Java 8 apps on PermGen | `-XX:MaxMetaspaceSize=512m` (Java 8) |
