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