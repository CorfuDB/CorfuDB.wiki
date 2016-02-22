## Layout server

The layout server `org.corfudb.infrastructure.LayoutServer` serves layouts, which are used by clients to find the Corfu infrastructure.

### The Layout object

A Corfu layout object `org.corfudb.runtime.view.Layout` indicates all the Corfu components, and the segmentation and striping of the Corfu log entries over Corfu log-units. Each components is represented as a communication endpoint, a string of the form IP:port. 

A layout has three fields: 

1. A list `layoutServers` endpoints representing `LayoutServer` components. The layout servers store replicas of the current Layout. The Corfu client-runtime makes use of this service. It can query any server for the current layout. Additionally, it can drive layout-changes via a Paxos consensus decision over the group of layout servers. 

2. A list `sequencerServers` endpoints representing `SequencerServer` components. This group contains a succession of sequencer servers. The Corfu client-runtime uses sequencer(s) to obtain a hint on the current tail of the log.

3. A list of `layoutSegments`. A Corfu log is partitioned into contiguous segments, e.g., [1..100], [101..200], [201..), where the last segment is active and open-ended. Each segment is striped, and each stripe is replicated over a group of endpoints representing `LogUnitServer` components.

### Representing Layouts as Json objects

In addition to the Layout representation, a Corfu layout may be stored and recovered using a Json representation. For example, a single endpoint Corfu layout may look as follows:

```json
{
  "layoutServers": [
    "localhost:9000"
  ],
  "sequencers": [
    "localhost:9000"
  ],
  "segments": [
    {
      "replicationMode": "CHAIN_REPLICATION",
      "start": 0,
      "end": -1,
      "logServers": [
        "localhost:9000"
      ]
    }
  ],
  "epoch": 0
}
```

This means that the infrastructure is currently configured with a single layout server, a single sequencer, and a single replica which is replicated using chain replication.

 

### Bootstrap

A layout server starts either with a layout stored in a file, or with an empty layout.

### Changing layouts

For replication and high availability, the layout server implements a basic Paxos protocol. The layout server functions as a Paxos acceptor, and accepts proposals from clients consisting of a rank and desired layout. The protocol consists of three rounds:

1.   Prepare(rank) - Clients first contact each server with a rank.
       If the server responds with ACK, the server promises not to
       accept any requests with a rank lower than the given rank.
       If the server responds with LAYOUT_PREPARE_REJECT, the server
       informs the client of the current high rank and the request is
       rejected.
 
2.   Propose(rank,layout) - Clients then contact each server with
       the previously prepared rank and the desired layout. If no other
      client has sent a prepare with a higher rank, the layout is
      persisted, and the server begins serving that layout to other
      clients. If the server responds with LAYOUT_PROPOSE_REJECT,
      either another client has sent a prepare with a higher rank,
      or this was a propose of a previously accepted rank.

3.   Committed(rank) - Clients then send a hint to each layout
      server that a new rank has been accepted by a quorum of
      servers.
