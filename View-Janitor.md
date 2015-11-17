## Reconfiguration

The Corfu configuration in maintained by agreement among all the components. An admin needs to pick an initial configuration layout and install it. The API method `ViewJanitor::install()` installs an initial configuration. `install()` picks a unique deployment ID and informs all the components of the initial layout about the ID and the layout.

Every node will persist the information about the configuration, including the follows:
  - the layout 
  - the ID
  - the epoch 

If a component crashes, it recovers the configuration information when it restarts. 

Within every node, a monitor thread is automatically started which periodically probes the other nodes. If it detects any change to the configuration, it may trigger reconfiguration using a API method `ViewJanitor::reconfig()` for changing the configuration. A configuration change is driven by a  majority-based consensus decision in the current configuration. 

If an admin wants to install a clean configuration, it can invoke an API method `ViewJanitor::resetInstall()`.

### Typical Life-Cycle Example

A typical life-cycle execution example is as follows: 

* An admin deploys the Corfu service on three hosts/ports, denoted h1:p1, h2:p2, and h3:p3. These servers do not store any information on the configuration layout or any runtime ID.

* An admin invokes `ViewJanitor::install()` which picks an ID, denoted `uid` and an initial layout over three nodes, denoted layout(h1:p1,h2:p2,h3:p3). Install then sets the initial configuration with epoch=0 on all three nodes. 

* Then h1 crashes. 

* The configuration monitor on h2 detects the crash and triggers a `ViewJanitor::reconfig()` request for layout(h2:p2, h3:p3) with epoch 2. 

* Then h1 restarts. Upon restarting, h1 recovers its configuration information, including the epoch value 1 and the layout information layout(h1:p1, h2:p2, h3:p3). 

* When it tries to probe h2 (or h3), is discovers that the configuration information it has is not current. It updates the configuration information to the latest one

* Then h1 issues a `ViewJanitor::reconfig()` request to form a configuration layout(h1:p1, h2:p2, h3:p3) with epoch=3.
   
