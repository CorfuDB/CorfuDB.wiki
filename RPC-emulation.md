## RPC emulation for testing

The test folder includes an RPC emulator for testing Corfu within a single JVM without any real network/socket communication.

In Corfu, a server side _router_ has to implement the `IServerRouter` interface. It has two roles, one is to route incoming requests to the approriate server, invoking `handleMessage` on it; the other is to implement the `sendRepsonse` method.

Pictorially:

       -----------                               --------------
       |         |     invoke handleMessage      |            |
       | server- |   --------------------------> | service-   |
       | router  |                               | component  |
       |         |   <-------------------------- |            |
       -----------      invoke sendMessage       --------------

`TestServerRouter` 