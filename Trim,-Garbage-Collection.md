In Corfu, objects store state machine updates (which can be thought of as deltas) to the log. Since every change to an object results in a new log entry being written, an object can take up a significant amount of storage on a disk. 

Below you will find the average storage requirements for various data structures in Corfu:

| Structure                  | Update Size (bytes) | Updates per 100GB disk | Time to fill 100GB at 100 updates/s | Time to fill 100GB at 10000 updates/s |
|----------------------------|---------------------|------------------------|-------------------------------------|---------------------------------------|
| Counter                    | 62                  | 1.613E9                | 186 days                            | 44.8 hours                            |
| HashMap\<Integer, Integer\>  | 68                  | 1.47E9                 | 170 days                            | 40.85 hours                           |
| HashMap\<String, String\>    | 112                 | 8.929E8                | 103 days                            | 24.8 hours                            |
| SkipList\<Integer, Integer\> | 68                  | 1.47E9                 | 170 days                            | 40.85 hours                           |

The main penalty of having a large number of updates on disk, however, is not so much the storage penalty, but the performance cost to new clients of an object (since they must read the entire log to retrieve the current state of the object) and the cost of recovery.

To combat these issues, Corfu provides two mechanisms: *checkpointing*, and *trim*. We discuss each mechanism below:

## Checkpointing
Checkpointing allows a client of a Corfu object to insert the current state of the object into the log. Instead of reading all the updates, a client can just read a checkpoint and all the updates that follow it to get up to date. When a client inserts a checkpoint, the checkpoint entry contains the timestamp that the log is currently synchronized to, as well as the serialized version of the client's in-memory view of the object. The client informs the sequencer of the new checkpoint, which allows new clients to locate the new checkpoint quickly. Finally, the client also updates the global metadata object, which describes all objects in a Corfu system. This allows the sequencer to recover with the latest checkpoints quickly during recovery.

The size of the checkpoint is related to the objects in-memory size, and the complexity of serialization. Corfu uses kryo for serialization, and we have found that for moderately large (~100MB) objects, serialization time is relatively short (<1ms) and the main cost is that the object cannot be synchronized while a checkpoint is being made.

## Trim

Trim is a mechanism which allows an object to inform the system that updates are no longer in use and that the system can reclaim that free space. Corfu supports only a *prefix trim* for objects, which means that only the head of the updates for an object can be trimmed. For instance, an object can request to discard all updates prior to timestamp 100. A client cannot randomly request trims on its own address space.

Corfu guarantees write-once semantics across all timestamps: that is - once a timestamp is written to, it is immutable and must not change. Trim respects this guarantee: any address that has been trimmed will either return the original data or a trimmed error. No client will be able to write to a trimmed address. 

While the implementation of trim is relatively trivial at the object level, the underlying Corfu distributed log must perform garbage collection, since the global log is actually composed of multiple objects. A prefix trim at the global log is insufficient, because a object with non-trimmed updates can prevent a large prefix from being trimmed. As a result, the underlying logging units support trim on random address spaces and implement their own garbage collector. When an object requests a trim, it sends the trim request with the object id to each logging unit. Each logging unit keeps a table of trimmed address ranges for each stream, and periodically sweeps the subset of its address ranges to free unused ranges.