What should Corfu do for managing NVRAM vs SSD vs online disk vs nearline disk?

... and other classes of storage, separated by cost: CapEx cost, OpEx
costs for energy/cooling/etc., bandwidth, latency, ...

What should be done with a single Corfu log server that has multiple
types of storage devices?  Should that difference be managed only at
the local level (and hidden from the global cluster), or should the
Global Corfu Layout Service(tm) be aware of placement of these
different devices?
