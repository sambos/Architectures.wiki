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
* [Best-practices-for-building-a-microservice-architecture](https://www.vinaysahni.com/best-practices-for-building-a-microservice-architecture)
* [Data sharing between Micorservices](https://www.linkedin.com/pulse/code-better-ddd-bounded-context-microservices-balazs-hideghety
* Using CQRS/Event Sourcing 
### Examples
* Springboot microservice with H2 DB
* Springboot microservice with Mongo DB
* Springboot microservice with Cassandra DB
