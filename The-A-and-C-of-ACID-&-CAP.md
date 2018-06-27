## The A and C of ACID & CAP

_The A & C of CAP is not the same as that of ACID, they are different concepts._  CAP Theorem is very simplistic in its statement and does not cover all the causes or solutions to consistency or availability. 

`CAP:` In any distributed system there is a fundamental trade-off between consistency, availability, and partition tolerance. A Partition tolerant system (prone for network failures) can either guarantee availability or consistency but not both. 
In other words, in the presence of partitions (i.e. network failures), a system cannot be both consistent and available, and must choose one of the two.
This link shows a good example - [Understanding CAP Theorem](https://dzone.com/articles/understanding-the-cap-theorem)

_Lower availability or lower consistency may be good enough for one set of applications but not for others._ On the other hand designing for Ideal C and Ideal A is not (or rather may not be) practical due to its cost-benefit.

CAP theorem a very narrow spectrum of fault (network fault) which do occur, but is not the only possible fault. System should be designed in consideration of wide other possibilities that can bring the nodes or partial system (partition) down.

### Linearizability

### Serializablility