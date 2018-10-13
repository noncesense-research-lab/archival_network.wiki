Ideally, we operate with 
-  Normal archival node on each continent
-  One archival node configured for use as a remote node (wherever)
-  One archival node running previous version of software (wherever)

Thoughts? Here's an example of what this might look like:

|Region | Location | IP | Version | Configuration | URL | Comment |
| ------------- | ------------- | ------- | --------------- | ------------- | -----| ---- |
| Africa | ??? | x.x.x.z | v 0.13.0.2 |  MAP archival node | unassigned | Does not yet exist |
| Asia | Singapore | x.x.x.z | v 0.13.0.2 | MAP archival node | unassigned | Does not yet exist |
| Europe | Frankfurt | x.x.x.100 | v 0.13.0.2 | MAP archival node | unassigned | Extant |
| North America | NYC | x.x.x.z | v 0.13.0.2 | MAP archival node | unassigned | Volunteer |
| South America | ??? | x.x.x.z | v 0.13.0.2 | MAP archival node | unassigned | Does not yet exist |
| Asia | Tokyo | x.x.x.43 | v 0.13.0.2 | Remote node | MAP_log_node.neptuneresearch.org | For R & D ground truth |
| (???) | (???) | x.x.x.z | v 0.12.* | old-software version | unassigned | Watch both sides of the fork |