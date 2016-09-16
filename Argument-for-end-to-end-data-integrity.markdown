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
