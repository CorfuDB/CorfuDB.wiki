# Replication in Corfu

Every log-entry in Corfu is replicated on multiple logging-units for durability and availability. Replication is done automatically when entries are added to the log; Corfu applications need not worry about explicitly replicating data. 

Each Corfu instance has a configuration that determines the log replication level, the replication scheme, and the logging-units which store data replicates. See [configuration and deployment](configuration) for a description of the configuration-specification syntax and examples.

Corfu currently supports a single type of replication scheme called Chain Replication (CR). In CR, the replicas are arranged in a linear chain. The CR `write` protocol first tries to write to the head of the chain. Only the first writer will succeed, and logging-units will prevent overwriting existing entries. The write protocol copies the entry-value from the head to the tail, one chain-link at a time. The entry is considered committed and becomes visible for reads only when a copy of the data reaches the tail.

It the writer of an entry fails or suspends before it completes copying the write to the tail, other clients might get stuck when reading the sequence. Corfu contains a mechanism that pushes the log forward in this case called _hole filling_. Hole filling is just like a normal write, but it tries to write a special "junk" mark at the entry. The hole filling protocol first tries to write to the head a junk mark. Then it copies the entry -alue from the head to the tail, on chain-link at a time, just like a normal write. The result is that if the chain was partially filled, the hole filling protocol helps complete it. Otherwise, it fills it with junk. Either way, only one value ever reaches the tail of the chain and there is consensus on this value.

### Chain Replication Reconfiguration

When a reconfiguration occurs, the group of logging-units that constitute a CR group can change. In order to preserve the safety of the log, the reconfiguration mechanism must guarantee that every committed log-entry remain committed and the committed value survives.

There are two cases to consider.

1. Reconfiguration removes some links of the chain. This case is straight-forward to handle. In a sub-chain of a chain, any value that was previously committed remains committed in the sub-chain. An entry that was previously only partially written may later complete in the new chain or it may disappear. In either case, no safety of any committed entry is lost. 

2. Reconfiguration adds link to the chain (or to a sub-chain). Handling this case requires caution. The new links must be successors to all the links of the original chain. Additionally, if a value has been committed in the original chain, then that value must be copied to the new links before the new chain can become functional.

## 

## Write-Once-Address-Spaces and Replication

Inside the Corfu runtime package, replication protocols are accessed when the library invokes `write` on a `WriteOnceAddressSpace` (WOAS) object. A WOAS expresses a writable address space, hiding any configuration details. Those are captured in the `CorfuDBView` field inside the WOAS. Each `segment` of a `CorfuDBView` may have its own replication regime, and has an associated object implementing an `IReplicationProtocol` interface. 

A `write` operation on a WOAS identifies the relevant segment and invokes the `write` method of the replication protocol associated with it.

A `read` operation is similar ...

