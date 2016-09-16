When might it make sense to have only partial order in a log?

Ha, does this question even make sense?  What was I thinking when I
wrote it?  Well, let's roll anyway...

Might it make sense to have only a partial order within a single Corfu
stream?  (That stream embedded in an otherwise-strictly-ordered Corfu
system like today's.)

WAN use?  Strict ordering is difficult without latency penalties.
What about trying to marry Corfu with the Replication Chains technique
("Transaction chains: achieving serializability with low latency in
geo-distributed storage systems", Zhang et al. and also Aguilera)?

See also: [ChainReaction: a causal+ consistent datastore based on chain replication][chain-reaction]

[chain-reaction]: http://groups.ist.utl.pt/~meic-padi.daemon/labs/presentations/X5-eurosys13-chainreaction-chain-replication.pdf

