# GC Algorithms Comparison

## What It Does

Comparing garbage collection algorithms — G1, ZGC, Shenandoah, Parallel, CMS. Each has different tradeoffs between pause times, throughput, and memory overhead.

## Why It Matters

Wrong GC = poor performance or Latency spikes:

```mermaid
flowchart TB
    subgraph Algorithms["GC Algorithms"]
        Serial["Serial GC<br/>100ms+ pauses"]
        Parallel["Parallel GC<br/>10-100ms pauses<br/>Throughput focus"]
        G1["G1 GC<br/>1-10ms pauses<br/>Balanced (default)"]
        ZGC["ZGC<br/>sub-ms pauses<br/>Low latency"]
        Shenandoah["Shenandoah<br/>Low pauses<br/>Concurrent GC"]
    end

    subgraph UseCases["Match to Use Case"]
        Batch["Batch → Parallel GC"]
        Trading["Trading → ZGC"]
        General["General → G1"]
        Container["Container → ZGC/Shenandoah"]
    end

    Serial --- Batch
    Parallel --- Batch
    G1 --- General
    ZGC --- Trading
    ZGC --- Container
    Shenandoah --- Container

    style Serial fill:#ffcdd2
    style Parallel fill:#ffe0b2
    style G1 fill:#c8e6c9
    style ZGC fill:#c8e6c9
    style Shenandoah fill:#c8e6c9
```

## Algorithm Comparison

```bash
# G1 (Garbage First) - Default since Java 9
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200     # Target max pause
-XX:G1HeapRegionSize=4m      # 1MB-32MB regions

# ZGC (Z Garbage Collector) - Low latency
-XX:+UseZGC
-XX:MaxGCPauseMillis=5       # Sub-millisecond target
-XX:+ClassUnloading          # Class unloading enabled
# Note: ZGC in Java 21+ supports generational mode

# Shenandoah - Low pause, different algorithm than ZGC
-XX:+UseShenandoahGC
-XX:MaxGCPauseMillis=5

# Parallel GC - Throughput focused
-XX:+UseParallelGC
-XX:ParallelGCThreads=8
```

## ZGC Deep Dive

```java
// ZGC characteristics:
// - Concurrent: Runs concurrently with application threads
// - Paralled: Uses multiple threads
// - Compacting: Reduces memory fragmentation
// - Low pause: < 1ms pause time design
// - Large heap support: Up to 16TB (Java 21+)

// When to use ZGC:
public class ZgcUseCase {
    // Low-latency requirements
    // < 10ms pause unacceptable: trading, gaming, real-time
    // Large heaps (> 32GB)
    // Containers with large memory
}

// ZGC performance characteristics:
// Pause times: ~0.5ms regardless of heap size
// Throughput: ~5-10% lower than G1
// Memory overhead: ~10% more for forwarding pointers
```

## G1 Deep Dive

```java
// G1 characteristics:
// - Regions: Heap divided into regions (1MB-32MB)
// - Mixed collections: Collects young + old regions
// - Predictive: Uses past collection data to predict times
// - Compacting: Handles large heaps with compaction

// When to use G1:
public class G1UseCase {
    // General-purpose applications
    // Balance between latency and throughput needed
    // Heap sizes 4GB-32GB
    // Java versions before 21
}

// G1 tuning
-XX:G1HeapRegionSize=4m              # Match workload
-XX:MaxGCPauseMillis=200              # Don't set too aggressive
-XX:G1ReservePercent=10              # Reserve for concurrent collections
```

## Shenandoah Comparison

```java
// Shenandoah characteristics:
// - Concurrent: Like ZGC, runs with app threads
// - Brooks pointers: Uses indirection for forwarding
// - No region concept: Different heap management
// - Liveness data: Uses load barrier for GC state

// ZGC vs Shenandoah differences:
/*
| Aspect          | ZGC                  | Shenandoah         |
|----------------|---------------------|-------------------|
| Pause behavior | < 1ms, concurrent   | < 1ms, concurrent |
| Heap limits    | 16TB (21+), 4TB    | Virtually unlimited|
| CPU overhead   | ~10%                | ~20%              |
| Memory overhead| ~10% (forward ptrs)| ~10-15% (Brooks)  |
| JDK support    | Java 11+            | Java 12+          |
| Concurrent class| Yes (Java 21+)     | Experimental      |
*/
```

## Key Insight

> **Java 21+ makes ZGC the default for containers.** Use ZGC or Shenandoah for latency-sensitive workloads. Use G1 for general-purpose where pause times under 200ms are acceptable. Parallel is only for batch processing where throughput matters most.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Serial GC in production | Long pause times | Use G1 or ZGC |
| Too aggressive pause target | Overhead, no improvement | Set realistic targets |
| Not tuning region size | G1 inefficiency | Tune G1HeapRegionSize |
| Using old GC for new requirements | Unnecessary pause times | Re-evaluate with new JDK |
| Ignoring GC logs | Don't know GC behavior | Enable -Xlog:gc* |
