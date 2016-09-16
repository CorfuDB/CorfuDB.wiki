My apologies to Dahlia, Zeeshan, and Medhavi!  When we'd first
discussed checkpointing in person, I was trying to present a scheme
that was more complicated than what is presented here.  That extra
complication was unnecessary, hooray!

Update on 02 September: I added a new section about QuickCheck.

# Basic assumptions for this checkpointing scheme

* We assume that it may be advantageous to split any single checkpoint's
  data into multiple log entries.

* We make no assumption about how long it may take to create a
  checkpoint log entry.  This assumption allows us to space multiple
  checkpoint log entries arbitrarily far apart from each other.

    * In constrast, let's assume that all checkpoint entries are
      written contiguously (asking the sequencer for multiple log
      position tokens in a single request):

    * Any significant delays in writing any checkpoint entry can risk
      triggering the client's hole-filling behavior.

    * We could make hole-filling behavior more complicated, but (I
      believe) this proposed assumption allows us to keep today's
      simple hole-filling logic.

    * Arguments to the contrary are greatly appreciated.  `^_^`

# Illustration: a global log with 15 entries for a single Corfu stream

|                       | 1   |   2 |   3 |   4 |   5 |   6 |   7 |   8 |   9 | 10  |  11 |  12 |  13 |  14 |  15 |
|-----------------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|Entry type             | CP  | M   | M   | M   | CP  | M   | M   | CP  | M   | CP  | M   | CP  | M   | CP  | M   |
|Entry logical position | 0.0 | 0.a | 0.b | 0.c | 1.0 | 1.a | 1.b | 1.1 | 1.c | 1.2 | 1.d | 2.0 | 2.a | 2.1 | 2.b |
|CP status              | OK  |     |     |     | --  |     |     | --  |     | OK  |     |     |     | FAIL|     |
|Backpointer            | nil |  1  |  2  |  3  |  4  |  5  |  6  |  7  |  8  |  9  | 10  | 11  | 12  | 13  |  14 |

* `CP` = checkpoint log entry
* `M` = mutation log entry

The logical position of the entry is a notation for illustration
purposes only ... not required (I think) to be physically present in
each log entry.

# Properties

* For any global log position `G`, replay of all log entries prior to
  `G` (inclusive) using a checkpoint scheme must be equal to replaying
  only `M` type log entries prior to `G` (inclusive).

# Replay algorithm

1. Start with today's replay algorithm.
   Start from some log position `G`.
   Modify it as follows.

2. Maintain additional state as log entries are read and as new
   backpointers discovered:
    * Observed checkpoint number: integer/long, initially -1 (or other impossible value)
    * Checkpoint entry list: initially empty.

3. If we read a CP entry of checkpoint `N` at global log position `P`,
   and if 'Observed checkpoint number' is -1, and if the entry's CP
   status is 'OK', then:

    * Set 'Observed checkpoint number' = `N`.

4. If we read a CP entry of checkpoint `N`, and 'Observed checkpoint
   number' == `N`:

    * Add this log location to the 'Checkpoint entry list'.

4. If we read a CP entry of checkpoint `N`, and 'Observed checkpoint
   number' =/= `N`, then ignore this CP entry.

5. When we encounter CP `N.0` when `N` == 'Observed checkpoint
   number', then stop chasing backpointers.  Call this log position
   `B`.  Proceed to next phase of algorithm:

    * First, replay CP type log entries in 'Checkpoint entry list' in
      global log order.

    * Second, replay all M type log entries from position `B` to `G`
      (inclusive) in global log order.

# Replay scenarios

### Replay with starting log location G in 10..15

* Replay will ignore any checkpoint #2 entries, because no CP
2.x entry with 'OK' state is ever witnessed.

* Checkpoint #1 is recognized as the last successful checkpoint.

* Backpointer chasing will halt at log position 5.

* Starting with the data structure's default/new value, replay in order:
    * CP type entries 1.0, 1.1, and 1.2
    * M type entries from positions 5..`G`.

### Replay with starting log location G in 5..9

* Replay will ignore any checkpoint #1 entries, because no CP
1.x entry with 'OK' state is ever witnessed.

* Checkpoint #0 is recognized as the last successful checkpoint.

* Backpointer chasing will halt at log position 0.

* Starting with the data structure's default/new value, replay in order:
    * CP type entry 0.0.
    * M type entries from positions 5..`G`.

### Replay with starting log location G in 1..4

Same as today (if we consider CP 0.0's value equivalent to be the data
structure's default/new value).

# Restrictions

### Limitation on mutation entry

For any mutation entry `M`:

    apply(M, CP_new) is equal to apply(M, CP_old)

Some types of mutation logging cannot satisfy this property, e.g.,
descriptions of mutating a tree, "Delete {something} from node #5."
Depending on order in which mutations are applied to the tree, the
tree may have different shapes relative to the `CP_old` checkpoint
and `CP_new` checkpoint; therefore "node #5" may not refer to the
same node in both trees.

### Snapshot data

For a checkpoint number `N` and log position `G` where `G` is the
location of CP entry `N`.0, any data in a checkpoint entry `N`.x must
be a valid subset of the data structure's value as of log position
`G`.

I.e., we want snapshot semantics for anything written in a CP entry.
It might be feasible to relax this restriction, but it isn't obvious
(to SLF at least) when it's safe to do so.

### Something else that I've missed?

Are there any complications with snapshots that involve multiple
objects?

# QuickCheck model

First, I created a function that would create a simulated list of `m`
mutation log records, e.g.,

```
[...
 {m,{put,"key2","val2-3"}},
 {m,{put,"key3","val3-1"}},
 {m,{del,"key3"}},
 {m,del_all},
 ...]
```


... then function to create a series of `cp` checkpoint records, e.g.,

```
 {cp,"cp-name-1",start},
 {cp,"cp-name-1",[{put,"key2","val2-1"},{put,"key10","val10-7"]},
 {cp,"cp-name-1",ok},
```

The list of mutations and list of checkpoint records are shuffled
together such that the relative order of entries within a checkpoint
list or the mutation list is preserved.  A full small example looks
like this:

```
73> checkpoint_sim:make_random_cmd_list_with_cps(1,3,3,2).
[{m,{put,"key1","val1-2"}},
 {m,{put,"key2","val2-3"}},
 {m,{put,"key2","val2-1"}},
 {cp,"cp-name-1",start},
 {cp,"cp-name-2",start},
 {cp,"cp-name-1",[{put,"key2","val2-1"}]},
 {m,del_all},
 {cp,"cp-name-2",[{put,"key2","val2-1"}]},
 {m,{put,"key1","val1-1"}},
 {cp,"cp-name-1",[{put,"key1","val1-2"}]},
 {m,{put,"key1","val1-3"}},
 {cp,"cp-name-1",fail},
 {m,{del,"key1"}},
 {m,{del,"key3"}},
 {m,{put,"key3","val3-1"}},
 {m,{put,"key3","val3-3"}},
 {m,{del,"key2"}},
 {cp,"cp-name-2",[{put,"key1","val1-2"}]},
 {cp,"cp-name-2",fail},
 {m,{put,"key3","val3-2"}},
 {m,{put,"key2","val2-2"}}]
```

My MacBook Pro laptop can run 10K test cases in about three minutes.
Annotated output looks like this:

```
OK: Passed 10000 test(s).

cmd_length            %% Length of entire m's + cp's sequence
minimum: 4
average: 167.6116
maximum: 889

successful_cps        %% Number of successful checkpoints/test
minimum: 0
average: 2.0297
maximum: 5

fail_cps              %% Number of failed checkpoints/test
minimum: 0
average: 0.9921
maximum: 5

num_unique_keys       %% Number of unique keys/test
minimum: 0
average: 4.0532
maximum: 10

Has mods during CP    %% Is there at least one modification during a checkpoint?
87% true
12% false

Has overlapping CPs   %% Is there at least one pair of overlapping checkpoints?
62% false
37% true
```

The code for the [model and the QuickCheck specification][qc] is
available.

[qc]: https://github.com/CorfuDB/CorfuDB/compare/master...slfritchie:slf/checkpoint-sim1

