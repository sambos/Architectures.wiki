## Cloud Native Principles
* Follow [12-Factor](https://12factor.net/) Princiles (Heroku proj)
* Establish a contract between apps and underlying platform
* Cloud Native apps are phemeral, minimize/eliminate dependency on underlying platform
* Deployable as JAR file (exampl for java apps), Application is self contained
  * start as command/shell (e.g. java -jar) or 
  * register your applications as systemd or init.d on linux-based systems - so it can start when the server starts
  * Use cloud ecosystem (such as PaaS - PCF)
* Cloud Mindset for building application from start
* 