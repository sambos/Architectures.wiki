## Docker Swarm or Kubernetes - Which one is best for you ?
Docker swarm has much more control and flexibility at the expense of complexity in building and maintaining the clusters yourself. Hence its best for small scale development. Bur for larger scale and production ready applications, Kubernetes is recommended. Besides kubernetes is very portable and can run containers with docker, rkt etc..

### Kubernetes

#### POD
* Can host grouping of containers, containers share same IPAddress and volumes and are bound to a Node
* multi container : One container can serve web traffic, vs other one can pull static content from another resource.
* Containers are aphemeral. Termination/crash results in loss of data
#### ReplicaSets
* Is a POD definition that specifies # of replicas for a POD
* Ensures a POD is running and creates N copies of a POD
* Replicated PODs are fungible - with no implied order or identity

#### Kubernetes Volume Subsystem
* Is a Directory with some data - accessible by all containers in a POD
* lifetime of a volume can be independent of a POD for storage persistence
* THESE VOLUMES CAN BE MOVED from POD to POD
* A ```Kubernetes Volume plugin``` extends the Kubernetes volume interface to support a block and/or file storage system.
  * Remote Storage
    * e.g AWS EBS, GCE Peristence Disk, Azure File Storage, NFS etc.
  * Epheneral Storage
    * Lifecycle of a POD - Empty dir - tmpfs
    * Expose Kubernetes API as a File system for -> Secret, ConfigMap, DownwardAPI
    * So an application can simply read Secret/ConfigMap as a file
  * Local Storage
  * Out of Tree
  * Other
    * Host Path
