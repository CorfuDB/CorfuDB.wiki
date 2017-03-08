## Enabling collection of metrics

By default, both the collection & reporting of metrics is disabled within both the Corfu server and the Corfu client `Runtime`.

To enable collection of metrics and/or reporting of metrics, define the environment variable `METRICS_PROPERTIES` to be a path to the local file system that contains a Java properties file.  If the `METRICS_PROPERTIES` env var is defined and a file exists with that pathname, then metrics partially enabled.  Periodically, the properties file will be parsed; if successful, collection and/or reporting activity can be changed.

Example property file:

    collection-enabled:true
    reporting-enabled:true
    directory:/tmp/metrics-reporting-dir
    interval:15

Property descriptions:

`collection-enabled`: boolean: If true, then the Dropwizard metrics embedded in the server (or the client's `Runtime` object) will be enabled.
`reporting-enabled`: boolean: If true, then CSV files containing the values of the embedded metrics will be written to disk (using the path specified by the `directory` property.
`directory`: String: Specify the directory path for all CSV reporting output files.
`interval`: Integer: Specify the reporting interval (in seconds) for new entries to be written to the CSV reporting output files.

## Example listing of Corfu client Runtime CSV report files

    corfu.runtime.as-view.0x104ab57b.cache.cache-size.csv
    corfu.runtime.as-view.0x104ab57b.cache.evictions.csv
    corfu.runtime.as-view.0x104ab57b.cache.hit-rate.csv
    corfu.runtime.as-view.0x104ab57b.cache.hits.csv
    corfu.runtime.as-view.0x104ab57b.cache.misses.csv
    corfu.runtime.client-router.localhost:53376.async-op-sent.csv
    corfu.runtime.client-router.localhost:53376.connect-failed.csv
    corfu.runtime.client-router.localhost:53376.connect.csv
    corfu.runtime.client-router.localhost:53376.connected.csv
    corfu.runtime.client-router.localhost:53376.send-disconnected.csv
    corfu.runtime.client-router.localhost:53376.send-timeout.csv
    corfu.runtime.client-router.localhost:53376.sync-op.csv
    corfu.runtime.jvm.file-descriptors-used.csv
    corfu.runtime.jvm.gc.PS-MarkSweep.count.csv
    corfu.runtime.jvm.gc.PS-MarkSweep.time.csv
    corfu.runtime.jvm.gc.PS-Scavenge.count.csv
    corfu.runtime.jvm.gc.PS-Scavenge.time.csv
    corfu.runtime.jvm.memory.heap.committed.csv
    corfu.runtime.jvm.memory.heap.init.csv
    corfu.runtime.jvm.memory.heap.max.csv
    corfu.runtime.jvm.memory.heap.usage.csv
    corfu.runtime.jvm.memory.heap.used.csv
    corfu.runtime.jvm.memory.non-heap.committed.csv
    corfu.runtime.jvm.memory.non-heap.init.csv
    corfu.runtime.jvm.memory.non-heap.max.csv
    corfu.runtime.jvm.memory.non-heap.usage.csv
    corfu.runtime.jvm.memory.non-heap.used.csv
    corfu.runtime.jvm.memory.pools.Code-Cache.usage.csv
    corfu.runtime.jvm.memory.pools.Compressed-Class-Space.usage.csv
    corfu.runtime.jvm.memory.pools.Metaspace.usage.csv
    corfu.runtime.jvm.memory.pools.PS-Eden-Space.usage.csv
    corfu.runtime.jvm.memory.pools.PS-Old-Gen.usage.csv
    corfu.runtime.jvm.memory.pools.PS-Survivor-Space.usage.csv
    corfu.runtime.jvm.memory.total.committed.csv
    corfu.runtime.jvm.memory.total.init.csv
    corfu.runtime.jvm.memory.total.max.csv
    corfu.runtime.jvm.memory.total.used.csv
    corfu.runtime.jvm.thread.blocked.count.csv
    corfu.runtime.jvm.thread.count.csv
    corfu.runtime.jvm.thread.daemon.count.csv
    corfu.runtime.jvm.thread.deadlock.count.csv
    corfu.runtime.jvm.thread.deadlocks.csv
    corfu.runtime.jvm.thread.new.count.csv
    corfu.runtime.jvm.thread.runnable.count.csv
    corfu.runtime.jvm.thread.terminated.count.csv
    corfu.runtime.jvm.thread.timed_waiting.count.csv
    corfu.runtime.jvm.thread.waiting.count.csv
    corfu.runtime.log-unit-client.testServer:0-fillHole.csv
    corfu.runtime.log-unit-client.testServer:0-read.csv
    corfu.runtime.log-unit-client.testServer:0-readRange.csv
    corfu.runtime.log-unit-client.testServer:0-writeByteBuf.csv
    corfu.runtime.log-unit-client.testServer:0-writeCommit.csv
    corfu.runtime.log-unit-client.testServer:0-writeObject.csv
    corfu.runtime.log-unit-client.testServer:0-writeStreamByteBuf.csv
    corfu.runtime.log-unit-client.testServer:0-writeStreamObject.csv
    corfu.runtime.log-unit-client.testServer:1-read.csv
    corfu.runtime.log-unit-client.testServer:1-writeObject.csv
    corfu.runtime.log-unit-client.testServer:2-read.csv
    corfu.runtime.log-unit-client.testServer:2-writeObject.csv
    corfu.runtime.object.access-locked.csv
    corfu.runtime.object.access-optimistic.csv
    corfu.runtime.object.access.csv
    corfu.runtime.object.log-write.csv
    corfu.runtime.object.txn-extra-retries.csv
    corfu.runtime.object.txn-first-retry.csv
    corfu.runtime.object.txn.csv
    corfu.runtime.object.upcall.csv

## Example listing of Corfu server CSV report files

    corfu.server.base.ping.csv
    corfu.server.base.version-request.csv
    corfu.server.datastore.cache.cache-size.csv
    corfu.server.datastore.cache.evictions.csv
    corfu.server.datastore.cache.hit-rate.csv
    corfu.server.datastore.cache.hits.csv
    corfu.server.datastore.cache.misses.csv
    corfu.server.jvm.file-descriptors-used.csv
    corfu.server.jvm.gc.PS-MarkSweep.count.csv
    corfu.server.jvm.gc.PS-MarkSweep.time.csv
    corfu.server.jvm.gc.PS-Scavenge.count.csv
    corfu.server.jvm.gc.PS-Scavenge.time.csv
    corfu.server.jvm.memory.heap.committed.csv
    corfu.server.jvm.memory.heap.init.csv
    corfu.server.jvm.memory.heap.max.csv
    corfu.server.jvm.memory.heap.usage.csv
    corfu.server.jvm.memory.heap.used.csv
    corfu.server.jvm.memory.non-heap.committed.csv
    corfu.server.jvm.memory.non-heap.init.csv
    corfu.server.jvm.memory.non-heap.max.csv
    corfu.server.jvm.memory.non-heap.usage.csv
    corfu.server.jvm.memory.non-heap.used.csv
    corfu.server.jvm.memory.pools.Code-Cache.usage.csv
    corfu.server.jvm.memory.pools.Compressed-Class-Space.usage.csv
    corfu.server.jvm.memory.pools.Metaspace.usage.csv
    corfu.server.jvm.memory.pools.PS-Eden-Space.usage.csv
    corfu.server.jvm.memory.pools.PS-Old-Gen.usage.csv
    corfu.server.jvm.memory.pools.PS-Survivor-Space.usage.csv
    corfu.server.jvm.memory.total.committed.csv
    corfu.server.jvm.memory.total.init.csv
    corfu.server.jvm.memory.total.max.csv
    corfu.server.jvm.memory.total.used.csv
    corfu.server.jvm.thread.blocked.count.csv
    corfu.server.jvm.thread.count.csv
    corfu.server.jvm.thread.daemon.count.csv
    corfu.server.jvm.thread.deadlock.count.csv
    corfu.server.jvm.thread.deadlocks.csv
    corfu.server.jvm.thread.new.count.csv
    corfu.server.jvm.thread.runnable.count.csv
    corfu.server.jvm.thread.terminated.count.csv
    corfu.server.jvm.thread.timed_waiting.count.csv
    corfu.server.jvm.thread.waiting.count.csv
    corfu.server.layout.bootstrap.csv
    corfu.server.layout.committed.csv
    corfu.server.layout.prepare.csv
    corfu.server.layout.propose.csv
    corfu.server.layout.request.csv
    corfu.server.layout.set-epoch.csv
    corfu.server.logunit.cache.cache-size.csv
    corfu.server.logunit.cache.evictions.csv
    corfu.server.logunit.cache.hit-rate.csv
    corfu.server.logunit.cache.hits.csv
    corfu.server.logunit.cache.misses.csv
    corfu.server.logunit.commit.csv
    corfu.server.logunit.fill-hole.csv
    corfu.server.logunit.force-gc.csv
    corfu.server.logunit.gc-interval.csv
    corfu.server.logunit.read.csv
    corfu.server.logunit.trim.csv
    corfu.server.logunit.write.csv
    corfu.server.management-server.bootstrap-request.csv
    corfu.server.management-server.failure-detected.csv
    corfu.server.management-server.heartbeat-request.csv
    corfu.server.management-server.start-failure-handler.csv
    corfu.server.sequencer.conflict.cache.cache-size.csv
    corfu.server.sequencer.conflict.cache.evictions.csv
    corfu.server.sequencer.conflict.cache.hit-rate.csv
    corfu.server.sequencer.conflict.cache.hits.csv
    corfu.server.sequencer.conflict.cache.misses.csv
    corfu.server.sequencer.token-query.csv
    corfu.server.sequencer.token-req.csv
    corfu.server.sequencer.token-sum.csv

## Early implementation history

* Requirements overview 1: [Issue #234](https://github.com/CorfuDB/CorfuDB/issues/234)
* Requirements overview 2: [Earlier revision of this wiki topic](https://github.com/CorfuDB/CorfuDB/wiki/Runtime-Statistics-&-Metrics/a80bfb5529a2895894d992e4443ff7f4f8ff7701)
* Initial implementation: [Issue #444](https://github.com/CorfuDB/CorfuDB/issues/444)