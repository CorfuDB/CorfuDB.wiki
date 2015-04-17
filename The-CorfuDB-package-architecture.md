The CorfuDB package consist of the following main components.

* `infrastructure` contains the shared distributed log. The shared log implementation consists of several components.
    + sequencer

    + log-unit

    + config-master server


 
    + each one of the infrastructure components is instantiated and started by `ConfigParser`. It takes a yml description of a configuration, parses it, and populates a map with the entry-pairs. It then starts a thread that runs the class specified by <role> in the yml file, passing the map to it as parameter. 