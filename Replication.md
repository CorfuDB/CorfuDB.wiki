# Replication in Corfu

Every log-entry in Corfu is replicated on multiple logging-units for durability and availability. Replication is done automatically when entries are added to the log; Corfu applications need not worry about explicitly replicating data. 

Each Corfu instance has a configuration that determines the log replication level, the replication scheme, and the logging-units which store data replicates. See [configuration and deployment](configuration) for a description of the configuration-specification syntax and examples.

We now explain the replication schemes used in Corfu. In the description below, we refer to the logging-units simply as _replicas_ and describe how a single entry is replicated. 

## Chain Replication (CR)

Corfu currently supports a replication scheme called Chain Replication (CR). In CR, the replicas are arranged in a linear chain. Each replica is a link in the chain, one replica is the head and one is the tail. Typically, we use chains of length 2 (head and tail) or 3. 

The CR `write` protocol first tries to write to the head of the chain. Only the first writer will succeed, and replicas will prevent overwriting existing entries. The write protocol copies the entry-value from the head to the tail, one chain-link at a time. The entry is considered committed and becomes visible for reads only when a copy of the data reaches the tail.

Reader can read the tail of a chain. If a reader knows (through another mechanism) that a value already committed in a chain, then it can fetch the data from any chain link. 

### Hole Filling

It the writer of an entry fails or suspends before it completes copying the write to the tail, other clients might get stuck when reading the sequence. Corfu contains a mechanism that pushes the log forward in this case called _hole filling_. Hole filling is just like a normal write, but it tries to write a special "junk" mark at the entry. The hole filling protocol first tries to write to the head a junk mark. Then it copies the entry from the head to the tail, one chain-link at a time, just like a normal write. The result is that if the chain was partially filled, the hole filling protocol helps complete it. Otherwise, it fills it with junk. Either way, only one value ever reaches the tail of the chain and there is consensus on this value.

### CR Reconfiguration

When a reconfiguration occurs, the group of logging-units that constitute a CR group can change. In order to preserve the safety of the log, the reconfiguration mechanism must guarantee that every committed log-entry remain committed and the committed value survives.

There are two cases to consider.

1. Reconfiguration removes links from the chain. This case is straight-forward to handle. In a sub-chain of a chain, any value that was previously committed remains committed in the sub-chain. An entry that was previously only partially written may later complete in the new chain or it may disappear. In either case, no safety of any committed entry is lost. 

2. Reconfiguration adds link to the chain (or to a sub-chain). Handling this case requires caution. The new links must be successors to all the links of the original chain. Additionally, if a value has been committed in the original chain, then that value must be copied to the new links before the new chain can become functional.

## Quorum Replication

In the near future, we plan to add Quorum Replication (QR) in Corfu. In QR, there 2F+1 replicas, and the read and write protocol can access any subset of F+1. The advantage of QR is that the write protocol can commit a value using the fastest majority of replicas, and not have to wait for a slow (or failed) replica.

In QR, there are three write protocols, _normal-write_, _recovery-write_, and _hole-filling_. For every entry, only one client may ever obtain a capability to perform a normal-write. All other clients either perform recovery-write or hole-filling. The sequencer guarantees this property (more on this below).

The normal-write protocol tries to write the value tagged with rank 0 to a majority of the replicas. A replica will accept the value only if no other value (which must be tagged with a higher rank) was already written. Otherwise, it rejects the write.

The recovery-write protocol works in two phases. 

1. The first phase of the protocol selects a unique rank greater than 0 and tries to write the rank to a majority of the replicas. A replica will accept the rank only in no higher rank was written to it, and will reply with the value it stores, if any. Otherwise, it rejects the rank. 

2. If the first phase of the protocol succeeds in collecting responses from a majority, the second phase of the protocol proceeds as follows. First, the value with the highest rank returned in the first phase is selected, or the value of the recovery-write if none. Then the protocol tries to write this value with the new rank to a majority of the replicas. Once again, a replica will accept this value only if no higher rank was written to it, and it will store the value besides the rank. Otherwise, it will reject it. 

Finally, a hole-filling protocol works precisely like a recovery-write, but tries to write a junk-mark instead of a real value.

Readers familiar with Paxos, View-Stamped Replication and Raft, will recognize that the recovery-write protocol is identical to these. The normal-write protocol is unique to Corfu. It is a unique optimization stemming from the use of a soft-state sequencer, that allows to assign a _default leader_ capability on-the-fly to the first writer. In this way, the first writer that attempts to write an entry can avoid the first phase of consensus, without using increased quorums (like Fast Paxos), and without using a leader (like Paxos, VR, or Raft). 

## Write-Once-Address-Spaces and Replication

Inside the Corfu runtime package, replication protocols are accessed when the runtime library invokes `write` on a `WriteOnceAddressSpace` (WOAS) object. A WOAS expresses a writable address space, hiding any configuration details. Those are captured in the `CorfuDBView` field inside the WOAS. Each `segment` of a `CorfuDBView` may have its own replication regime, and has an associated object implementing an `IReplicationProtocol` interface. 

A `write` operation on a WOAS identifies the relevant segment and invokes the `write` method of the replication protocol associated with it.

A `read` operation is similar.

