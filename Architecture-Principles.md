## General Architecture Concepts

Common Architecture Styles/Patterns
* [top-5-architecture Patterns](https://techbeacon.com/top-5-software-architecture-patterns-how-make-right-choice)
* [Microservices on AWS Whitepaper](https://docs.aws.amazon.com/aws-technical-content/latest/microservices-on-aws/microservices-on-aws.pdf?icmpid=link_from_whitepapers_page)
* AWS reInvent 2016 : [From Monolithic to Microservices](https://www.youtube.com/watch?v=oRIYtOsAlzk)
* [refactor monolith into microservice stategies](https://www.nginx.com/blog/refactoring-a-monolith-into-microservices/)
* [Migrating to cloud native architectures](https://content.pivotal.io/ebooks/migrating-to-cloud-native-application-architectures)

## Cloud
* Cloud Migration Strategies
  * [6 R's for Cloud Migration](https://spr.com/6-rs-of-a-cloud-migration/)
  * [AWS 6-R cloud migration strategies](https://aws.amazon.com/cloud-migration/#application-migration-strategies) also [see](https://aws.amazon.com/cloud-migration/)
  * [Re-Host, Re-Platform, Re-enginner strategies](https://www.forbes.com/sites/forbestechcouncil/2018/03/23/the-best-cloud-migration-path-lift-and-shift-replatform-or-refactor/#6baf14444f51)
  * [Possible migration strategies](https://www.einfochips.com/blog/application-migration-strategies-rehost-vs-replatform-vs-refactor-when-to-use-which/)
* Deployment Strategies
  * [Deployment Strategies](https://thenewstack.io/deployment-strategies/)
  * [k8s deployment strategies with worked Examples](https://github.com/ContainerSolutions/k8s-deployment-strategies)


## Serverless
Mostly suited for batch and event-driven workloads. Something that need variable resources for a short (not continuous) period of time.
* [Awesome Serverless](https://github.com/anaibol/awesome-serverless) - List of awesome solutions and resources for serverless applications
* Serverless Framework
* AWS SAM (Serverless Application Modules)

## Design Principles
Principles that can be applied to building applications for 
* [SOLID](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design) Principle
* [12 Factor](https://12factor.net) & beyond [15 Factor](https://content.pivotal.io/blog/beyond-the-twelve-factor-app) (addition of telemetry, security and API-First)
* [Data Sharing between Microservices](https://www.linkedin.com/pulse/code-better-ddd-bounded-context-microservices-balazs-hideghety)

## Common Terms & Definitions
### Layer vs Tier
Tiers are the physical deployments of Layers. Tier is a unit of deployment, where as Layer is logical separation of responsibility
* Layers are simply a way of organizing your software components (presentation, sevice etc..)
* Tier is where your layers are deployed and run

### Arachitecure Pattern vs Architecture Style vs Design Pattern
* Architectural Style
   * Defines the components and connectors (the _What_ part) - Highest level abstraction
   * Not Domain Specific but applicable in a given development context
   * e.g Layered, Publish-subscribe, event-driven, Client-Server
* Architectural Pattern
   * Defines the implementation stratgies of those components and connectors (the _How_ part) 
   * A way to implement and archictural style
   * A Pattern is a general reusable solution to a recurring problem. They solve the problem related to an architectural style.
   * Are domain specific
   * n-tier, MVC
* Design Pattern
  * More localized in their scope then Architectural Patterns
  * A way to solve localized problem.
  * A good architecture always uses design patterns
  * Factory-method, abstract factory


### UML
[Aggregation vs Composition](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-aggregation-vs-composition/)

### TOGAF vs Zacman


### Design Patterns Review
[Simple Factory vs Factory method vs Abstract Factory](https://vivekcek.wordpress.com/2013/03/17/simple-factory-vs-factory-method-vs-abstract-factory-by-example/)


### Other 
* Design Software with High Cohesion and Low Coupling
  * Design module to do what it supposed to do 'fully' - rather than doing a lot other things as well.
  * Low Coupling will ensure less dependency on individual modules, each module can be managed independent or with mininmum changes in some situations.
