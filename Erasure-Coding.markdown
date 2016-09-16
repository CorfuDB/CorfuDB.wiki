Internally at VMware, Sandeep's use case probably really cares about
EC, eventually.

### General discussion

In cases of big Corfu clusters (e.g., multi-petabyte scale), the lower
CapEx cost of reducing physical data redundancy will push a lot of
customers to ask for erasure coding.  Compared to simple whole-copy
replication, EC has different (and typically higher) costs in software
complexity, time, energy, and network bandwidth use.

If we assume that customers will demand EC, then what?

Scott's half-baked opinion so far:

* Corfu's log entries are variable sized: I can write 3 bytes or 300K
  into a single log entry.  If we want to store an EC replica of a log
  entry (or some contiguous segment of the log), the log addresses
  alone cannot tell us if there's enough bytes there to be worth the
  cost of EC.

* Perhaps we merely accept the cost of today's API: we need to read
  some data to discover its size, prior to making a yes/no decision to
  store an EC replica?

* Perhaps we change the Corfu API so that log position is not today's
  logical offset but an actual byte offset?  I.e., to write a single
  log entry, the client does not ask for a single token but instead
  for `B` tokens, where `B` is the number of bytes for the log entry
  to be written.

* I am but an egg ... there's likely an entire EC universe that I'm
  unaware of.

### Machi EC's hack

In the original Machi proof-of-concept hack, Scott had created a
mostly-functional EC implementation.
To explain in Corfu-like terms:

1. Writes happen to the log without any change from today.

2. Sometime later, a thingie decides that a range of the log is "old
   enough" to be stored EC style instead of N-way chain replicated.

3. Lazily, another thingie reads the log range, splits the range into
   `n` data chunks and `k1 parity chunks, then stores each of the `n+k`
   chunks into separate logs.

    * Machi could do this because Machi has multiple independent logs
    with different names.  The named logs for all EC data were also
    stored CR-style (being lazy by reusing existing APIs)
    but with only 1-way replication, i.e., no redundancy.

4. Attempt to read all `n+k` chunks.  If that fails, fix the problem.
    * Aside: if the storage system enforces immutability, but you later
    discover that a chunk of data is corrupt (bit-flip, bit-rot on
    disk, whatever), how do you un-immutable the bad data in order to
    fix it?

5. If all chunks are healthy, update the layout to specify the segment
   map to point to the EC data store log + positions inside that log.

Machi was designed to permit this kind of lazy data copy &
replace-layout-with-EC-indirection scheme.  For this kind of scheme to
work, Corfu would need some big changes.  For example:

* Remove the assumption that there's only one log.
    * At minimum, there are two logs: the actual log with N-way
    CR of all of its segments, and a second log with 1-way CR of all
    of its segments.

* Play layout games with a single log: designate portions of the
  single log's address space that are unassignable by the Today's
  Sequencer.  Add another sequencer that's responsible only for
  segments that store EC data.  The global layout policy prefers N-way
  CR for Real Log data and prefers 1-way CR for EC Log data.

* None of the above?
