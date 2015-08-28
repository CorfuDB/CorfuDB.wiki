# Replication in Corfu

Every log-entry in Corfu is replicated on multiple logging-units for durability and availability. Replication is done automatically when entries are added to the log; Corfu applications need not worry about explicitly replicating data. 

Each Corfu instance has a configuration that determines the log replication level, the replication scheme, and the logging-units which store data replicates. See [configuration and deployment](./configuration) for a description of the configuration-specification syntax and examples.

Corfu can employ different replication schemes, each has to implement the ICorfuDBReplication interface and designated by the configuration view. A detailed description of the replication schemes appears under the links below:

* [Chain Replication (CR)](./Chain-Replication)

* [1-Phase Quorum Replication (1-QR)](./Quorum-Replication)

# Write-Once-Address-Spaces and Replication

Inside the Corfu runtime package, replication protocols are accessed when the runtime library invokes `write` on a `WriteOnceAddressSpace` (WOAS) object. A WOAS expresses a writable address space, hiding any configuration details. Those are captured in the `CorfuDBView` field inside the WOAS. Each `segment` of a `CorfuDBView` may have its own replication regime, and has an associated object implementing an `IReplicationProtocol` interface. 

A `write` operation on a WOAS identifies the relevant segment and invokes the `write` method of the replication protocol associated with it.

A `read` operation is similar.

