# AAA: Authentication, Authorization, and Accounting

For a brief summary of AAA, see the latter half of this topic.

Right now, anyone that can open a TCP connection to a Corfu server can
do anything they want ... including doing Byzantine things that can
really confuse a correct Corfu client.  This topic doesn't propose
doing anything Byzantine behavior, but AAA can limit access to the
system to only correct clients and provide an audit trail for their
behavior.

Some definitions of "correct" that we might want to be able to enforce
could include:

* Only members of an administrator-defined group of hosts/VMs may
  participate in a Corfu cluster.

* Only members of an administrator-defined group of client
  hosts/VMs/apps may:
    * communicate with a Corfu cluster
    * access certain streams within a Corfu log
    * have read-only, write-only, or read-write access to a Corfu log
    * Perhaps some subset of clients may be trusted to trim parts of a
      Corfu log?

Client-side possibilities: shared secret? Challenge-response?  In-band
with current ad hoc protocol?  Out-of-band?

Server-side: Hrm, well, Corfu servers don't speak to each other.  Yet.
But they will, quite soon.  Use cases: layout management, data
sync/repair during chain lengthening

Another use case for inter-server authentication (industry
experience): very useful for avoiding disasters like accidentally
joining together two clusters that ought to remain separate.

See also:
* "Crypto and Corfu"
* "Alarms, Events, and Alarm & Event Management"
* ["Apache Kafka Security 101" via Confluent blog][kafka-101]

### AAA summary

Source credit: [IETF '98 AAA Tutorial][IETF89]


#### 1st "A": Authentication

* Control user Identity
* Credentials provided by the user to prove his/her Id
* Examples of credentials:
    * passwords, one-time token, digital certificates, or any other
      information related to the identity (e.g. biometric parameters.) 

#### 2nd "A": Authorization

* Allowing access to specific types of
service
* Authorization typically based on user authentication but not restricted to
* Access configuration based on user access rights and local policies.
* Examples of services:
    * IP address filtering, IP address assignment – Route assignment, 
      Encryption, QoS/differential services, Bandwidth control/traffic management.

#### 3rd "A": Accounting

* Tracking of the consumption of network resources by users
* Typical information gatheredin accounting report:
    * User Id (e.g. lionel@ietf89.com), Service description, Data
    volume, Session duration, etc.
* Useful for management, planning, billing, etc.

[IETF89]: https://ietf.org/edu/tutorials/IETF89-Tutorial-AAA.pdf
[kafka-101]: http://www.confluent.io/blog/apache-kafka-security-authorization-authentication-encryption
