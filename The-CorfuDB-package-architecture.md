The CorfuDB package consist of the following main components.

### `org.corfudb.infrastructure` 

The `infrastructure` package contains the shared distributed log. The shared log implementation consists of several components.

+ sequencer

    + log-unit

    + config-master server. The main class is `ConfigMasterServer`. The configuration master is an HTTP server, listening on <http://localhost:&lt;port&rt;/corfu> and <http://localhost: &lt; port &rt; /control>. Control commands 

  There is a common interface <ICorfuDBServer> which every component implements. Right now, it simply contains a <getInstance> method, which takes a configuration as parameter and instantiates a component. Each component must also implement the Java <Runnable> interface, so it may run within a thread. 

Each infrastructure component is instantiated by `ConfigParser`. `ConfigParser` takes a yml description of a configuration, parses it, and populates a map with the entry-pairs. It then starts a thread that runs the class specified by <role> in the yml file, passing the map to it as parameter. 

### 