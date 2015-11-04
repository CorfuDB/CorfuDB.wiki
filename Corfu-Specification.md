# Corfu Design Specification
This document specifies the design of Corfu, a scalable distributed object store built on top of a distributed shared log. 

### Revision History
0.1 - 11/03/2015 - Initial Release

## Introduction

Corfu is a distributed platform designed around the abstraction of a shared log. Corfu objects are in-memory, highly available data structures providing linearizable read/write operations and strictly serializable transactions. CorfuDB is based on peer-reviewed research published at SOSP, TOCS, and NSDI.

Corfu can be broken down into two major components: the Corfu client library, which enables clients to interact with Corfu, and the server infrastructure, which is responsible for providing the distributed shared log that the object store is built on top of. 

This document specifies the data structures, communication protocols and APIs that a Corfu client library and server infrastructure must implement in order to provide all the features and guarantees that a Corfu object store can offer.

## Assumptions

Some familiarity with basic distributed systems concepts, as well as the Corfu distributed shared log as described in the NSDI paper is expected.

## Table of Contents
- [Architecture](#architecture)
- [Communication Protocol](#communication-protocol)
    - [Message Fields](#message-fields)
    - [Basic Message Types](#basic-message-types)
    - [Protocol Guarantees](#protocol-guarantees)
- [Server Infrastructure](#server-infrastructure)
    - [Directory](#directory)
    - [Sequencer](#sequencer)
    - [Logger](#logger)
    - [Election Algorithm](#election-algorithm)
- [Client Library](#client-library)
    - [View Manager](#view-manager) 
    - [Address Space](#address-space)
    - [State-Machine Replication](#state-machine-replication)
    - [Transactional Runtime](#transactional-runtime)

## Architecture

## Communication Protocol
The Corfu communication protocol is a simple message-oriented RPC protocol which provides both unidirectional and bidirectional calls. It does not depend on a reliable transport protocol nor does it require in-order delivery. As a result, it may be implemented on top of a transport protocol such as UDP. The Corfu communication protocol is used for both server-server communication and client-server communication. The typical communication pattern in Corfu is request-reply (**bidirectional RPC**). In addition, the Corfu communication protocol supports a **unidirectional RPC** mode where the reply is omitted, and an **unsolicited communication** mode where an informational message message is sent without a corresponding request.

### Message Fields
Each Corfu message must contain the following fields:
  - **Sender ID** - A unique ID specifying the node sending the message.
  - **Request ID** - A unique number for each sender-receiver pair. This number is typically implemented using a monotonically increasing counter.
  - **Epoch** - A number representing the epoch the message is being sent in. For a server, this represents the current epoch the server is in. For a client, this represents the current epoch the client expects the server to be in.
  - **Unsolicited Flag** - This flag is set when the message is unsolicited (when the receiver has not explicitly sent a request corresponding to the message).
  - **Message Type** - A number representing the type of message that is being sent. The message types specific to each component of Corfu are specified in the respective section in this document. The names of each message type are to be expressed as constants (capital letters, with spaces separated by underscores). Basic messages that any client or receiver must implement are documented in the section [Basic Message Types](#basic-message-types). 

Optionally, each Corfu message may contain a payload, which is dependent on the type of message being sent. A specification of the payload, if present, follows the specification of each message type in this document.

### Basic Message Types
These messages are basic messages that each Corfu client libary and Corfu server infrastructure is expected to implement:

- **PING** - A request to ping a receiver. The receiver must respond with a *PONG* message.
- **PONG** - A reply to a ping message.
- **ACK** - A general purpose acknowledgement message indicating a command was successful.
- **NACK** - A general purpose failure message indicating that a command failed.
- **WRONG_EPOCH** - A reply to a message that has the wrong epoch set in the *epoch* field. The correct epoch is in the *epoch* field of this message.

### Protocol Guarantees

The Corfu communication protocol makes no guarantees about the reliability or ordering of messages. Clients and servers must expect and be able to handle dropped and out of order messages. Typically, dropped messages may be handled with a simple timeout-retry mechanism.

In addition, each server is guaranteed to only respond to messages in the correct epoch. Any message that does not match the server's current epoch results in a WRONG_EPOCH message as a reply.

## Server Infrastructure

The Corfu server infrastructure is responsible for providing a distributed shared log. It consists of three services: a **directory**, which describes how to find the distributed shared log, a **sequencer**, which issues tokens for writing into the distributed shared log, and a **logger**, which is responsible for storing data that belongs to the distributed shared log. A collection of all the servers in a system is referred to as a **deployment**.

While we describe each service as a seperate component, an administrator should not have to configure each service seperately. Rather, we expect the administrator to only have to deploy of monoltihic server infrastructure binary, and an [election algorithm](#election-algorithm) will be used to determine which services each node will provide.

### Directory
The directory service is responsible for describing how to find the distributed shared log. In essence, it serves the configuration for the entire *deployment*. As such, the directory must be strongly consistent. The directory service is *distributed* and fault tolerant. The directory service can operate and remains available as long as a majority of nodes are available. 

#### Bootstrapping
When a node serving the directory service first comes online, it starts in the &empty; state, which means that the directory service is not yet configured. In the &empty; state, the directory service returns a *DIRECTORY_UNCONFIGURED* error message, which means that the directory service is unconfigured. To bring the server out of the &empty; state, an administrator must send a *DIRECTORY_BOOTSTRAP* message, which creates a new *deployment* containing only that directory server. Subsequent servers in the deployment can join this deployment using a *DIRECTORY_JOIN* message with a properly configured payload. The server will receive a *DIRECTORY_CURRENT* response with the current configuration it should start serving. An administrator can request that a directory server in the &empty; state join a deployment by sending a *DIRECTORY_ASSOCIATE* message with the address of a directory server to join to.

#### Serving Directory Requests
The directory service provides a directory to clients, which describes the configuration of the entire Corfu deployment. To obtain the latest configuration, a client sends a *DIRECTORY_GET* message, which retrieves the current epoch number as well as the configuration in a *DIRECTORY_CURRENT* message. The format of a configuration is described in [Configuration Contents](#configuration-contents).

The directory service uses state-machine replication internally, which is provided on top of a quorum-replicated log. Every change to the directory is recorded in this log and each entry in the log represents a new epoch. Possible entries in the log and their effects on the configuration are described in [Directory Service Entries](#directory-service-entries).

#### Appending to the Directory Service Log
When a directory service node wishes to append to the directory service log (essentially, when a directory service node wishes to change the configuration for the entire *deployment*), it first tries to obtain a token from the **bootstrap directory server** using a *DIRECTORY_TOKEN_NEXT* message. By convention, the bootstrap directory server is always the *first* server in the directory server list. The bootstrap directory server responds with the next open position in the directory service log with a *DIRECTORY_TOKEN* message (this token should coincide with the next epoch). The directory service then must write the entry to all of the directory servers in the previous epoch using a *DIRECTORY_WRITE* message with the change it wishes to write to the configuration, the token given, and rank 0. The server will reply with an *ACK* if nothing was previously written to that address and the rank is set to 0 or replies *NACK* otherwise. Once the directory service collects a quorum of *ACK* messages, indicating that the write was successful, the directory server can update its in-memory state of the configuration with the update and serve the new, updated configuration. This is referred to a the *normal-write protocol*.

When the bootstrap directory server fails and does not issue a token, a quorum of directory servers will remove the directory server using the following protocol: a directory server which fails to receive a response to a *DIRECTORY_TOKEN* message will initiate a vote to remove the *bootstrap directory server* by sending a *DIRECTORY_VOTE* message to each directory server in the configuration, with the token that it believes is the next token and the index 0 for the bootstrap directory server. Each server in the configuration other than the bootstrap server then checks if it can contact the bootstrap server by sending a *PING* message. If the directory server does not receive a *PONG* reply, it increments the rank of the entry at the token, then responds with an *DIRECTORY_VOTE_REMOVE* with the incremented rank if nothing was previously present at that address, otherwise, it responds with a *NACK*. If the server does recieve a *PONG* reply from the directory service, it replies with a *NACK*. If the server that sent the votes receives a quorum, it removes the bootstrap directory server from the configuration by sending a *DIRECTORY_WRITE* message to every availabile directory server with a *DIRECTORY_REMOVE* entry and the token it used in the *DIRECTORY_VOTE* message and incremented rank. If the bootstrap directory server is removed from the configuration, the next directory server with index 0 becomes the primary directory server.

In some cases, a *DIRECTORY_WRITE* or a *DIRECTORY_VOTE* will be incomplete, as the writer may not be able to reach a quorum of servers or may crash after getting a token. This is referred to as a *hole*, and a mechanism called hole filling is invoked during a read operation to complete the write. Completing a write invokes the *write-completion protocol*, which consists of two phases: the first phase involves selecting a rank, which is typically incremented from the previous rank, and sending a *DIRECTORY_RANK* message to each directory server with the new rank and token. A server which receives a *DIRECTORY_RANK* message promises that it will reject any *DIRECTORY_WRITE* messages with a lower rank and responds with an *ACK* if the new rank is greater than the previous rank. If the server collects a quorum of *ACK* messages, then the directory server sends a new *DIRECTORY_WRITE* message with the replacement data, which may be a *NO_OP* entry, and the new rank. The hole fill is complete when some write successfully completes.

#### Reading From the Directory Service Log
Since the directory service log is quorum replicated, a directory server cannot apply updates directly from its own local copy of the log. A directory server must read updates from a quorum of directory servers before it can apply updates to its own in-memory state. To reduce the load, every server that sucessfully appends a message to the log broadcasts an unsolicited *DIRECTORY_UPDATE* message with the index of the update to all servers it receives an *ACK* from. This functions to both notify directory servers when new updates are sucessfully committed and enables each directory server to safely serve updates without performing a quorum read. In case a directory server does not recieve a *DIRECTORY_UPDATE* message for a particular update, it can check for an update by sending a *DIRECTORY_READ* message with the token to read from. A directory server may discover holes from a failed server during this process and invoke the hole filling mechanism described in the previous section. 

#### Handling Reconfiguration Requests
The directory service has two reconfiguration modes: *administrative* and *client-driven*. In the administrative mode, an administrator manually requests operations on the configuration information. In the client-driven mode, the Corfu client library reports errors to the directory service and a user-defined policy modules decides on how to handle the error.

In the *administrative* mode, an administrator directly writes update entries in the log. To do this, a special administrative client invokes the normal directory log write procedure described in [Appending to the Directory Service Log](#appending-to-the-directory-service-log).

In the *client-driven* mode, clients report errors that occur using a *DIRECTORY_CLIENT_ERROR* request with the type of server, type of error and an optional error-dependent payload which describes the error. The directory service then applies a user-defined policy module which may change the configuration as a result of the error. If the server sucessfully makes a configuration change, it replies with an *ACK*, otherwise it replies with a *NACK*. When the client receieves an *ACK* as a response to a *DIRECTORY_CLIENT_ERROR* request, it will typically follow by fetching the new configuration with *DIRECTORY_CURRENT*.

#### Directory Service Entries
- **ADD_DIRECTORY** - Add a new directory node to the list of directory servers. The entry contains a single payload with the address of the directory server.
- **REMOVE_DIRECTORY** - Remove a directory node from the list of directory servers. The entry contains a single payload with the index of the directory server to remove.
- **NO_OP** - No operation. An entry which is used for hole filling.

#### Directory Service Messages
- **DIRECTORY_UNCONFIGURED** - This reply indicates that the directory service node has not yet been configured and is in the &empty; state.
- **DIRECTORY_BOOTSTRAP** - This request bootstraps a deployment by configuring a node to be the first directory server in a deployment. If successful, the receiver replies with an *ACK* messsage, otherwise it replies with a *NACK* message.
- **DIRECTORY_JOIN** - This is a server-to-server request for a server to join a directory. If successful, the receiver replies with a *DIRECTORY_CURRENT* messsage with the configuration that the server should install, otherwise it replies with a *NACK* message. The request must contain a payload with the following fields:
    - **ADDRESS** - This field contains the address of the server that is joining.
    - **VERSION** - This field contains the version of the current server.
- **DIRECTORY_ASSOCIATE** - This is a request for a directory server to join an existing deployment. If successful, the receiver replies with an *ACK* messsage, otherwise it replies with a *NACK* message. The request must contain a payload with the following fields:
    - **ADDRESS** - This field contains the address of a directory server in the target deployment.
- **DIRECTORY_GET** - This request retrieves the current configuration of the directory. If sucessful, the reciever replies with a *DIRECTORY_CURRENT* message with the latest configuration information. If the server is in the &empty; state, it replies with a *DIRECTORY_UNCONFIGURED* message. 
- **DIRECTORY_CURRENT** - This reply contains the current configuration, as of the epoch number given in the message. The reply must contain a payload with the following fields:
    - **CONFIGURATION** - The current configuration, as of the epoch given in the message. The format of this payload is described in [Configuration Contents](#configuration-contents).
- **DIRECTORY_TOKEN_NEXT** - This request retrieves the next token from the bootstrap directory server. If the server is not a directory token server, the server responds with a *NACK* message. Otherwise, the server responds with a *DIRECTORY_TOKEN* messsage containing the next directory token.
- **DIRECTORY_TOKEN** - This reply contains the next directory token. This reply must contain a payload with the following fields:
    - **TOKEN** - The next token, which is a monotonically increasing number.
- **DIRECTORY_VOTE** - This request asks the server to check if can reach the directory server at the given index. If the directory server at the given index cannot be reached, the server increases the rank at the given token by one and replies with *DIRECTORY_VOTE_REMOVE* with the incremented rank. The payload must contain the following:
    - **TOKEN** - The token to increment the rank at.
    - **INDEX** - The index of the server to check connectivity for.
- **DIRECTORY_VOTE_REMOVE** - This reply indicates that the server has voted to remove the directory server at the given index, and also gives the new rank. The payload must contain the following:
    - **NEW_RANK** - The incremented rank at the given token.
- **DIRECTORY_RANK** - This request sets the rank at the given token, if it is greater than the previous rank.
    - **RANK** - The rank to set the token to.
    - **TOKEN** - The token to set the rank for.
- **DIRECTORY_UPDATE** - An unsolicitied message which contains the token of a committed update. A server which receives this message can safely read directory from its local log.
- **DIRECTORY_READ** - This request retrieves the update written at a particular token number. If no entry is present at the token, the server responds with *NACK*. Otherwise, a *DIRECTORY_DATA* message is sent with the update at that address.
    - **TOKEN** - The token to read from.
- **DIRECTORY_DATA** - This reply contains the update at the token requested. The payload must contain the following:
    - **UPDATE** - The update that was written at the given token.
- **DIRECTORY_WRITE** - This request writes an update to the given token and rank. If the request is successful, the server replies with *ACK*, otherwise, the server replies with *NACK*. The payload must contain the following:
    - **UPDATE** - The update to write. 
    - **TOKEN** - The token to write to.
    - **RANK** - The rank of the write request.
#### Configuration Contents
- **Directory Servers** - an ordered list of directory servers. The first server in the list is the *bootstrap directory server*. 
- **Sequencers** - an ordered list of sequencers in the system.  

### Sequencer
Th
### Logger


