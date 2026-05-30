# JVM Memory Model Core Concepts

## Heap Structure: Old Gen → Metaspace

Understanding JVM memory layout is critical for performance tuning and debugging memory issues in production Java applications.

### Heap Memory Regions

```mermaid
flowchart TB
    subgraph JVM["JVM Process Memory"]
        subgraph Heap["Heap (object storage)"]
            subgraph YoungGen["Young Generation"]
                E[Eden Space<br/>new objects]
                S0[Survivor S0]
                S1[Survivor S1]
            end
            OldGen["Old Generation<br/>(Tenured)<br/>long-lived objects"]
        end
        Meta["Metaspace<br/>class metadata<br/>method info"]
    end

    E --> S0
    E --> S1
    S0 <--> S1
    S0 --> OldGen
    S1 --> OldGen

    style Heap fill:#e3f2fd
    style YoungGen fill:#c8e6c9
    style OldGen fill:#ffe0b2
    style Meta fill:#fce4ec
```

### What Each Region Does

| Region | Purpose | GC Behavior |
|--------|---------|-------------|
| **Eden** | Allocates new objects | Minor GC collects here |
| **Survivor (S0/S1)** | Holds objects that survived Minor GC | Objects copy between S0↔S1 |
| **Old Generation** | Long-lived objects | Major/Full GC runs less frequently |
| **Metaspace** | Stores class metadata, method info, JIT compiled code | NOT garbage collected — controlled by class loader lifecycle |

### Why This Matters

- **Young Gen → Old Gen**: Objects that survive multiple Minor GC cycles get promoted to Old Gen. If objects accumulate unexpectedly in Old Gen, it signals memory leaks or improper object lifecycle management.

- **Metaspace replaced PermGen (Java 8+)**: PermGen was fixed-size and caused `OutOfMemoryError: PermGen space` errors. Metaspace is allocated off-heap and grows dynamically, limited only by available system memory (controlled by `-XX:MaxMetaspaceSize`).

### Common GC Algorithms

| Algorithm | Pause Behavior | Use Case |
|-----------|----------------|----------|
| **Serial** | Stop-the-World, single thread | Single-threaded apps, debugging |
| **Parallel/Throughput** | STW, multi-threaded | Batch processing, throughput-focused |
| **G1 (Garbage First)** | Configurable pause target | Balanced latency/throughput (default in Java 9+) |
| **ZGC** | Sub-millisecond, concurrent | Low-latency applications |
| **Shenandoah** | Similar to ZGC, different internals | Low-latency with different trade-offs |

### Production JVM Arguments

```bash
# Heap sizing
-Xms4g -Xmx4g                      # Heap size (min and max)

# GC selection
-XX:+UseZGC                         # ZGC for low latency
-XX:+UseG1GC                        # G1 as alternative

# Memory optimization
-XX:+UseStringDeduplication         # Reduce string memory footprint
-XX:MaxGCPauseMillis=10           # Target max pause time
-XX:+AlwaysPreTouch                # Commit all memory at startup
-XX:+UseLargePages                # Large page support for heap

# Metaspace (if needed)
-XX:MaxMetaspaceSize=512m          # Limit Metaspace growth
```

### Practical Troubleshooting

```bash
# Check heap histogram
jmap -histo:live <pid> | head -50

# Dump heap for analysis
jmap -dump:format=b,file=heap.hprof <pid>

# View GC logs
-XX:+PrintGCDetails -Xloggc:gc.log
```

### Key Insight

> The arrow **"Old Gen → Metaspace"** in the handbook comment highlights the memory flow from tenured objects to class metadata space. In practice, these are separate regions — objects live in Old Gen, class metadata lives in Metaspace. The comment likely emphasizes the transition to Metaspace as the replacement for the legacy PermGen.
