# Redis Distributed Lock

## What It Does

Provides distributed mutual exclusion using Redis as the coordination backend. Ensures only one instance can hold a lock at a time across multiple processes/machines.

## Why It Matters

Single-instance locks don't work at scale:

```mermaid
flowchart TB
    subgraph Problem["X Single-Instance Lock"]
        IA[Instance A]
        IB[Instance B]
        L1["Local Lock"]
        IA --> L1
        IB --> L1
        Note1["X Each instance has its own lock<br/>No coordination between instances"]
    end

    subgraph Solution["Check Redis Distributed Lock"]
        IA2[Instance A]
        IB2[Instance B]
        R[(Redis<br/>SETNX Lock)]
        IA2 -->|SETNX| R
        IB2 -->|SETNX| R
        Note2["Check Centralized lock manager<br/>A gets lock, B is denied"]
    end

    style Problem fill:#ffcdd2
    style Solution fill:#c8e6c9
```

## Redisson Implementation

```java
@Configuration
public class RedissonConfig {
    @Bean(destroyMethod = "shutdown")
    public RedissonClient redissonClient() {
        return Redisson.create(Config.create()
            .setServers(List.of(
                "redis://" + redisHost + ":" + redisPort
            ))
            .setConnectionMinimumIdleSize(10)
            .setConnectionPoolSize(64));
    }
}

@Service
public class DistributedLockService {
    private final RedissonClient redisson;

    public <T> T executeWithLock(String lockKey,
                                  int waitTimeSeconds,
                                  TimeUnit unit,
                                  Supplier<T> action) {
        RLock lock = redisson.getLock(lockKey);

        boolean acquired = lock.tryLock(waitTimeSeconds, unit);
        if (!acquired) {
            throw new LockNotAcquiredException(
                "Could not acquire lock: " + lockKey);
        }

        try {
            return action.get();
        } finally {
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }

    public void executeWith leaseTimeout(String lockKey, Runnable action) {
        RLock lock = redisson.getLock(lockKey);
        // Lock auto-releases after 30 seconds (lease timeout)
        // Good for long operations where unlock might not be called
        lock.lock(30, TimeUnit.SECONDS);
        try {
            action.run();
        } finally {
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
}
```

## Lua Script for Atomic Lock (Low-Level)

```java
@Service
public class RedisDistributedLock {
    private final RedisTemplate<String, Object> redis;
    private final StringlockScript = """
        if redis.call('SET', KEYS[1], ARGV[1], 'NX', 'EX', ARGV[2]) then
            return 1
        else
            return 0
        end
        """;

    public boolean tryAcquire(String key, String value, Duration ttl) {
        Long result = redis.execute(
            new DefaultRedisScript<>(lockScript, Long.class),
            List.of(key),
            value,
            String.valueOf(ttl.toSeconds())
        );
        return result == 1L;
    }

    public boolean release(String key, String value) {
        String unlockScript = """
            if redis.call('GET', KEYS[1]) == ARGV[1] then
                return redis.call('DEL', KEYS[1])
            else
                return 0
            end
            """;
        Long result = redis.execute(
            new DefaultRedisScript<>(unlockScript, Long.class),
            List.of(key),
            value
        );
        return result == 1L;
    }
}
```

## Common Use Cases

```java
@Service
public class InventoryLockService {
    private final DistributedLockService lockService;

    public boolean tryDecrementStock(UUID productId, int quantity) {
        String lockKey = "lock:inventory:" + productId;

        return lockService.executeWithLock(lockKey, 5, TimeUnit.SECONDS, () -> {
            Inventory inventory = inventoryRepository.findById(productId);
            if (inventory.getStock() >= quantity) {
                inventory.decrementStock(quantity);
                inventoryRepository.save(inventory);
                return true;
            }
            return false;
        });
    }
}

@Service
public class BatchJobLockService {
    private final DistributedLockService lockService;

    public void executeBatchJob(String jobName, Runnable job) {
        String lockKey = "lock:job:" + jobName;

        try {
            lockService.executeWithLock(lockKey, 0, TimeUnit.SECONDS, job);
        } catch (LockNotAcquiredException e) {
            log.info("Job {} already running on another instance", jobName);
        }
    }
}
```

## Key Insight

> **Redis distributed locks solve coordination but are not a substitute for proper distributed transactions.** Locks have failure modes: if the lock holder crashes, the lock eventually releases (lease timeout), but during that window other instances can't proceed. Use for short-duration, non-critical coordination.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Long-held locks | Single point of contention | Keep lock duration short |
| Lock without timeout | Lock holder crash → stuck lock | Always set lease timeout |
| No lock holder identification | Can't debug who's holding | Store instance ID in lock value |
| Using Redis locks for critical transactions | Single Redis = SPoF | Use Redlock for multi-master |
