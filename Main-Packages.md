The Corfu software contains two main parts, a distributed stateful _infrastructure service_ (see [[Corfu-Service]]) and a client-side _runtime library_ (see [[App-Runtime]]). 

    ---------app        ---------app      ---------app      ---------app
    |app-logic|         |       |         |       |         |       |
    |   ^     |         |   ^   |         |   ^   |         |   ^   |
    |   |     |         |   |   |         |   |   |         |   |   |
    |   v     |         |   v   |         |   v   |         |   v   |
    |runtime  |         |runtime|         |runtime|         |runtime|
    -----------         ---------         ---------         ---------
        |                  |                 |                 |           wire-protocol
    ----------------------------------------------------------------------------- 
            |                              |                           |
      -------------                   -------------              -------------
      | Corfu-    |                   | Corfu-    |              | Corfu-    |
      |   server  |                   |   server  |              |   server  |
      -------------                   -------------              -------------


The `org.corfudb` package has two main sub-packages:

1. The service infrastructure package `org.corfudb.infrastructure`; see [[Corfu-Service]]
2. The client-side runtime package `org.corfudb.runtime`; see [[App-Runtime]]

In many deployments, applications will co-locate with Corfu infrastructure servers on the same host; however, this is a deployment choice left for Corfu users.

### The RPC Framework

Corfu applications interact with the Corfu service through an asynchronous RPC framework,  described in [[RPC-Framework]]. The framework as a service-side and a runtime-side. The server-side and app-side both utilize `org.corfudb.protocols.wireprotocol` for inter-node marshalling/de-marshalling protocol. 

### Data Services

The log service is oblivious to the content which it stores and their semantics. The application-side runtime builds several layers data services which provide meaning to data and expose to application builders. These layers provide application builders with seamless data-object replication, version management, and transactions. The layers use a library in `org.corfub.protocols.logprotocol` for object representation.

### Utilities

Some utility methods that span across the entire code-base `org.corfudb.util`.


