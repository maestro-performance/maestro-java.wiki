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

### Records

The records section of the file consists of one or more records. A single record consists of the following fields:  metadata, count and timestamp.


| Metadata | Count | Timestamp |
|----------|-------|-----------|

* Metadata: record metadata. Currently reserved for the future. It should be 0 by default for the current version. It it an integer.
* Count: a long integer containing the number of messages exchanged within 1 second.
* Timestamp: a long integer containing the time of collection, with microseconds precision.

## Test Properties File

Contain the test properties as setup by a client.

Sample content for the `test.properties`:

```
#maestro-plotter
#Tue Jan 15 12:31:52 UTC 2019
fcl=0
parallelCount=1
apiName=JMS
duration=1000000
limitDestinations=1
durationType=count
rate=0
variableSize=false
apiVersion=1.1
brokerUri=tcp\://sut\:61616/test.performance.queue?protocol\=OPENWIRE&durable\=true&limitDestinations\=1
messageSize=100
protocol=OPENWIRE
```

## System Properties File

Contain the system properties of the peer running the test. Sample:

```
#maestro-plotter
#Tue Jan 15 12:31:52 UTC 2019
workerJvmVersion=25.191-b12
workerOperatingSystemName=Linux
workerOperatingSystemCpuCount=1
workerOperatingSystemVersion=3.10.0-957.el7.x86_64
workerOperatingSystemMemory=4026138624
workerJvmName=OpenJDK 64-Bit Server VM
workerOperatingSystemArch=amd64
workerJvmJavaHome=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.191.b12-1.el7_6.x86_64/jre
workerJvmJavaVersion=1.8.0_191
```

## HDR Latency File

