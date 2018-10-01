## Docker Swarm or Kubernetes - Which one is best for you ?
Docker swarm has much more control and flexibility at the expense of complexity in building and maintaining the clusters yourself. Hence its best for small scale development. Bur for larger scale and production ready applications, Kubernetes is recommended. Besides kubernetes is very portable and can run containers with docker, rkt etc..

[[https://cdn.mirantis.com/wp-content/uploads/2016/02/Kubernetes.png]]

## Helm
Use [Helm](https://github.com/helm/helm) `package manager` for kubernetes - simplifies deployment and management of kubernetes apps

>If you are new to helm, [Create your first helm chart](https://docs.bitnami.com/kubernetes/how-to/create-your-first-helm-chart/)

>Developing infrastructure code with Helm is much more structured and easy than with AWS CloudFormation.

### Kubernetes dashboard
https://github.com/kubernetes/dashboard

```sh
To deploy Dashboard, execute following command:
$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml

To access Dashboard from your local workstation you must create a secure channel to your Kubernetes cluster:
$ kubectl proxy

Now access Dashboard at:
http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/.


```
## Kubernetes Concepts for building Stateful Apps
* [Little old but nice detailed explanation of kubernetes concepts](https://medium.freecodecamp.org/learn-kubernetes-in-under-3-hours-a-detailed-guide-to-orchestrating-containers-114ff420e882)
### POD
* Can host grouping of containers, containers share same IPAddress and volumes and are bound to a Node
* multi container : One container can serve web traffic, vs other one can pull static content from another resource.
* Containers are aphemeral. Termination/crash results in loss of data

### Services
* Entry point to the pods what provide the same functional service - does heavy lifting, of discovering services and load balancing between them 
* object abstraction that sits in front of a set of Pods and provides a static virtual IP (VIP) address and DNS name. 
* Main purpose --> provide stable networking for groups of Pods.
* Can also be used to provision cloud-native load balancers (provide load balancing of requests coming in to the cluster from external sources)
*  Services allow your applications to receive traffic. Services can be exposed in different ways by specifying a _type_ in the _ServiceSpec_
   * _ClusterIP_ (default)  - Exposes the service on an internel cluster IP - only accessible from within cluster
   * _NodePort_ - Makes a Service accessible from outside the cluster using <NodeIP>:<NodePort>
   * _LoadBalancer_ - Creates an external load balancer and assigns a fixed, external IP to the Service.
   * _ExternalName_ - Exposes using a name specified by _externalName_ in the spec - requires v1.7 or higher of kube-dns.

 [[https://cdn-images-1.medium.com/max/1600/1*nFNYyevWnLxgpfGSq5X_pg.png]]
### ReplicaSets
* Is a POD definition that specifies # of replicas for a POD
* Ensures a POD is running and creates N copies of a POD
* Replicated PODs are fungible - with no implied order or identity

### Deployments
* Higher level abstraction is a “controller” that wraps around a set of Pods and adds things such as scalability, rolling updates, and simple rollbacks.
  * (comparable to _docker service_ in swarm that wraps around a container and adds things such as scalability and rolling updates)
* specifies # of pod replica to deploy and their spec - [see here for details](https://docs.docker.com/docker-cloud/migration/kube-primer/#deployments)
[[https://docs.docker.com/docker-cloud/migration/images/kube-manifest.png]]

### Kubernetes Volume Subsystem
* Is a Directory with some data - accessible by all containers in a POD
* lifetime of a volume can be independent of a POD for storage persistence
* THESE VOLUMES CAN BE MOVED from POD to POD
* A ```Kubernetes Volume plugin``` extends the Kubernetes volume interface to support a block and/or file storage system. Volume Plugins:
  * Remote Storage
    * e.g AWS EBS, GCE Peristence Disk, Azure File Storage, NFS etc.
  * Epheneral Storage
    * Lifecycle of a POD - Empty dir - tmpfs
    * Expose Kubernetes API as a File system for -> Secret, ConfigMap, DownwardAPI
    * So an application can simply read/write Secret/ConfigMap as a file
  * Local Storage 
    * Allows to build your own storage system and maps the pod to local storage on node (node affinity)
    * Reduced availability since its tied to a Node
    * You may try some sort of replication at Application layer to increase availability
  * Out of Tree
    * Volume plugins are not in kubernetes code base, hence out of tree and dev is independent.
  * Other
    * Host Path -> please expose directory on a Node m/c into a Container - designed for testing only not prod - since it tightly couples containers to a particular node fs.

`Kubernetes allows you to reference a volume directly but this is not a recommended practice. Instead using Persistence Volume (PV) and Persistence Volume Claims (PVC) should be used for abstraction.`

### Persistence Volume
* PV is an object that does not have a namespace
* Only supposed to be accessible by `cluster administrators`
* PV objects can be backed by any volume provider (AWS, GCE etc) 

### Persistence Volume Claim
When needing storage for a container, You create a `request for storage` which is basically a PVC object - by specifying the storage size in yaml config.
* Kubernetes automatically makes a particular PVs available to you and binds a PV to PVC.
* Once bound, that PV cannot be used for any other claim - basically yours.

### Dynamic Provisioning & Storage Classes
Prevents Cluster administrators to manually provision PV - manually provisioning is a pain
* Storage Classes - is a new API object (_kind: StorageClass_)
* Cluster/Storage admins "enable" dynamic provisioning by creating Storage Class
* Allows to create storage On-Demand - automatically provisions volume in the backend
* Users consume the same way by creating a PVC - but they can also specify storage class name 


### Kubernetes vs Docker Swarm vs Mesos
[Comparison](https://thenewstack.io/containers-container-orchestration/)


[[https://cdn-images-1.medium.com/max/1600/1*omxbZosFjTQZHC9jUelUjw.png]]
