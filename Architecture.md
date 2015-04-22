The logical structure of CorfuDB consists of three layers. 

1. At the bottom we have logs and streams. Both a log and a stream provide an append-able queue of entries. A stream is attached to a physical log and may be moved from one log to another via a _hop_ command. 

2. In the middle we have a layer that implements distributed transactions. The API is very simple. A program first calls `begin_tx`. It then invokes a block of normal operations on CorfuDB objects, which may include both reading and updates. However, the effects of updates within a transaction are visible only to the process running the transaction, and not outside, until commit time. At the end of the block, a program calls `end_tx`. This resolves the transaction, and if it does not conflict with any previous committed transaction, exposes the updates made by the transaction.

3. At the top we have a library of data structures and template modules that assist in building new ones. 

Everything is packaged in the `org.corfudb` Java package, see [[org.corfudb]] .