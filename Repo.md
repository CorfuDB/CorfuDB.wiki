## A Corfu software repository walk-through

As shown in the figure below , Corfu contains two logically separate parts, a distributed stateful _infrastructure service_ and a stateless application _runtime library_. In many deployments (as depicted in the enlarged square), applications will co-locate with Corfu infrastructure servers on the same host; however, this is a deployment choice left for Corfu users.

![server architecture]( https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/server_arch.png )

The main package `org.corfudb` has two main parts:

1. A service infrastructure package `org.corfudb.infrastructure`; see [[server-side architecture|Server]]
2. A client-side runtime package `org.corfudb.runtime`; see [[client-side architecture|Runtime]]

