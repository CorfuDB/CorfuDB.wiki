How does Corfu recover today from failure?

It doesn't.  But we're slowly putting items in place to fix this.

## Scott's prior experiences with Chain Replication Recovery

In my work on HibariDB and on Machi, both used Chain Replication.
HibariDB used traditional style (server->server messaging to implement
CR).  Machi used Corfu-style (client-implemented CR).

Both systems had a formal notion of a "repair" period: when a cluster
member reboots (or starts for the first time), it's likely to be
missing data.  During the repair period:

* The restarted node(s) participates in new CR writes while in repair
  mode.

    * Hibari put the repairing server at the end of the chain.  Its
      "sync chain flush" operation (used at the final repair step,
      described below) makes this safe.

    * The Machi prototype didn't have Hibari's sync chain flush.
      It is susceptible to a race condition during the final step;
      Corfu should not repeat this mistake.  `^_^`

    * For Corfu, I propose adding the repairing server to the middle
      of the chain.

        * Corfu clients never interact directly with middle servers.
          Therefore, servers under repair cannot tell lies to clients.

        * If the chain is length 1, then there is no middle.  In this
          case, we create *split personality* for the single server:
          phantom head and phantom tail.  The chain order used during
          repair is: phantom head, repair node(s), phantom tail.

* New CR reads never query servers in repair mode.

* Any missing data is copied from long-running node(s) to repair mode
  node(s).

* When the missing data copy is finished, the restarted node(s) have
  data that's as fully in-sync as is possible (when we ignore new CR writes
  in progress).  The chain then moves to a new configuration where the
  restarted node(s) are full chain members.  Chain order is not
  altered.

## Inexperience with Chain Replication Recovery

Scott's homework list:

* TODO: Study HyperDex's recovery mechanism

## Missing pieces

For the sake of a concrete proposal, let's assume that we wish to
implement Hibari-style failure recovery for Corfu log units & chains.
To the best of my knowledge, Corfu is missing the following:

* Log unit Query API for discovering which log addresses are written,
  junked/filled, and trimmed.

    * We need to delete an immutable log entry in certain cases: if
      a log item exists on repairee unit that is not present in the
      surviving chain.  (Such an entry on the repairee is the result
      of a partial write that must be un-done.)

    * Sometime, perhaps later (?), we should worry about recovery between
      two machines with petabytes of data.  Exchanging raw log metadata
      may take too much space and/or time.  Use a Merkle tree to
      minimize data exchange to find missing & incorrect log entries?

* A Corfu runtime client that executes the log resync logic.  Probably
  collocated on either the source or destination Log Unit?

    * When/if do we need to try parallel recovery, i.e., use multiple
      sources to repair a single destination Log Unit?

    * Do we want to do the extra work of repairing more than a single
      Log Unit at a time?

* Extend the the Configuration Manager to coordinate: when recovery is
  needed, when repair should start, did repair finish successfully,
  etc.

