Corfu support transactions with snapshot-isolation isolation guarantee (only). These transactions execute against a consistent snapshot (like all transactions), but commit so long as there is no write-write conflict.

In place of `TXBegin()` , the syntax for indicating a block of code should check only for write-write conflict is:

     // instead of TXBegin, indicate isolation level explicitly
     // only demonstrating explicit indication of snapshot position 
     getRuntime().getObjectsView().TXBuild()
                .setType(TransactionType.WRITE_AFTER_WRITE)
                .setSnapshot(2L)
                .begin();
