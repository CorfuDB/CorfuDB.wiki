# Netty Asynchronous IO in Corfu 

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

A full, dummy Netty Corfu server code which actually compiles (but does nothing useful) is pasted below. The easiest way to form a new service is to copy this code and fill in the server logic:

    /**
     * This class implements a bare Netty Corfu service, which doesn't do much, but is useful as template.
     */
    public class NettyDummyServer extends AbstractNettyServer {

      private boolean serverState = false; // server-specific state

      public NettyDummyServer() {
      }

      /**
       * this method is invoked at server startup, before it enters the server main loop.
       * @param configuration bootstrap  parameters
       */
      @Override
      void parseConfiguration(Map<String, Object> configuration) {
      }

      /**
       * this method processes incoming service requests.
       * @param corfuMsg the request message
       * @param ctx Netty context, used for returning responses
       */
      @Override
      public void processMessage(NettyCorfuMsg corfuMsg, ChannelHandlerContext ctx) {

        switch (corfuMsg.getMsgType())
        {
            case DUMMY_REQ:
                serverState = true;
                NettyDummyResponseMsg resp = new NettyDummyResponseMsg(true);
                sendResponse(resp, corfuMsg, ctx);
                break;
        }
      }

      // end of class NettyDummyServer
    }

    /**
     * class used for the dummy-server response messages. 
     * A similar class should be defined for dummy-server request messages. 
     */
    public class NettyDummyResponseMsg extends NettyCorfuMsg {

      boolean ack = false;

      public NettyDummyResponseMsg(boolean ack) {
        this.msgType = NettyCorfuMsg.NettyCorfuMsgType.DUMMY_RES;
        this.ack = ack;
      }

      /**
       * Serialize the message into the given bytebuffer.
       *
       * @param buffer The buffer to serialize to.
       */
      @Override
      public void serialize(ByteBuf buffer) {
        super.serialize(buffer);
        buffer.writeBoolean(ack);
      }

      /**
       * Parse the rest of the message from the buffer. Classes that extend NettyCorfuMsg
       * should parse their fields in this method.
       *
       * @param buffer
       */
      @Override
      public void fromBuffer(ByteBuf buffer) {
        super.fromBuffer(buffer);
        ack = buffer.readBoolean();
      }
    }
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

