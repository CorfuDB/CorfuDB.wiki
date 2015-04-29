The `org.corfudb` package consist of an infrastructure component and a client-side library.

On the client side, an assembly of org.corfudb.client.* packages interact with the infrastructure and build layers of abstractions and services. The client software stack is illustrated below:

[client-side software illustration](http://corfudb-illustrations.001.png)

The client software consists of the following layers.

* A protocol layer which interacts directly with physical services and is wrapped in a CorfuDBView [[org.corfudb.infrastructure]]  
* A runtime [[org.corfudb.runtime]]
* A client-side library [[org.corfudb.client]]. 

For most application builders, the main interface point would be `clients`, whereas `runtime` and `infrastructure` should be of interest mostly for advanced users only.

