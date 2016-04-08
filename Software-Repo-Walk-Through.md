As shown in the figure below , Corfu contains two logically separate parts, a distributed stateful _infrastructure service_ and a client-side _runtime library_. In many deployments (as depicted in the enlarged square), applications will co-locate with Corfu infrastructure servers on the same host; however, this is a deployment choice left for Corfu users.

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

The main package `org.corfudb` has two main parts:

1. A service infrastructure package `org.corfudb.infrastructure`; see [[server-side architecture|Server]]
2. A client-side runtime package `org.corfudb.runtime`; see [[client-side architecture|Runtime]]

