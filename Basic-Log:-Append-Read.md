The client-side runtime implements a distributed, shared global log. 
The code for all of these algorithms is in package `runtime.view`. 

The picture below gives a snapshot of the various components of this package. For example, say that a deployed Corfu service looks like the following picture. 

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


### Striping and Replication
Generally, the log is striped over a cluster of logging-units, each running on a node that has a LogUnitServer. Each log offset is mapped to a replicated group of logging-units for fault tolerance. 

### Layout view: 
The mapping scheme that stripes the log over logging-units and the replication scheme are maintained by a layout-service. This is a highly-available service, running on a group of nodes that each has a LayoutServer.
Inside the runtime, `LayoutView` has a group of LayoutClient endpoints that interact with LayoutServers. LayoutView obtains an initial layout. When a client wants to change the layout, LayoutView drives the configuration changes using a two-phase quorum consensus protocol. See [[Configuration Changes]] for more details about the protocol

### Appending and Reading
Appending an entry to the log is done in two steps. 

1. The first step reserves an offset in the log by contacting a node that has a SequencerServer. `SequencerView` implements the offset reservation algorithm. It contains the SequencerClient endpoints, and interacts with SequencerServers. It main function is to obtain the next offset(s) in the log.

2. The second step writes content directly to the logging-units mapped to the offset. 
`AbstractReplicationView` implements replication over a set of logging units. Each replication view contains a group of LogUnitClient endpoints. There are two instances that extend it, `ChainReplicationView` and `QuorumReplicationView`, each implementing a different replication regime.  

Reading an offset is done in one step, directly delivering content from logging-units mapped to the offset. 

The details of the writing and reading algorithm depend on the replication scheme; see [[Replication]] for more details. 

### AddressSpace view
`AddressSpaceView` represents the entire log. This is a compound view, which makes use of the other views and implements a log. It reserves sequence offsets through SequencerView. It discovers how to map offsets to replica sets of logging-units using LayoutView. It writes to the log by mapping an offset to a set of LogUnitServers, and replicating over the set via a ReplicationView algorithm. 

