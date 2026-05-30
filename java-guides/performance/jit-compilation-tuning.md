# JIT Compilation Tuning

## What It Does

Optimizing Java Just-In-Time compilation for better runtime performance. JIT compiles hot code paths to native machine code, and tuning can significantly improve throughput.

## Why It Matters

JIT compilation is free performance you might be losing:

```
Default JIT Behavior:
-JVM starts → Interpreted execution
            → Profiler identifies hot methods
            → JIT compiles hot methods (background)
            → Compiled code executes

Problems:
1. Startup: JIT doesn't complete before app starts = slow startup
2. Warmup: JIT overhead during early traffic
3. Compilation limit: Too many threads competing
4. Method inlining issues: Bigger methods not inlined
```

## JIT Configuration

```bash
# JVM flags for JIT optimization

# Tiered compilation (default in Java 8+)
-XX:+TieredCompilation
-XX:TieredStopAtLevel=1  # Compile quickly, optimize later

# Compilation thresholds
-XX:CompileThreshold=10000  # Invocations before compiling (default 10000)
-XX:ujan:CompileThreshold=10000  # Same forTieredCompilation

# Method inlining
-XX:+Inline  # Enable inlining
-XX:MaxInlineLevel=35  # Max call depth to inline
-XX:MaxInlineMethodSize=35  # Max method size to inline
-XX:MinInliningThreshold=250  # Min invocation count before considering

# Escape analysis (enables stack allocation)
-XX:+DoEscapeAnalysis
```

## Flight Recorder for JIT Analysis

```bash
# Enable JIT compilation events in JFR
java -XX:+UnlockCommercialFeatures \
     -XX:+FlightRecorder \
     -XX:StartFlightRecording=filename=compilation.jfr,duration=60s \
     -XX:FlightRecorderOptions=repository=/var/log/jfr \
     -XX:+DebugDirectlyInvokeJVMTIFunction=true \
     -XX:+PrintCompilation \
     myapp.jar
```

```java
// Programmatic JFR for compilation
@Service
public class JitAnalysisService {
    private final FlightRecorderService recorder;

    @EventListener
    public void onCompilationEvent(JFRJvmtiFrameEvent event) {
        // log.info("Method {} compiled at level {}",
        //     event.getMethodName(),
        //     event.getCompileLevel());
    }
}
```

## Profiling JIT Decisions

```bash
# Print inlining decisions
java -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintCompilation \
     -XX:+PrintInlining \
     -XX:LogFile=/tmp/jit.log \
     myapp.jar

# Analyze log:
#   67   3  java.lang.String::charAt (3 bytes)
#   Without inlining: method too small
#
#  1234   4  com.example.OrderService::getOrder (45 bytes)
#   @ 2   somewhereSpecial called too frequently (call_site_id=...)
#   @ 4   otherMethod is not reached -> not inlining
```

## Key Methods for Hot Paths

```java
@Service
public class HotPathOptimization {
    // JIT-friendly: final methods more likely to be inlined
    public final int calculateTotal(int[] values) {
        int sum = 0;
        for (int v : values) {
            sum += v;
        }
        return sum;
    }

    // JIT-friendly: simple object allocation
    public OrderDTO toDTO(Order order) {
        return new OrderDTO(
            order.getId(),
            order.getName(),
            order.getStatus()
        );
    }

    // JIT-hostile: boxing/unboxing in loop
    public long sumWithBoxing(List<Integer> values) {
        long sum = 0L;
        for (Integer v : values) {  // Boxing on each iteration
            sum += v;  // Unboxing
        }
        return sum;
    }

    // Better: primitive array or specialized collection
    public long sumPrimitive(long[] values) {
        long sum = 0L;
        for (long v : values) {
            sum += v;
        }
        return sum;
    }
}
```

## Key Insight

> **JIT tuning matters most for long-running services with consistent traffic.** For short-lived processes or low-traffic services, the JIT overhead isn't worth the effort. Start with TieredCompilation, use JFR to identify hotspots, and let the JIT do its job for frequently called methods.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Too low CompileThreshold | Overhead from excessive compilation | Default is often optimal |
| Too high CompileThreshold | Not enough warmup | Start with default |
| Disabling TieredCompilation | Slow warmup | Use TieredCompilation |
| Not using JFR/PrintCompilation | Don't know what's happening | Profile before tuning |
| Premature optimization | Complex code for minimal gain | Profile first, tune hot paths |
