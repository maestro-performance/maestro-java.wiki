# Data Files

## Sender

A sender peer must write the following report files:
* A file named ```sender.dat```, in the Maestro Binary Rate Format, with the rate recorded during the test.
* A file named ```test.properties``` with the testing properties.
* A file named ```system.properties``` with the system properties.

## Receiver

A receiver peer must write the following report files:

* A file named ```receiver.dat```, in the Maestro Binary Rate Format, with the rate recorded during the test.
* A file named ```test.properties``` with the testing properties.
* A file named ```system.properties``` with the system properties.
* A file named ```receiverd-latency.hdr``` with the latency distribution recorded during the test.

### Inspector and Agent

Other types of peers may provide files in any format suitable for the operation they perform. Ideally, they should provide conversion tools to make them accessible via the reports server.

# File Formats

## Maestro Binary Rate Format

The Maestro Binary Rate Format is used to store the rates recorded during the test. The format consists of the following fields: header and records.

| Header | Records |
|--------|---------|


### Header

The header contains metadata related to the file format and contents. It consists of the following fields: format name, format version, maestro version and role.

| Format Name | Format Version | Maestro Version | Role |
|-------------|----------------|-----------------|------|

* Format Name: a string with the text "maestro", used to identify the file format.
* Format Version: an integer containing the format version, used to identify the version of the data file. The current version is 1. 
* Maestro Version: an integer containing the Maestro version used to create the file. The number should be the version string stripped of non-numeric chars. For example, 1.5.0-SNAPSHOT becomes 150, 1.5.1 becomes 151, and so on.
* Role: the numeric peer role code as an integer as documented in the Maestro Orchestration Protocol.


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