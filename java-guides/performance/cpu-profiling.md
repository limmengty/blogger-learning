# CPU Profiling

## What It Does

Techniques for identifying what code consumes CPU time and where hotspots are. CPU profiling answers "why is my application slow?" by showing where execution time is spent.

## Why It Matters

Without CPU profiling, optimization is guesswork:

```mermaid
flowchart TB
    subgraph Without["X Without CPU Profiling (Guesswork)"]
        W1["Application is slow"] --> W2["Guess: Database?"]
        W2 --> W3["Optimize indexes"]
        W3 --> W4["Still slow"]
        W4 --> W5["Guess: GC?"]
        W5 --> W6["Tune GC"]
        W6 --> W7["Still slow"]
        W7 --> W8["... weeks of guessing"]
    end

    subgraph With["Check With CPU Profiling (Targeted)"]
        P1["Application is slow"] --> P2["Profile"]
        P2 --> P3["getOrder() takes 40% CPU"]
        P3 --> P4["Fix: batch query"]
        P4 --> P5["40% improvement<br/>Done in 1 day"]
    end

    Without --> With

    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

## Profiling Methods

### 1. Async Profiler (Production Safe)

```bash
# Install async-profiler
# CPU sampling every 10ms
./profiler.sh -d 60 -e cpu -o collapsed \
  --classfilter=com.example.order.* \
  -f /tmp/profile.svg 12345

# Generates flame graph SVG
```

### 2. JFR (Java Flight Recorder)

```java
@Configuration
public class JfrProfilingConfig {
    @Bean
    public RecordingOptions recordingOptions() {
        return RecordingOptions.builder()
            .destination(Paths.get("/var/log/app/profile.jfr"))
            .settings(Map.of(
                "jdk CPuIProfiling=virtualized",  // JFR based profiling
                "methodProfiling=objectAllocation",
                "profilingDuration=60s"
            ))
            .build();
    }

    @Bean
    public ExecutorServiceRecording recording(RecordingOptions options) {
        return Executors.newSingleThreadExecutor();
    }
}

// Programmatically start/stop
@Service
public class JfrProfiler {
    private FlightRecorderService recorder;

    public void startRecording(String name) {
        recorder.startRecording(name, Duration.ofMinutes(1));
    }

    public void stopRecording(Path output) {
        Recording recording = recorder.stopRecording();
        recording.dump(output);
    }
}
```

## Flame Graph Analysis

```java
// Common hotspot patterns in code:

// Pattern 1: N+1 loop in hot path
void processOrders(List<UUID> orderIds) {
    for (UUID id : orderIds) {  // Hot loop
        Order order = orderRepository.findById(id);  // N queries
        processOrder(order);
    }
}
// Fix: use findByIdIn(ids) with batch query

// Pattern 2: String concatenation in loop
for (int i = 0; i < 10000; i++) {
    result += process(i);  // Creates 10000 StringBuilder/strings!
}
// Fix: use StringBuilder or join()

// Pattern 3: Boxing/unboxing in tight loop
for (Integer value : values) {  // Auto-boxing
    sum += value;  // Unboxing
}
// Fix: Use primitive long[] or specialized collection
```

## IDE Profiler Integration

```bash
# IntelliJ IDEA Profiler
# Run → Profile (or Ctrl+Alt+F5)
# CPU sampling: 1ms interval
# Shows:
# - Call tree (where time spent)
# - Hot spots (method with most own time)
# - Flame graph (visual call stack)
```

### Hot Spot Identification

```
Own Time: Time spent in method itself (not children)
Total Time: Time in method + all children

Example for getOrder():
getOrder() - Own: 2000ms, Total: 5000ms
  └── findById() - Own: 500ms, Total: 500ms
  └── enrich() - Own: 1500ms, Total: 2000ms
       └── fetchImage() - Own: 500ms, Total: 500ms

If own time is high:
  → The method itself is slow (algorithmic issue)

If total time is high but own time is low:
  → Time is spent in children (nested calls)
```

## JIT Compilation Impact

```java
// JIT warmup - code runs slower until compiled
@Service
public class WarmupDemo {
    private volatile boolean warmedUp = false;

    @PostConstruct
    public void warmup() {
        // Trigger JIT compilation for hot methods
        for (int i = 0; i < 10000; i++) {
            hotPath(i);  // Force compilation
        }
        warmedUp = true;
    }

    @Benchmark
    public Object hotPath(int input) {
        // This method will be JIT compiled after warmup
        return complexCalculation(input);
    }
}

// -XX:CompileCommand=print,*HotPath*  → Print compiled assembly
```

## Key Insight

> **CPU profiling shows where time is spent, not where bugs are.** A hotspot consuming 40% of CPU might be doing important work correctly — optimization should target the hot spots where improvement matters most. Always measure before and after.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Profiling production without warning | Resource contention | Use async-profiler, low overhead |
| Confusing own time vs total time | Wrong optimization target | Understand call tree |
| Optimizing cold code | No measurable impact | Only optimize hot paths |
| Premature optimization | Complex code | Profile first, then optimize |
| Not measuring after | Don't know if improved | Always measure impact |
