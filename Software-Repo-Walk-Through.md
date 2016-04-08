The Corfu software contains two main parts, a distributed stateful _infrastructure service_ and a client-side _runtime library_. 

    ---------app        ---------app      ---------app      ---------app
    |app-logic|         |       |         |       |         |       |
    |   ^     |         |   ^   |         |   ^   |         |   ^   |
    |   |     |         |   |   |         |   |   |         |   |   |
    |   v     |         |   v   |         |   v   |         |   v   |
    |runtime  |         |runtime|         |runtime|         |runtime|
    -----------         ---------         ---------         ---------
        |                  |                 |                 |
    ----------------------------------------------------------------------------- wire-protocol (over Netty)
            |                              |                           |
      -------------                   -------------              -------------
      | Corfu-    |                   | Corfu-    |              | Corfu-    |
      |   server  |                   |   server  |              |   server  |
      -------------                   -------------              -------------


The main package `org.corfudb` has two main packages:

1. The service infrastructure package `org.corfudb.infrastructure`; see [[server-side architecture|Server]]
2. The client-side runtime package `org.corfudb.runtime`; see [[client-side architecture|Runtime]]

In addition, there are three packages:

3. An inter-node communication marshalling/de-marshalling protocol `org.corfudb.protocols.wireprotocol`
4. An object version management protocol `org.corfub.protocols.logprotocol` 
5. Some utility method the span across the code-base `org.corfudb.util`

In many deployments, applications will co-locate with Corfu infrastructure servers on the same host; however, this is a deployment choice left for Corfu users.

