# Introduction

The Maestro Orchestration Protocol is a lightweight orchestration protocol used to set test parameters, orchestrate test execution and share testing status among the members of the testing cluster. It is a publish/subscribe based protocol that is implemented on top of the MQTT version 3.1.1 messaging protocol.

The current version of the protocol is 1.1.0 and is the version used for Maestro 1.5.x.

# Establishing the connection

The peers MUST perform an authentication-less connection to a MQTT 3.1.1 compliant message broker. 

**Terminology**

The MQTT 3.1.1 compliant message broker used for the purpose of exchanging data between Maestro components is referred as the _Maestro Broker_.

A Maestro-compliant component, connected to the Maestro Broker, is referred to as a _Maestro Peer_ (or simply _peer_).

The set of Maestro Peers connected to the same Maestro Broker is collectively described as _Testing Cluster_ or _Maestro Test Cluster_.

## Roles

The peers on the testing cluster are further divided according to the kind of activity they will execute during the test. This is defined as their _role_ on the testing cluster. The assignment of roles for the peers can be dynamic or static. 

### Static Roles

Peers with static roles perform one and only one type of activity throughout the lifetime of their execution. The static roles are: 

* Client
* Agent
* Exporter
* Inspector
* Reports Server

### Dynamic Roles

Peers with dynamic roles can be have their role on the testing cluster determined during the execution of the test. The dynamic roles are: 

* Other
* Receiver 
* Sender

**Note**:  until the role assignment occurs, a peer with dynamic role allocation capability MUST report its role as 0 (Other). 

**Terminology**

A peer capable of dynamic role assignment is known as a _Maestro Worker_. 

## Data Exchange

The data exchange between peers on the testing cluster is performed using a set of predefined topics. The topics to which a peer connects to is determined by their role, name and unique identification generated prior to or at the moment of the connection. 

### Peer Name

The peer name is used as a friendly identification of the peer on the test cluster. Maestro peers MUST set a name prior to the connection to the Maestro broker. The peer name MUST be static and MUST NOT change during the lifetime of the connection of the peer with the Maestro Broker.

The peer name MAY be used, in part or in full, by the test client as part of the test orchestration logic. The peer name SHOULD be be unique.

### Unique Peer Identification

The unique peer identification (or simply, _peer id_) is cluster-wide unique ID that identifies the peer in the test cluster. The peer ID MUST be unique within the test cluster. The peer ID MUST be static and MUST NOT change during the lifetime of the connection of the peer with the Maestro Broker.

The peer ID MAY be used, in part or in full, by the test client as part of the test orchestration logic. 

## Subscription

Upon successful connection, the peers MUST subscribe to a collection of topics according to their role, name and peer ID (unique identification). The subscription to the topics MUST use the MQTT QoS level AT LEAST ONCE.

### Client Subscriptions

The a Maestro Client, connecting with the purpose of orchestrating the test execution, MUST subscribe to the following topics: 

| Topic | Description |
|-------------|----------------------|
| `/mpt/maestro` | this topic is used to publish replies to requests sent by a peer|
| `/mpt/notifications` | this topic is used to publish notifications raised by any peer|
| `/mpt/logs` | this topic is used to publish log files as a response to a log request|

### Agent peer


| Topic | Description |
|-------------|----------------------|
| `/mpt/maestro` | this topic is used to publish replies to requests sent by a peer|
| `/mpt/peer/by-role/agent` | this topic is used by a peer to convey requests applicable to an agent peer |

### Inspector Subscriptions

| Topic | Description |
|-------------|----------------------|
| `/mpt/maestro` | this topic is used to publish replies to requests sent by a peer|
| `/mpt/peer/by-role/inspector` | this topic is used by a peer to convey requests applicable to an inspector peer |

### Reports Server

| Topic | Description |
|-------------|----------------------|
| `/mpt/maestro` | this topic is used to publish replies to requests sent by a peer|
| `/mpt/peer/by-role/reports-server` | this topic is used by a peer to convey requests applicable to a a reports server peer |


### Worker peer

| Topic | Description |
|-------------|----------------------|
| `/mpt/maestro` | this topic is used to publish replies to requests sent by a peer|
| `/mpt/peer/worker` | this topic is used by a peer to convey requests applicable to a worker peer |


### Dynamic topics

Certain events in the lifetime of a peer can cause a new subscription to required. Subscriptions whose address cannot be determined before the peer connects to the Maestro broker are said to be dynamic. 

| Topic | Applicable Roles | Description |
|-------------|---------|----------------------|
| `/mpt/peer/by-id/${id}` | All | this topic is used by a peer to convey requests applicable to an specific peer identified by its ID|
| `/mpt/peer/by-name/${name}` | All | this topic is used by a peer to convey requests applicable to an specific peer identified by its name |
| `/mpt/peer/by-role/${role}` | Sender or Receiver | transient subscription for Workers peers upon role assignment |
| `/mpt/peer/by-group/${group}` | All | transient subscription for Workers peers upon group assignment (reserved for future protocol versions |

# Maestro Protocol

## Basic Details

The Maestro protocol is a binary protocol implemented on top of [msgpack](https://msgpack.org/) API version 1.0. 
The [MQTT](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/csprd02/mqtt-v3.1.1-csprd02.html) messaging 
protocol, version 3.1.1, is used to exchange data between the testing nodes. 

**Terminology**

The messages exchanged between the peers of the testing cluster are called _notes_. 

## Notes Format

The notes consists of four sections: type, command, correlation information and payload.

| Type | Command | Correlation | Payload |
|------|---------|-------------|---------|

The type, command and correlation information compose the _header_ of the note. The fields composing the header MUST be present on all notes. 

## Type 

Type is a short integer that identifies the purpose of the note. It MUST be present on all messages. The values MUST be one of:

* Request (0): a note published by a peer to convey a request.
* Response (1): a note published by a peer as a response for a request note.
* Notification (2): an asynchronous note published by a peer to notify other peers that a certain event has occurred.
* Data (3): a note published by a peer to carry data as a response for a request for data.

Obs.: the values in parenthesis represent the numeric value of the type. 

## Command

The command is a long integer that identifies the action to being requested or being replied to. It MUST be present on all notes. 

Some commands are only valid on the context of some note types. Additionally, some commands are only applicable to certain peer roles. The constraints for each command is documented in greater detail further in the specification.

The accepted commands are listed below, along with the numeric value that represent them:

* MAESTRO_NOTE_START_WORKER (0)
* MAESTRO_NOTE_STOP_WORKER (1)
* MAESTRO_NOTE_START_TEST (2)
* MAESTRO_NOTE_STOP_TEST (3)
* MAESTRO_NOTE_START_INSPECTOR (4)
* MAESTRO_NOTE_STOP_INSPECTOR (5)
* MAESTRO_NOTE_SET (7)
* MAESTRO_NOTE_STATS (8)
* MAESTRO_NOTE_HALT (9)
* MAESTRO_NOTE_PING (10)
* MAESTRO_NOTE_OK (11)
* MAESTRO_NOTE_PROTOCOL_ERROR (12)
* MAESTRO_NOTE_INTERNAL_ERROR (13)
* MAESTRO_NOTE_ABNORMAL_DISCONNECT (14)
* MAESTRO_NOTE_NOTIFY_FAIL (15)
* MAESTRO_NOTE_NOTIFY_SUCCESS (16) 
* MAESTRO_NOTE_GET (17)
* MAESTRO_NOTE_START_AGENT (18)
* MAESTRO_NOTE_STOP_AGENT (19)
* MAESTRO_NOTE_AGENT_SOURCE (21)
* MAESTRO_NOTE_USER_COMMAND_1 (30)
* MAESTRO_NOTE_LOG (40)
* MAESTRO_NOTE_DRAIN (41)
* MAESTRO_NOTE_NOTIFY_DRAIN_COMPLETE(42)
* MAESTRO_NOTE_GROUP_JOIN (50)
* MAESTRO_NOTE_GROUP_LEAVE (51)
* MAESTRO_NOTE_ROLE_ASSIGN (60)
* MAESTRO_NOTE_ROLE_UNASSIGN (61)
* MAESTRO_NOTE_NOTIFY_TEST_STARTED (70)

The following command(s) was(were) used in the past but are not supported in the current version of the protocol:

* MAESTRO_NOTE_FLUSH(6)

When receiving a request for a command that is not supported for the protocol version, a peer MUST reply with an internal error:

## Correlation Information 

The correlation information carries content that allow notes to be correlated to each other. The contents of the correlation information field allow a response to be related to a request. The correlation information consists of two fields: correlation ID and message ID.


| Correlation ID | Message Id |
|----------------|------------|

* Correlation ID: an arbitrary length, randomly generated, string. Typically, this SHOULD be the string representation a randomly generated [https://tools.ietf.org/html/rfc4122](UUID). 
* Message ID: This field is reserved for future use and implementations of the current protocol MUST NOT consider it when correlating messages. The field MUST be present on the notes and implementations of the current protocol version MAY use any string value for this field.

## Payload

The payload is the data carried by the note as part of its command. The payload varies according to the note type and command value. The payload is documented separately for each command.


**Request: MAESTRO_NOTE_START_RECEIVER** 

This note is issued by a controller to the receiver node to request it to start receiving data. 

* Value: 0
* Payload: none
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed,


**Request: MAESTRO_NOTE_STOP_RECEIVER**

This note is issued by a controller to the receiver node to request it to stop receiving data. 

* Value: 1
* Payload: none
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.

**Request: MAESTRO_NOTE_START_SENDER**

This note is issued by a controller to the sender node to request it to start sending data. 

* Value: 2
* Payload: none
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.

**Request: MAESTRO_NOTE_STOP_SENDER**

This note is issued by a controller to the sender node to request it to stop sending data.

* Value: 2
* Payload: none
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.


**Request: MAESTRO_NOTE_START_INSPECTOR**

This note is issued by a controller to the inspector node to request it to start inspecting 
the SUT.

* Value: 4
* Payload: none
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.


**Request: MAESTRO_NOTE_STOP_INSPECTOR**

This note is issued by a controller to the inspector node to request it to inspecting the SUT.

* Value: 5
* Payload: none
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.


**Request: MAESTRO_NOTE_FLUSH**

This note is issued by a controller to the any node to request it to flush test data to disk.

* Value: 6
* Payload: none
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.

**Request: MAESTRO_NOTE_SET**

This note is issued by a controller to the any node to set the testing properties.

* Value: 7
* Payload: yes (described below)
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.

**Request: MAESTRO_NOTE_SET Payload**

| Option | Value |
|--------|-------|

* Option: a long that represents the test option being set. 
* Value: a string containing the value to be set.
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` if the request was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.

The available options, as well as their acceptable values are:


* MAESTRO_NOTE_OPT_SET_BROKER (0): (aka MAESTRO_NOTE_OPT_SET_ENDPOINT) used to set a URL that the 
peers must send that to or receive data from.
    * Value: a string in the format ```protocol://<hostname>/<queue name>```.
* MAESTRO_NOTE_OPT_SET_DURATION_TYPE (1): sets the duration type and duration of the test. 
    * Value: an integer that represents the number of messages to exchange or properly formatted 
        string representing days, hours, minutes and/or seconds.
        * Example durations: `1d` for 1 day;  `1d1h` for 1 day and 1 hour; `1d1h1m1s` for 1 day, 
        1 hour, 1 minute and 1 second.
* MAESTRO_NOTE_OPT_SET_LOG_LEVEL (2): used to set the log level on the nodes
    * Value: one of trace, debug, info, warning, error or fatal.
* MAESTRO_NOTE_OPT_SET_PARALLEL_COUNT (3): sets the number of concurrent connection for the node.
    * Value: an integer up to 65535.
* MAESTRO_NOTE_OPT_SET_MESSAGE_SIZE (4):
    * Value: a numeric string that represents a fixed message size or a number prefixed with `~` 
    for a variable message size (5% size variation). 
        * Example: `256` for 256 bytes or `~256` for 256 bytes with a 5% size variation.  
* MAESTRO_NOTE_OPT_SET_THROTTLE (5): sets throttling on on the sender. Do not use. Deprecated feature. 
    * Value: a numeric value representing the number of messages to be sent per connection.
* MAESTRO_NOTE_OPT_SET_RATE (6): sets the desired target rate for each connection. 
    * Value: a number that represents the desired number of messages that each connection should try 
    to send.  
* MAESTRO_NOTE_OPT_FCL (7): sets "fail condition on latency". If the latency ever exceeds this value, 
the test fails.
    * Value: the maximum acceptable latency.


**Request: MAESTRO_NOTE_STATS**

This note is issued by a controller to the any node to request the current performance statistics.

* Value: 8
* Payload: no.
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_STATS``` reply if the requested was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.

**Request: MAESTRO_NOTE_HALT**


This note is issued by a controller to the any node to request them to stop and exit cleanly.

* Value: 9
* Payload: no.
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_OK``` reply if the requested was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.

**Request: MAESTRO_NOTE_PING**


This note is issued by a controller to the any node to verify which peers are alive in the cluster.

* Value: 10
* Payload: yes.
* Response: the peers respond to this note by sending a ```MAESTRO_NOTE_PING``` reply if the requested was
successful or ```MAESTRO_NOTE_INTERNAL_ERROR``` if the request failed.

| Seconds | Microsends |
|---------|------------|

* Seconds: seconds since epoch in the controller node.
* Microseconds: microseconds within the second.

**Responses:**

| Id | Name | Body |
|----|------|------|

* ID: the ID, represented as a UUID, of the node. 
* Name: the name of the node in the format ```test_node_type@FQDN```
* Body: the response body


**Response: MAESTRO_NOTE_PROTOCOL_ERROR**

This note is issued by any node whenever the protocol is malformed.

* Value: 12
* Payload: no.

**Response: MAESTRO_NOTE_INTERNAL_ERROR**

This note is issued by any node when it is unable to comply with a request.

* Value: 13
* Payload: no.


**Response: MAESTRO_NOTE_OK**

This note is a generic response when the node complies with a request

* Value: 11
* Payload: no.

**Response: MAESTRO_NOTE_STATS**

This note is sent by a node as a response to a ```MAESTRO_NOTE_STATS``` request.

* Value: 8
* Payload: yes (see below).


| Child Count | Role | Role Info | Stats Type | Perf Data |
|-------------|------|-----------|------------|-----------|

* Child Count: number of connections
* Role (sender, receiver, inspector)
* Role Info: additional information about the peer (ie.: "msg-perf-tool C test client")
* Stats type: identify the type of statistics being published. This is ignored for now (use 0)
* Perf data (structure, see below)


Perf Data Format: 

| Timestamp | Count | Rate | Latency |
|-----------|-------|------|---------|


* Timestamp: epoch seconds.microseconds
* Count: number of messages exchanged 
* Rate: the combined current rate for all connections
* Latency: latency (when applicable)

Note: unstable interface which may change in the future.

**Response: MAESTRO_NOTE_PING**

This note is sent by the peers as a response to a ```MAESTRO_NOTE_PING``` request.

* Value: 10
* Payload: yes (see below)

| Elapsed |
|---------|

* Elapsed: the elapsed time, in milliseconds, between the request and receiving it on the peer. 


**Response: MAESTRO_NOTE_ABNORMAL_DISCONNECT**

This note is issued by any node as a last-will message.

* Value: 14
* Payload: no.


**Notify: MAESTRO_NOTE_NOTIFY_FAIL**

This note is issued by any node when the test failed.

* Value: 15
* Payload: yes.

| Message |
|---------|

* Message: the error message for the failure


**Notify: MAESTRO_NOTE_NOTIFY_SUCCESS**
 
This note is issued by any node when the test completed successfully.
 
 * Value: 16
 * Payload: yes.
 
 | Message |
 |---------|
 
 * Message: the success message (if any).
 
Maestro Topics
----

The following topics are used for message and notification exchanges:

* /mpt/daemon: the topic used to publish messages for all daemons.
* /mpt/notifications: the topic used to publish notification messages.
* /mpt/maestro: the topic where responses are published.
* /mpt/daemon/sender: the topic used to publish messages for all sender daemons.
* /mpt/daemon/receiver: the topic used to publish messages for all receiver daemons.
* /mpt/daemon/brokerd: the topic used to publish messages for all broker inspector daemons.


Maestro Data Server:
----

A simple HTTP server that provides access to the logs of the nodes. It must run on port 8000 
on the testing node.

Must provide the following content:

* A directory or link named `last`, containing the data from the last test.
* A directory or link named `lastSuccessful`, containing the data from the last successful test
* A directory or link namedf `lastFailed`, containing the data from the last failed test. 


**Sender Content:**

A sender node must provide: 
* A file named ```senderd-rate.csv.gz``` with the compressed CSV data for the sender.
* A file named ```test.properties``` with the testing properties

Sample content for the `test.properties`:

```
brokerUri=amqp://performance.testing.node.com:15000/test.performance.queue
durationType=time
duration=300
parallelCount=16
messageSize=25
variableSize=1
rate=3500
fcl=500
```


**Receiver Content:**

A receiver node must provide: 
* A file named ```receiverd-rate.csv.gz``` with the compressed CSV data for the sender.
* A file named ```test.properties``` with the testing properties

Sample content for the `test.properties`:

```
brokerUri=amqp://performance.testing.node.com:15000/test.performance.queue
durationType=time
duration=300
parallelCount=16
messageSize=25
variableSize=1
rate=3500
fcl=500
```