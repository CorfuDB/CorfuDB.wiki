## RPC emulation for testing

The test folder includes an RPC emulator for testing Corfu within a single JVM without any real network/socket communication.

In Corfu, a server-side _router_ has to implement the `IServerRouter` interface. It has two roles, one is to route incoming requests to approriate servers. A server is any class that implements the `IServer` interface. Upon message arrival whose type matches a service, the router invokes `handleMessage` on the server. The second role of the router is to implement the `sendRepsonse` method:

                                                         |--------------
                                                     |--------------   |
       -----------                               --------------    |   |
       |         |     invoke handleMessage      |            |    | 3 |
       | server- |   --------------------------> | service-   |  2 |----
       | router  |                               | component 1|    |
       |         |   <-------------------------- |            |-----
       -----------      invoke sendMessage       --------------


In the production, distributed Corfu infrastructure uses `NettyServerRouter` as the RCP server-side router.

In emulation within a single JVM, the class `TestServerRouter` routes messages to only one service component (`serverUnderTest`). It exposes an explicit method `sendServerMessage`, incstead of getting messages off of a transport channel. The method invokes `handleMessage` directly on the server under test. It has a queue of response messages `responseMessages`. 

The server-side emulation test is used in one abstract class, `AbstractServerTest`, which every test service class must extend. The class instantiates a TestServerRouter with a single server instance (where a server is anything that implements the `IServer` interface). 