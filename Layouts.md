## Configuration Management

Corfu maintains a deployed configuration which may change dynamically, responding to failures and to admin-requests. Internally in the Corfu code repository, there are three levels of configuration representation:

1. The format for expressing a **desired configuration** is a Json object. it may be passed around during bootstrap, in response to querying, in driving configuration changes, and so on.

2. Internally, a Corfu application (both server side and client side) maintains a **realized** representation of a view in a class called `CorfuDBView`. This class contains for every component of the view a runtime endpoint, which implements the interface `IServerProtocol`. It includes API methods for translating between a realized view and a desired view, and vice-versa.

3. A Corfu application can access a running Corfu installation uses a **runtime** class called `LocalCorfuDBInstance`. This class contains all the software components needed by a Corfu client, such as accessing raw logging, and querying about the layout.

An initial configuration is installed via a [[View Janitor]] module. The configuration may be dynamically modified by driving changes through the janitor module, see [[View Janitor]] for details.


------

### Desired Layout -- `JsonObject`

A **desired configuration** layout is a hierarchical structure containing the following components:

1. A chain of segments, which are ranges of log-indices, e.g., [0..9], [10..99], [100.. )

  * each segments has a list of logging-unit groups, e.g., {A,B,C}, {D,E,F}, and a replication protocol for each

2. A list of sequencers
3. A list of layout-keepers 

-----

### Realized View --  `CorfuDBView`

An execution instance maintains a realized view of the layout, which is implemented in a class `CorfuDBView`. A `CorfuDB` object contains lists of _protocol-endpoints_ (which implement the interface `IServerProtocol`) corresponding to the layout:

1. For logging-units, each endpoint implements a logging-unit protocol, e.g., the `INewWriteOnceLogUnit` interface
 *         A replication protocol implements the `IReplication` interface

2. For sequencers, each endpoint implements a sequencer protocol, e.g.,  the `INewStreamSequencer` interface

3. For layout-keepers, each endpoint implements a layout-keeper protocol, e.g., the `ILayoutKeeper` interface

The `CorfuDBView` class provides a mapping between a desired-layout and a realized CorfuDB instance. The class contains various utility methods for translating between a desired-layout, expressed as a `JsonObject`, and a realized view.

-----

### Runtime Instance -- `LocalCorfuDBInstance`

The first thing that a Corfu application needs to do is obtain a runtime object of type `LocalCorfuDBInstance`. This object contains protocol endpoints that interface with all the components of a running Corfu installation:
 
  - A component for interacting with the layout-management service, e.g., for querying about to layout, and driving layout changes.
  - A component for interacting with the sequencer(s). 
  - A component for interacting with a write-once-address-space component, which internally, interacts with groups of logging-units.
  - A component for managing streams over a write-once-address-space
  - A component for managing objects
  - A component for managing transactions
