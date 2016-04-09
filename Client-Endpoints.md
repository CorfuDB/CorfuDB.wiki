Every Corfu service component has a client-side endpoint that interacts with it: For each SequencerServer there is a SequencerClient, for each LogUnitServer a LogUnitClient, and for each LayServer a LayoutClient. A ClientRouter multiplexes/de-multiplexes RPC messages to/from the various endpoints. The clients code is in the package `runtime.clients`.

For example, say that a deployed Corfu service looks like the following picture. 

    ----------------------------------------------------------------------------- 
            |                      |                      |                     | 
      -------------          -------------          -------------          -------------
      | LogUnit-  |          | LogUnit-  |          | Layout-   |          | Sequencer-|
      |   Server  |--|       |   Server  |--|       |   Server  |--|       |  Server   |
      |   A-1     |  |       |   B-1     |  |       |     1     |  |       -------------
      -------------  |       -------------  |       -------------  | 
         |  A-2      |          |  B-2      |          |    2      |
         |-----------|          |-----------|          |-----------|

When a `CorfuRuntime` object starts, it instantiates a client endpoint for each of the components: LogUnitClient(A-1), LogUnitClient(A-2), LogUnitClient(B-1), LogUnitClient(B-2), LayoutClient(1), LayoutClient(2), and SequencerClient. A map of these endpoints is stored in `CorfuRuntime.nodeRouters`.

    nodeRouters map: 
      -------------       -------------       -------------       -------------
      | LogUnit-  |       | LogUnit-  |       | Layout-   |       | Sequencer-|
      |   Client  |       |   Client  |       |   Cleint  |       |  Client   |
      |   A-1     |       |   B-1     |       |     1     |       -------------
      -------------       -------------       ------------- 
    
      -------------       -------------       ------------- 
      | LogUnit-  |       | LogUnit-  |       | Layout-   | 
      |   Client  |       |   Client  |       |   Cleint  | 
      |   A-2     |       |   B-2     |       |     2     | 
      -------------       -------------       ------------- 


