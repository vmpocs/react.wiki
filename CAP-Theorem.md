The CAP theorem, also known as Brewer's theorem, is a fundamental principle in distributed systems and database design. It states that in a distributed computer system, you can only guarantee two out of the following three properties:

1. **Consistency**: Every read receives the most recent write or an error. In a consistent system, all nodes see the same data at the same time, regardless of where the data is accessed.

2. **Availability**: Every request receives a response, without guaranteeing that it contains the most recent write. An available system is always responsive to client requests, even if some nodes fail.

3. **Partition tolerance**: The system continues to operate despite arbitrary message loss or failure of part of the system. A partition-tolerant system can sustain network failures (partitions) that prevent nodes from communicating with each other.

In essence, the CAP theorem tells us that in the presence of a network partition (P), we have to make a trade-off between consistency (C) and availability (A). This means that when designing a distributed system or choosing a database, you need to decide which two of these properties are most important for your application.

Different distributed databases prioritize different aspects of the CAP theorem. For example:

- **CP databases** prioritize consistency and partition tolerance over availability. These databases ensure that data remains consistent across all nodes even in the face of network partitions. Examples include traditional relational databases like PostgreSQL and distributed systems like Apache HBase.

- **AP databases** prioritize availability and partition tolerance over strict consistency. These databases are designed to remain available even if some nodes fail or if there are network partitions. They may sacrifice strict consistency for improved availability and partition tolerance. Examples include NoSQL databases like Couchbase and Amazon DynamoDB.

- **CA databases** aim to provide both consistency and availability but cannot guarantee partition tolerance. These systems are typically deployed in environments where network partitions are rare or where the network is highly reliable. Achieving CA typically involves sacrificing partition tolerance, making the system vulnerable to network failures. Examples are traditional single-node databases like SQLite.

In practice, the choice of database depends on the specific requirements and constraints of your application, such as the need for high availability, strong consistency, scalability, and tolerance to network partitions.