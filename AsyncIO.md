# Asynchronous IO in Corfu 

All the communication between Corfu clients (via the runtime) and the Corfu servers is done through an asynchronous RPC communication layer. The current implementation of the communication layer uses [netty.io](http://netty.io). A useful Netty tutorial can be found in the [See All Hear All](http://seeallhearall.blogspot.com/) blog.

The components of the communication layer are:

* Asynchronous server framework
* Asynchronous client library
* Messages

------

### Server framework

The abstract class `AbstractNettyServer` provides a framework for servers. Specific services extend this class. Each specific service must override the method `processMessage`, which is a handler for incoming requests. It gets an incoming message as input, and the channel it arrives on for context.

For example, the `processMessage` of `NettyStreamingSequencerServer` increments the maximal index of the log and returns it:

     class NettyStreamingSequencerServer extends AbstractNettyServer {

       @Override
       void processMessage(NettyCorfuMsg msg, ChannelHandlerContext ctx)
       {
          NettyStreamingServerTokenResponseMsg resp = new NettyStreamingServerTokenResponseMsg(max);
          sendResponse(resp, msg, ctx); 
       }
     }

There is one additional method which every service must override, `parseConfiguration`. This method is used for initializing a service. It is invoked before everything else, when the service is deployed, and is passed the service-specific parameters (if any). 

The utility method `sendResponse` is provided by the base abstract `AbstractNettyServer` class for responding to the requester. 

`AbstractNettyServer` is instantiated with an input configuration. The main configuration parameter is a port to listen on. After an AbstractNettyServer is constructed, the method `serve` contains the main service loop, which sets up a worker-thread pool to handle incoming requests in parallel, and dispatch `processMessage` on them.

For example, the following codes sets up a streaming-sequencer server `NettyStreamingSequencerServer` to run a serve-loop that listens on port 9999:

            NettyStreamingSequencerServer ds = new NettyStreamingSequencerServer ();
            ds.getInstance(new HashMap<String, Object>(){{
                    put("port", 9999);
                }});
            ds.run();  

-----

### Asynchronous RPC client

On the client-side, the runtime sets up a Netty client endpoint per target server, e.g., per sequencer or per logging-unit. 

A client sets up a worker thread pool to handle outgoing requests and incoming responses by invoking the Netty utility `NioEventLoopGroup`.  It sets up a socket connection with the target server and associates with this socket the worker pool via the Netty utility `Bootstrap.connect`. Using the `Bootstrap.handler` utility, a client associates an incoming message handler. The handler should extend  `NettyRPCChannelInboundHandlerAdapter`, and override the method `handleMessage`. 

The class `NettyRPCChannelInboundHandlerAdapter` provides client-side asynchronous RPC handling, extending the base Netty class `ChannelInboundHandlerAdapter`. 

Asynchronous RPCs are handled by `sendMessage` or `sendMessageAndGetCompletable`:

* Asynchronously sends a message of type `NettyCorfuMsg`
* Insert a completableFuture into a map `rpcMap` of pending RPC requests' futures
* (`sendMessageAndGetCompletable`:) Return the completableFuture to the caller for tracking completion

For example, setting up a Netty dummy runtime endpoint is done as follows: 

    workerGroup = new NioEventLoopGroup(Runtime.getRuntime().availableProcessors() * 2); 
    NettyRPCChannelInboundHandler handler = new DummyClientHandler();
    Bootstrap b = new Bootstrap().
    b.group(workerGroup);
    b.handler(new ChannelInitializer<SocketChannel>() {
                @Override
                public void initChannel(SocketChannel ch) throws Exception {
                    ch.pipeline().addLast(new LengthFieldBasedFrameDecoder(Integer.MAX_VALUE, 0, 4, 0, 4));
                    ch.pipeline().addLast(handler);
                }
            });
    if (!b.connect(host, port).awaitUninterruptibly(5000)) {
        throw new RuntimeException("Couldn't connect to endpoint " + this.getFullString());
    }
    handler.sendMessage(new NettyCorfuMsg(NettyCorfuMsgType.NettyCorfuMsgType.ERROR_OK) );

The response handler is as follows: 

    class DummyClientHandler extends NettyRPCChannelInboundHandlerAdapter {

            @Override
            public void handleMessage(..., NettyCorfuMsg message) {
                    ...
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

