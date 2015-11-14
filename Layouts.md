### Configuration Management

Corfu maintains a deployed configuration which may change dynamically, responding to failures and to admin-requests.

A desired configuration layout is a hierarchical structure containing the following components:

1. A chain of segments, which are ranges of log-indices, e.g., [0..9], [10..99], [100.. )

  * each segments has a list of logging-unit groups, e.g., {A,B,C}, {D,E,F}, and a replication protocol for each

2. A list of sequencers
3. A list of layout-keepers 

An execution instance maintains a realized view of the layout, which is implemented in a class `CorfuDBView`. A `CorfuDB` object contains lists of _protocol-endpoints_ corresponding to the layout:

1. For logging-units, each endpoint implements a logging-unit protocol, e.g., the `INewWriteOnceLogUnit` interface
 *         A replication protocol implements the `IReplication` interface

2. For sequencers, each endpoint implements a sequencer protocol, e.g.,  the `INewStreamSequencer` interface

3. For layout-keepers, each endpoint implements a layout-keeper protocol, e.g., the `ILayoutKeeper` interface

The `CorfuDBView` class provides a mapping between a desired-layout and a realized CorfuDB instance. The class contains various utility methods for translating between a desired-layout, expressed as a `JsonObject`, and a realized view.
