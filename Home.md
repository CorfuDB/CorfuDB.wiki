### CorfuDB is a data platform that drives scale-out programs with consistency and transactional requirements.

Everything in CorfuDB starts with a commit-log, hence the log picture in our logo. 

The sequential nature of a commit log drives sequential IO for good performance. The log is a source of persistence which stores an entire history of versions. 

There is hardly any dispute that a log is a super strong enabler for in-memory data applications. But how would you scale out programs which are each written with its own log? If only there was a shared, distributed log which they could all drive transactions from and would not become a bottleneck... 

This is where the innovative technology that underpins CorfuDB comes in. CorfuDB build on a novel distributed logging architecture which separates control from IO. It harnesses distributed logging for driving distributed transactions at data-center scale and even across data center boundaries. 