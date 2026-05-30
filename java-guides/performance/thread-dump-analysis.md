# Thread Dump Analysis

## What It Does

Parses JVM thread dumps to identify lock contention, deadlocks, excessive CPU usage, and hung threads in production.

## When to Use

- Threads appear stuck or unresponsive
- High CPU with no obvious cause
- Prolonged GC pauses suspected
- Lock contention between threads
- Deadlock detection

## Capturing Thread Dumps

### jcmd (Preferred)

```bash
# Capture thread dump with all threads
jcmd <pid> Thread.print -l

# With lock info and heap summary
jcmd <pid> Thread.print -l -e

# Output to file
jcmd <pid> Thread.print > /tmp/threaddump.txt
```

### jstack

```bash
# Simple usage
jstack <pid> > /tmp/threaddump.txt

# With deadlock detection
jstack -l <pid> > /tmp/threaddump.txt

# Multiple dumps over time (for trending)
for i in 1 2 3; do jstack <pid> > /tmp/threaddump_$i.txt; sleep 10; done
```

### kill -3 (Signal, works everywhere)

```bash
# Sends SIGQUIT to Java process (like pressing Ctrl+\ in JMX)
kill -3 <pid>
# Output goes to stdout/stderr (check nohup.out or -XX:ErrorFile)
```

## Reading a Thread Dump

```
Full thread dump 'Java HotSpot(TM) 64-Bit Server VM':

"http-nio-8080-exec-20" #100 daemon             ← Thread name
    prio=5 tid=0x00007f8a4c1a2800             ← Priority & thread ID
    java.lang.Thread.State: RUNNABLE          ← Current state
    java.lang.Thread.State: BLOCKED          ← BLOCKED = blocked on lock
    java.lang.Thread.State: TIMED_WAITING    ← TIMED_WAITING = wait with timeout
    java.lang.Thread.State: WAITING           ← WAITING = indefinite wait
        at sun.nio.ch.KQueue.poll0(Native Method)
        at sun.nio.ch.KQueueSelectorImpl.doSelect(KQueueSelectorImpl.java:122)
        at sun.nio.ch.SelectorImpl.lockAndDoSelect(SelectorImpl.java:86)
        ... rest of stack trace
        Locked ownable synchronizers:
            - None                                     ← No internal locks held

"DB-pool-thread-35" #87 prio=5 tid=0x00007f8a3c0d4000
    java.lang.Thread.State: WAITING
        at java.lang.Object.wait(Object.java:502)
        at com.zaxero.hikari.pool.PoolBase.asyncTimeout(PoolBase.java:XXX)
        ....

"order-processor" #42 prio=5 tid=0x00007f8a4c1a2000
    java.lang.Thread.State: BLOCKED
        at com.example.inventory.InventoryService.decrementStock(InventoryService.java:42)
        - blocked on <0x00007f8a4c3d4b90> (a java.util.concurrent.locks.ReentrantLock)
        - locked <0x00007f8a4c3d4b90> (a java.util.concurrent.locks.ReentrantLock)
        // ↑ BLOCKED means waiting to acquire lock 0x00007f8a4c3d4b90
        // locked means this thread HOLDS the lock
```

## Identifying Common Problems

### 1. Deadlock (Immediate priority)

```
Found one Java-level deadlock:
=============================
"order-processor-1":
  waiting to lock Monitor@0x00007f8a4c3d4b90 (a java.util.concurrent.locks.ReentrantLock)
  which is locked by "order-processor-2"

"order-processor-2":
  waiting to lock Monitor@0x00007f8a4c3d4c00 (a java.util.concurrent.locks.ReentrantLock)
  which is locked by "order-processor-1"

Found 1 deadlock.
```

**Fix**: Look at both thread stacks; identify the circular wait. Use **consistent lock ordering** (acquire locks sorted by ID or name) to prevent deadlock.

### 2. Lock Contention

```
"pool-10-thread-5" #100 prio=5 tid=0x... nid=36 waiting for monitor entry
    java.lang.Thread.State: BLOCKED
        at com.example.OrderService.processOrder(OrderService.java:42)
        - blocked on <0x00007f8a4c3d4b90> (a java.util.concurrent.locks.ReentrantLock)
        - locked by "pool-10-thread-1" (tid=...)

"pool-10-thread-1" #96 prio=5 tid=0x... nid=35 runnable
    java.lang.Thread.State: RUNNABLE
        at com.example.OrderService.processOrder(OrderService.java:42)
        at com.example.OrderService.tryAtomicIncrement(OrderService.java:58)
```

**Fix**: Reduce lock contention by:
- Splitting into finer-grained locks (per-entity, not global)
- Using `StampedLock` for read-heavy workloads
- Moving to lock-free data structures (ConcurrentHashMap)

### 3. Excessive TIMED_WAITING / WAITING Threads

```
"http-nio-8080-exec-30" #100 java.lang.Thread.State: WAITING
    java.util.concurrent.ThreadPoolExecutor.get(Task.java:1227)
    ... (queue.take() or queue.poll() with no timeout)

"http-nio-8080-exec-31" #100 java.lang.Thread.State: TIMED_WAITING
    java.util.concurrent.ThreadPoolExecutor.waitAffinity(Task.java:XXX)
    ... (queue.poll(timeout))
```

**Fix**: Too many idle threads → reduce `corePoolSize`. Too many waiting → tasks complete too fast; expected behavior but verify queue is bounded.

### 4. CPU Spinners / Infinite Loops

```
"hot-loop-thread" #50 prio=5 tid=0x... cpu=18472338.0us
    java.lang.Thread.State: RUNNABLE
        at com.example.DataProcessor.processBatch(DataProcessor.java:128)
        at com.example.DataProcessor.runLoop(DataProcessor.java:89)
```

CPU time shown (~18 seconds of CPU time) in `jstack -l` output. Look for loops in the stack trace.

## Analyzing with Tools

### fastThread (https://fastthread.io)

Upload thread dump — automatic analysis:
- Deadlock detection
- Thread states pie chart
- Top lock holders
- Most common stack traces

### Spotify's火焰图 for Thread Dumps

```bash
# Convert thread dump to flame graph
git clone https://github.com/spotify/flamegraph.git
./stackcollapse-jstack.pl threaddump.txt | ./flamegraph.pl > threaddump.svg
```

### IBM Thread Analyzer (jca)

```bash
# IBM Thread and Process Analyzer
java -jar jca.jar
# Import thread dump → visual dependency graph
```

## Real-World Pattern: Diagnosing Hang

**Problem**: Service appears to hang; requests time out intermittently.

```
Step 1: Capture 3 dumps, 10 seconds apart
$ jstack -l 12345 > dump1.txt && sleep 10 && jstack -l 12345 > dump2.txt

Step 2: Compare thread counts
$ grep "java.lang.Thread.State" dump*.txt | sort | uniq -c

Step 3: Look for BLOCKED threads (lock contention)
$ grep -A5 "BLOCKED" dump1.txt | head -50

Step 4: Check for deadlock
$ grep "deadlock" dump1.txt

Step 5: Check CPU-heavy threads (if jstack -l)
$ grep "cpu=" dump1.txt | sort -t= -k2 -rn | head -10
```

## Thread States Reference

| State | Meaning |
|-------|---------|
| **NEW** | Thread created but not started |
| **RUNNABLE** | Executing or waiting for CPU |
| **BLOCKED** | Blocked, waiting for monitor lock |
| **WAITING** | `Object.wait()`, `LockSupport.park()`, `thread.join()` |
| **TIMED_WAITING** | `Thread.sleep()`, `LockSupport.parkNanos()`, `wait(timeout)` |
| **TERMINATED** | Thread completed |

## Lock Info Abbreviations

| Term | Meaning |
|------|---------|
| `locked <addr>` | Thread holds this lock |
| `waiting to lock <addr>` | Thread is BLOCKED, waiting to acquire |
| `waiting on <addr>` | Thread is WAITING on condition (`wait()`) |

## Key Insight

> **Three dumps over time beat one.** A single dump shows a moment in time. Compare dumps taken 10-30 seconds apart to see which threads are progressively accumulating work (spinner) vs which are genuinely stuck.

## Quick Reference

```bash
# Capture high-CPU thread
jstack -l <pid> > /tmp/dump.txt
# Find the thread consuming CPU:
grep "cpu=" /tmp/dump.txt | sort -t= -k2 -rn | head -5

# Find threads blocked longest
grep -B10 "BLOCKED" dump.txt | grep "tid=" | head -10

# Deadlock detection
jstack -l <pid> | grep -A20 "deadlock"

# Count threads by state
grep "java.lang.Thread.State" dump.txt | sort | uniq -c | sort -rn
```
