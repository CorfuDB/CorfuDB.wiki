Should OS kernel (or hardware) RAID implementation take care of hiding
individual disk devices from the Corfu log server?  Or should a log
server be aware of the different disk devices (via multiple file
system mount points)?

Should a Global Corfu Layout Service(tm) be aware of these multiple
devices?  In the Machi design phase, I argued "yes", placement should
be aware of these devices.  The big & unanswered question for this
method is: what if you have hardware with huge JBODs, e.g. 60 disks
per server.  The complexity for Machi (in terms of number of chains to
manage) then scales by `S*J` (#-of-servers * #-of-jbod-disks-per-server)
instead of merely by `S` (#-of-servers).

Somewhat-related topic: if/when would we ever want to get into the
business of bypassing the OS file system and manipulate raw disk
devices directly?
