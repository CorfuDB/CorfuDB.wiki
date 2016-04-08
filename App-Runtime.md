runtime.client contains the client-side runtime.

The client-side runtime maintains a view which has client-side protocols for interacting directly with server-side endpoints. As shown in the picture below, for every Corfu service component there is a client-side endpoint in the view. The endpoints interact using the asynchronous RPC framework, and there is a Router which multiplexes/de-multiplexes messages.

a SequencerClient endpoint interacts with a SequencerServer; a LogUnitClient interacts with a single LogUnitServer there is a logUnitClient; and a LayoutClient interacts with a single LayoutServer. NettyRouter multiplexes RPC.

    ---------app----------------------------------|
    |                                             |
    -----------------------------------------------
        |                  |                 |                 |           wire-protocol
    ----------------------------------------------------------------------------- 
            |                              |                           |
      -------------                   -------------              -------------
      | LogUnit-  |                   | Corfu-    |              | Corfu-    |
      |   Server  |                   |   server  |              |   server  |
      |   A-1
      -------------                   -------------              -------------


On top of clients there are views. The code is in runtime.view . it includes a layoutView, which imlements the layout protocol over the collection of layout servers. It contains Sequencer view for the sequencer view. ChainReplicationView implements replication over a set of logging units. It belongs to AddressSpaceView which represents the entire log , mapping to replication groups. 

A look at how the log is STORED on a cluster of logging units, and how the runtime representation of it using views:LogUnitClients objects per LU endpoint, ChainReplicationView per replica-set, and AddressSpaceView represents the entire cluster.

The mapping between log offsets to the approriate components of the ASView is managed by LayoutView, and internally, an object called Layout. 

StreamView talks both to SequencerView and AddressSpaceView and implements streams. 

On top of that is ObjectsView 
