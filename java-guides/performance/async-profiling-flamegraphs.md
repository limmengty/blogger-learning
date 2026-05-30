# Async Profiling with Flame Graphs

## What It Does

Using async-profiler to generate flame graphs that visualize CPU consumption across the entire call stack. Helps identify performance bottlenecks and hot code paths.

## Why It Matters

Traditional profiling gives tables of methods — flame graphs give intuition:

```mermaid
flowchart TB
    subgraph Traditional["Traditional Profile (Table)"]
        T1["Method                    Own    Total"]
        T2["OrderService.getOrder()  5000ms  8000ms"]
        T3["ProductService.findAll() 3000ms  3000ms"]
        Note1["Hard to understand call hierarchy"]
    end

    subgraph FlameGraph["Flame Graph (Visual)"]
        FG1["main"]
        FG2["OrderService.getOrder<br/>(Tall = hot)"]
        FG3["ProductRepo.findAll"]
        FG4["CustomerService.find"]
        FG5["JDBC query"]
        FG6["socketRead"]
        FG1 --> FG2 --> FG3
        FG2 --> FG4 --> FG5 --> FG6
        Note2["Width = proportion of time<br/>Easy to see call stack"]
    end

    style Traditional fill:#ffcdd2
    style FlameGraph fill:#c8e6c9
```

## Installation

```bash
# Download async-profiler
wget https://github.com/async-profiler/async-profiler/releases/download/2.9/async-profiler-2.9-linux-x64.tar.gz
tar -xzf async-profiler-2.9-linux-x64.tar.gz

# Attach to running Java process
./profiler.sh -d 60 -e cpu <PID> -f profile.html

# Or profile entire system for 60 seconds
./profiler.sh -d 60 -e cpu -o flamegraph.svg
```

## Generating Flame Graphs

```bash
# CPU profiling
./profiler.sh -d 30 -e cpu -o flamegraph.svg $(pgrep -f myapp)

# Memory profiling (allocations)
./profiler.sh -d 30 -e alloc -o flamegraph.svg $(pgrep -f myapp)

# Lock profiling
./profiler.sh -d 30 -e lock -o lockgraph.svg $(pgrep -f myapp)

# Wall-clock profiling (real time, not CPU)
./profiler.sh -d 30 -e wall -o flamegraph.svg $(pgrep -f myapp)
```

## Interpreting Flame Graphs

```
         [jvm]=[kernel]=[application]       [jvm]=[kernel]=[application]
              │                                  │
    ┌─────────┴──────────┐               ┌────────┴────────┐
    │    [OrderService]  │               │  [OrderService] │
    │         │          │               │       │         │
    │  ┌──────┴──────┐   │               │  ┌───┴───┐     │
    │  │Product find │   │               │  │Sleep  │     │ ← Wide = lots of time
    │  └─────────────┘   │               │  └───────┘     │
    │         │          │               │               │
    │  ┌──────┴──────┐   │               │               │
    │  │JDBC query   │   │               │               │
    │  │(database)   │   │               │               │
    │  └─────────────┘   │               │               │
    ▼                              ▼
CPU Burning                        I/O Waiting
(needs optimization)                (connection tuning)
```

## Filtering and Analysis

```bash
# Only include classes from specific package
./profiler.sh -d 30 -e cpu --filter=com.example.order.* -f profile.html $(PID)

# Exclude JVM internal methods
./profiler.sh -d 30 -e cpu --exclude=jvm,native -f profile.html $(PID)

# Show only top 20 stacks
./profiler.sh -d 30 --output=top=20 -f top.txt $(PID)
```

## Key Insight

> **Flame graphs show WHERE time is spent, not WHERE problems are.** The tallest stacks are the hottest paths. Focus optimization effort there first. Multiple flame graphs at different times show consistency of hot paths.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Profiling short-lived processes | Not enough data | Profile for enough time |
| Confusing CPU time vs wall-clock | Misleading graphs | Use -e cpu for CPU, -e wall for wait |
| Ignoring kernel time | Miss blocking I/O | Check [kernel] stacks |
| Profiling production without warning | Resource contention | Schedule low-traffic periods |
