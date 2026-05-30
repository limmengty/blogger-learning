# Consensus Raft Implementation

## What It Does

Concrete implementation patterns for Raft consensus algorithm — election, log replication, membership changes, and membership recovery.

## Why It Matters

Understanding Raft helps you build consensus-based systems:

```
Raft is the most common consensus algorithm:
- etcd uses Raft for distributed configuration
- CockroachDB uses Raft for SQL data
- Kafka uses Raft-like for controller election
- TiDB uses Raft for data replication

Understanding Raft implementation helps:
- Debugging distributed systems issues
- Configuring consensus-based databases
- Building distributed primitives correctly
```

## Raft Node Roles

```java
public enum ServerRole {
    FOLLOWER,    // Replicates from leader, responds to requests
    CANDIDATE,   // Running for leader election
    LEADER       // Handles all writes, replicates log entries
}

public class RaftServerState {
    private final NodeId nodeId;
    private volatile ServerRole role = ServerRole.FOLLOWER;
    private volatile long currentTerm = 0;
    private volatile NodeId votedFor = null;
    private volatile NodeId leaderId = null;

    private final RaftLog log;
    private final VoteTracker votes;
    private final HeartbeatScheduler heartbeatScheduler;
}
```

## Leader Election

```java
@Service
public class RaftElectionService {
    private final RaftServerState state;
    private final VoteService voteService;
    private final LogService logService;

    public void startElection() {
        long newTerm = state.currentTerm() + 1;
        state.setCurrentTerm(newTerm);
        state.setRole(ServerRole.CANDIDATE);
        state.setVotedFor(state.nodeId());  // Self-vote

        int votesReceived = 1;  // Self vote

        for (NodeId peer : state.allPeers()) {
            if (requestVoteFromPeer(peer, newTerm)) {
                votesReceived++;
            }
        }

        if (votesReceived > state.majority()) {
            becomeLeader();
        }
    }

    private boolean requestVoteFromPeer(NodeId peer, long term) {
        RequestVoteRequest request = RequestVoteRequest.builder()
            .term(term)
            .candidateId(state.nodeId())
            .lastLogIndex(logService.lastIndex())
            .lastLogTerm(logService.lastTerm())
            .build();

        RequestVoteResponse response = voteService.requestVote(peer, request);

        if (response.voteGranted()) {
            return true;
        } else if (response.term() > term) {
            state.becomeFollower(response.term());
            return false;
        }
        return false;
    }

    private void becomeLeader() {
        state.setRole(ServerRole.LEADER);
        state.setLeaderId(state.nodeId());
        heartbeatScheduler.startHeartbeats();
        replicateHeartbeat();
    }
}
```

## Log Replication

```java
@Service
public class RaftLogReplication {
    private final RaftLog log;
    private final PeerService peers;
    private final StateMachine stateMachine;

    public void replicate(LogEntry entry) {
        int[] successes = new int[1];

        for (NodeId peer : peers.allPeers()) {
            CompletableFuture<Boolean> future = replicateToPeer(peer, entry);
            future.whenComplete((success, ex) -> {
                if (success) {
                    successes[0]++;
                    if (successes[0] > peers.majority()) {
                        commitEntry(entry);
                    }
                }
            });
        }
    }

    private CompletableFuture<Boolean> replicateToPeer(NodeId peer,
                                                        LogEntry entry) {
        AppendEntriesRequest request = AppendEntriesRequest.builder()
            .term(state.currentTerm())
            .leaderId(state.leaderId())
            .prevLogIndex(log.lastIndex())
            .prevLogTerm(log.lastTerm())
            .entries(List.of(entry))
            .leaderCommit(state.commitIndex())
            .build();

        return peers.appendEntries(peer, request)
            .thenApply(response -> {
                if (response.success()) {
                    return true;
                }
                if (response.term() > state.currentTerm()) {
                    state.becomeFollower(response.term());
                }
                return false;
            });
    }

    private void commitEntry(LogEntry entry) {
        if (entry.index() > state.commitIndex()) {
            state.setCommitIndex(entry.index());
            stateMachine.apply(entry);
        }
    }
}
```

## Membership Changes

```java
@Service
public class RaftMembershipChanges {
    private final ConfigurationService configService;
    private final RaftServerState state;
    private final ConsensusMetrics metrics;

    // Joint consensus approach for adding/removing nodes
    public void addNode(NodeId newNode) {
        // Phase 1: Add to joint configuration (old + new)
        Configuration jointConfig = new Configuration(
            state.getCurrentConfig().getAll(),
            newNode
        );
        logService.appendNewConfig(jointConfig);

        // Phase 2: Once joint committed, switch to new config
        Configuration newConfig = new Configuration(List.of(newNode));
        logService.appendNewConfig(newConfig);
    }

    public void removeNode(NodeId nodeToRemove) {
        // Similar two-phase approach
        Configuration jointConfig = new Configuration(
            state.getCurrentConfig().getAllExcept(nodeToRemove),
            nodeToRemove  // Include removed node in joint (it still votes during transition)
        );
        logService.appendNewConfig(jointConfig);

        Configuration newConfig = new Configuration(
            state.getCurrentConfig().getAllExcept(nodeToRemove)
        );
        logService.appendNewConfig(newConfig);
    }
}
```

## Key Insight

> **Raft's leader-based design makes consensus understandable.** A single leader handles all writes, replicates to followers via log entries, and requires majority acknowledgment before committing. Membership changes use joint consensus for safety.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Split-brain without monitoring | Leader election failures | Monitor term changes |
| Not waiting for commit | Uncommitted writes lost | Wait for majority ack |
| Ignoring stale reads | Reads from behind leader | Always read from leader |
| No membership change testing | Failures in production | Test adding/removing nodes |
