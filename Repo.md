## A Corfu software repository walk-through

The main package `org.corfudb` has two main parts, service infrastructure and client-side runtime.

### Service Infrastructure

A Corfu service contains a Netty service endpoint. Behind it there are several service components, such as a layout-keeper, a sequencer, and a logging-unit. The service-endpoint multiplexes requests and routes them to the appropriate service component.

Each component implements the `IServer` interface which has one method: `handleMessage()`. There are currently three components implementing IServer: `LayoutServer`, `SequencerServer`, and `LogUnitServer`. 

The IO path of a Corfu request is as follows: A request is intercepted by `NettyServerRouter`. Inside `NettyServerRouter` there is a map `handlerMap` that relates Corfu message-types `CorfuMsg.CorfuMSgType` to `IServer` handlers. When a request arrives, the correct handler is invoked by the service router. 

When a server is brought up, it has no layout information and no active components. 

* activating service components
* updating the layout