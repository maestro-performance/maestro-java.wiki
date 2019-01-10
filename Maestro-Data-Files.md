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