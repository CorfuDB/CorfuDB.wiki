## Reconfiguration

The Corfu configuration in maintained by agreement among all the components. An admin needs to pick an initial configuration layout and install it. The class `ViewJanitor` contains an API method `install()` for installing an initial configuration. `install()` picks a unique deployment ID and informs all the components of the initial layout about the ID and the layout.

Every component records the last configuration it was part of in persistent storage. If the component crashes, it recovers this information when it restarts. There is an API method for resetting an installation called `ViewJanitor.resetInstall()`.

The `ViewJanitor` class has an API method `reconfig()` for changing the configuration. A configuration change is driven by a  majority-based consensus decision in the current configuration. 

### Monitoring

### Typical Life-Cycle Example

A typical life-cycle execution example is as follows. An admin deploys the Corfu service on three hosts/ports, denoted h1:p1, h2:p2, and h3:p3. These servers do not store any information on the configuration layout or any runtime ID.

An admin invokes `ViewJanitor.install()` which picks an ID, denoted `uid` and an initial layout over three nodes, denoted layout(h1:p1,h2:p2,h3:p3). Install then sets the initial configuration with epoch=0 on all three nodes. 

Each node persists the information about the configuration, including the follows:
  - the layout 
  - the ID
  - the epoch 
Each node starts a monitor thread which periodically probes the other nodes.

Then h1 crashes. The configuration monitor on h2 detects the crash and triggers a `reconfig` request for layout(h2:p2, h3:p3). Then h1 restarts. Upon restarting, h1 recovers its configuration information layout(h1:p1, h2:p2, h3:p3), but when it tries to probe h2 (or h3), is discovers that the configuration information it has is not current. It updates the configuration information to the latest one, and then issues a `reconfig` request to form a configuration (epoch=3, layout(h1:p1, h2:p2, h3:p3)).
   
The `ViewJanitor` class has an API method `monitor()` for checking availability of all the components in the configuration. An 