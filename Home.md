# Introduction

Kinesis Manager is a service designed to wrap the existing Amazon Kinesis service with something that is more user/developer friendly.

## High-Level vs. Low-Level
In particular, Kinesis Manager is to Kinesis what file systems are to disk drives.

In the early days of computing, IBM operating systems knew little or nothing about disk drives. In particular, it was common for the software application to be written for a specific type of disk drive, such as the IBM 3330. The application would be responsible for formatting the drive, often with custom sector sizes, often with different sectors sizes on different tracks and cylinders. When a new device came along, such as the IBM 3380, the application would need to be rewritten to handle the different device layout.

More modern operating systems, MTS, Multics, Unix, etc., came along and abstracted the disk into file systems. The operating system was responsible for the device details, and typically standardized on a standard sector size. From the application point of view, it could read and write an arbitrary number of bytes to a file, and did not really have to care about much else. Some operating systems added other features, such as MTS Line Files, Macintosh Resource Forks, Windows Resource Streams, etc.

Using Kinesis APIs directly is similar to accessing a disk drive directly, you need to worry about concepts such as 'shards' and for each shard, there are limits on how fast you can read/write each shard, as well as limits on the number and size of records you can read/write from each shard.

The basic idea is that Kineis Manager offers a simple way to ingest messages at high speed as a Kineis Producer, and a simple way to archive as a Kineis Consumer. The applications can write logical messages of any size, and the messages are archived to S3; as well, applications can setup listener streams for real-time message processing.

## Kinesis

### Constraints

* each message durable for up to 24 hours
* Producer Throughput: 1,000 message per second per shard
* Consumer Throughput: 4 messages per sedond per shard
* Maximum Message Size: 51,200 bytes
* bulk putRecordsRequest
  * 500 messages
  * 4.5 MB total

### Costs

* $0.015 per shard per hour
* $0.028 per 1,000,000 records

### Features
* can dynamically create and delete streams
* can dynamically add and subtract shards
* can get messages from any point in the buffer
  * based on shard-id/sequence-number

### Warts
* complex low level API
* using more than one shard adds significant complexity
* abysmal documentation

## Kinesis Manager

### Features

An attempt to 
* make Kinesis easier to use
* simplify developer/user interface
  * no limit on logical message size
  * ignore the details of shards
* more cost effective
  * pack more logical messages per Kinesis message
  * reduce/delay need for extra shards
* more performance effective
  * increase throughput of shorter logical messages
* archival to AWS S3
* ingestion from GNIP Power Stream and ...

### Limits

* unlimited logical message size
  * well, a lot bigger than 51200 bytes
* faster logical message rate
  * where application message size < 51200 bytes
  * slower where size > 51200 bytes

### Mechanics

* blocking: multiple logical messages packed into blocks
* segmentation: blocks segmented into physical messages
  * block-cluster: Kinesis putRecords bulk operation
* [pulse-queue](https://github.com/3tierlogic/kinesis-manager/wiki/Pulse-Queue): a method of processing data concurrently/asynchronously
  * uses [ConcurrentLinkedQueue](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ConcurrentLinkedQueue.html) and [Akka Futures](http://doc.akka.io/docs/akka/2.0.1/scala/futures.html)
  * pulse: time over which logical message or block-cluster is collected and flushed
  * Futures operate on separate threads and update the queue with completed results using non-blocking data structures: Compare And Swap (CAS)
* Java serialization
* Compression (under consideration)

### REST Endpoint
* curl http://localhost:<port>/ping
* pong
  * basic stay-alive
* curl --data “Hello World” http://localhost:<port>
  * basic POST request
* curl --data “Hello World” http://localhost:<port>?type=text
  * if type is not specified, default is “unknown”
* POST parameters: type, uuid, time, nano
  * no errors, if parameter is flawed/missing
  * reasonable default is used
  * warning result is returned

### GNIP
* Tightly coupled with Akka Actor System
* PowerTrack: Twitter et al
* Enterprise Data Collector: Instagram et al

### Miscellaneous
* REST API so that anything can stream
  * Useful for low volume messages because of archival
  * Event, Scraped, . . . whatever data you want to capture
* Remote Actors?

### Scalable for Cloud Applications
* Horizontally scalable
* Add more producers as necessary

### Archival to AWS S3
* raw data saved immediately
  * object names contain checkpoint information
    * eliminates dynamo loophole
  * segmented, blocked
  * potentially shard based
* post-processed to create logical message archive
  * raw data optionally removed

### Real Time API
* TBD

# Operation
## Service
* java -jar kinesis-manager.jar --producer
* java -jar kinesis-manager.jar --consumer
* java -jar kinesis-manager.jar --producer --consumer
* java -jar kinesis-manager.jar --producer --port=12345
* java -jar kinesis-manager.jar
  * prints out some basic information

## Configuration
* Environment Variables
* application.conf
* logback.xml

# Metrics
* Throughput
  * 10,000 logical records ingested in 50 ms
* Latency
  * 2.3 seconds for PutRecordsRequest, 20 records, 50K each
  * Likely less time than 20 PutRecordRequests
  * Certainly less time than 10,000 messages

# Development Environment

* Maven
  * 
* Java
  * 1.8
* Typesafe
  * Scala 2.11
  * Akka
* Eclipse Luna
  * Scala IDE 4.0
  * m2e connector for scala-maven-plugin

