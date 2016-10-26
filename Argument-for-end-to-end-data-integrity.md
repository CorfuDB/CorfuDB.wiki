Opinion/rant by Scott.

IMHO, Sandeep's use case only amplifies all arguments made below.

All data storage systems (network databases, local file systems,
and everything in between) today ought to have end-to-end data
integrity checks.  Given the amount of data these systems store, and
given that we *know* how frequently bitflips & bit-rot & other
corruption triggers strike, it feels criminal to me to design a system
*without* end-to-end data integrity protection.

[The Machi project][machi] got this right.
At least in comparison to most other systems,
which have zero end-to-end integrity mechanisms: e.g., Kafka, Apache
Bookkeeper, nearly every RDBMS and NoSQL database on the planet,
`......`

### The end-to-end argument for client-generated checksums

The ZFS file system has very strong file (and entire file system)
corruption detection capability.  However, file system storage devices
are not the only source of corruption: memory bitflips, corruption on
internal buses and RDMA controllers, NICs, and in-flight packet
corruption not detected by Ethernet & IP protocol checksums.

I believe that the client should be calculating the checksum for the
data it wants Corfu to store.

* Both data + checksum are included in the Corfu log write API.  The
  server can refuse to store data that was corrupted in-transit.

* Both data + checksum are included in the log read API.  The client
  can detect corruption, request a good copy from another Corfu log
  segment replica, and request that the Corfu cluster repair the
  broken log entry so that other clients don't have to perform the
  same song-and-dance.

### The server-side argument

In Corfu's implementation today, I don't know how difficult it would
be to add SHA checksum metadata to all log write & read operations.
But I believe that using this metadata internally in the server has a
lot of additional value.  My favorite use case is:

Imagine a periodic "data scrub" process can detect local storage
bit-rot using only local data (no communication with other cluster
members).  Just local disk reads, which can be throttled to any
desirable rate and operate as a background process.

When a checksum violation has been found, the checksum on remote
copies of the data can be checked to verify that the repairing
replica's data is not corrupted.

Data storage appliances such as NetApp and EMC have been doing this
kind of RAID parity scrub for decades.  However, their schemes require
reading multiple disks in parallel to perform a scrub.  By analogy,
I'm proposing a scheme where a single NetApp/EMC disk stores a local
checksum of that disk's own data; there's no need to consult other
disks to verify local data integrity.

See also: [Dropbox's data integrity checking process: "Pocket watch: Verifying exabytes of data"][dropbox]

[dropbox]: https://blogs.dropbox.com/tech/2016/07/pocket-watch/
[machi]: https://github.com/basho/machi

** Scott's argument, #1 of many

Consider the phenomenon of "lost writes".  This type of error does
happen, even with modern hardware.  They can be caused by:

1. Disk hardware error: the disk head is literally too high above the
   platter to properly write the desired data onto the spinning disk
   below.  The disks magnetic surface may be partially altered
   (probably corrupting the data) or not altered at all (leaving
   whatever existing data in-place, with a correct block-level
   checksum (if supported)).

2. Disk firmware errors: disk does not write internal memory buffer to
   the disk platter but reports successful write anyway

3. Disk firmware and/or hardware error writes a block to the wrong
   location: i.e. the disk platter and/or write head is not located in
   the position expected by the firmware.  The expected data block B
   is not written to the correct place; in addition, some other data
   block B' is overwritten (and if a disk block-level checksum is supported,
   the checksum is probably correct)

4. Disk controller firmware error: disk reports a write failure, but
   success is erroneously reported to the OS.

Type 1 is typically called a "high-fly write".
Types 2-4 both of the above are typically called "lost writes".

Note that a good & paranoid file system can detect all of these types
of errors above.  See below for descriptions errors at system memory
and network interconnect level.

Bugs at the OS level (file system, virtual memory, etc.) are not
considered at all, though real bugs in all OS levels do exist (see
also below).

** END­TO­END ARGUMENTS IN SYSTEM DESIGN, 1984

http://www.ece.ucdavis.edu/~chuah/classes/eec273/eec273-w12/refs/SRC84-e2e.pdf

Section 2.2, "A too-real example"

"An interesting example of the pitfalls that one can encounter turned
up recently at M.I.T.: One network system involving several local
networks connected by gateways used a packet checksum on each hop from
one gateway to the next, on the assumption that the primary threat to
correct communication was corruption of bits during
transmission. Application programmers, aware of this checksum, assumed
that the network was providing reliable transmission, without
realizing that the transmitted data was unprotected while stored in
each gateway. One gateway computer developed a transient error in
which while copying data from an input to an output buffer a byte pair
was interchanged, with a frequency of about one such interchange in
every million bytes passed. Over a period of time many of the source
files of an operating system were repeatedly transferred through the
defective gateway. Some of these source files were corrupted by byte
exchanges, and their owners were forced to the ultimate end­to­end
error check: manual comparison with and correction from old listings.

** IBM GPFS: end-to-end checksum

http://www.ibm.com/support/knowledgecenter/SSFKCN_4.1.0/com.ibm.cluster.gpfs.v4r1.gpfs200.doc/bl1adv_introe2echecksum.htm

"Most implementations of RAID codes implicitly assume that disks
reliably detect and report faults, hard-read errors, and other
integrity problems. However, studies have shown that disks do not
report some read faults and occasionally fail to write data, while
actually claiming to have written the data. These errors are often
referred to as silent errors, phantom-writes, dropped-writes, and
off-track writes. To cover for these shortcomings, GPFS™ Native RAID
implements an end-to-end checksum that can detect silent data
corruption caused by either disks or other system components that
transport or manipulate the data."

** Lustre file system also has end-to-end checksums

http://wiki.lustre.org/images/6/6f/SC09-ZFS-End-to-End-Integrity.pdf

Slide 11: "Detects data corruption over network"

** Lucene adds checksums to index files

https://issues.apache.org/jira/browse/LUCENE-2446

Though not end-to-end like GPFS and Lustre, the Lucene recognized that
hardware-induced corruption of index files was a serious problem.

** How both TCP and Ethernet checksums fail

http://www.evanjones.ca/tcp-and-ethernet-checksums-fail.html

** IETF RFC draft for NFS: End-to-end Data Integrity Feature For NFSv4

https://tools.ietf.org/html/draft-cel-nfsv4-end2end-data-protection-00

Section 1.4:

"Suppose a RAID array on an NFSv4 server receives incorrect data for
some reason.  The array will generate RAID parity blocks from the
incorrect data.  The data is incorrect, but the accompanying parity
matches it.  The write operation completes without reporting an error,
and upper layers discard the original copy of the data."

** An Analysis of Data Corruption in the Storage Stack

https://www.usenix.org/legacy/event/fast08/tech/full_papers/bairavasundaram/bairavasundaram.pdf

Section 6.1.2 & 6.1.3: corruption due to disk controller bugs & cache
controller flush bugs, respectively

** DRAM Errors in the Wild: A Large-Scale Field Study

https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/35162.pdf

From the abstract:

"We find that DRAM error behavior in the field differs in many key
aspects from commonly held assumptions. For example, we observe DRAM
error rates that are orders of magnitude higher than previously
reported, with 25,000 to 70,000 errors per billion device hours per
Mbit and more than 8% of DIMMs affected by errors per year. We provide
strong evidence that memory errors are dominated by hard errors,
rather than soft errors, which previous work suspects to be the
dominant error mode. We find that temperature, known to strongly
impact DIMM error rates in lab conditions, has a surprisingly small
effect on error behavior in the field, when taking all other factors
into account. Finally, unlike commonly feared, we don’t observe any
indication that newer generations of DIMMs have worse error behavior."

** CHARACTERISTICS, IMPACT, AND TOLERANCE OF PARTIAL DISK FAILURES

http://pages.cs.wisc.edu/~laksh/research/Bairavasundaram-PhDThesis.pdf

Section 2.2.1, "Sources of failures"

"Drive firmware: Interesting errors arise in the drive controller,
which consists of many thousands of lines of real-time, concurrent
firmware. For example, disks have been known to return correct data
but circularly shifted by a byte [85] or have memory leaks that lead
to intermittent failures [138]. One of the disk drive models in our
study of partial disk failures [13] had a bug specific to flushing the
disk’s write cache. Upon reception of a cache flush command, the disk
drive sometimes returned success without committing the data to 16 17
the disk medium. If, for any reason, the disk was then power-cycled
the data just written was lost. This type of silent data corruption is
called a “lost write” [131]. In summary, drive firmware bugs often
lead to sticky or transient block corruption."

"Transport: The transport connecting the drive and host can also be
problematic. For exam- ple, a study of a large disk farm [137] reveals
that most of the systems tested had interconnect problems, such as bus
timeouts. Parity errors also occurred with some frequency, either
caus- ing requests to succeed (slowly) or fail altogether. Thus, the
transport often causes transient errors for the entire drive."

"Bus controller: The main bus controller can also be buggy. For
example, the EIDE con- troller on a particular series of motherboards
incorrectly indicates completion of a disk re- quest before the data
has reached the main memory of the host, leading to silent data
corrup- tion [145]. A similar problem causes some other controllers to
return status bits as data if the floppy drive is in use at the same
time as the hard drive [54]. Others have also observed IDE protocol
version problems that yield corrupt data [48]. In summary, controller
problems can lead to transient block failure and silent data
corruption."

"Low-level drivers: Recent research has shown that device driver code
is more likely to contain bugs than the rest of the operating system
[34, 45, 133]. While some of these bugs will likely crash the
operating system, others can issue disk requests with bad parameters,
data, or both, resulting in silent data corruption."

"File system: Finally, at the very top of the storage stack, the file
system itself may contain bugs that lead to silent data
corruption. Recent research has identified various bugs various file
system components including the journaling infrastructure, file-system
mount code, and in failure-handling code [104, 148, 149, 150]."

** Understanding Real World Data Corruptions in Cloud Systems

http://dance.csc.ncsu.edu/papers/ic2e2015.pdf

From the abstract:

"Our study has made the following findings: 1) the impact of data
corruption is not limited to data integrity; 2) existing data
corruption detection schemes are quite insufficient: only 25% of data
corruption problems are correctly reported, 42% are silent data
corruption without any error message, and 21% receive imprecise error
report. We also found the detection system raised 12% false alarms; 3)
there are various causes of data corruption such as improper runtime
checking, race conditions, inconsistent block states, improper network
failure handling, and improper node crash handling; and 4) existing
data corruption handling mechanisms (i.e., data replication, replica
deletion, simple re-execution) make frequent mistakes including
replicating corrupted data blocks, deleting uncorrupted data blocks,
or causing undesirable resource hogging."

From Section IV.A:

"Some data corruption is not detected because the data is already
corrupt before being stored in HDFS. Hadoop assumes the data stored in
HDFS is correct, causing any corrupted data to be found only when
manually inspected or when used as job input. MAPREDUCE-4832 is an
instance in which two AMs write different data into the same output
file due to a failure. This corrupted data is then stored in
HDFS. Similarly, HADOOP-5326 describes how data compression causes
corruption in the intermediate stage of a MapReduce task. This results
in a corrupted output file being stored in HDFS.

** Erasure Coding in Windows Azure Storage

https://www.usenix.org/system/files/conference/atc12/atc12-final181_0.pdf

From section 4.  Look at the (good-style!) paranoia here, with
multiple redundant calculations done to really-really-really be sure
that Azure isn't storing corrupted data.

"Consistency of Coded Data. Data corruption can happen throughout the
storage stack for numerous rea- sons [36]. In a large-scale
distributed storage system, data can become corrupted while at rest,
while being read or written in memory, and while passing through
several data paths. Therefore, it is essential to check the con-
sistency of the data in every step of the storage system operations in
addition to periodically scrubbing the data at rest."

"Checksum and parity are the two primary mechanisms to protect against
data corruption [35]. In WAS, we em- ploy various CRC (Cyclic
Redundancy Check) fields to detect data and metadata corruptions. For
example, each append block contains a header with CRC of the data
block, which is checked when the data is written and ev- ery time data
is read. When a particular data read or reconstruction operation fails
due to CRC checks, the operation is retried using other combinations
of erasure- coded fragments. Also, the fragment with the corrupted
block is scheduled for regeneration on the next available EN."

"After each erasure encoding operation, several decod- ing
combinations are tried from memory on the coordi- nator EN to check
for successful restorations. This step is to ensure that the erasure
coding algorithm itself does not introduce data inconsistency. For LRC
(12, 2, 2), we perform the following decoding validations before
allowing the EC to complete: i) randomly choose one data fragment in
each local group and reconstruct it us- ing its local group; ii)
randomly choose one data frag- ment and reconstruct it using one
global parity and the remaining data fragments; iii) randomly choose
one data fragment and reconstruct it using the other global parity and
the remaining data fragments; iv) randomly choose two data fragments
and reconstruct them; v) randomly choose three data fragments and
reconstruct them; and vi) randomly choose four data fragments (at
least one in each group) and reconstruct them. After each decoding
combination above, the CRC of the decoded fragment is checked against
the CRC of the data fragment for suc- cessful reconstruction of data."

"Finally, the coordinator EN performs a CRC of all of the final data
fragments and checks that CRC against the original CRC of the full
extent that needed to be erasure- coded. This last step ensures we
have not used data that might become corrupted in memory during coding
op- erations. If all these checks pass, the resulting coded fragments
are persisted on storage disks. If any failure is detected during this
process, the erasure coding oper- ation is aborted, leaving the full
extent copies intact, and the SM schedules erasure coding again on
another EN later."

** Shouting in datacenters

https://www.youtube.com/watch?v=tDacjrSCeq4

If you've read this far, then you deserve a treat.  ^_^
