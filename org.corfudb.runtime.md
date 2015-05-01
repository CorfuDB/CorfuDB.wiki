On the client side, an assembly of org.corfudb.runtime.* packages interact with the infrastructure and build layers of abstractions and services. The client software stack is illustrated below:

-----
![client-side software illustration](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/corfudb-illustrations.005.png)
-----

The org.corfudb.client package provides the user-code with raw log, streams, state-machine-replication, transactions and transactional data services. It allows it to take advantage of the abstractions and constructions at any of the client-side layers. The different layers are as follows:


* A protocol layer which interacts directly with physical services [org.corfudb.view](#org.corfudb.view).
* An abstract-logging layer which orchestrates a striped-log with replication over the physical protocols [org.corfudb.client.logging](#org.corfudb.client.logging).
* A state-machine-replication library [org.corfudb.client.SMR](#org.corfudb.client.SMR). 
* A transaction coordinator [org.corfudb.client.TX](#org.corfudb.client.TX).
* A collection of ready-made transactional data structures [org.corfudb.client.collections](#org.corfudb.client.collections).

For most application builders, the main interface point would be `collections`, `TX` or `SMR`, whereas `logging` and `view` should be of interest mostly for advanced users only.

### org.corfudb.view

A view provides protocol endpoints to physical services: logging-units, sequencers, and configuration masters. Presently, these protocols are built with Thrift. A logging-unit exposes methods like read, write and trim. Two sequencer services are defined. A simple-sequencer has one API method, nextpos(X), which allocates the next contiguous batch of X tokens. A streaming-sequencer has an API to establish a logical stream, and then nextpos(streadID, X) allocates a batch of X tokens for the stream, which is not necessarily contiguous. 

### org.corfudb.logging

A logging abstraction provides two services: a write-once-address-space (WOAS) and a sequencing service. 

A WOAS is a storage service which implements a reliable and potentially distributed linear store, with _write once_ semantics. There may be other features such as in-memory caching. 

The sequencing service abstract underlying sequencer implementations. 

Logging and streaming is built by implementing append in two steps. First, an offset is allocated using the sequencing service. Then an entry is written to the WOAS. 

### org.corfudb.SMR



### org.corfudb.TX

### org.corfudb.collections

