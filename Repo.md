## A Corfu software repository walk-through

The main package `org.corfudb` has two main parts, service infrastructure `org.corfudb.infrastructure` and client-side runtime `org.corfudb.runtime`.

### Service Infrastructure `org.corfudb.infrastructure`

A Corfu service contains a Netty service endpoint. Behind it there are several service components, such as a layout-keeper, a sequencer, and a logging-unit. The service-endpoint multiplexes requests and routes them to the appropriate service component.

Each component implements the `IServer` interface and is required to override only a single method, `handleMessage()`. The method takes three parameters, `(CorfuMsg msg, ChannelHandlerContext ctx, IServerRouter r)`:
  * `org.corfudb.protocols.wireprotocol.CorfuMsg` is a base class which is used for communication inside Corfu. `org.corfudb.protocols.wireprotocol` contains a bunch of message-types which extend this base class. 
  * `ChannelHandlerContext` is a channel context used by the underlying netty layer
  * `IServerRouter` is a utility interface with a single method `sendResponse`. This method takes three parameters `(ChannelHandlerContext ctx, CorfuMsg inMsg, CorfuMsg outMsg)`. The first is the channel context utilized by the underlying netty layer. The second is the incoming `CorfuMsg`, provided for reference. The response is captured in another messages of type `CorfuMsg`.

See also [[Corfu netty RPC page|AsyncIO]] for more details on the Curfo netty-based RPC layer.

There are currently three components implementing IServer: `LayoutServer`, `SequencerServer`, and `LogUnitServer`. Additionally, `BaseServer` is implements a trivial ping/pong service.

![server architecture]( https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/server_arch.png )

The server architecture diagram depict the IO path of a Corfu message arriving at a server. The request is intercepted by `NettyServerRouter`. Inside `NettyServerRouter` there is a map `handlerMap` that relates Corfu message-types `CorfuMsg.CorfuMSgType` to `IServer` handlers. When a request arrives, the correct handler is invoked by the service router. The service returns a response via `sendResponse`. 

When a server is brought up, it has no layout information and no active components. 

* activating service components
* updating the layout