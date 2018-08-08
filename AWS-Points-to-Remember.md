# AWS Points to remember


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

[[https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/images/security-diagram.png]]