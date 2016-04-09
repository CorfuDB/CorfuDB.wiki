
`runtime.view` contains algorithms that use all the cluster components to implement a distributed, shared global log whose entries is replicated.

`SequencerView` is an offset reservation algorithm. It contains the SequencerClient endpoints, and interacts with SequencerServer component(s). It main function is to obtain the next offset(s) in the log.

`LayoutView` is a configuration manager. It interacts with the group of LayoutServer components. It obtains an initial layout, and drives configuration changes using a two-phase quorum consensus protocol.

`AbstractReplicationView` implements replication over a set of logging units. There are two instances that extend it, `ChainReplicationView` and `QuorumReplicationView`, each implementing a different replication regime. Replication is carried over LogUnitClient endpoints. For example, in the picture above, if the runtime writes an entry which is mapped to logging-units A-1, A-2, then the ReplicationView will use LogUnitClient(A-1) and LogUnitClient(A-2) for writing.

`AddressSpaceView` represents the entire log, mapping offsets to replication groups. `AddressSpaceView` is a compound algorithm, which makes use of other views, and implements a log. It reserves sequence offsets through SequencerView. It writes to the log by mapping an offset to a set of LogUnitServers, and replicating over the set via a ReplicationView algorithm.

