The <org.corfudb> package consist of the following main components: <infrastructure> , <runtime> and <client>. For most application builders, the main interface point would be <clients>, whereas <runtime> and <infrastructure> should be of interest mostly for advanced users only.

### `infrastructure` 

The `infrastructure` package contains the shared distributed log. The shared log implementation consists of three logical components: a configuration-master server, a sequencer, and a logging-unit. The sequencer orchestrates appends to the collection of log-units. Each time a client appends to a log, the sequencer determines the next log position. Based on that, the client proceeds directly to log-units and writes data there. 

+ **sequencer.**
    There are two types of sequencers, a log-sequencer and a stream-sequencer. The log-sequencer provides a single main API method, <nextpos(ntokens)>. The streaming-sequencer provides additional APIs <setAllocationSize(size)> and <nextstreampos>. Both sequencer API are Thrift services and are defined respectively in <org.corfudb.thrift.SimpleSequencerService.thrift> and <org.corfudb.thrift.StreamingSequencerService.thrift>. 

    There is a sequencer and a streaming sequencer implementations named <SimpleSequencerServer> and <StreamingSequencerServer> respectively. 

+ **logging-unit.**
    A log-unit is the main storage building block from which the log is comprised. Each log-unit is itself an appendable log. The main API methods it needs to implement are <write> and <read>, which append and retrieve entries at the log-unit, respectively. Additionally, there is a method <sync> for waiting until previously written data has been flushed to disk. There should be, but currently missing, a <trim> call for reclaiming a prefix of the local log. The logging-unit API is a Thrift service that is defined in <org.corfudb.thrift.LogUnitService.thrift>. 

    There is currently one implementation, <SimpleLogUnitServer>, which caches the log in memory and optionally persists it to local disk.  

+ **config-master server.**
   The main class is `ConfigMasterServer`. The configuration master is an HTTP server, listening on <http://localhost:_myport_/corfu> and <http://localhost:_myport_/control>. Through the config-master control API, you can add a log, get a log-handle, add a stream and get a stream-handle. 

  There is a common interface <ICorfuDBServer> which every component implements. Right now, it simply contains a <getInstance> method, which takes a configuration as parameter and instantiates a component. Each component must also implement the Java <Runnable> interface, so it may run within a thread. 

Each infrastructure component is instantiated by `ConfigParser`. `ConfigParser` takes a yml description of a configuration, parses it, and populates a map with the entry-pairs. It then starts a thread that runs the class specified by <role> in the yml file, passing the map to it as parameter. 

### 