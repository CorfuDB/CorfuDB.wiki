The `org.corfudb` package consist of an infrastructure component and a client-side library, packed in the corresponding packages:
* [[org.corfudb.infrastructure]]
* [[org.corfudb.client.*]]

On the client side, an assembly of org.corfudb.client.* packages interact with the infrastructure and build layers of abstractions and services. The client software stack is illustrated below:

![client-side software illustration](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/corfudb-illustrations.004.png)

The org.corfudb.client library need to be linked with user code and allows the user-code to take advantage of the abstractions and constructions at any of the client-side layers, as follows:

* A protocol layer which interacts directly with physical services [[org.corfudb.view]].
* An abstract-logging layer which orchestrates a striped-log with replication over the physical protocols [[org.corfudb.client.logging]].
* A state-machine-replication library [[org.corfudb.client.SMR]]. 
* A transaction coordinator [[org.corfudb.client.TX]].
* A collection of ready-made transactional data structures [[org.corfudb.client.collections]].

For most application builders, the main interface point would be `collections`, `TX` or `SMR`, whereas `logging` and `view` should be of interest mostly for advanced users only.

