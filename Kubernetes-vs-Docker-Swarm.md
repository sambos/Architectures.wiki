## Docker Swarm or Kubernetes - Which one is best for you ?
Docker swarm has much more control and flexibility at the expense of complexity in building and maintaining the clusters yourself. Hence its best for small scale development. Bur for larger scale and production ready applications, Kubernetes is recommended. Besides kubernetes is very portable and can run containers with docker, rkt etc..

### Kubernetes

#### POD
* Can host multiple containers, containers share same IPAddress and volumes and are bound to a Node
* multi container : One container can serve web traffic, vs other one can pull static content from another resource.
#### ReplicaSets
* Is a POD definition that specifies # of replicas for a POD
* Ensures a POD is running and creates N copies of a POD
* Replicated PODs are fungible - no implied order or identity

