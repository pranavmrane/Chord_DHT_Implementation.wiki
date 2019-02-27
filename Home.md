Welcome to the Chord_DHT_Implementation wiki!
# Introduction about the topic
Distributed Hash Tables are a form of a distributed database that can store and retrieve information associated with a key in a network of peer nodes that can join and leave the network at any time. The nodes coordinate among themselves to balance and store data in the network without any central coordinating party. Distributed Hash Tables are both fault tolerant and resilient when key/value pairs are replicated. [Source](https://medium.com/@michael.dufel_10220/distributed-hash-tables-and-why-they-are-better-than-blockchain-for-exchanging-health-records-d469534cc2a5)

Chord DHT is a way to efficiently locate the node that stores the desired data item. More details about Chord can be found [Source1](https://pdos.csail.mit.edu/papers/ton:chord/paper-ton.pdf) and [Source2](https://medium.com/greedygame-engineering/chord-building-a-dht-distributed-hash-table-in-golang-67c3ce17417b)

# Implementation
Data storage is simulated using saving integer values. Values once added cannot be removed.

Features of Project include:

* Add Nodes Through Anchor Node
* Addition of Nodes is Randomized to ensure fairness
* Update relevant finger tables when new nodes is Added/Removed
* Save Data at Node added through Client Node
* Load Balancing(Move Data) when new node is Added/Removed
* Get Node Location where data is stored/ Return Null id data not found

