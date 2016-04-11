Corfu can be broken down into two major components: the Corfu client library [[App Runtime]], which enables clients to interact with Corfu, and the server infrastructure [[Corfu Service]],
which is responsible for providing the distributed shared log that the object store is built on top of.

The Corfu server infrastructure is responsible for providing a distributed shared log. It consists of three services: a **layout services**, which describes how
to find the distributed shared log, a **sequencer**, which issues tokens for writing into the distributed shared log, and a **logging unit**, which is
responsible for storing data that belongs to the distributed shared log. A collection of all the servers in a system is referred to as a **deployment**.

While we describe each service as a seperate component, an administrator should not have to configure each service separately. Rather, we expect the
administrator to only have to deploy of monolithic server infrastructure binary, and a [[Layout Service]] will be used to determine
which services each node will provide.

In many deployments, applications will co-locate with Corfu infrastructure servers on the same host; however, this is a deployment choice left for Corfu users.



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

### The RPC Framework

Corfu applications interact with the Corfu service through an asynchronous RPC framework,  described in [[RPC-Framework]]. The framework as a service-side and a runtime-side. The server-side and app-side both utilize `org.corfudb.protocols.wireprotocol` for inter-node marshalling/de-marshalling protocol. 

### Data Services

The log service is oblivious to the content which it stores and their semantics. The application-side runtime builds several layers data services which provide meaning to data and expose to application builders. These layers provide application builders with seamless data-object replication, version management, and transactions. The layers use a library in `org.corfub.protocols.logprotocol` for object representation.

### Utilities

Some utility methods that span across the entire code-base `org.corfudb.util`.


