# PostgreSQL Advisory Lock

## What It Does

Database-level locks that aren't tied to table rows. Applications use these for coordinating across sessions, implementing task queues, or ensuring singleton behavior — without polluting application data.

## Why It Matters

Regular row locks only work within transactions. Advisory locks work across sessions:

```
Problem: Need to coordinate between sessions without table data
Use case 1: Only one worker should process a queued task
Use case 2: Prevent duplicate batch job execution
Use case 3: Rate limit across all application instances

Without advisory locks:
- Application-level mutex (fails across restarts)
- Table-based locks (requires dummy rows, clutters data)
- External coordination (Redis, ZooKeeper) — adds dependency

With advisory locks:
- PostgreSQL handles coordination
- Works across restarts, machine failures
- No application state needed
```

## Advisory Lock Functions

```sql
-- Acquire exclusive advisory lock (blocks until available)
SELECT pg_advisory_lock(key::bigint);

-- Acquire shared advisory lock (blocks if exclusive held)
SELECT pg_advisory_lock_shared(key::bigint);

-- Try to acquire (non-blocking, returns true/false)
SELECT pg_try_advisory_lock(key::bigint);

-- Release lock
SELECT pg_advisory_unlock(key_name::bigint);

-- Check if lock is held
SELECT pg_advisory_lock_status(key::bigint);
```

## Spring Integration

```java
@Service
public class AdvisoryLockService {
    private final JdbcTemplate jdbcTemplate;

    public AdvisoryLockService(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public <T> T executeWithLock(String lockName, int timeoutSeconds,
                                   Supplier<T> action) {
        long key = hashLockName(lockName);

        acquireLock(key, timeoutSeconds);
        try {
            return action.get();
        } finally {
            releaseLock(key);
        }
    }

    private void acquireLock(long key, int timeoutSeconds) {
        Boolean acquired = jdbcTemplate.execute((Connection conn) -> {
            try (CallableStatement stmt = conn.prepareCall("""
                SELECT pg_advisory_lock(?)
                """)) {
                stmt.setLong(1, key);
                stmt.execute();
                return true;
            } catch (SQLException e) {
                throw new CannotAcquireLockException(
                    "Failed to acquire advisory lock: " + key, e);
            }
        });

        if (Boolean.FALSE.equals(acquired)) {
            throw new LockNotAcquiredException("Lock " + key + " not acquired");
        }
    }

    private void releaseLock(long key) {
        jdbcTemplate.execute("SELECT pg_advisory_unlock(?)", key);
    }

    // Deterministic key from lock name prevents collisions
    private long hashLockName(String name) {
        return Math.abs(name.hashCode());
    }
}
```

## Job Processing with Advisory Locks

```java
@Service
public class JobProcessingService {
    private final JdbcTemplate jdbcTemplate;
    private final AdvisoryLockService lockService;

    @Transactional
    public Optional<Job> try ClaimNextJob(String workerId) {
        // Try to claim any unclaimed job
        List<Job> jobs = jdbcTemplate.query("""
            SELECT * FROM jobs
            WHERE status = 'PENDING'
            ORDER BY created_at
            LIMIT 10
            FOR UPDATE SKIP LOCKED
            """, jobRowMapper);

        for (Job job : jobs) {
            // Try to get advisory lock for this specific job
            if (tryAdvisoryLockForJob(job.getId())) {
                return Optional.of(job);
            }
        }
        return Optional.empty();
    }

    private boolean tryAdvisoryLockForJob(UUID jobId) {
        long key = hashLockName("job:" + jobId);

        Boolean acquired = jdbcTemplate.execute((Connection conn) -> {
            try (CallableStatement stmt = conn.prepareCall("""
                SELECT pg_try_advisory_lock(?)
                """)) {
                stmt.setLong(1, key);
                try (ResultSet rs = stmt.executeQuery()) {
                    return rs.next() && rs.getBoolean(1);
                }
            }
        });

        return Boolean.TRUE.equals(acquired);
    }

    @Transactional
    public void completeJob(UUID jobId) {
        jdbcTemplate.update("UPDATE jobs SET status = 'COMPLETED' WHERE id = ?",
            jobId);
        releaseLock("job:" + jobId);
    }
}
```

## Rate Limiting Across Instances

```java
@Service
public class AdvisoryRateLimiter {
    private final JdbcTemplate jdbcTemplate;
    private final Map<String, Instant> windowStart = new ConcurrentHashMap<>();
    private static final int WINDOW_SECONDS = 60;
    private static final int MAX_CALLS = 100;

    public boolean allow(String operation) {
        String lockName = "rate:" + operation;

        return lockService.executeWithLock(lockName, 1, () -> {
            Instant now = Instant.now();
            Instant window = windowStart.get(lockName);

            if (window == null || window.isBefore(now.minusSeconds(WINDOW_SECONDS))) {
                windowStart.put(lockName, now);
                return true;
            }

            // Too many calls in window - rate limited
            return false;
        });
    }
}
```

## Singleton Task Execution

```java
@Service
public class SingletonScheduler {
    private final AdvisoryLockService lockService;
    private final ScheduledExecutorService executor;

    public void scheduleIfNotRunning(String taskName, Runnable task) {
        executor.submit(() -> {
            try {
                lockService.executeWithLock("singleton:" + taskName, 5, () -> {
                    log.info("Executing singleton task: {}", taskName);
                    task.run();
                    return null;
                });
            } catch (CannotAcquireLockException e) {
                log.debug("Task {} already running on another instance", taskName);
            }
        });
    }
}
```

## Avoiding Lock Conflicts

```java
@Service
public class LockNameResolver {
    private final Map<String, Long> cache = new ConcurrentHashMap<>();

    // Reserve a namespace for your application
    private static final long NAMESPACE = 1000L << 32;  // Upper 32 bits

    public long resolve(String lockName) {
        return cache.computeIfAbsent(lockName, name -> {
            // Combine namespace with hashed lock name
            // Ensures locks don't collide with other applications
            long hash = Hashing.murmur3_128().hashString(name, UTF_8).asLong();
            return NAMESPACE | (Math.abs(hash) & 0xFFFFFFFFL);
        });
    }
}
```

## Key Insight

> **Advisory locks are the simplest distributed coordination primitive when you're already using PostgreSQL.** No external systems, no application state, no dummy rows. The trade-off is that PostgreSQL must be the coordinator — if PostgreSQL is down, advisory locks don't work.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Lock held too long | Blocks other sessions | Keep transaction short |
| Lock name collisions | Different features fight over same lock | Use namespaced key design |
| No timeout | Lock held forever if process crashes | Always set session_timeout |
| Forgotten unlock on exception | Leak locks until session ends | Try-finally, always unlock |
| Skipping PostgreSQL for Redis | Adds dependency for simple lock | Use advisory lock if already using PG |
