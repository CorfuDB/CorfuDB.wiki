The client-side runtime implements a distributed, shared global log. The code for all of these algorithms is in package `runtime.view`.

The log is striped over a cluster of logging-units, each running on a node that has a LogUnitServer. Each log offset is mapped to a replicated group of logging-units for fault tolerance.

; Append
: Appending an entry to the log is done in two steps. The first step reserves an offset in the log by contacting a node that has a SequencerServer. The second step writes content directly to the logging-units mapped to the offset. 

; Read
: Reading an offset is done in one step, directly delivering content from logging-units mapped to the offset. The details of the writing and reading algorithm depend on the replication scheme. 

; Striping
: The mapping scheme that stripes the log over logging-units and the replication scheme are maintained by a layout-service. This is a highly-available service, running on a group of nodes that each has a LayoutServer.

; `SequencerView` 
: implements the offset reservation algorithm. It contains the SequencerClient endpoints, and interacts with SequencerServer component(s). It main function is to obtain the next offset(s) in the log.

; `LayoutView` 
: is a configuration manager. It interacts with the group of LayoutServer components. It obtains an initial layout, and drives configuration changes using a two-phase quorum consensus protocol.

; `AbstractReplicationView` 
: implements replication over a set of logging units. There are two instances that extend it, `ChainReplicationView` and `QuorumReplicationView`, each implementing a different replication regime. Each replication view contains a group of LogUnitClient endpoints. 

For example, say that a deployed Corfu service looks like the following picture. 

    ----------------------------------------------------------------------------- 
            |                      |                      |                     | 
      |-----------|          |-----------|          |-----------|          |-----------|
      | LogUnit-  |          | LogUnit-  |          | Layout-   |          | Sequencer-|
      |   Server  |--|       |   Server  |--|       |   Server  |--|       |  Server   |
      |   A-1     |  |       |   B-1     |  |       |     1     |  |       |-----------|
      |-----------|  |       |-----------|  |       |-----------|  | 
         |  A-2      |          |  B-2      |          |    2      |
         |-----------|          |-----------|          |-----------|


The runtime has the following views corresponding to this deployment:

     |----------------------------------------------------------------------------------|
     |  |-----------------|  |----------------|  |----------------|  |---------------|  |
     |  |  |-----------|  |  | |-----------|  |  | |-----------|  |  | |-----------| |  |
     |  |  | LogUnit-  |  |  | | LogUnit-  |  |  | | Layout-   |  |  | | Sequencer-| |  |
     |  |  |   Client  |  |  | |   Client  |  |  | |   Client  |  |  | |  Client   | |  |
     |  |  |   A-1     |  |  | |   B-1     |  |  | |     1     |  |  | |-----------| |  |
     |  |  |-----------|  |  | |-----------|  |  | |-----------|  |  |               |  |
     |  |                 |  |                |  |                |  |               |  |    
     |  |  |-----------|  |  | |-----------|  |  | |-----------|  |  | SequencerView |  |
     |  |  | LogUnit-  |  |  | | LogUnit-  |  |  | | Layout-   |  |  |---------------|  | 
     |  |  |   Client  |  |  | |   Client  |  |  | |   Client  |  |                     | 
     |  |  |   A-2     |  |  | |   B-2     |  |  | |     2     |  |                     |
     |  |  |-----------|  |  | |-----------|  |  | |-----------|  |                     |
     |  |                 |  |                |  |                |                     |
     |  | ReplicationView |  | ReplicationView|  | LayoutView     |                     |
     |  |-----------------|  |----------------|  |----------------|                     |
     |                                                                                  |
     |                                                          AddressSpaceView        |
     |----------------------------------------------------------------------------------|

`AddressSpaceView` represents the entire log, mapping offsets to replication groups. `AddressSpaceView` is a compound algorithm, which makes use of other views, and implements a log. It reserves sequence offsets through SequencerView. It writes to the log by mapping an offset to a set of LogUnitServers, and replicating over the set via a ReplicationView algorithm.

