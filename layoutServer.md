## Layout server

The layout server serves layouts, which are used by clients to find the Corfu infrastructure.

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
