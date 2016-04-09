`runtime.client` contains the client-side runtime. Most of the Corfu functionality is driven by client-side algorithms; the server-side components sit passively and wait for RPC calls, do not initiate any activity and do not communicate with one another.

There are several types of algorithms.
* `runtime.clients` contains client-side endpoints that interact directly with individual server-side components.
* `runtime.view` contains algorithms that implement logging over the full cluster of components. These include replication, configuration changes of the cluster, and others.
* `protocols.logprotocol` contains utilities for representing updates to application objects as log entries.  


### Clients: Protocol Endpoints

The package `runtime.clients` contains client-side endpoints that interacts directly with corresponding server-side endpoints. Every Corfu service component has a client-side endpoint: For each SequencerServer there is a SequencerClient, for each LogUnitServer a LogUnitClient, and for each LayServer a LayoutClient. A ClientRouter multiplexes/de-multiplexes RPC messages to/from the various endpoints.

Let's say that a deployed Corfu service looks like the following picture. 

    ----------------------------------------------------------------------------- 
            |                      |                      |                     | 
      -------------          -------------          -------------          -------------
      | LogUnit-  |          | LogUnit-  |          | Layout-   |          | Sequencer-|
      |   Server  |--|       |   Server  |--|       |   Server  |--|       |  Server   |
      |   A-1     |  |       |   B-1     |  |       |     1     |  |       -------------
      -------------  |       -------------  |       -------------  | 
         |  A-2      |          |  B-2      |          |    2      |
         |-----------|          |-----------|          |-----------|

The first thing that any client must do is establish a `CorfuRuntime` object. This object will instantiate a client endpoint for each of the components: LogUnitClient(A-1), LogUnitClient(A-2), LogUnitClient(B-1), LogUnitClient(B-2), LayoutClient(1), LayoutClient(2), and SequencerClient. A map of these endpoints is stored in `CorfuRuntime.nodeRouters`.

    nodeRouters map: 
      -------------       -------------       -------------       -------------
      | LogUnit-  |       | LogUnit-  |       | Layout-   |       | Sequencer-|
      |   Client  |       |   Client  |       |   Cleint  |       |  Client   |
      |   A-1     |       |   B-1     |       |     1     |       -------------
      -------------       -------------       ------------- 
    
      -------------       -------------       ------------- 
      | LogUnit-  |       | LogUnit-  |       | Layout-   | 
      |   Client  |       |   Client  |       |   Cleint  | 
      |   A-2     |       |   B-2     |       |     2     | 
      -------------       -------------       ------------- 


### View: Log Algorithms

`runtime.view` contains algorithms that use all the cluster components to implement a distributed, shared global log whose entries is replicated.

`SequencerView` is an offset reservation algorithm. It contains the SequencerClient endpoints, and interacts with SequencerServer component(s). It main function is to obtain the next offset(s) in the log.

`LayoutView` is a configuration manager. It interacts with the group of LayoutServer components. It obtains an initial layout, and drives configuration changes using a two-phase quorum consensus protocol.

`AbstractReplicationView` implements replication over a set of logging units. There are two instances that extend it, `ChainReplicationView` and `QuorumReplicationView`, each implementing a different replication regime. Replication is carried over LogUnitClient endpoints. For example, in the picture above, if the runtime writes an entry which is mapped to logging-units A-1, A-2, then the ReplicationView will use LogUnitClient(A-1) and LogUnitClient(A-2) for writing.

`AddressSpaceView` represents the entire log, mapping offsets to replication groups. `AddressSpaceView` is a compound algorithm, which makes use of other views, and implements a log. It reserves sequence offsets through SequencerView. It writes to the log by mapping an offset to a set of LogUnitServers, and replicating over the set via a ReplicationView algorithm.

The mapping between log offsets to the approriate components of the ASView is managed by LayoutView, and internally, an object called Layout. 

StreamView talks both to SequencerView and AddressSpaceView and implements streams. 

On top of that is ObjectsView 
