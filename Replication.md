# Replication in Corfu

Every log-entry in Corfu is replicated on multiple logging-units for durability and availability. Replication is done automatically when entries are added to the log; Corfu applications need not worry about explicitly replicating data. 

Each Corfu instance has a configuration that determines the log replication level, the replication scheme, and the logging-units which store data replicates. See [configuration and deployment](./configuration) for a description of the configuration-specification syntax and examples.

We now explain the replication schemes used in Corfu. In the description below, we refer to the logging-units simply as _replicas_ and describe how a single entry is replicated. 


***

# CR: Chain Replication

Corfu currently supports a replication scheme called Chain Replication (CR). In CR, the replicas are arranged in a linear chain. Each replica is a link in the chain, one replica is the head and one is the tail. Typically, we use chains of length 2 (head and tail) or 3. 

The CR `write` protocol first tries to write to the head of the chain. Only the first writer will succeed, and replicas will prevent overwriting existing entries. The write protocol copies the entry-value from the head to the tail, one chain-link at a time. The entry is considered committed and becomes visible for reads only when a copy of the data reaches the tail.

Readers can read the tail of a chain. If a reader knows (through another mechanism) that a value already committed in a chain, then it can fetch the data from any chain link. 

## Hole Filling

It the writer of an entry fails or suspends before it completes copying the write to the tail, other clients might get stuck when reading the sequence. Corfu contains a mechanism that pushes the log forward in this case called _hole filling_. Hole filling is just like a normal write, but it tries to write a special "junk" mark at the entry. The hole filling protocol first tries to write to the head a junk mark. Then it copies the entry from the head to the tail, one chain-link at a time, just like a normal write. The result is that if the chain was partially filled, the hole filling protocol helps complete it. Otherwise, it fills it with junk. Either way, only one value ever reaches the tail of the chain and there is consensus on this value.

## CR Reconfiguration

When a reconfiguration occurs, the group of logging-units that constitute a CR group can change. In order to preserve the safety of the log, the reconfiguration mechanism must guarantee that every committed log-entry remain committed and the committed value survives.

There are two cases to consider.

1. Reconfiguration removes links from the chain. This case is straight-forward to handle. In a sub-chain of a chain, any value that was previously committed remains committed in the sub-chain. An entry that was previously only partially written may later complete in the new chain or it may disappear. In either case, no safety of any committed entry is lost. 

2. Reconfiguration adds link to the chain (or to a sub-chain). Handling this case requires caution. The new links must be successors to all the links of the original chain. Additionally, if a value has been committed in the original chain, then that value must be copied to the new links before the new chain can become functional.


***

# 1-QR: Single-Phase Quorum Replication

In the near future, we plan to add to Corfu quorum-based replication which is based on a novel 1-Phase Quorum Replication (1-QR) we developed. 

In quorum-based replication, there are 2F+1 replicas, and the read and write protocols can operate over any subset of F+1. The advantage of quorum-based replication is that the write protocol can commit a value using the fastest majority of replicas, and not have to wait for a slow (or failed) replica. Quorums can replace majorities wherever they are used below, we use these terms interchangeably. 

> Importantly, 1-QR is faster than previous Paxos variants: In the common steady-state case, it does not require a client to perform two phases of exchanges with quorums of replicas, nor send write requests through a centralized leader. 

1-QR achieves this enhanced performance by levering the Corfu sequencer paradigm. The sequencer administers to exactly one client exclusive rights to an entry. Levereging this, the normal write protocol in 1-QR, called _normal-write_, lets clients write in one-exchange with any majority of the replicas. Normal-write is the most frequently used protocol, and is employed in steady state. 

As we explain below (see "QR and the sequencer"), this requires the sequencer to persist a lease, but sequencers may lease say millions of entries each time. Failing over to a new sequencer has to respect the previous lease, either by reading it, or going to all the logging-units and querying--sealing them.

There are two circumstances which require a different write protocol in 1-QR. The first is a sequencer failure, and it is handled with a _recovery-write_ protocol. The second is hole-filling, and it is handled with a _hole-write_ protocol. Both of these circumstances are handled via a standard, two-phase exchange with majorities.

We proceed to describe each one of the 1-QR components in detail.

### 1-QR normal-write

The _normal-write_ protocol tries to write a pair consisting of value and a rank 0 to a majority of the replicas. A replica will accept the pair only if no higher rank was already written to it. Otherwise, it rejects the write. In this case, the writer may retry using the recovery-write protocol, or it may learn that a value was already committed and return an error. 

### 1-QR recovery-write

The _recovery-write_ protocol works in two phases. 

1. The first phase selects a unique rank _myrank_, greater than 0, and tries to write the rank to a majority of the replicas. A replica will accept the rank only if no higher rank was sent to it, and will reply with the pair it stores, if any. The replica will not overwrite the pair, but it will remember receiving _myrank_. Otherwise, if a higher rank than _myrank_ was previously sent to the replica, it rejects the _myrank_. 

2. If the first phase of the protocol succeeds in collecting responses from a majority, the second phase of the protocol proceeds. In the second phase, a value _myvalue_ is picked. This will be the value from the first phase which has the highest rank, or if none, it will be the input to the recovery-write protocol. Then the protocol tries to write this value with _myrank_ to a majority of the replicas. Once again, a replica will accept the pair (_myvalue_, _myrank_) only if no higher rank was written to it, and it will store the value and rank, replacing any previous pair. Otherwise, it will reject it. 

### 1-QR hole-write

A _hole-write_ protocol works precisely like a recovery-write, but tries to write a junk-mark instead of a real value.

### 1-QR read

A read protocol can access replicas until it picks the same pair (value,rank) from a majority. If the reader learns that an entry is committed, it can access any majority and simply pick the value with the highest rank.

### 1-QR and the sequencer

The role of the sequencer is essential in the 1-QR normal-write protocol. In normal circumstances (hence the name normal-write), there is a healthy sequencer assigning each log entry to only one client. If the sequencer crashes, a fail-over sequencer may be deployed, and it must handle normal-write capabilities with care. This is done as follows. For each sequencer, we persist a _sequencer-lease_ that indicates a bound on entries assigned by the sequencer for normal-write by clients. When it gets close to the limit, a sequencer can renew the lease by persisting a higher bound. 

In case the sequencer crashes, a fail-over sequencer needs to read the previous sequencer's lease. Below the previous sequencer's lease bound, the fail-over sequencer allows clients to only use recovery-write. The new sequencer can get a lease on entries starting just past the previous sequencer's bound.

### 1-QR and Paxos

Readers familiar with Paxos, View-Stamped Replication (VR) and Raft, will recognize that the recovery-write protocol is identical to these. However, the normal-write protocol is unique to Corfu. It is an optimization stemming from the use of a soft-state sequencer, that allows to assign a _default leader_ on-the-fly to the first writer. In this way, the first writer that attempts to write an entry can avoid the first phase of consensus, without using increased quorums (like Fast Paxos), and without using a fixed leader (like Paxos, VR, or Raft). 

## Write-Once-Address-Spaces and Replication

Inside the Corfu runtime package, replication protocols are accessed when the runtime library invokes `write` on a `WriteOnceAddressSpace` (WOAS) object. A WOAS expresses a writable address space, hiding any configuration details. Those are captured in the `CorfuDBView` field inside the WOAS. Each `segment` of a `CorfuDBView` may have its own replication regime, and has an associated object implementing an `IReplicationProtocol` interface. 

A `write` operation on a WOAS identifies the relevant segment and invokes the `write` method of the replication protocol associated with it.

A `read` operation is similar.

