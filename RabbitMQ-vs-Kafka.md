# RabbitMQ vs Kafka

| RabbitMQ  |  Kafka 
|---|---
| Message Broker, supports complex routing scenarios & federated queues  |  Uses a dumb message broker and smart consumers
| Based on AMQP , Prefers consistency over performance| Based on low-latency commit log storage
|Queue: Msg is consumed by ONE consumer from Pool of Consumers, can be scaled - not multi-subscribe <br/>  PubSub: Msg is consumed by all consumers, limited scaling  <br/> No Ordering Guarantees - msgs may not be in order when consumed <br/> |Topic based - Can scale processing and is multi-subscriber. Provides Strong ordering Guarantee. <br/>Uses pool of Consumers -- Consumer Group <br/> Provides Parallelism by partitioning the Topic - Each consumer in consumer group then can be a consumer for each partition.<br/>Data is written to disk, replicated for fault tolerance. <br/>Can be used as stateful Storage. <br/>
|No Streaming | [Kafka Streaming API](https://kafka.apache.org/documentation/streams/) <br/>Provides Exactly-Once semantics. <br/> Runs as a java dependency within an application not on the kafka broker.<br/>Fully scalable with your application (scale with your app instances)
| | Calculating [Kafka Partition Req](https://www.linkedin.com/pulse/kafka-optimization-how-many-partitions-needed-maria-hatfield-phd) <br/>Partitions = Desired Throughput / Partition Speed <br/> Desired throughput = 5 TB per day. That figure comes out to about 58 MB/s. Using the estimate of 10 MB/s per partition, this example implementation would require 6 partitions.
