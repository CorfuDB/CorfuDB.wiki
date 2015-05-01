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

A State-Machine-Replication (SMR) layer provides transparent object replication. An object is replicated by inflicting all object accesses through the SMR engine in class `SMREngine`. 

To mutate the object state, methods need to propose an update through the `SMREngine.propose` method. 

To access the state of an object, methods need to sync up their in-memory state through the `SMREngine.sync`. The `sync` method plays back the sequence of SMR updates, which are each applied to the in-memory state. 

Inside `SMREngine.sync`, upon playback completion, the access method is immediately invoked, thus preventing any further updates from interfering with it.

Synchronization invokes `Apply` on each update. `Apply` is the only method which must be implemented by an object developer in order to register itself to `SMREngine`.  

Following is a six-step recipe for transforming an object into a replicated object via SMREngine:

1. Instantiate an `SMREngine` object over a stream. 

2. Turn methods which mutate the object state private.

3. Write public versions of the mutating-methods. The public version of a mutating-method is a one-line wrapper. It captures the method parameters and its type in a Serializable object and passes it to `propose`.

4. Write an `Apply` method which takes an update description, and invokes the corresponding private mutating method. The `Apply` method is registered with the SMREngine at construction time. 


5. Turn reading methods to first invoke `SMREngine.sync`.

### org.corfudb.TX

### org.corfudb.collections

