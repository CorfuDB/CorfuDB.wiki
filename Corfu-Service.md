A Corfu service is deployed in one binary (JVM) that bundles all server-side functionality. In this way, admins simply deploy the entire service wherever a Corfu function needs to run, turning on/off the components they desire to activate.

     |------------------------------------------------------------|
     |                                                            |
     |                                  |----------------------|  |
     |                   ---------------|  SequencerServer     |  |
     |                  /               |----------------------|  |
     |    |---------|  /                                          |
     |    | Service | /                 |----------------------|  |
    ------|   Router|-------------------|  LogUnitServer       |  |
     |    |---------| \                 |----------------------|  |
     |                 \                                          |
     |                  \               |----------------------|  |
     |                   ---------------|  LayoutsServer       |  |
     |                                  |----------------------|  |
     |                                                            |
     |------------------------------------------------------------|

The package `org.corfudb.infrastructure` contains the Corfu service components: `LayoutServer` ([[Layout server|layoutServer]]), `SequencerServer` ([[Sequencer server|sequencerServer]]), and `LogUnitServer` ([[LoggingUnit server|logUnitServer]]). Each of them extends the based class `BaseServer`. A `RouterServer` multiplexes/demultiplex RPCs to/from the various components.

See [[RPC framework|RPC-framework]] for details on the Corfu netty-based RPC framework.

When a server is brought up, it has no layout information and no active components. 

* TODO: document how to bootstrap the layout



