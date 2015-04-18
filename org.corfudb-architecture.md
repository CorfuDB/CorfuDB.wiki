The <org.corfudb> package consist of the following main components: <infrastructure> , <runtime> and <client>. For most application builders, the main interface point would be <clients>, whereas <runtime> and <infrastructure> should be of interest mostly for advanced users only.

### `infrastructure` 

The `infrastructure` package contains the shared distributed log. The shared log implementation consists of several components.

    + sequencer
    The sequencer orchestrates appends to the collection of log-units. Each time a client appends to a log, the sequencer determines the next log position. Based on that, the client proceeds directly to log-units and writes data there. There are two sequencer implementations. <SimpleSequencerServer>. <StreamingSequencerServer>

    + log-unit

    + config-master server. The main class is `ConfigMasterServer`. The configuration master is an HTTP server, listening on <http://localhost:_myport_/corfu> and <http://localhost:_myport_/control>. Through the config-master control API, you can add a log, get a log-handle, add a stream and get a stream-handle. 

  There is a common interface <ICorfuDBServer> which every component implements. Right now, it simply contains a <getInstance> method, which takes a configuration as parameter and instantiates a component. Each component must also implement the Java <Runnable> interface, so it may run within a thread. 

Each infrastructure component is instantiated by `ConfigParser`. `ConfigParser` takes a yml description of a configuration, parses it, and populates a map with the entry-pairs. It then starts a thread that runs the class specified by <role> in the yml file, passing the map to it as parameter. 

### 