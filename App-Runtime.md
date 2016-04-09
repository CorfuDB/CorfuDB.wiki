`runtime.client` contains the client-side runtime. Most of the Corfu functionality is driven by client-side algorithms; the server-side components sit passively and wait for RPC calls, do not initiate any activity and do not communicate with one another.

There are several types of algorithms.
* `runtime.clients` contains client-side endpoints that interact directly with individual server-side components. See [[Client Endpoints]].
* `runtime.view` contains algorithms that implement logging over the full cluster of components. These include replication, configuration changes of the cluster, and others. See [[Log Algorithms]].
* `protocols.logprotocol` contains utilities for representing updates to application objects as log entries.  

-------
The mapping between log offsets to the approriate components of the ASView is managed by LayoutView, and internally, an object called Layout. 

StreamView talks both to SequencerView and AddressSpaceView and implements streams. 

On top of that is ObjectsView 
