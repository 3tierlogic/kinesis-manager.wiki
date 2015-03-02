# Introduction

Kinesis Manager is a service designed to wrap the existing Amazon Kinesis service with something that is more user/developer friendly.

## High-Level vs. Low-Level
In particular, Kinesis Manager is to Kinesis what file systems are to disk drives.

In the early days of computing, IBM operating systems knew little or nothing about disk drives. In particular, it was common for the software application to be written for a specific type of disk drive, such as IBM 3330. The application would be responsible for formatting the drive, often with custom sector sizes, often with different sectors sizes on different tracks and cylinders. When a new device came along, such as the IBM 3380, the application would need to be rewritten to handle the different device layout.

Using Kinesis APIs directly is similar to accessing a disk drive directly, you need to worry about concepts such as 'shards' and for each shard, there are limits on how fast you can read/write each shard, as well as limits on the number and size of records you can read/write from each shard.

