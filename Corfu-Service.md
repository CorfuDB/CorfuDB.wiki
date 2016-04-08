A Corfu service is deployed in one binary (JVM) that bundles all server-side functionality. In this way, admins simply deploy the entire service wherever a Corfu function needs to run.

     |------------------------------------------------------------|
     |                                                            |
     |                                  |----------------------|  |
     |                   ---------------|  SequencerServer     |  |
     |                  /               |----------------------|  |
     |    |---------|  /                                          |
     |    | Service | /                 |----------------------|  |
     |----|   Router|-------------------|  LogUnitServer       |  |
     |    |---------| \                 |----------------------|  |
     |                 \                                          |
     |                  \               |----------------------|  |
     |                   ---------------|  LayoutsServer       |  |
     |                                  |----------------------|  |
     |                                                            |
     |------------------------------------------------------------|

The package `org.corfudb.infrastructure` contains the Corfu service components: `LayoutServer`, `SequencerServer`, and `LogUnitServer` and `BaseServer`. 



More details about each component are provided in the following pages: [[Layout server|layoutServer]], [[Sequencer server|sequencerServer]], [[LoggingUnit server|logUnitServer]]. 

![server architecture]( https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/components.png )

The service picture above depicts the IO path of a Corfu message arriving at a Corfu server. The request is intercepted by `NettyServerRouter`. Inside `NettyServerRouter` there is a map `handlerMap` that relates Corfu message-types `CorfuMsg.CorfuMSgType` to the relevant `IServer.handleMessage` handler. Each component implements the `IServer` interface: it overrides the handler `handleMessage`, and uses `sendResponse` to return responses. 

When a server is brought up, it has no layout information and no active components. 

* activating service components
* updating the layout

### IServer interface

Each component implements the `IServer` interface and is required to override only a single method, `handleMessage()`. The method takes three parameters, `(CorfuMsg msg, ChannelHandlerContext ctx, IServerRouter r)`:
  * `org.corfudb.protocols.wireprotocol.CorfuMsg` is a base class which is used for communication inside Corfu. `org.corfudb.protocols.wireprotocol` contains a bunch of message-types which extend this base class. 
  * `ChannelHandlerContext` is a channel context used by the underlying netty layer
  * `IServerRouter` is a utility interface with a single method `sendResponse`. This method takes three parameters `(ChannelHandlerContext ctx, CorfuMsg inMsg, CorfuMsg outMsg)`. The first is the channel context utilized by the underlying netty layer. The second is the incoming `CorfuMsg`, provided for reference. The response is captured in another messages of type `CorfuMsg`.

See also [[RPC framework|RPC-framework]] for details on the Corfu netty-based RPC framework.

