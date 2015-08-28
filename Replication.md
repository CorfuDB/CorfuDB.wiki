# Replication in Corfu

Every log-entry in Corfu is replicated on multiple logging-units for durability and availability. Replication is done automatically when entries are added to the log; Corfu applications need not worry about explicitly replicating data. 

Each Corfu instance has a configuration that determines the log replication level, the replication scheme, and the logging-units which store data replicates. See [configuration and deployment](./configuration) for a description of the configuration-specification syntax and examples.

Corfu can employ different replication schemes, each has to implement the IReplicationProtocol interface and designated by the configuration view. A detailed description of the replication schemes appears under the links below:

* [Chain Replication (CR)](./Chain-Replication)

* [1-Phase Quorum Replication (1-QR)](./Quorum-Replication)


