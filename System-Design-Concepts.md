## Scalability and Reliability 

### Scalability

* Capability of a system, process or a network to grow and manage increased demand.
* Systems that can evolve to support growing amount of work is considered scalable.

Still system speeds decreases with scale

* Slower Network because of distance between machines.
* tasks may be atomic in nature.
* flaw in system design

#### Vertical vs Horizontal Scalability

* Vertical scalability has a hard limit. After that its *super expensive* or *not possible*.
* Vertical scalability is simpler. No application change or an abstraction layer.
* OS Design or application itself may limit vertical scaling. MySQL will have lock contention (especially if using old MYSQL Storage engine - MyISAM).
* I/O capacity can be added by adding more hard drive in RAID(Redundant Array of Independent disks). RAID 10 has both redundancy and throughput. App treats it as single disk.
* SSDs have faster random reads and writes. However MySQL tries mostly for sequential I/O. Databases like Cassandra always use Sequential I/O for writes and most reads. Hence SSDs are not of much here as sequential writes and reads are not much faster.

* Horizontal scalbility is harder to achieve. Either built from scratch or added later(requires lot of development efforts).
* No Hard Limit
* Cost efficient .. just add more servers when needed.
* Lot of development and design effort needed .. hence we should target by sequence and only till needed.<br/>
Web servers-> Cache -> DBs -> Other persistence stores.

#### Global Scalability

##### GeoDNS

##### Edge Cache

## Availability and Efficiency 



## Serviceability and Manageability 
## Load balancing 
## Caching, Invalidation and Eviction 
## CDN 
## Data Partitioning, Criteria and Challenges 
## Indexes 
## Proxy 
## Proxy Server Types 
## Redundancy and Replication
## CAP Theorem 
## Consistent Hashing
## Long Polling vs WebSockets vs Server Sent Events

