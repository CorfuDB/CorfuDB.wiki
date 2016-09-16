Ah, this is a rich field.  There's nothing today in the code that
suggests placement policy awareness of failure domains, e.g.,
rack-aware placement.  Customers *will* demand such placement policy.

The current layout config appears to be generic enough to support
a lot of useful policies that I (Scott) can envision today.

Survey/bibliography starting points:

* "Availability in Globally Distributed Storage Systems",
   Ford et al., Google
* Research from Stanford on placement policy that argues that
  scattering too much/widely is more susceptible to data loss than a
  restricted/clumpy policy.
  "Copysets: Reducing the Frequency of Data Loss in Cloud Storage",
  Cidon et al.
* Ceph's CRUSH algorithm
