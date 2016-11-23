**COMING in the new annotationProcessor branch **

By default, Corfu transaction wrapped between `TXBegin()`/`TXEnd()` guarantee serializabilty.

Other isolation levels are supported. All transactions execute against a consistent snapshot, but have different conflict resolution criteria.

Currently supported are:

  * write-write: Check that modification by this transaction do not overwrite concurrent modifications.
  * snapshot: Always commits, only guarantees execution against a consistent snapshot

By default, the snapshot time of a transaction is the time of its first object accessor. Corfu supports explicitly designating snapshot time (a log offset, which is returned by object mutators).

The following snipit demonstrates the syntax replacing `TXBegin()` for indicating isolation level and/or snapshot time:

     // instead of TXBegin, indicate isolation level explicitly
     // only demonstrating explicit indication of snapshot position 
     getRuntime().getObjectsView().TXBuild()
                .setType(TransactionType.WRITE_AFTER_WRITE)
                .setSnapshot(2L)
                .begin();
