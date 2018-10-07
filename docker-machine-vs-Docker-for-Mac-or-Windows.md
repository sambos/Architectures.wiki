## Resources to get Started

> [Good tutorials, Play with Docker - self paced](https://training.play-with-docker.com/)   
> [DockerCon 2017](https://youtu.be/M7ZBF-JJWVU) - containers vs vm - how to choose    
> [Docker Networking - bridge/overlay/McVlan](https://www.youtube.com/watch?v=2vcLgcH_hDI)    
> [Docker Advanced Networking concepts](https://www.youtube.com/watch?v=Xxhhdo2e-DA)

### Examples 
* [postgres setup in docker](https://www.youtube.com/watch?v=A-ab9YrvriA)


## Brief on Docker Terminology

`Advantage of Docker:` Ability to run docker images on any OS   
`Docker Image:` Lightweight, stand-alone executable package that includes everything needed to run a software. 

Containers can run on bare-metal hardware (all containers share the same kernel) vs within a virutal machine (provides an vm isolation). Containers running on bare metail has better performance than on vm. 
When choosing, factors to look into are :
* Performance
* Scalability
* Cost reduction
* Security and 
* Leveraging existing skillset.

>[`windows server containers` vs `Hyper-V` containers](https://docs.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/hyperv-container) 

### _Kernel differences between Linux, Windows and Mac:_   
**On Linux:** Docker directly leverages kernel of the host system. Also File system mounts are native.   
**On Windows & Mac:** Docker starts a virtual machine with a small Linux installed and runs Docker Containers in it. File sytem mounts are NOT native and need a helper system (docker provides as well).

**Docker Machine** (also called _Docker Tool Box_) is a set of tools that let you manage and install Docker Hosts (Hosts with Docker Engine running on them) using CLI commands. Prior to Docker v1.12, docker machine was the only way to run Docker on Windows or Mac.

Typically, you install Docker Machine on your local system. 
* Docker Machine has its own command line client _docker-machine_ and 
* Docker Engine has a client called _docker_

> `You use docker-machine to install Docker Engine on local or remote virtual hosts. Once installed you use docker commands to run images on them.`


* docker-machine is essentially as set of CLI tool that start a boot2docker virtual machine inside a provided hypervisor (e.g. VirtualBox, Parallels, VMWare etc). 
* File system mounts are either provided via the hypervisor itself or with external tool like NFS (hypervisor is usually slow).
          

### _The New Way_ 
(Docker for Mac, Docker for Windows - launched as public beta during DockerCon 2016)

Starting with Docker v1.12, the Docker for Mac and Docker for Windows are available as native apps (for Mac and Windows) which does not require you to install separate Hypervisor (VirtualBox).

The docker for Mac has its own hypervisor called _"hyperkit"_  and a shared file system called _"osxfs"_. It is deeply integrated with OSX native virtualization, networking and filesystem.
It still starts a virtual machine (under the hood) and hence provides a much easier installation and Linux experience.


#### boot2docker
since we can't run Docker natively on Windows or a Mac, we install a bare-bones Linux VM that can run Docker, and then we communicate with it using a Docker client running on our host (i.e., the terminal on our main OS).
The main difference is that our "docker" process is running inside a VM, rather than as a native service.

#### Hypervisor
VirutalBox is a type-2 hypervisor. 
There are two types of hypervisors: Type 1 and Type 2. 
* Type 1 hypervisors run directly on the system hardware. They are often referred to as a "native" or "bare metal" or "embedded" hypervisors in vendor literature. 
* Type 2 hypervisors run on a host operating system. examples: Hyper-V, ESX/ESXi, Xen, XenServer, KVM and OpenVZ

#### Docker Engine
Consists of Docker Daemon (server), REST API for interacting with daemon and docker-CLI that talks to daemon through Restful api. Typically docker refers to Docker Engine. [read more](https://docs.docker.com/machine/overview)

#### Docker Hub
A store for hosting public docker images that anyone can create and share.

#### Docker Store
Not freely accessible but is maintained and managed by validated providers.

#### Docker Compose
[Docker Compose](https://docs.docker.com/compose/overview/) is a tool for defining & running multi-container Docker applications. You use a YAML file to configure your application’s services and use the following command:
```
docker-compose up 
# This will create and start all the services from your configuration
```


#### Docker Swarm
[Docker Swarm Mode](https://docs.docker.com/get-started/part4/)