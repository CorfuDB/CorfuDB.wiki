These are notes based on Scott's prior work on the
[Machi distributed configuration manager][machi-chain-mgr].  The notes
below are mostly opinion, though they are colored by a lot of
experience.  If I'm speculating or don't have a strong opinion, I'll
mark it so.

### Scheduling of Configuration Manager work

Zeeshan is starting work on the CM in mid-September.  Scott will be
out of the office from Sept 20 - Oct 9 but will keep an eye on email
for questions from Zeeshan & others about the CM development.

Zeeshan is working on a document to guide his work:
[failure detection in Corfu][zeeshan-gdoc].  Note that I use "failure
detection" in a much more limited context; see below for an
explanation.

# 1. Principles for the Configuration Manager

I'd like to see the CM's design & implementation separated into these
four major areas.

1. Network monitoring, a.k.a., failure detection
2. Calculation of a new layout
3. Sealing the current epoch with each of the `LogUnit` servers in the cluster.
4. Storing a new layout via the `LayoutServer`'s Paxos protocol

## 1.1. Network monitoring, a.k.a., failure detection

Here's my quick opinion.  There are some papers that are much more
rigorous about how to define failure detection.

* [Stable leader election][sle], Marcos Aguilera et al.
* [Omega meets Paxos][omp], Dahlia Malkhi et al.
* [Implementing the Omega failure detector in the crash-recovery model][io]
* [SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol][swim]
* [Brief announcement about Lifeguard failure detector by Hashicorp][lifeguard]

My summary and opinion...

__"The remote service available & usable right now?"__
The result is a Boolean true/false state.  Failure detection is
noticing when this Boolean state changes over time.

Specifically for Corfu, if the failure detector is incorrect, then
availability suffers:

* For a false positive (a server is believed down/unavailable when it
  is actually running correctly): Corfu will shorten the chain.
  Shorter chains mean fewer replicas and therefore risk of data loss
  in the long term.

* For a false negative (a server is believed running correctly when it
  is actually down/unavailable), then then chain is unavailable for
  writes and perhaps also for readss.

Furthermore, there's a cost to Corfu if the failure detector "flaps":
the Boolean state changes several times for a short period of time.  I
don't have a good definition for "several times" or for "a short
period of time".  Research papers and various real-world systems use a
wide range of definitions for these terms.

For Corfu, we'll have to experiment.

### Failure detector recommendation: be simple now...

The current prototype for the failure detector on the `master` branch
[as of commit f1cd5d96 on 2016-09-16][ls-commit-f1cd5d96] implements
the following:

* "several times" is "more than two" (line 734).  This must be a
  sequence of failures in a row.

* "short period of time" is based on `poll_interval` (default = 1
  second but is configurable via command-line flag) multiplied by the
  "several times" factor.

That code then uses current measurements to calculate a
`status_change` map that contains our new observations of "Boolean
state has changed".

### Failure detector recommendation: ... add complexity when needed

We will probably need other sources of information about the current
health of remote servers, for example:

* Using Corfu protocol operations other than `PING` for a better
  indication of available service.  For example, the server might be
  able to respond to `PING` protocol commands even when the local disk
  is in read-only mode, e.g., due to file system corruption.

* Add another (independent!) network service for monitoring to be able
  to ask, "Is operating system process $PID still alive?".  This
  information could help us tell if `PING` commands are failing
  because of a stop-the-world GC pause or if the server has really
  crashed.

* Network tests via ICMP `ECHO REQUEST`, which is what the `ping(8)`
  utility uses.  Again, knowing if the entire machine has crashed is
  useful information.

We could also add fuzzy logic, probabilistic methods, or other
techniques for determining availability status. A hard choice of
Boolean up/down status is really only required by the layout
calculation phase.

## 1.2. Calculation of a new layout

The 2016-09-16 code in `LayoutManager` does not include calculation of
a new layout (see line 753).

Quick/short term priority:

* Layout or sequencer server up->down: remove from list
* Layout or sequencer server down->up: add to list
* LogUnit server up->down: remove from each chain in the `segments` list

The case of a LogUnit server down->up is tricky: we have to re-sync
any missing data on the formerly-down server before we can add it to
the chain.  See the
"Chain Repair (lengthening) proposal: description & modeling"
topic for more detail.

## 1.3. Sealing the current epoch with each LogUnit server

Steps 1.1 and 1.2 can be considered "read-only" operations: they don't
change server state.  Beginning with this step, 1.3, we start changing
cluster state.

This is from Dahlia in an email thread, "reconfig plan", from July 2016.

```
So the protocol flows like this (server side is in purple):
 
1. A client C want to change the layout in epoch 1 (denoted without
ambiguity `layout.1`). Denote the new layout that it wants to propose
C.2

2. C sends SET_EPOCH(2) to all the components in `layout.1`

    * purple SERVER: A router sets the epoch to 2 if it is greater
      than its current epoch

3. C waits for a set of responses R to satisfy a SEAL condition as
follows: R must contain a single member from every chain of `layout.1`
```

Assume that we have multiple Configuration Managers running
concurrently.  Each CM may decide that it needs to execute steps 1.3 &
1.4.  If the old epoch was 1, and the new epoch that each CM
independently chooses is epoch 2, then each CM may race when sending
the `SET_EPOCH(2)` calls to each LogUnit server.

* If the server's response is epoch=2, then this race is OK.  We are
working toward the same goal: moving from epoch 1 -> epoch 2.  We will
rely on the Paxos implementation in step 1.4 to choose the winner of
the race.
* If the server's error response is greater than 2, then we are racing
against a CM who's "in the future" somehow.  We are in the past, so we
abort our attempt to change cluster state.

## 1.4. Storing a new layout via the `LayoutServer`'s Paxos protocol

The `LayoutServer`'s version of the Paxos protocol is aware of the
epoch number inside of the layout.  Normal Paxos does not care what's
inside of its decision payload.

In the event that multiple CMs are in a race to change the epoch from
epoch 1 -> epoch 2, it's this Paxos protocol that will determine which
CM will "win" the race and have its new layout used by clients in the
cluster.

Any CM that loses a race to update the same epoch will know it is a
loser when the `updateLayout()` function fails.  In this case, the CM
must read the layout (using the usual `LayoutView::getLayout()`) and
then return to its observation/polling loop; any action that the
losing CM may take in the future must be relative to the new layout.

Noteworthy things:

* Though I'm not 100% positive, I think that the
  `LayoutView::updateLayout()` method is what we want to use here.

* The use of "rank" in the Paxos protocol has some detail & nuance
  that is normally assumed by Paxos designers & implementors.  Every
  participant in Paxos (as far as a Corfu CM is concerned) must have a
  unique ID.  This unique ID must be encoded into the `rank` number
  used for `LayoutServer`'s Paxos!

  The usual technique is to divide the rank into two parts:
    * upper bits: an increasing counter, `I`, in the usual sense of
      a rank number, namely, "This is my `I`th attempt to obtain a
      quorum of successful Paxos PROPOSE phase responses."
    * lower bits: the CM's unique ID number.

  Dahlia may have a suggestion for more implementation details here.
  My guess is using 8 bits for the CM's ID number?  Then perhaps each
  CM's ID number should also be added to & stored inside of the
  `Layout` class?

[machi-chain-mgr]: https://github.com/basho/machi/blob/master/doc/high-level-chain-mgr.pdf
[zeeshan-gdoc]: https://docs.google.com/document/d/1ZrCVRGbWRJikjhhhLERK21M6lxLVXF6u4KmDEHWczfk/edit
[sle]: https://www.irif.univ-paris-diderot.fr/~cd/rech/rapp01.04.ps.gz
[omp]: https://www.researchgate.net/profile/Lidong_Zhou3/publication/225332267__Meets_Paxos_Leader_Election_and_Stability_Without_Eventual_Timely_Links/links/54e5ffe60cf2cd2e028b5b73.pdf
[io]: http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.151.6458&rep=rep1&type=pdf
[swim]: http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.19.5253&rep=rep1&type=pdf
[ls-commit-f1cd5d96]: https://github.com/CorfuDB/CorfuDB/blob/f1cd5d96c186fca299286a63240fd6ae3c5a2c5e/src/main/java/org/corfudb/infrastructure/LayoutServer.java#L660-L764
[lifeguard]: https://www.hashicorp.com/blog/consul-0-7.html#lifeguard
