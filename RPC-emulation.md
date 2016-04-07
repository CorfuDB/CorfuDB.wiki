## RPC emulation for testing

The test folder includes an RPC emulator for testing Corfu within a single JVM without any real network/socket communication.

In Corfu, a server-side _router_ has to implement the `IServerRouter` interface. It has two roles, one is to route incoming requests to approriate servers. A server is any class that implements the `IServer` interface. Upon message arrival whose type matches a service, the router invokes `handleMessage` on the server. The second role of the router is to implement the `sendRepsonse` method:

                                                         |--------------
                                                     |--------------   |
       -----------                               --------------    |   |
       |         |     invoke handleMessage      |            |    | 3 |
       | IServer-|   --------------------------> | IServer    |  2 |----
       | Router  |                               |     1      |    |
       |         |   <-------------------------- |            |-----
       -----------      invoke sendResponse      --------------


In the production, distributed Corfu infrastructure uses `NettyServerRouter` as the RPC server-side router.

In emulation (during unit tests), the class `TestServerRouter` routes messages to only one service component (`serverUnderTest`). It exposes an explicit method `sendServerMessage`, instead of getting messages off of a real transport channel. The method invokes `handleMessage` directly on the server under test. It maintains a queue of response messages `responseMessages`. 


       -----------                               -------------- 
       | Test-   |     invoke handleMessage      |            |
       | Server- |   --------------------------> | IServer    |
       | Router  |                               |            |
       |         |   <-------------------------- |            |
       -----------      invoke sendResponse      --------------




The server-side emulation test is used in one abstract class, `AbstractServerTest`. The test server-side components (`LayoutServerTest`, `LogUnitServerTest` and `SequencerServerTest`) each extends this class. The class instantiates a TestServerRouter with a single server instance (where a server is anything that implements the `IServer` interface). It provides additional methods for handling messages, `getResponseMessages`, which returns a list of all responses from this server, and `getLastMessage`, which returns the last response in the list. This allows the unit test framework to make assertions on messages produced by the servers.