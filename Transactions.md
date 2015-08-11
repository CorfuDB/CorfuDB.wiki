# Transactions in Corfu

In Corfu, a transaction consists of multiple state machine changes on one or more objects. We exploit the totally ordered and strongly consistent distributed Corfu log to provide strong atomicity, consistency, isolation and durability guarantees. In addition, Corfu also provides opacity, which ensures that transactions never see inconsistent views.

## Components of a transaction

We characterize a transaction by 3 basic components: 
- The **execution**, which describes what the transaction should do. This usually is the code that expresses the transaction.
- A **read set**, which describes which objects a transaction reads during its execution, and what versions they were read at.
- A **write set**, which describes the modifications that the transaction has made during its execution.

With these 3 components, we can now describe the standard ACID guarantees that transactions provide, and the levels that Corfu provides them at:
- **Atomicity** is satisfied if the *write set* of a transaction is indivisible - that is, other clients see either the entire write set at once, or they do not see the write set at all.
- **Consistency** is satisfied if the *read set* of a transaction reflects the write set of any other transactions which have committed before the transaction, and none of the write sets of any transactions which are ordered after this transaction.
- **Isolation** is satisfied if the *write set* of a transaction which has not committed is not visible in the read set of any other transaction, and conversely, the read set of any transaction that has not 
- **Durability** is satisfied if a *write set* of a committed transaction is never lost: that is, the *read set* of any future transactions will reflect the *write set* of a committed transaction.

In addition to the standard ACID guarantees, Corfu transactions have the following additional properties which are not always provided in standard transactional implementations:
- **Read own writes** - During the execution of a transaction, a read will reflect any writes in that transactions' own write set.
- **Opacity** - Although transactional opacity is a property similar to consistency - it has a slightly stricter requirement in that transactions are not allowed to ever see an inconsistent state, even if they abort and do not commit their write set. 

## Types of transactions

In Corfu, we support three basic types of transactions. The choice of which type of transaction to use will depend on your particular workload, but the default transactional type, snapshot transactions, are a reasonable choice for most workloads.

The three basic types of transactions are:
- [[Snapshot Transactions|snapshot-txn]] - Snapshot transactions place the execution into the log, and they are executed when they are read back. The execution is encapsulated into a single entry, and the address the entry is appended to serves as a read snapshot for the execution. Since the ordering of the transaction is serialized by the log, it is guaranteed that the execution of the transaction will see an consistent, isolated and opaque version of the read set. The transaction is committed as soon as it is inserted into the log.
- [[Optimistic Transactions|optimistic-txn]] - Optimistic transactions execute optimistically against the clients in memory state. During execution the client records the version and each object that it reads, and buffers away the write set. Once the execution completes, the client inserts an entry into the log containing the versions of the read set and the write set. The transaction commits once any holes before that entry is filled and there has been no change to the read set. If there has been a change in the read set, the transaction is aborted.
- [[Locking Transactions|locking-txn]] - Locking transactions execute by acquiring a token (log position), which acts as a read snapshot for execution. The execution proceeds by reading each object up to the acquired token, which may have to wait for holes to be filled, in order to completely resolve any changes to those objects. Finally, at the end of execution, the transaction inserts a write set into the log at the pre-reserved log position.

## Running a transaction in Corfu

Transactions run independently of any objects, so to create a transaction, you'll need a CorfuDBInstance. We use the ```executeTransaction()``` interface to execute a transaction. For example, to swap a value between two maps:

```java
CorfuDBInstance instance = runtime.getLocalInstance();

CDBSimpleMap<Integer, String> map1 =
            (CDBSimpleMap<Integer, String>)
                cdr.getLocalInstance().openObject(UUID.randomUUID(), CDBSimpleMap.class);

CDBSimpleMap<Integer, String> map2 =
            (CDBSimpleMap<Integer, String>)
                cdr.getLocalInstance().openObject(UUID.randomUUID(), CDBSimpleMap.class);

map1.put(0, "a");
map2.put(1, "b");
Boolean success = instance.executeTransaction({
String old = map1.get(0);
map1.put(0, map2.get(1));
map2.put(1, old);
if (map1.get(0) == "b" && map2.get(1) == "a")
{
return true;
}
return false;
});
```