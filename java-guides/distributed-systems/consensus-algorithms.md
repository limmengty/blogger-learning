# Consensus Algorithms

## What It Does

Fundamental algorithms for achieving distributed agreement. Explains Raft, Paxos, and their trade-offs for coordinating distributed systems.

## Why It Matters

Distributed systems need consensus:

```mermaid
flowchart TB
    subgraph Problem["Distributed Agreement Problem"]
        A["Node A: value=5"]
        B["Node B: value=5"]
        C["Node C: value=7"]
        Note1["Who is right?"]
        Note2["Split-brain, data loss, inconsistency"]
    end

    subgraph Solution["Consensus Algorithms Solve"]
        Agree["All nodes agree on same value"]
        Replicated["Values preserved if node crashes"]
        Quorum["Majority required for writes"]
    end

    style Problem fill:#ffcdd2
    style Solution fill:#c8e6c9
```

## Raft Overview

```mermaid
flowchart TB
    subgraph States["Raft States"]
        L[Leader<br/>Handles all writes]
        F1[Follower 1<br/>Replicates from leader]
        F2[Follower 2<br/>Replicates from leader]
    end

    subgraph Election["Election Process"]
        Follower[Follower] -->|no heartbeat| Candidate[Candidate]
        Candidate -->|majority votes| Leader
        Leader -->|heartbeats| Follower
    end

    L --> F1
    L --> F2

    style L fill:#c8e6c9
    style Candidate fill:#ffe0b2
```

## Raft Implementation

```java
public class RaftNode {
    private final NodeId nodeId;
    private volatile ServerState state = ServerState.FOLLOWER;
    private volatile long currentTerm = 0;
    private volatile NodeId votedFor;
    private volatile NodeId leaderId;

    private final Map<Long, LogEntry> log = new ConcurrentHashMap<>();
    private volatile long commitIndex = 0;
    private volatile long lastApplied = 0;

    private final Voters voters;
    private final NodeRegistry nodeRegistry;

    // Election implementation
    public void startElection() {
        state = ServerState.CANDIDATE;
        currentTerm++;
        votedFor = nodeId;  // Vote for self

        int votes = 1;  // Self vote
        for (NodeId peer : voters.getPeers()) {
            RequestVoteResponse response = sendRequestVote(peer);
            if (response.term() > currentTerm) {
                handleStaleTerm(response.term());
                return;
            }
            if (response.granted()) {
                votes++;
            }
        }

        if (votes > voters.quorumSize()) {
            becomeLeader();
        }
    }

    private void becomeLeader() {
        state = ServerState.LEADER;
        leaderId = nodeId;
        // Send heartbeat to all peers
        for (NodeId peer : voters.getPeers()) {
            sendAppendEntries(peer);
        }
    }
}

public record LogEntry(
    long term,
    byte[] command,
    Instant timestamp
) {}
```

## Raft Log Replication

```java
@Service
public class RaftConsensusService {
    public boolean replicate(LogEntry entry) {
        int replicas = 1;  // Leader has entry
        NodeId leaderId = getLeader();

        for (NodeId peer : getPeers()) {
            AppendEntriesResponse response = appendToPeer(peer, entry);
            if (response.success()) {
                replicas++;
            } else if (response.term() > currentTerm()) {
                stepDown(response.term());
                return false;
            }
        }

        return replicas > quorum();
    }

    public void commit(LogEntry entry) {
        if (entry.index() <= commitIndex) {
            return;  // Already committed
        }
        if (replicate(entry)) {
            commitIndex = entry.index();
            applyToStateMachine(entry);
        }
    }
}
```

## Consensus in Databases

```java
// PostgreSQL uses quorum commit for replication
public class PostgresReplicationConfig {
    // Synchronous replication requires quorum
    @Value("${spring.datasource.hikari.synchronous-commit}")
    private boolean synchronousCommit;

    // Alternative: asynchronous (faster, risk of data loss)
    // quorum commit = majority acknowledged = safe
}

// CockroachDB uses Raft for consistency
// etcd uses Raft (via etcd raft library)
```

## Key Insight

> **Consensus algorithms like Raft solve distributed agreement by electing a leader and requiring quorum for writes.** Understanding consensus helps developers appreciate why distributed databases have specific read/write patterns, why they require majority for writes, and why minority failures don't cause data loss.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Not understanding quorum | Underestimating failure tolerance | Majority required for writes |
| Writes to minority | Uncommitted writes at risk | Route writes through leader |
| Ignoring term/heartbeat | Split-brain possible | Monitor leader election |
| No read-after-write consistency | Stale reads | Read-from-leader or use lease read |
