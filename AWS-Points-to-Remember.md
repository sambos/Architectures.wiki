#### AWS Points to remember


### Encryption at Rest (and in transit)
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
* `EBS volumes`

### EFS Mount Target

[[https://i.pinimg.com/originals/d8/5b/fe/d85bfe3608c78ddcd7fdd702bfe917c0.jpg]]