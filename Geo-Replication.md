Geo must be required for widely distributed development teams for any big enterprise and it also provides a disaster recovery strategy.  It will reduce the time taken for developers to clone and fetch large repositories and projects.  One of the requirements is to support up to 5GB repository. 

The proposal is to establish one primary node and multiple secondary nodes for any repository created in the system. When the repository is first created, it will be stored in the primary node. 
* Write will always go to the primary node, and the secondary nodes always redirect the write to the primary one. 
* The metadata will be saved in the database such as PostgreSQL and the writes always happen in the primary node.  