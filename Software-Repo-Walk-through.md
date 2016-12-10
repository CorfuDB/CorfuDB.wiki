Please refer to the [javadoc](http://corfudb.github.io/CorfuDB/javadoc/index.html) for detailed code documentation.

The Corfu repo has four packages: infrastructure, runtime, annotations, annotationProcessor.

Corfu is client-heavy, most of the data functionalities are driven by a client-side runtime. We will start with a walk-through of the runtime package.

The infrastructure package contains the server-side distributed log, and configuration maintenance.

## Client-side Runtime Packages

### SMR Objects

The basic functionality which a shared log enables is replication. A log stores a history of updates to `SMRobject`, and the runtime transparently exposes replicated objects which are backed by a log. The following components make this magic happen.
 
  * [[SMRObject]]
  * [[Corfu Objects]]

### Transactions and Transactional-Collections

Transactions are driven by the runtime.

  * [[Transactions]]
  * [[Collections]]

### Directly using the log

Application can access the Corfu log directly through a global-log API, or through streams API. It is not recommended to do this, except for core builders of the Corfu system itself.
 
  * [[Client Endpoints]]
  * [[The Basic Log]]
  * [[Streams]]

***
## Server-side Packages

### infrastructure package

  * [[Corfu Service]]
    * [[Layout Service]]

### RPC framework

  * [[RPC Framework]]
    * [[RPC Emulation]]
