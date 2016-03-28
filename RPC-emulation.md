## RPC emulation for testing

The test folder includes an RPC emulator for testing Corfu within a single JVM without any real network/socket communication.

In Corfu, a server side _router_ has to implement the `IServerRouter` interface. It has two roles, one is to route incoming requests to the approriate server, invoking `handleMessage` on it; the other is to implement the `sendRepsonse` method:

                                                         |--------------
                                                     |--------------   |
       -----------                               --------------    |   |
       |         |     invoke handleMessage      |            |    | 3 |
       | server- |   --------------------------> | service-   |  2 |----
       | router  |                               | component 1|    |
       |         |   <-------------------------- |            |-----
       -----------      invoke sendMessage       --------------


The emulation class `TestServerRouter` routes messages to only one service component (`serverUnderTest`). It exposes an explicit method `sendServerMessage`, incstead of getting messages off of a transport channel. The method invokes `handleMessage` directly on the server under test. It has a queue of response messages `responseMessages`. 