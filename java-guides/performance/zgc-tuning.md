# ZGC (Z Garbage Collector) Deep Dive

## What It Does

A scalable, low-latency garbage collector designed for applications requiring minimal GC pauses (typically under 1ms), regardless of heap size.

## Why It Matters

```mermaid
flowchart LR
    subgraph G1["X G1 GC (Large Heap)"]
        A1[Application]
        G1a["GC pause 100-500ms"]
        G1b["GC pause 100-500ms"]
        G1c["GC pause 100-500ms"]
        A1 --> G1a --> G1b --> G1c
    end

    subgraph ZGC["Check ZGC"]
        A2[Application]
        Z1["sub-ms pause"]
        Z2["sub-ms pause"]
        Z3["sub-ms pause"]
        Z4["sub-ms pause"]
        A2 --> Z1 --> Z2 --> Z3 --> Z4
    end

    style G1 fill:#ffcdd2
    style ZGC fill:#c8e6c9
```

## Configuration

```yaml
# JVM flags for ZGC
-xx:+UseZGC
-xx:+ZGenerational  # ZGC generational mode (Java 21+)
-xx:MaxGCPauseMillis=1
-xx:+IgnoreUnrecognizedVMOptions

# Heap sizing
-xx:ZHeapSize=8G
-xx:+UseLargePages  # Better performance with large heaps

# Concurrency settings
-xx:ConcGCThreads=8  # Number of GC threads (auto-detected if not set)
```

## ZGC Phases

```
Marking (concurrent):
- ZGC marks live objects without stopping the world
- Uses load barriers (read barrier + coloring)
- Takes ~100ms but application continues

Relocation (concurrent):
- Moves objects to new memory locations
- Updates references using forwarding pointers
- Non-relocating vs relocating collections

Remapping (concurrent):
- Updates all references to relocated objects
- Uses remember sets to track cross-region references
```

## Generational ZGC (Java 21+)

```yaml
# Generational ZGC (new in Java 21) - even better for most workloads
-xx:+UseZGC
-xx:+ZGenerational

# Why generational?
# Young generation = short-lived objects (most allocations)
# Old generation = long-lived objects
# Most collection work happens in young generation = faster
```

## Java 21 Improvements

```
ZGC Improvements in Java 21:
1. Generational ZGC (ZGenerational)
   - Two generations: young and old
   - ~50% less memory overhead
   - ~40% lower latency
   - Default mode in Java 21+

2. Faster marking
   - Improved concurrent reference processing
   - ~10% faster

3. Uncommit unused memory
   - ZGC can now return unused heap to OS
   - Better for containers with varying load
```

## Monitoring ZGC

```bash
# Enable ZGC logging
-XX:+PrintGC
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
-Xlog:gc*:file=gc.log

# Or modern logging
-Xlog:gc=info:file=gc.log:time,uptime:filecount=5,filesize=10M
```

### GC Log Entry Example

```
[2024-01-15T10:30:00.123+0000] ZGC GC(100) Pause Young (Normal) (Young)
  Garbage Collection: 512M->0M(8192M) 0.5ms
```

### JMX Monitoring

```java
@Component
public class ZGCMetrics {
    private final MBeanServer mBeanServer;

    public Map<String, Object> getZGCStats() {
        try {
            ObjectName name = new ObjectName("java.lang:type=GarbageCollector,name=ZGC*");
            Set<ObjectInstance> instances = mBeanServer.queryMBeans(name, null);

            Map<String, Object> stats = new HashMap<>();
            for (ObjectInstance instance : instances) {
                TabularDataSupport data = (TabularDataSupport)
                    mBeanServer.getAttribute(instance.getObjectName(), "LastGcInfo");
                // Extract GC statistics
            }
            return stats;
        } catch (Exception e) {
            return Map.of();
        }
    }
}
```

## Comparison with Other GCs

| GC | Max Pause | Avg Pause | Throughput | Heap Size |
|----|-----------|-----------|------------|----------|
| ZGC (gen) | < 1ms | < 0.5ms | Highest | Any (tested to 16TB) |
| G1 | 100-500ms | 10-50ms | High | Up to 64GB |
| Shenandoah | < 10ms | < 1ms | High | Any |
| ZGC (old) | < 1ms | < 0.5ms | High | Any |

## Key Insight

> ZGC is the go-to GC for applications requiring consistent latency (trading, gaming, real-time). With Generational ZGC in Java 21+, you get both low latency AND high throughput. Use `-xx:+UseZGC -xx:+ZGenerational` as your starting point for latency-sensitive applications.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Using ZGC without ignoring UnrecognizedVMOptions | Warning spam in logs | Add +IgnoreUnrecognizedVMOptions |
| Setting MaxGCPause too low | GC uses too many resources | Let ZGC auto-tune, or set 2-5ms |
| Too many GC threads | Context switching | Let ZGC auto-configure |
| Using ZGC with small heaps | Overhead doesn't pay off | Use G1 for heaps < 4GB |
| Not enabling large pages | Performance not optimal | Enable with +UseLargePages |