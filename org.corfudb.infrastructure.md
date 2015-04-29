## `org.corfudb.infrastructure` 

The `infrastructure` package contains the shared distributed log. The shared log implementation consists of three functionalities: a _configuration-master_ server, a _sequencer_, and a _logging-unit_. 

The configuration master deploys on request logging units and sequencers. When queried, it returns handles to deployed components.

The sequencer and the logging-units together make up the striped shared log. As depicted below, each time a client appends to a log, the sequencer determines the next log position. Based on that, the client proceeds directly to log-units and writes data there. A client reads by directly mapping a log index to the appropriate logging unit.

----
![log architecture illustration](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/corfudb-illustrations.002.png)
----

### **sequencer.**

There are two types of sequencers, a log-sequencer and a stream-sequencer. The main API method of a sequencer is `nextpos(ntokens)`, which allocates `ntokens` positions at the tail of the log. The streaming-sequencer provides additional APIs. `setAllocationSize(size)`  set a reservation contiguous-length `size` per stream. `nextstreampos(stream-ID, ntokens)` allocates positions in the log but skips over regions of other streams. The sequencer APIs are defined as Thrift services in `org.corfudb.thrift.SimpleSequencerService.thrift` and `org.corfudb.thrift.StreamingSequencerService.thrift`. They are implemented in
 `SimpleSequencerServer` and `StreamingSequencerServer` respectively. 

### **logging-unit.**

A logging-unit is the main storage building block from which the log is comprised. Each logging-unit supports a linear write-once address space, whose main API methods are `write` and `read`, which store and retrieve entries at the log-unit, respectively. Internally, a logging unit sequentializes writes to physical store and maintains an efficient mapping of logical-to-physical addresses. Additionally, there is a method `sync` for waiting until previously written data has been flushed to disk. There should be, but currently missing, a `trim` call for reclaiming a prefix of the address space. The logging-unit API is a Thrift service that is defined in `org.corfudb.thrift.LogUnitService.thrift`. 

There is currently one implementation, `SimpleLogUnitServer`, which caches the log in memory and optionally persists it to local disk.  

### **config-master server.**
The configuration master is an HTTP server, listening on `http://localhost:_myport_/corfu` and `http://localhost:_myport_/control`. Through the config-master control API, you can add a log, get a log-handle, add a stream and get a stream-handle. 

Logging-units and sequencers need to implement a common interface `ICorfuDBServer`. Right now, it simply contains a `getInstance` method, which takes a configuration as parameter and instantiates a component. Each component must also implement the Java <Runnable> interface, so it may be started as a thread. These infrastructure components are instantiated by `ConfigParser`. `ConfigParser` takes a yml description of a configuration, parses it, and populates a map with the entry-pairs. It then starts a thread that runs the class specified by <role> in the yml file, passing the map to it as parameter. 

### 