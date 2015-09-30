# Asynchronous IO in Corfu 

All the communication between Corfu clients (via the runtime) and the Corfu servers is done through an asynchronous RPC communication layer (`org.corfudb.infrastructure.wireprotocol`).

# Netty wireprotocol  

The current implementation of the communication layer uses [neety.io](http://netty.io). 

## Base communication unit: NettyCorfuMsg
The base class for all communication messages is `NettyCorfuMsg`. The main fields it defines are:
* A UUID indeitifying the originator (client)
* A unique request ID
* A message type
* An epoch   

Specific message classes extend `NettyCorfuMsg`. They must override two main methods, `serialize` and `fromBuffer`. The `serialize` method writes the message contents into a buffer provided by the caller. The `fromBuffer` method processes the payload of the message (in a message-specific manner). 

Specific messages classes extend it. The current message types include `TOKEN_REQ`, `TOKEN-RES`, `WRITE`, `READ_REQUEST`, `READ_RESPONSE`, and so on. They include all the error responses from various services.