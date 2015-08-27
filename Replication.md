# Replication in Corfu

Every log entry in Corfu is replicated on multiple logging-units for durability and availability. Replication is done automatically when entries are added to the log and Corfu applications need not worry about replicating data. 

Each Corfu instance has a configuration that determines the replication level, the replication scheme, and the logging-unit which store replicated data. See [configuration and deployment](configuration) for a description of the configuration-specification syntax and examples.

Corfu currently supports a single type of replication scheme called Chain Replication (CR). In CR, the replicas are arranged in a linear chain. The CR `write` protocol first tries to write to the head of the chain. Only the first writer will succeed, as logging-units prevent overwriting existing entries. The write protocol copies the entry from the head to the tail, one chain-link at a time. The entry is considered committed and becomes visible for reads only when a copy of the data reaches the tail.

CR guarantees consensus of the value of the chain even in face of reconfiguration which leaves only any sub-chain surviving.

In the future, additional replication schemes will be provided.

## Write-Once-Address-Spaces and Replication

Inside the Corfu runtime package, replication protocols are accessed when the library invokes `write` on a `WriteOnceAddressSpace` (WOAS) object. A WOAS expresses a writable address space, hiding any configuration details. Those are captured in the `CorfuDBView` field inside the WOAS. Each `segment` of a `CorfuDBView` may have its own replication regime, and has an associated object implementing an `IReplicationProtocol` interface. 

A `write` operation on a WOAS identifies the relevant segment and invokes the `write` method of the replication protocol associated with it.

A `read` operation is similar ...

