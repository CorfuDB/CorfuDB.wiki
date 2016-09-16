The bulk of this draft was written on June 23, 2016.

Not long ago, I'd given Dahlia an overview of the techniques that I've
used in prior Chain Replication projects for dealing with chain
repair.  I've had success with a new technique that can work well in
the CorfuDB-style, client-side CR implementation.

(TL/DR: CorfuDB's CR implementation has a racy corner case that isn't
present in traditional CR.  That corner case is described later.)

# Problem: making a CR chain longer.

Shortening a CR chain is pretty straightforward, mostly.  It is
discussed in detail in the original CR paper by van Renesse &
Schneider.

Lengthening a CR chain is mostly not covered in any CR paper that I'm
aware of.  Simply shipping a mutation log from tail->repairing node is
fine, if you can implement it without adding windows of consistency
violations.  That's a big, big "if".  Ideally, we'd like an algorithm
that makes those violations impossible.  Failing that, we'd like the
practical time window where violations are impossible to be very small
(e.g., one second) and add something else to avoid violations (e.g.,
stop the world)

However, AFAIK, log shipping doesn't work well if there's more than
one event stream, e.g. one server participates in multiple chains.
How does one combine multiple repair log streams into the repairee's
log?  I dunno, I haven't considered it, even in Corfu's write-once
context.  Write-once data, and/or logical logs on a per-key basis
might make life easier?


# Additional problem: immutability is sometimes bad.

Corfu log servers are supposed to be exactly write-once stores.
However, CR repair _requires_ mutability to erase signs of partial
writes.  For example: a chain is [a,b].  A client writes key K value
V1 to a, then the client crashes.  Then server a crashes.  Another
client writes K with value V2 to the chain [b].  When server a
reboots, a very naive repair process does nothing; the chain is either
[a,b] or [b,a].

+ [b,a] is bad because any read to the tail at this time can witness
  the stale value V1.

+ [a,b] is bad because any new update to the head means the head will
  make its commit/abort decision based on the stale V1

```
a -> b                         Layout 1
V1   unwritten

     b                         Layout 2
     unwritten

     b                         Layout 2
     V2

     b -> a    or   a -> b     Layout 3
     V2   V1        V1   V2
```

Alternatively, in either post-repair scenario, if server b crashes
later, the chain will shorten to [a].  If server b never returns to
service, then value V2 is lost forever.

To fix these consistency problems, server a's value of K must be reset
to value V2 by a chain lengthening & repair process.  In CorfuDB's
case, if the value V2 is never written to server b, then the repair
process must change K's value to the unwritten state.


# Client-side CR repair without races and without extra messages for consistent reads

I've tested the scheme below in an executable model.  The model has
been tested with a DPOR-optimized tool to explore all possible event
interleavings and check for any CR consistency violations.  The model
passes in all possible event interleavings ... so this is an
executable proof of goodness in small cases ... or I've got a bug in
the implementation and/or model verification code.

Key insight: put the repairing node in the middle of the chain

The middle isn't visible to the client, so things can remain
inconsistent there for as long as we need to allow repair to finish.

_NOTE_: In all cases, we do not need extra messages for consistent
read operations.  We preserve CR's ability to serve consistent reads
with a single message + reply to the tail of the chain.

## Case A: surviving chain length > 1

This is easy: Head -> Middle* -> Repair -> Middle* -> Tail.  There may
be zero or more middle servers on either side of the repairing server.

Note also that multiple servers can be repaired together without
jeopardizing consistency.  I.e., Head -> Repair1 -> Repair2 -> Tail.

## Case B: surviving chain length == 1

The chain has no middle ... so we create one.  Split the sole node
into two logical parts, head and tail.  Then the chain becomes:

```
Server A -> Repair -> Server A
(head)                (tail)
```

... and then the Case A repair solution works fine.

Writes to a split-personality server must not be visible to client
reads that are sent to the tail role.  In my model implementation,
here's how I do it.  (Sketch, not exhaustive description.)

Write to head:

    If K doesn't exist in durable store, then:
        Store write in local durable store.
        Update ephemeral map with {K,V} tuple.

Read to head (e.g. for Corfu's read-repair and junk/hole-filling processes)
or
Update to the head (for the general CR case of storing mutable data)

    If K exists in ephemeral map, return its value.
    Otherwise, return value/unwritten based on durable store.

Read to tail: 

    If K exists in ephemeral map, return unwritten.
        * This is Corfu-specific; ponder further for general CR case.
        * What other cases here have I assumed Corfu behavior instead
          of general CR?
    Otherwise, return value/unwritten based on durable store.

Write to tail: 

    If K exists in ephemeral map, then delete K from ephemeral map.
    Otherwise, process based on durable store.

Epoch/layout change:

    Erase all keys in the ephemeral map.

Log server crash:

    The ephemeral map will be empty on restart.  This is no problem,
    because we have already been dropped from our former position in
    the chain.  We will become a new target of repair.

## If failures happen during repair

The cluster manager must treat servers under repair with a special
status.  Servers requiring repair have a lower, second-class status within
the chain.  If there is a failure in the chain during repair, then:

1. All repairee servers must be removed from the chain.  They can be
added later with repairing status, *and* the repair process restarts
from the beginning.

2. If there are no first-class/in-sync servers that remain healthy,
then the chain becomes available.  The cluster manager must wait for
one of the first-class servers from the last available configuration
to return to service before the chain can become available again.


# Prior solutions summary

TL/DR: Skip this section.  If you're curious, keep reading.

## 1. HyperDex's solution.

I really need to study this more.  Amy's
paper on Replex says that HyperDex's repair is slow, in part
because it's done in serial.  However, it appears to be queryable
and writable during data re-syncing.

## 2. For HibariDB, a KV store built on top of classical CR, I implemented this message flow.

```
Client -> Head -> Middle -> Official Tail -> repairing tail -> Client
                                |                 ^
                                + -- data repair -+
```

The data repair process from official -> repairing can be as fast
or slow as needed.  If the repair is finished with no errors,
there's a sync flush command sent down the chain, and when the ack
arrives from the repairing tail, the chain can be reconfigured.

The flush command causes a "stop the world" pause for both reads
and writes.  In production environments, this pause was less than
one second in nearly all cases.

Worst case: Due to limitations of the chain repair
management/orchestration/automation code, a crash at this time
could freeze the chain during stop the world and then remain
unavailable until a sysadmin intervened.  This was a known
limitation, and the customer ops staff were trained to recognize
this problem and how to fix it.
  
## 3. Machi (my CorfuDB+Kafka system at Basho) was going to use the same scheme as HibariDB's above.

Machi's CR is implemented on the
client side, like CorfuDB's.  However, there's a new hole that
client-side CR introduces that Hibari isn't vulnerable to.

## 4. Fixes for Machi's + client-side CR hole

... all involve making
updates to the {Official-Tail,Reparing-Tail} tuple
synchronous/atomic: they must be treated as a single server entity
for any op on the chain, read or write.

_NOTE_ This approach is certainly doable, but it comes at the cost of
extra messages for every read (when compared to CR's single request +
reply to the tail of the chain).

# Prior solutions detail

For HibariDB, a KV store built on top of classical CR, I implemented
this message flow.

```
Client -> Head -> Middle -> Official Tail -> repairing tail -> Client
                                |                 ^
                                + -- data repair -+
```

1. Client reads were sent to the official tail.

2. Client writes had to traverse the entire chain, including repairing tail.

3. An async process would copy missing keys from official tail ->
   repairing tail.
   The data repair process from official -> repairing can be as fast
   or slow as needed.  If the repair is finished with no errors

4. When it was time to promote the repairing tail server to the
   official tail, the head would:

   a. Halt new writes, queuing them locally during the reconfig period.

   b. Send a flush down the chain.  This mechanism was already in there
      for other traditional CR reasons.

   c. When the flush reaches the repairing tail, the repairing tail
      knows that it has received all chain updates from upstream.
      (This is flush's semantics.)  An ack is sent upstream.

   d. When the flush ack is received upstream, writes are permitted
      again.  Locally queued writes are processed in order.

   Amy correctly noted that the repairing tail can never be promoted
   to service until data repair has finished.  If H+M+OT all crash,
   the chain will remain unavailable until one of them returns to
   service.  Then repair restarts, etc. etc.

5. Machi (my CorfuDB+Kafka system at Basho) was going to use the same
   scheme as HibariDB's above.  Machi's CR is implemented on the
   client side, like CorfuDB's.  However, there's a new hole that
   client-side CR introduces that Hibari isn't vulnerable to.

```
Client 1   Official   Repairing    Client 2
             tail       tail
--------   --------   ---------    --------
write K,V --->|
  |<- ok -----
              |<-- read K -------------
              | -- {K,V} ------------->|

    ... reconfigure cluster event ...

Client 1    Middle      Tail       Client 2
--------   --------   ---------    --------
                       |<-- read K -------
                       | - not written -->|    Consistency violation!
------------ write K,V --->|                   Arrives too late
```

Fixes for Machi's + client-side CR hole ... all involve making
updates to the {Official-Tail,Reparing-Tail} tuple
synchronous/atomic: they must be treated as a single server entity
for any new write into the chain.  This can be done via:

   a. Server-side CR (as Hibari does)

   b. Client-side CR (e.g., the client reads from both tails and
      performs any read-repair before the client is allowed to continue)

   c. A hybrid of both: client-side CR for head & middle(s),
      server-side for updating both tails.

