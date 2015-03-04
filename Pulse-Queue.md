# Concept

A non-blocking queue is used to collect work that has been completed. Such data structures are thread-safe, and have very low overhead if there is contention by using hardware features such as [Compare And Swap](http://en.wikipedia.org/wiki/Compare-and-swap).

When dealing with a collection of futures, it can be tricky knowing when all the futures in the collection have completed their work. While there may be a good way of dealing with this, this author has not found something better. If you do know, i.e. reactive streams, please let us know.

The data-flow through Kinesis Manager is a steady flow of messages, and message-block-segments. These are all timestamped, so ordering is not important, and work can be performed on a first come, first serve basis.

A pulse, i.e. one second, is used to give messages a chance to accumulate into a block. Each pulse attempts to drain the queue. This results in a very elastic experience. When the rate is low, logical messages are guaranteed to be flushed to Kinesis on every pulse. When the rate is high, logical messages are blocked up, improving the efficiency of overall data-flow. 

Most real work is done by futures created by the actor, and not on the actor's receive thread. The assumption is that futures are very inexpensive, and tests indicate that with sufficient cores are available, throughput can be quite high.