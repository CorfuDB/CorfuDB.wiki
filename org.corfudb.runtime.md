On the client side, an assembly of org.corfudb.runtime.* packages interact with the infrastructure and build layers of abstractions and services. The client software stack is illustrated below:

-----
![client-side software illustration](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/corfudb-illustrations.004.png)
-----

The org.corfudb.client package provides the user-code with raw log, streams, state-machine-replication, transactions and transactional data services. It allows it to take advantage of the abstractions and constructions at any of the client-side layers. The different layers are as follows:


* A protocol layer which interacts directly with physical services [org.corfudb.runtime.view](org.corfudb.runtime.view).
* An abstract-logging layer which orchestrates a striped-log with replication over the physical protocols [org.corfudb.runtime.logging](org.corfudb.runtime.logging).
* A state-machine-replication library [org.corfudb.runtime.smr](org.corfudb.runtime.smr). 
* A transaction coordinator [org.corfudb.runtime.TX](org.corfudb.runtime.TX).
* A collection of ready-made transactional data structures [org.corfudb.runtime.collections](org.corfudb.runtime.collections).

For most application builders, the main interface point would be `collections`, `TX` or `SMR`, whereas `logging` and `view` should be of interest mostly for advanced users only.


