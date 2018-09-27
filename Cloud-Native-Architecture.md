## Cloud Native Principles
Cloud Native is a style of application development that encourages easy adoption of best practices in the areas of continuous delivery and value-driven development.
* [Pivotal Cloud Native definition](https://pivotal.io/cloud-native) - [read more](https://dzone.com/articles/implementing-cloud-native-enterprise-applications)
* Use DevOps/DevSecOps 
* Use convention over configuration
* Follow [12-Factor](https://12factor.net/) Princiles (Heroku proj)
* Establish a contract between apps and underlying platform
* Cloud Native apps are phemeral, minimize/eliminate dependency on underlying platform
* Deployable as JAR file (exampl for java apps), Application is self contained
  * start as command/shell (e.g. java -jar) or 
  * register your applications as systemd or init.d on linux-based systems - so it can start when the server starts
  * Use cloud ecosystem (such as PaaS - PCF)
* Cloud Mindset for building application from start
* Use Spring Cloud Services (Spring Cloud Netflix:OSS) as Best Practice reuse Frameworks

|Service| Description|
|-----------------    |------------------|
|  **Config Server**  |    Central Configuration server   |
| **Eureka**  | Service Registration & Discovery for Client/Server |
| **Ribbon** | Client-side Load Balancer |
| **Hystrix** | Circuit Breaker |
|**_Turbine_** | Hystrix stream provides information on a single application, Turbine provides a way to aggregate this information across all installations of an application in a cluster (overall health of the system) |
| **zuul** | Intelligent Routing - Reverse Proxy |
| Feign | Declarative Webservice Client |
| Archaius | External Configuration |