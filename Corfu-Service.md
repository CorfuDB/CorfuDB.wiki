A Corfu service is deployed in one binary (JVM) that bundles all server-side functionality. In this way, admins simply deploy the entire service wherever a Corfu function needs to run, turning on/off the components they desire to activate.

     |------------------------------------------------------------|
     |                                                            |
     |                                  |----------------------|  |
     |                   ---------------|  SequencerServer     |  |
     |                  /               |----------------------|  |
     |    |---------|  /                                          |
     |    | Service | /                 |----------------------|  |
 ---------|   Router|-------------------|  LogUnitServer       |  |
     |    |---------| \                 |----------------------|  |
     |                 \                                          |
     |                  \               |----------------------|  |
     |                   ---------------|  LayoutsServer       |  |
     |                                  |----------------------|  |
     |                                                            |
     |------------------------------------------------------------|

The package `org.corfudb.infrastructure` contains the Corfu service components: `LayoutServer` ([[Layout server|layoutServer]]), `SequencerServer` ([[Sequencer server|sequencerServer]]), and `LogUnitServer` ([[LoggingUnit server|logUnitServer]]). Each of them extends the based class `BaseServer`. A `RouterServer` multiplexes/demultiplex RPCs to/from the various components.

See [[RPC framework|RPC-framework]] for details on the Corfu netty-based RPC framework.

When a server is brought up, it has no layout information and no active components. 

* TODO: document how to bootstrap the layout

### IServer interface

Each component implements the `IServer` interface and is required to override only a single method, `handleMessage()`. The method takes three parameters, `(CorfuMsg msg, ChannelHandlerContext ctx, IServerRouter r)`:
  * `org.corfudb.protocols.wireprotocol.CorfuMsg` is a base class which is used for communication inside Corfu. `org.corfudb.protocols.wireprotocol` contains a bunch of message-types which extend this base class. 
  * `ChannelHandlerContext` is a channel context used by the underlying netty layer
  * `IServerRouter` is a utility interface with a single method `sendResponse`. This method takes three parameters `(ChannelHandlerContext ctx, CorfuMsg inMsg, CorfuMsg outMsg)`. The first is the channel context utilized by the underlying netty layer. The second is the incoming `CorfuMsg`, provided for reference. The response is captured in another messages of type `CorfuMsg`.


