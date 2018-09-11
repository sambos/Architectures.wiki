# AWS Points to remember

#### High Availability & Reliability example architectures on AWS - 2(9)'s - 4(9)'s - GOOD READ
* [HA Architectures](https://medium.com/becloudy/architecting-for-reliability-part-3-high-availability-architectures-8dfd0f87d25e)
* [DynamoDB vs Cassandra vs MongoDB](https://blog.panoply.io/dynamodb-vs-mongodb)

## Regions & AZs

* Each Amazon EC2 region is designed to be completely isolated from the other Amazon EC2 regions. 
* Regions are isolated from each other, and AWS don't replicate resources across regions automatically.
* When you launch an instance, you must select an AMI that's in the same region. If the AMI is in another region, you can copy the AMI to the region you're using.

[[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/images/aws_regions.png]]

## EKS vs ECS
[EKS vs ECS on AWS](https://cloudonaut.io/eks-vs-ecs-orchestrating-containers-on-aws/)

There are different solutions available (check on kubernetes.io for more details)
* Local-machine Solution
  * Minikube (single-node kubernetes cluster for dev/test)
* Hosted Solutions
  * EKS - Elastic Container Service for Kubernetes on AWS (AWS managed)
  * PKS - Pivotal Container Service for Kubernetes (on premise and public clouds)
* Turnkey Cloud Solutions
  * create your own K8s cluster on cloud IaaS providers.

## ELB - Elastic Load Balancers
[Diff between ALB, CLB and NLB](https://www.sumologic.com/aws/elb/aws-elastic-load-balancers-classic-vs-application/)


## Encryption at Rest (and in transit)
Supported by Default:
* Glacier
* Storage Gateway

Supported (must enable)
* `RDS for all database engines`
  * When enabled data stored at rest in the underlying storage is encrypted
  * Also its automated backups, read replicas, and snapshots are encrypted transparently
  * To add encryption to a previously unencrypted DB instance or DB cluster
     * Create DB snapshot, Create copy of this snapshot by specifying KMS encryption key. Then restore an encrypted DB instance or DB cluster from newly encrypted snapshot. 
* `Dynamo DB (must be enabled at table creation time)`
* `S3` 
  * Use SSE-S3, SSE-C, SSE-KMS, Client side encryption
    * SSE-S3 - AWS maintains the keys
    * SSE-C - Customer maintains the keys
    * SSE-KMS - uses AWS KMS to manage keys, more control over permissions and audit.
  * Complete control using Client side encryption library
  * You can protect data in transit by using SSL or by using client-side encryption
* `EFS`
  * Must be enabled when creating a new file system
  * Encryption and decryption happens transparently
  * Encryption of data at rest and of data in transit can be configured together or separately 
* `EBS volumes` (supported by all EBS volumes)
  * Encryption/Decryption is transparent
  * Once encrypted EBS volume is created and attached to **supported on certain EC2 instance types**, following is encrypted:
    * All Data at rest
    * All data in-transit
    * All volumes created from that snapshot
    * All snapshots created from that volume 
  * To encrypt an unencrypted volume or snapshot -> create a copy by providing a key and then restore from encrypted copy.
    * When you copy an unencrypted snapshot that you own, you can encrypt it during the copy process. 
    * When you copy an encrypted snapshot that you own, you can reencrypt it with a different key during the copy process.
## EFS Mount Target

[[https://i.pinimg.com/originals/d8/5b/fe/d85bfe3608c78ddcd7fdd702bfe917c0.jpg]]

## Security Groups and ACL 
[VPC Security Groups](https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_SecurityGroups.html)
* Upto 500 SG per VPC (per Region)
* 50 inbound and 50 outbound rules per SG
* #Rules * #SG per interface <= 250
* Limit of 200 ACLs per VPC
* Limit of 20 rules per ACL
* Upto 5 SG per EC2 instance
* (#VPCs in the region) x (#security groups per VPC) = < 10000.

[[https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/images/security-diagram.png]]

## VPC Basics
* [Ref architecture for Wordpress deploy](https://aws.amazon.com/blogs/architecture/wordpress-best-practices-on-aws)
* [Wordpress best practices](https://d1.awsstatic.com/whitepapers/wordpress-best-practices-on-aws.pdf)

[[https://d2908q01vomqb2.cloudfront.net/fc074d501302eb2b93e2554793fcaf50b3bf7291/2018/03/23/wordpress-on-aws.png]]

* Allowed block size in VPC is between a /16 netmask (65,536 IP addresses) and /28 netmask (16 IP addresses)
* Limit of 5 VPC per region (hence a limit of 5 Internet Gateway, one per VPC)
* The multiple of the number of VPCs in the region and the number of security groups per VPC cannot exceed 10000.
  * (#VPCs in the region) x (#security groups per VPC) = < 10000.
* Limit of 200 Subnets per VPC
* Limit of 200 ACLs per VPC (ACL can be associated to more than one subnet)
* Limit of 200 route Tables per VPC
* Limit of 5 IPv4 CIDR Blocks per VPC
* Limit of 1 IPv6 CIDR Block per VPC

* One Virtual Private Gateway can be attached per VPC (Max 5 per Region)

## VPC-VPC Peering


#### Key Points:
* Prefer NAT Gateway to NAT Instance for all IPv4 traffic
[[https://image.slidesharecdn.com/net303-161215140736/95/aws-reinvent-2016-nextgen-networking-new-capabilities-for-amazons-virtual-private-cloud-net303-20-638.jpg]]
* for IPv6 use egress-only gateway instead of NAT Gateway
* Once EFS Mount target in each AZ
* 

## ELB Sticky Sessions

## EBS Volume Types
[Volume Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSVolumeTypes.html)

* SSD-backed volumes optimized for frequent read/write operations (small I/O) - Perf Attribute = IOPS
  * General Purpose SSD (upto 10,000 IOPS) - boot volume, general purpose
  * Provisioned IOPs SSD (> 10,000 IOPS) - for Large Database workloads
    * Max Ratio (Pro IOPS/Volume-Size) = 50:1 `(100 GiB volume ==> upto 50*100 IOPS)`
* HDD-backed volumes optimized for large streaming workloads - Perf attribute = MiB/s
  * Throughput optimized HDD - For Big data workloads, streaming etc

## AWS Aurora
* It is fault-tolerant and self-healing, replicates six copies of your data across three Availability Zones.
* Designed for greater than 99.99% availability.
* Continuously backs up your data in Amazon S3. 
* Amazon Aurora is designed to automatically detect database crashes and restart without the need for crash recovery or to 
rebuild the database cache.
* Failover typically takes less than 30 seconds.
* You can create up to 15 lowlatency read replicas across three Availability Zones

## AWS Storage Gateway
AWS Storage Gateway is basically an on-premises software appliance that exposes AWS cloud storage to your local environment. You basically deploy the appliance, connect it to the AWS Storage Gateway backend service and create a File Share (S3 or Glacier backed) or Volume (EBS Snapshot backed):
[Also See How SG Works](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/file-gateway-concepts-diagram.png)
[[https://docs.aws.amazon.com/storagegateway/latest/userguide/images/file-gateway-concepts-diagram.png]]
### File Gateway
[[ https://image.slidesharecdn.com/3-170425003051/95/deep-dive-on-the-aws-storage-gateway-april-2017-aws-online-tech-talks-7-638.jpg]]
### Volume Gateway (stored and Cached)
[[https://image.slidesharecdn.com/3-170425003051/95/deep-dive-on-the-aws-storage-gateway-april-2017-aws-online-tech-talks-11-638.jpg]]

[[ https://image.slidesharecdn.com/3-170425003051/95/deep-dive-on-the-aws-storage-gateway-april-2017-aws-online-tech-talks-12-638.jpg]]
### Tape Gateway
[[https://image.slidesharecdn.com/3-170425003051/95/deep-dive-on-the-aws-storage-gateway-april-2017-aws-online-tech-talks-14-638.jpg ]]


# Other AWS Workload Configurations
### Connecting On-Premises to AWS for AWS Glue ETL workloads
[[https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2018/08/13/GlueOnPrem1.png]]

