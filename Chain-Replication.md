# CR: Chain Replication

Corfu currently supports a replication scheme called Chain Replication (CR). In the description below, we refer to the logging-units simply as _replicas_ and describe how a single entry is replicated. 


In CR, the replicas are arranged in a linear chain. Each replica is a link in the chain, one replica is the head and one is the tail. Typically, we use chains of length 2 (head and tail) or 3. 

The CR `write` protocol first tries to write to the head of the chain. Only the first writer will succeed, and replicas will prevent overwriting existing entries. The write protocol copies the entry-value from the head to the tail, one chain-link at a time. The entry is considered committed and becomes visible for reads only when a copy of the data reaches the tail.

Readers can read the tail of a chain. If a reader knows (through another mechanism) that a value already committed in a chain, then it can fetch the data from any chain link. 

## Hole Filling

It the writer of an entry fails or suspends before it completes copying the write to the tail, other clients might get stuck when reading the sequence. Corfu contains a mechanism that pushes the log forward in this case called _hole filling_. Hole filling is just like a normal write, but it tries to write a special "junk" mark at the entry. The hole filling protocol first tries to write to the head a junk mark. Then it copies the entry from the head to the tail, one chain-link at a time, just like a normal write. The result is that if the chain was partially filled, the hole filling protocol helps complete it. Otherwise, it fills it with junk. Either way, only one value ever reaches the tail of the chain and there is consensus on this value.

## CR Reconfiguration

When a reconfiguration occurs, the group of logging-units that constitute a CR group can change. In order to preserve the safety of the log, the reconfiguration mechanism must guarantee that every committed log-entry remain committed and the committed value survives.

There are two cases to consider.

1. Reconfiguration removes links from the chain. This case is straight-forward to handle. In a sub-chain of a chain, any value that was previously committed remains committed in the sub-chain. An entry that was previously only partially written may later complete in the new chain or it may disappear. In either case, no safety of any committed entry is lost. 

2. Reconfiguration adds link to the chain (or to a sub-chain). Handling this case requires caution. The new links must be successors to all the links of the original chain. Additionally, if a value has been committed in the original chain, then that value must be copied to the new links before the new chain can become functional.

***
([Back to Replication page](./Replication))

