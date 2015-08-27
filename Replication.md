# Replication in Corfu

Every log entry in Corfu is replicated on multiple logging-units for durability and availability. Replication is done automatically when entries are added to the log and Corfu applications need not worry about replicating data. 

Each Corfu instance has a configuration that determines the replication level, the replication scheme, and the logging-unit which store replicated data. See [configuration and deployment](configuration) for a description of the configuration-specification syntax and examples.

Corfu currently supports a single type of replication scheme called Chain Replication (CR). In CR, the replicas are arranged in a linear chain. The CR `write` protocol first tries to write to the head of the chain. Only the first writer will succeed, as logging-units prevent overwriting existing entries. The write protocol copies the entry from the head to the tail, one chain-link at a time. The entry is considered committed and becomes visible for reads only when a copy of the data reaches the tail.

CR guarantees consensus of the value of the chain even in face of reconfiguration which leaves only any sub-chain surviving.

In the future, additional replication schemes will be provided.

Looking at a configuration file, we see something like the follows:

```
role: org.corfudb.infrastructure.ConfigMasterServer
port: 8000
pagesize: 4096
epoch: 0
sequencers:
  - "ms://localhost:8002"
configmasters:
  - "cdbcm://localhost:8000"
layout:
  segments:
    - replication: "cdbcr"
      start: 0
      sealed: -1
      replicas: 1
      groups:
        - nodes:
          - "cdbslu://localhost:8003"
'''
