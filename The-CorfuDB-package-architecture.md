The CorfuDB package consist of the following main components.

## `infrastructure` 

the `infrastructure` package contains the shared distributed log. The shared log implementation consists of several components.
    + sequencer

    + log-unit

    + config-master server

  There is a common interface <ICorfuDBServer> which every component implements. Right now, it simply contains a <getInstance> method, which takes a configuration as parameter and instanciates a component. Each component must also implement the Java <Runnable> interface, so it may run within a thread. 


 
    + each one of the infrastructure components is instantiated and started by `ConfigParser`. It takes a yml description of a configuration, parses it, and populates a map with the entry-pairs. It then starts a thread that runs the class specified by <role> in the yml file, passing the map to it as parameter. 