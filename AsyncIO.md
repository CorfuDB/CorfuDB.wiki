# Asynchronous IO in Corfu 

All the communication between Corfu clients (via the runtime) and the Corfu servers is done through an asynchronous RPC communication layer (`org.corfudb.infrastructure.wireprotocol`).

## Netty wireprotocol  

The current implementation of the communication layer uses [neety.io](http://netty.io). 

### Base communication unit: NettyCorfuMsg

The base class for all communication messages is `NettyCorfuMsg`. It contains several fields which are common to all message types:

* A UUID indeitifying the originator (client)
* A unique request ID
* A message type
* An epoch   

Specific message classes extend `NettyCorfuMsg` with additional fields. They must override two main methods:

* `serialize`: Write the message contents into a buffer provided by the caller.
* `fromBuffer`: Process the message payload in a message-specific manner, after the leading common fields have been extracted from the message. 

Among the specific message types which extend NettyCorfuMsg are: `TOKEN_REQ`, `TOKEN-RES`, `WRITE`, `READ_REQUEST`, `READ_RESPONSE`, all the error responses from various services, and others.

