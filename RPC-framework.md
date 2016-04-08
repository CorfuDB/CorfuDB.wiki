The communication between Corfu client-side runtime and Corfu servers is done through an asynchronous RPC communication framework that uses [netty.io](http://netty.io). For testing purposes, there is an emulation RPC framework, see [[RPC-emulation]].

The components of the PRC framework are:

* Asynchronous server
* Asynchronous client
* Wire-protocol

------
# Server framework

### Service Router

The picture above depicts the IO path of a Corfu message arriving at a Corfu server. The request is intercepted by `NettyServerRouter`. Inside `NettyServerRouter` there is a map `handlerMap` that relates Corfu message-types `CorfuMsg.CorfuMSgType` to the relevant `IServer.handleMessage` handler. Each component implements the `IServer` interface: it overrides the handler `handleMessage`, and uses `sendResponse` to return responses. 

In Corfu, a server-side router has to implement the IServerRouter interface. It has two roles, one is to route incoming requests to approriate servers. A server is any class that implements the IServer interface. Upon message arrival whose type matches a service, the router invokes handleMessage on the server. The second role of the router is to implement the sendRepsonse method:

                                                       |--------------
                                                   |--------------   |
     -----------                               --------------    |   |
     |         |     invoke handleMessage      |            |    | 3 |
     | IServer-|   --------------------------> | IServer    |  2 |----
     | Router  |                               |     1      |    |
     |         |   <-------------------------- |            |-----
     -----------      invoke sendResponse      --------------



In the production, distributed Corfu infrastructure uses `NettyServerRouter` as the RCP server-side router. When a message arrives, `NettyServerRouter` intercepts it, and selects the appropriate handler based on the message type. It dispatches the handler with three parameter, the incoming message, and the channel it arrives on for context, and a self-reference to the router.

## Server Endpoint

The class `CorfuService` in the `infrastructure` package implements a netty RPC service endpoint. A service can register itself as an RPC handler via `NettyServerRouter.addServer()`. This call adds the calling service and all the messages it handles to a map called `NettyServerRouter.handlerMap`, which associates message types with service handlers.

In order to register itself as a handler, a service needs to implement the `infrastructure.IServer` interface and override a single method `handleMessage`.
 
For example, the `handleMessage` of `infrastructure.SequencerServer` increments the maximal index of the log and returns it:

    class ServerServer implements IServer {

        @Override
        public void handleMessage(CorfuMsg msg, ChannelHandlerContext ctx, IServerRouter r) {
            TokenRequestMsg req = (TokenRequestMsg) msg;
            r.sendResponse(ctx, msg, new TokenResponseMsg(max));
            max++;
        }
    }

The utility method `sendResponse` is provided by the IServerRouter class for responding to the requester. 

`CorfuServer` is instantiated with an input configuration. The main configuration parameter is a port to listen on. After it is constructed, the method `serve` contains the main service loop, which sets up a worker-thread pool to handle incoming requests in parallel, and dispatch `NettyServerRouter.channelRead()` on them.

-----

### Asynchronous RPC client

The abstract `AbstractNettyProtocol` provides a framework for client to interact with servers. The framework sets up a thread pool to handle outgoing requests and incoming messages using `NioEventLoopGroup`. 

Each specific client protocol must instantiate this class with a response-handler class that extends `NettyRPCChannelInboundHandlerAdapter`. A response handler of the appropriate type needs to be supplied as parameter to the constructor. The handler class needs to override the method `handleMessage`, which gets an incoming response as input:

    class DummyClientHandler extends NettyRPCChannelInboundHandlerAdapter {

            @Override
            public void handleMessage(..., NettyDummyResponseMsg message) {
                    ...
            }
        }

AbstractNettyProtocol contains several utility methods for client classes to use. ...

A complete dummy Netty Corfu client is pasted below for template:

    /**
     * This class implements a bare Netty Corfu client, which doesn't do much, but is useful as template.
     */
    public class DummyClient extends AbstractNettyProtocol<DummyClient.DummyClientHandler> {

      public DummyClient(String host, Integer port, Map<String,String> options, long epoch)
      {
        super(host, port, options, epoch, new DummyClientHandler());
      }

      public CompletableFuture<Boolean> sendDummyRequest() {
        NettyCorfuMsg r = new NettyCorfuMsg();
        return handler.sendMessageAndGetCompletable(getEpoch(), r);
      }

      static class DummyClientHandler extends NettyRPCChannelInboundHandlerAdapter {

        @Override
        public void handleMessage(NettyDummyResponseMsg message)
        {
            switch (message.getMsgType())
            {
                case PONG:
                    completeRequest(message.getRequestID(), message.getAck());
                    break;
            }
        }
    }


------

### Messages

Message formats are defined inside the package `org.corfudb.infrastructure.wireprotocol`. 

The base class for all communication messages is `NettyCorfuMsg`. It contains several fields which are common to all message types:

* A UUID indeitifying the originator (client)
* A unique request ID
* A message type
* An epoch   

Specific message classes extend `NettyCorfuMsg` with additional fields. They must override two main methods:

* `serialize`: Write the message contents into a buffer provided by the caller.
* `fromBuffer`: Process the message payload in a message-specific manner, after the leading common fields have been extracted from the message. 

Among the specific message types which extend NettyCorfuMsg are: `TOKEN_REQ`, `TOKEN-RES`, `WRITE`, `READ_REQUEST`, `READ_RESPONSE`, all the error responses from various services, and others.

For example, the abstract class `NettyLogUnitMetadataMsg` extends the base `NettyCorfuMsg` class with meta-information. The meta-data is given as a map of key-types to values:

* `STREAM`: a meta-data field that indicates for a log entry the stream(s) it belongs to.

* `RANK`: a meta-data field used by the quorum-replication protocol in order to provide consistent replication.  

Presently, only one class `NettyLogUnitPayloadMsg` extends `NettyLogUnitMetadataMsg`. This class adds a payload to messages. This class uses ByteBuf to allow simultaneously serializing into a buffer and de-serializing (reading) from it. 

