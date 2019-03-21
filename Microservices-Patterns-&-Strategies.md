### Pre-Requisites for Micro-services
Following are essential principles to evaluate if your applications can embrace micro-services based architectures, these are also outlined in [MartinFowler's work on microservices pre-requisites](https://martinfowler.com/bliki/MicroservicePrerequisites.html)
* Rapid Provisioning - how quickly you can provision
* Basic Monitoring - how quickly you can monitor & detect problems
* Rapid Deployment - embracing DevOps culture

### Patterns
* [Microservices Patterns](https://microservices.io/patterns/microservices.html)
* [Design Patterns for Microservices](https://dzone.com/articles/design-patterns-for-microservices)
* [Saga Pattern - for Transactional services](https://microservices.io/patterns/data/saga.html)
* [Mo -> Mi - role of Edge Gateway or API Gateway](https://blog.getambassador.io/using-api-gateways-to-facilitate-your-transition-from-monolith-to-microservices-5e630da24717)
### Service Mesh
* [Service Mesh Pattern using SideCar](https://medium.com/microservices-in-practice/service-mesh-for-microservices-2953109a3c9a)
  * [Isolating application-networking functions from appliction code using Service Mesh (Istio & Envoy)](https://thenewstack.io/microservicing-with-envoy-istio-and-kubernetes/)
* [Introduction to modern n/w load balancing/proxiying](https://blog.envoyproxy.io/introduction-to-modern-network-load-balancing-and-proxying-a57f6ff80236)
* [Simplifying micro-services with Istio](https://medium.com/google-cloud/simplifying-microservices-with-istio-in-google-kubernetes-engine-part-i-849555f922b8)

### Best Practices
Strategies for breaking monoliths into microservices
* [Good Presentation on concepts](https://www.slideshare.net/arafkarsh/microservices-architecture-workshop-part-14)
* [Best-practices-for-building-a-microservice-architecture](https://www.vinaysahni.com/best-practices-for-building-a-microservice-architecture)
* [Data sharing between Micorservices](https://www.linkedin.com/pulse/code-better-ddd-bounded-context-microservices-balazs-hideghety
* Using CQRS/Event Sourcing 

### Choosing Bounded Context
Identify Domains and sub Domains as bounded context
Model aggregates for each bounded context

### Design Principles for Aggregates
[Good article on Refactoring from Anemic Models to DDD Entities](http://pragmatists.pl/blog/2017/04/refactoring-from-anemic-model-to-ddd/)
* Identify aggregates for each bounded context
* Each aggregate will have one or more entities and value objects. The Aggregate root entity names the aggregate concept as a whole and has a global unique identity, its unique across all other aggregates.
Inside an aggregate as a whole, consider it as a transaction boundry. An aggregate is a transactional consistency boundary. Inside an aggregate, everything must be consistent and upto-date at the end of transaction. No two aggregates will participate in a single transaction, each aggreage will be bound to its own transaction context and consistent within its own single transaction boundry.

* Identify root entity from the entities as aggregate root.

### Rules of effective aggregate design
* Protect Business invariants inside aggregate boundary
* Design small aggregates
  * start from smaller aggregates to avoid possible overlapping transactional boundaries with large aggregates spanning multiple entities. Multiple users may modify different parts of large aggregate and cause consistency violations (one tx will fail while not the other)
  * large aggregates could potentially create large footprints in memory causing GC problems.
* Reference other aggregates by identity only
* Update Other aggregates using eventual consistency




### Examples
* [Worked Examples](https://github.com/sambos/micro-services)

