# Report scelta progetto
## Perchè un message broker ha bisogno di più nodi?
- **availability**: un server può fallire (single point of failure), dobbiamo averne almeno uno di backup pronto
  - **durability**: i messaggi sono salvati su disco, quindi se un disco si rompe, i messaggi vanni persi => bisogno di repliche
- **capacity**: un singolo server non può gestire tutto il carico, quindi ne servono più di uno per distribuire il carico -> se vogliamo distribuire i messaggi servono più nodi

## Replicating a stream
- JetStream cluster runs a **coordinator** => servers elect one **meta leader** which owns every decision about where streams and consumers live
- The set of servers participating in that coordination is the **meta group**. Every JetStream-enabled server in the cluster belongs to it. One of them is the **meta leader**, and the rest are **followers**.
- odd number of servers => you can still have a majority if one server fails, with even number of servers you have the same majority as the next lower odd number of servers, so you have the same fault tolerance but more cost
- a write is never stored on a single copy that a majority hasn't confirmed
- **consumers have a state too**: how far a reader has gotten and which messages are still waiting for an ack
  - each consumer gets its own Raft group and leader — chosen independently of the stream's
- an R1 (replicated once) consumer on an R3 stream is its own single point of failure: its position lives on one server, so losing that server loses the reader's place even though the stream survives

## Super-cluster
- Gateways: the cluster-to-cluster connection that joins clusters into a super-cluster.
- Geo-affinity: the behavior that keeps queue-group and request traffic in its home region, crossing a gateway only when no local worker can serve it.

## Cluster
- a **route** is *bidirectional* and it is used to connect servers together into a cluster
### Raft
- roles: **candidate**, **leader**, **follower**
- the leader is the only server that can accept writes -> it copies writes to the followers and the group advances together
- meta-group $\not\equal$ per-asset group, totally independent, but they are both Raft groups
- **meta-group**: 
  - cluster-wide Raft group
  - composed of all servers in the cluster (with JetStream enabled)
  - its logs hold data like: which streams exist, how many replicas each has, and which servers hold them
  - **meta leader**: the server that is currently leading the meta-group, also it decides where new streams and consumers are placed and replicated
- **per-asset-group**:
  - every replicated **stream** and **consumer** gets its own RAFT group
  - **stream leader**, is the server that accepts writes for the stream and replicates them
- usually, the leader sends a periodic **heartbeat** to its followers (by default about once a second), the followers stay followers and do nothing but accept the leader's entries => a leader from an older term is automatically obsolete the moment a newer term exists
- **leader election**:
  - **term**: a number that counts elections and only ever goes up -> every entry and every vote is stamped with a term => the group can always tell a stale message from a current one
  - WHEN the leader fails:
    - each follower runs an **election timer**, and if no heartbeat arrives before it fires, that follower assumes the leader is gone and *starts an election to replace it*
    - **follower** becomes a **candidate**, increments the term to one higher than any it's seen (doesn't need to be a term where there was a leader, just the biggest ever seen), votes for itself, and asks every other peer to vote for it in this new term
    - each peer grants its vote if it *hasn't already voted in this term* (**at most one candidate per term** (not possible double leader)) and the *candidate's log is at least as up to date as its own*
    - **candidate** becomes the leader the instant it collects a quorum of votes: a majority of the group's peers, $\frac{N+1}{2}$
    - the new leader immediately starts sending heartbeats, the other peers return to being followers, and the group is whole again under the new term
  - **election timer** fires between four and nine seconds after the last heartbeat, deliberately staggered so two followers don't become candidates at the *exact same instant*
- in NATS we can also ask to the leader to **step down** and let the followers elect a new leader, this is useful for maintenance or if we want to move the leader to another server
- election takes seconds => when you kill a leader, expect a short window where writes are refused saying "no leader" which hasn't to be treated as a fatal error
- **replication**:
  - every write goes through the leader. The followers never take writes directly; they receive them from the leader
- **write commits with quorum**:
  - the leader does not return success on storing it locally; it runs a short sequence first:
    - the leader **appends** the write to its **own log**
    - leader then sends an append entry to each follower, they write it to their own logs, and reply with an **ack**
    - the leader counts acks. *A write is committed once a **quorum** holds the entry*
    - the instant the first follower acks, the entry is **committed**
    - now the leader can acknowledge the write to the client
- **apply the leader's commit**:
  - copying a committed entry from the log into the **stream store**, where consumers can read it (the real local state of the stream in that node)
  - leader tracks a **commit index**, the position up to which entries are committed, it is incremented every time a new entry has a quorum of acks
  - the **commit index** is included on the next append entry or heartbeat, so followers learn "everything up to here is committed; apply it."
  - each follower then applies those *log entries* to its own *stream store* in the same order the leader did
  - a *read from a follower can lag* the leader by a few entries, but it never reorders them and never skips one.
  -  => **order is guaranteed**
  -  once a the acknowledgment from the leader returns, a read from the leader sees that order (**read-after-write consistency**)
- **syncing data to disk**:
  - Quorum commit protects against losing a server, not against losing a server's disk
  - JetStream doesn't `fsync` every write immediately => tradoff between performance and durability, bigger sync intervals give better performance but increase the risk of losing data if a server crashes
  - trick: run most clusters on the 2-min sync_interval, and add a separate cluster tagged for `sync_interval: always` for the most critical streams, which will fsync every write

## Note
- **route**: 
  - server-to-server connection
  - cluster è un grafo completo
  - basta specificare altrettante route per creare un cluster connesso => poi fa auto-discovery, rischio di avere un cluster non connesso se i nodi intermedi non si avviano correttamente
  - client si connette ad un server non al "cluster"
  - a two-server set loses its majority as soon as one server is down, and a four-server set tolerates only one loss — the same as three — so the extra server adds cost without buying more failure tolerance => you want an odd count of nodes
