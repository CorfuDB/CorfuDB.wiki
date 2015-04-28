The `org.corfu.runtime` package provides infrastructure for _streams_, which are built on top of _write-once address spaces_ (WOAS); it provides the infrastructure support for transactions atop streams, including a _hopping_ mechanism which moves streams from one log to another and bundles multiple streams; and more ...

### Write-Once Address Space (WOAS)

A `org.corfu.runtime.WriteOnceAddressSpace` object is an abstract interface to a container of log-data. The main API methods it exposes are to write and to read extents at designated offsets. Importantly, the semantics of `write` is _write-once_, namely, an attempt to overwrite an offset which has already been written should fail. 

Note that a WOAS does not implement an _append_ functionality. In CorfuDB, the _sequencer_ is responsible for reserving offsets on behalf of a log-append operation. Then append writes directly to the reserved offset at the appropriate WOAS.

The primitive API of WOAS expresses the only requirements from any storage service that CorfuDB may employ for persisting log entries. The infrastructure package `org.corfudb.infrastructure` (see [[org.corfudb.infrastructure]]) contains several adapters of the WOAS API over stores. Currently, included are a native CorfuDB in-node store and a Reddis adapter. Other storage services may be used, provided they support conditional write (put). All that is required is to implement a thin shim which implements the WOAS interface methods.

The CorfuDB native WOAS implementation is provided in a class `org.corfudb.runtime.CorfuLogAddressSpace`, which oddly makes use of `org.corfudb.client.view.ObjectCachedWriteOnceAddressSpace`, WTF ...
