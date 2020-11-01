### Eventual consistency
* Each repository is saved in one node and replicated to two other nodes in the same sharding.  
* Eventual consistency of the secondary replicas. (Not a strong consistency solution)
* Automatic failover from the primary to the secondary
* Reporting of possible data loss if the replication queue is non empty.
* Marking the newly promoted primary read only if possible data loss is detected.
* Distributed read can route the read request to an up to date node that has completed last replication and no scheduled replication.   The primary node is always a fallback option.  

### Strong Consistency
* In order to achieve strong consistency, the proxy node can issue write to multiple git nodes.  After the proxy node receives all success from the git nodes, it will then issue the commit to all git nodes.  
* The second replication cluster established in the different geo region, it may only support read. All writes will be redirected to the primary cluster. 

[[/images/DeGitX_Sharding.jpg|Sharding]]

### References
https://gitlab.com/gitlab-org/gitaly/-/blob/master/doc/design_ha.md