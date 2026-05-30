# JVM Flags Reference

## What It Does

Comprehensive reference for important JVM flags organized by category. Quick lookup for debugging, performance tuning, and troubleshooting.

## Why It Matters

JVM has 1000+ flags — this is a curated reference:

```
Common categories:
1. Memory: -Xms, -Xmx, -XX:MaxMetaspaceSize
2. GC: -XX:+UseG1GC, -XX:+UseZGC
3. Threading: -XX:ParallelGCThreads
4. I/O: -XX:+UseConcMarkSweepGC
5. Profiling: -XX:+PrintGC, -XX:+Use特 profiling
```

## Memory Flags

```bash
# Heap size
-Xms2g           # Initial heap size
-Xmx2g           # Maximum heap size
-Xmn256m         # Young generation size
-XX:MaxMetaspaceSize=256m  # Max Metaspace

# Heap more predictable via ergonomics
-XX:+UseG1GC
-XX:G1HeapRegionSize=4m
-XX:MaxGCPauseMillis=200

# Off-heap
-XX:MaxDirectMemorySize=512m
```

## GC Flags

```bash
# G1 GC (default in Java 9+)
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
-XX:G1HeapRegionSize=4m
-XX:InitiatingHeapOccupancyPercent=45

# ZGC (low-latency)
-XX:+UseZGC
-XX:MaxGCPauseMillis=5
-XX:+ClassUnloading
-XX:+ClassUnloadingWithConcurrentMark

# Shenandoah (low-latency, different algorithm)
-XX:+UseShenandoahGC

# Parallel GC (throughput)
-XX:+UseParallelGC
-XX:ParallelGCThreads=8
```

## Logging Flags

```bash
# GC logging
-Xlog:gc*=info
-XX:+PrintGC
-XX:+PrintGCDetails
-XX:+PrintGCTimeStamps
-XX:+PrintGCApplicationConcurrentTime  # Time between stop-the-world pauses

# Class loading
-Xlog:class+load=level,threadid
-XX:+TraceClassLoading
-XX:+TraceClassUnloading

# JIT compilation
-XX:+PrintCompilation
-XX:+PrintInlining
-XX:LogFile=/tmp/jit.log
```

## Threading Flags

```bash
# Thread stack size
-Xss1m           # Thread stack size (1MB default)

# Thread pool
-XX:ParallelGCThreads=8
-XX:ConcGCThreads=4

# Virtual threads (Java 21+)
-XX:+VirtualThreads
-XX:VirtualThreadLeakPreventionThreshold=1000
```

## Debugging Flags

```bash
# Heap dump
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/heapdump.hprof
-XX:+CrashOnOutOfMemoryError  # Force crash for diagnostic

# Assertion
-enableassertions
-ea:com.example...

# Flight Recorder
-XX:+UnlockCommercialFeatures
-XX:+FlightRecorder
-XX:FlightRecorderOptions=repository=/var/log/jfr
```

## Key Insight

> **Start with JVM defaults unless you have evidence to change.** Most flags exist for specific use cases. Use -Xlog:gc* to understand GC behavior before tuning. JFR provides the best data for production JVM tuning.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| -Xms = -Xmx not set | Heap resize pauses | Set equal values |
| Too small heap | OOM, swapping | Profile, set appropriate max |
| Too many GC flags | Conflicting assumptions | Start simple, add flags with evidence |
| Copy-paste from blog | What works elsewhere may not work here | Measure, don't guess |
