# Memory Leak Detection

## What It Does

Techniques for detecting and diagnosing memory leaks in Java applications. Covers heap dumps, profiling, common leak patterns, and leak diagnostics.

## Why It Matters

Memory leaks cause slow degradation:

```
Memory Leak Pattern:
Application starts → 256MB heap used
                   → Gradually grows over days/weeks
                   → OOM crashed
                   → Must restart

Without leak detection:
- OOM → Panic → Restart → Happens again
- No understanding of leak cause

With leak detection:
- OOM approaching → Alertbefore crash
- Heap dump analysis → Root cause identified → Fix
```

## Heap Dump Analysis

```bash
# Trigger heap dump on OOM
java -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=/var/log/heapdump.hprof \
     myapp.jar

# Or trigger manually via jmap
jmap -dump:format=b,file=/tmp/heapdump.hprof <PID>

# Analyze with jhat
jhat /tmp/heapdump.hprof
# Then open http://localhost:7000 for browser analysis

# Or with VisualVM
visualvm --heapdump /tmp/heapdump.hprof
```

## Common Leak Patterns

```java
// Pattern 1: Static collections
public class StaticCollectionLeak {
    private static final Map<String, Object> cache = new HashMap<>();

    public void addToCache(String key, Object value) {
        // BAD: Never cleaned
        cache.put(key, value);
    }

    // FIX: Use WeakHashMap if entries should be GC-eligible
    private static final Map<String, WeakReference<Object>> safeCache =
        new WeakHashMap<>();
}

// Pattern 2: Listener/observer leaks
public class ListenerLeakExample {
    private final EventBus eventBus = new EventBus();
    private final List<MyListener> listeners = new ArrayList<>();

    public void addListener(MyListener listener) {
        listeners.add(listener);  // Never removed
        eventBus.register(listener);  // Never unregistered
    }

    // FIX: Always unregister in shutdown or use weak references
    public void removeListener(MyListener listener) {
        listeners.remove(listener);
        eventBus.unregister(listener);
    }
}

// Pattern 3: ThreadLocal without removal
public class ThreadLocalLeak {
    private static final ThreadLocal<Connection> connectionHolder =
        new ThreadLocal<>();

    public void process() {
        connectionHolder.set(getConnection());
        // If connectionHolder.remove() not called, thread pool leaks connections
    }

    // FIX: Always call remove() in finally block
    public void processSafe() {
        try {
            connectionHolder.set(getConnection());
            // do work
        } finally {
            connectionHolder.remove();
        }
    }
}
```

## Diagnostic Commands

```bash
# Check heap usage
jmap -heap <PID>
# Output shows:
# - Heap configuration (size, GC algorithm)
# - Heap usage summary
# - Old Gen and Young Gen usage

# Check object statistics
jmap -histo <PID>
# Shows class-by-class object counts:
#  num     #instance         #bytes  class name
#  ----    ---------         -----   -------------
#  1:       123456           8765432 [Ljava.lang.Object;

# Top memory consumers
jmap -histo <PID> | head -50

# Check class loader statistics  
jmap -clstats <PID>
```

## MAT (Memory Analyzer Tool)

```java
// Common MAT analyses:
// 1. Dominator Tree: Shows who keeps what in memory
// 2. Leak Suspects: Automatic detection of likely leaks
// 3. Histogram: Object counts by class
// 4. OQL: SQL-like queries on heap dump

// OQL examples:
SELECT * FROM java.util.HashMap WHERE size > 100
SELECT p FROM java.lang.Thread p WHERE getAllStackTraces().size() > 10
SELECT s FROM java.lang.String s WHERE s.value.length > 1000
```

## Spring-Specific Leaks

```java
// Spring bean circular reference leak (rare but happens)
// Spring WebFlux reactor threadLocal leak
// HikariCP connection pool leaks

@Service
public class WebClientLeakFix {
    private final WebClient webClient;

    @PostConstruct
    public void init() {
        this.webClient = WebClient.builder()
            .baseUrl("http://api.example.com")
            .filter((req, next) -> {
                // Don't store request-specific data in WebClient
                String traceId = MDC.get("traceId");
                return next.exchange(req)
                    .contextWrite(ctx -> ctx.put("traceId", traceId));
            })
            .build();
    }
}
```

## Key Insight

> **Most Java memory leaks are from collections, listeners, or threads.** Static collections that grow unbounded, unregistered listeners, and ThreadLocals not cleaned up are the top causes. Use WeakHashMap for cache entries that should be GC'd when not strongly referenced.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Static Map in production | Unbounded growth | WeakHashMap or LRU cache |
| Not cleaning ThreadLocal | Thread pool leaks objects | Always remove() in finally |
| Anonymous inner classes holding references | Hidden references to outer | Use static inner classes |
| Large object cache | OOM | Set max size with eviction |
| No heap dump on OOM | Can't diagnose | HeapDumpOnOutOfMemoryError |
