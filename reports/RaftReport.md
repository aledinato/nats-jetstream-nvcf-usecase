<style>
  h1,h2,h3,h4,h5{
    color:rgb(52, 133, 255);
  }
  strong, em{
    color:rgb(255, 131, 69);
  }
</style>

# RAFT
Consensus algorithm equivelent to Paxos but easier to understand

Drawbacks of Paxos:
- difficult to understand
- no foundation for implementation (implementations eventually diverge from paxos)
- peer-to-peer approach

Consensus allow a collection of machines to work coherently and to survive failures of nodes

Commands are sent by clients to servers and put in the log by the consensus module

Servers contain a log with commands executed in order by a deterministic state machine. Every server has the same log and thus produce the same state and outputs

<img src="imgs/ReplicatedStateMachines.png">

The consensus algorithms keeps the logs consistent across servers

Cluster appears as single state machine, the command can run when the majority of the cluster has received it. So half of the servers can fail without disrupting availability

## Raft Consensus algorithm
A leader is elected and data flow from to leader to followers to manage replicated logs:
1. leader accepts commands from clients
2. replicates them on all logs and
3. tells when it's ok to run them

If a leader fails or disconnects another one is elected

Servers can be either
- **leader**
- **follower**
-  **candidate** 
  
at any given time. 

Followers are passive, leader handles all requests (requests to followers get redirected to leader)

Time divided in **terms** of arbitrary lenght. Each term start with an **election**, if election fails the term finishes istantly. 

Each servers stores a **current term number** that can be exchanged:
- If a server has an smaller current term number than other server is updates it
- If a candidate or leader current term is out of date it revert to follower
- If a request has an old term number it's rejected

Communication happens with **RPC**
- **RequestVote RPC** sent by candidates during elections
- **AppendEntries RPC** sent by leader to followers (replication and heartbeat)
- RPC for transferring snapshots

Servers **retry** RPC if they don't get response in time and send RPC in **parallel** for performance

### Leader election
Server starts and remains follower as long as it receives RPC from leader or candidate. Leaders send **heartbeat** to establish its authority and prevent elections (empty AppendEntries RPC).

If the **election timeout** expires (no hearthebeat received), the follower:
1. increments the current term number
2. transitions to candidate
3. votes for itself
4. sends in parallel RequestVote RPCs to other servers

It stays in this state until:
- it wins (obtains majority of votes) -> becomes leader
- another candidate wins
- timeout expires with no winner

During this period:
- if the vote is split and no one wins, the election could repeat indefinitely (avoided using **randomized election timeouts**)
- if the candidate receives an AppendEntries RCP
  - if it has lower term number it rejects it and continues to be candidate
  - if it has greater term number it recognizes the leader and returns to follower

<img src="imgs/ServerStates.png">

### Log replication
When the leader receives a request with a command:
1. appends the command in its log as an entry: (log index + command + leader's current term number)
2. sends in parallel AppendEntries RPC to followers
3. if a leader doesn't get an ack (follower crashes or is slow, or packets are lost) it retries the RPC indefinitely untill all followers store the entry
4. when it is safe the leader runs the command
5. leader return result to client

#### Execution
The leader decides when it's safe to apply the replicated log entry to the state machines. An entry is **committed** when it has been replicated on the majority of servers (included the leader).

Each server saves a `committedIndex` and a `lastApplied` to track the last committed entry and the last executed entry. An **"applyLoop"** checks:
```
if commitIndex > lastApplied:
    lastApplied = lastApplied + 1 
    Execute log[lastApplied]
```

Followers update their `committedIndex` when they receive the RPC from the leader, this also commits all preceding entries, so the applyLoop checks and executes all committed entries **one at time in log order**.

In the leader the execution happens almost immediately, in followers there is the delay of the network. The applyLoop can be implemented in various ways (event-driven, periodic, independent thread). 

##### Example
Small Example (1 Leader, 2 Followers — Majority = 2)\
Start: commitIndex = 0, lastApplied = 0 on all servers
1. Client sends x=1 (index 1)
     - Leader appends it and replicates to Follower 1 (2/3 majority)
     - Leader sets commitIndex = 1
     - Suppose the leader's apply loop hasn't run yet (still lastApplied = 0)
2. Client sends y=2 (index 2)
     - Leader appends it and replicates to Follower 1 (2/3 majority)
     - Leader sets commitIndex = 2
     - Now 2 committed entries (1 and 2) are sitting ahead of lastApplied = 0
3. Now the apply loop runs (one step at a time):
     - lastApplied becomes 1 → executes x=1
     - lastApplied becomes 2 → executes y=2

#### Guarantees
Log property ensured by Raft: "*If two entries in different logs have the same index and term then they store the same command and the logs are identical in all preceeding entries*"

Reasons:
- leader creates at most one entry with an index $i$ per term (no duplicate indexes and fixed entries position)
- **Consistency check in AppendEntryRPC**: in the AppendEntries RPC for the entry $i$ the leader includes the index and term of the entry $i-1$. The follower refuses the new entry if it doesn't find the entry $i-1$ in its log (guarantees that the follower's log is identical to the leader's)


#### Leader crashes
If a leader crashes before committing entries logs become inconsistent (follower may have missing or extra entries)

A leader maintains a `nextIndex` for each follower which points the next entry to sent to that follower. By default all `nextIndex` are set to the index after the last entry (to send the next incoming command)

If a follower's log is inconsistent, the leader **overwrites conflicts** between the follower's and its own log:
1. finds the last entry where both logs agree
   1. Consistency check in AppendEntryRPC fails (follower rejects entry)
   2. leader decrements the `nextIndex`for that follower and retries the RPC (Repeat untill the logs agree)
2. deletes all subsequent entries
3. sends to the followers the correct entries after that shared entry

Candidate and follower crashes are handled easily: the RPCs don't get an ack and thus the retry mechanism resends them indefinitely, since they're idempotent duplicates are ignored

### Safety
#### Election restriction
To ensure coherence we still need to add a **restriction** on which server can become leaders, ensuring the new leader's log contains all committed commands of previous terms.

The restriction is in the RequestVote RPC which contains information about the candidate's log. The vote is denied if the receiver log is **more up-to-date** than candidate log (compares first the term and then the index of the last entry), otherwise the vote is given.

The voting mechanism requiring majority guarantees that at least one voter has a log with all committed entries by definition of committed entry

#### Committing old entries

As we saw a leader knows that an entry of the current term is committed when it's replicated in the majority. After a leader crashes without committing an entry, the new leaders won't be able to define it committed just by replicating it to the majority. 

Because a situation like shown in this figure could happen:

<img src="imgs/OldEntries.png" with="50%">

The solution is to never commit log entries from previous terms by counting replicas but instead doing it **indirectly**:
1. Let the new leader finish to replicate the uncommitted entries but block it from declaring that entry committed. 
2. When a new request in the current term will be committed (by replicating the majority) then also all previous uncommitted entries of previous terms will become committed as a consequence

Each leader at the start of its term commits a blank *no-op* entry to commit all previous ones

#### Availability
For raft to work properly there is a **timing requirement**:

 broadcastTime  $<<$ electionTimeout $<<$ MTBF

- broadcastTime: avg time to send in parallel + receive ack from all followers
- electionTimeout: max time without heartbeat before starting new election
  - is the only one we can manually set: typically broadcastTime = 0.5-20ms, electionTimeout = 10-500ms and MTBS = months/years
- MTBF: avg time between failures of single servers 

## Cluster changes

When changing the cluster configuration the simple approach is to take down the cluster, update configuration and restart it (cluster unavailable)

Switching directly from one configuration to another is unsafe because different servers will switch at different times, there can be a point in time where two different leaders can be elected for the same term 

To ensure **safety** while **allowing servicing** client requests during the transition there is **2-phase** approach:
1. Cluster switches to a *transitional configuration* (called **joint consensus**)
    - combines old and new configurations $C_{old}$ and $C_{new}$ with the rules:
      - entries get replicated in all servers of both configurations
      - any server of both configuration can become leader
      - agreements requires to get the majority of both configurations separately
    1. when requested to change configuration, the leader stores a special entry for the joint consensus configuration $C_{old,new}$. Each server follows the rules of the last configuration entry in their log
    2. leader replicates $C_{old,new}$, if it crashes and the new server still has $C_{old}$ it's ok because $C_{new}$ cannot make decisions
    3. leader commits $C_{old,new}$, now $C_{old}$ and $C_{new}$ cannot make decisions without approval of each other and only servers with $C_{old,new}$ can become leaders
2. Once the joint consensus is committed, the cluster switches to the new configuration
    1. leader can now create a special entry for $C_{new}$
    2. $C_{new}$ is replicated and committed
    3. $C_{new}$ operates independently so the old configuration is irrelevant and servers not in the new config can be shut down

Problems:
- Some new server might have *empty logs*, needing time to fill them
  - Solution: Raft adds an additional phase before configuration change where these empty servers join the clusters as non-voting members to receive the leader RPC to fill the log without interfering with voting
- The leader could *may not be* in the new configuration
  - Solution: It becomes follower as soon as $C_{new}$ is committed
- Before committing $C_{new}$, removed servers that are not in $C_{new}$ can *disrupt the cluster*. They don't receive heartbeat anymore from new leaders so they continue to send RequestVote RPC indefinitely suffocating the cluster
  - Solution: server (leader included) ignore RequestVote RPC that arrive before the minimum election timeout (known because the range for the random election timeout 0.5-20ms is given to all servers). So this doesn't affect normal elections

## Log compaction
Logs can become long and reduce availability.

Solution is **snapshotting** to save configurations to disk and eliminate old saved entries by substituting them in the log with the snapshot.

Servers normally take snapshots independently, but leaders can occasionally send snapshots (with dedicated RPC) to followers that lag behind (really slow) that either 
- integrates snapshot if its log contains the last entry of the snapshot
- overwrites all the log if there are conflicts

The time of snapshotting impacts performance, they can be taken after the log reaches a fixed size. Since writing to disk is slow and can froze the state machine while doing it, copy-on-write techniques are used

## Clients

- A client at first sends at a **random** server
- If it's not the leader the server rejects the request and gives information about the last known leader
- If the leader crashes, the client requests **timeouts** and clients retry sending randomly

If a leader crashes after commitment but before returning, clients retry with the next leader. To avoid repeating the same operation, clients associate a **serial number** to their commands. So retried request have the same serial number and leader only returns the result

**Read-only** operations can be handled without writing the log so the old-leader could return old data if he's  still unaware of the new leader. So leaders exchange **heartbeat** messages with the **majority** of the cluster before answering read-only requests

---
## Summary
<img src="imgs/summary.png">