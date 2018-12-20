[[https://www.logolynx.com/images/logolynx/b5/b514b447981de9dfb76d29baffd7ec28.png]]
## Getting Started with Kuberbetes Cluster
Following are possible options for standing up Kubernetes Cluster to play around. More solutions can be found at https://kubernetes.io/docs/setup/

### Options
* Local m/c
  * minikube - creates a single node cluster on local machine
  * Docker for desktop - includes kubernetes option
* Play with Kubernetes (PWK)
  * http://play-with-k8s.com
  * gives you 4-hour cluster to play around
* GKE - Google Cloud
* EKS - AWS Cloud
* AKS - Azure Cloud
  * TBD
* Kops 
  * Spin your own cluster on AWS and GCP.
  * You own the control plane
* Kubeadm
  * for On-premise setup

### Googe Kubernetes Engine (GKE)
By Far the simplest and quickest way of standing up Kubernetes cluster
* Create a free account on GCE (it will give you $300 credit to use for year)
* Install gcloud SDK/CLI 
* login and create your own `Kubernetes Engine` then connect remotely with it's provided command (similar to below)
```
 gcloud container clusters get-credentials standard-cluster-1 --zone us-central1-a --project composite-baton-96704

```

### AWS - Elastic Container Service for Kubernetes (EKS)
Real Easy setup, two options
#### Option 1 - Setup using AWS EKS Cluster through AWS Console
  * Follow [EKS getting started guide](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html)
  * Hint: create a new use and grant all necessary permissions before proceeding

Recommended Pre-req:
Install aws, aws-cli, kubectl , aws-iam-authenticator CLI tools
Do 'aws configure' to provide your access-key and secret-key. This step will also let aws-iam-authenticator to pickup the config changes

useful commands
```
# get caller identity
aws sts get-caller-identity
# show cluster status
aws eks describe-cluster --name sam-k8s-cluster --query cluster.status --region us-east-1
#update cluster name in kube config .kube/config
aws eks update-kubeconfig --name sam-k8s-cluster
```

#### Option2 - Setup using kops on AWS
  * Follow the guide https://ramhiser.com/post/2018-05-20-setting-up-a-kubernetes-cluster-on-aws-in-5-minutes/
  * Note: if your cluster name ends with *.k8s.local then it’s a gossip based cluster, kubernetes recognizes it and does not require you to create a DNS entry

Recommended (if you get id_rsa.pub ssh key error) :
* generate ssh key
  `ssh-keygen -t rsa`
* kops create secret --name ${KOPS_CLUSTER_NAME} sshpublickey admin  -I ~/.ssh/id_rsa.pub

### AKS - Azure Kubernetes Service
TBD
