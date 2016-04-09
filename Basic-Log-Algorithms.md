The client-side runtime contains algorithms that use server components in order to implement a distributed, shared global log. The code of these algorithms is in package `runtime.view`.

`SequencerView` is an offset reservation algorithm. It contains the SequencerClient endpoints, and interacts with SequencerServer component(s). It main function is to obtain the next offset(s) in the log.

`LayoutView` is a configuration manager. It interacts with the group of LayoutServer components. It obtains an initial layout, and drives configuration changes using a two-phase quorum consensus protocol.

`AbstractReplicationView` implements replication over a set of logging units. There are two instances that extend it, `ChainReplicationView` and `QuorumReplicationView`, each implementing a different replication regime. Replication is carried over LogUnitClient endpoints. 

For example, say that a deployed Corfu service looks like the following picture. 

    ----------------------------------------------------------------------------- 
            |                      |                      |                     | 
      -------------          -------------          -------------          -------------
      | LogUnit-  |          | LogUnit-  |          | Layout-   |          | Sequencer-|
      |   Server  |--|       |   Server  |--|       |   Server  |--|       |  Server   |
      |   A-1     |  |       |   B-1     |  |       |     1     |  |       -------------
      -------------  |       -------------  |       -------------  | 
         |  A-2      |          |  B-2      |          |    2      |
         |-----------|          |-----------|          |-----------|


The runtime has the following views corresponding to this deployment:

     |----------------------------------------------------------------------------------|
     |  |-----------------|  |----------------|  |----------------|  |---------------|  |
     |  |  -------------  |  | -------------  |  | -------------  |  | ------------- |  |
     |  |  | LogUnit-  |  |  | | LogUnit-  |  |  | | Layout-   |  |  | | Sequencer-| |  |
     |  |  |   Client  |  |  | |   Client  |  |  | |   Client  |  |  | |  Client   | |  |
     |  |  |   A-1     |  |  | |   B-1     |  |  | |     1     |  |  | ------------- |  |
     |  |  -------------  |  | -------------  |  | -------------  |  |               |  |
     |  |                 |  |                |  |                |  |               |  |    
     |  |  -------------  |  | -------------  |  | -------------  |  | SequencerView |  |
     |  |  | LogUnit-  |  |  | | LogUnit-  |  |  | | Layout-   |  |  |---------------|  | 
     |  |  |   Client  |  |  | |   Client  |  |  | |   Client  |  |                     | 
     |  |  |   A-2     |  |  | |   B-2     |  |  | |     2     |  |                     |
     |  |  -------------  |  | -------------  |  | -------------  |                     |
     |  |                 |  |                |  |                |                     |
     |  | ReplicationView |  | ReplicationView|  | LayoutView     |                     |
     |  |-----------------|  |----------------|  |----------------|                     |
     |                                                                                  |
     |                                                          AddressSpaceView        |
     |----------------------------------------------------------------------------------|

`AddressSpaceView` represents the entire log, mapping offsets to replication groups. `AddressSpaceView` is a compound algorithm, which makes use of other views, and implements a log. It reserves sequence offsets through SequencerView. It writes to the log by mapping an offset to a set of LogUnitServers, and replicating over the set via a ReplicationView algorithm.

