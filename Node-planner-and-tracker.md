Ideally, we operate with 
-  Normal archival node on each continent (Currently: EU, Asia, North America)
-  One archival node running previous version of software (wherever, currently London)
-  One archival node configured for use as a remote node (wherever, lower priority)

Thoughts? Here's an example of what this might look like:

|Region | Location | IP | Version | Configuration | URL | Comment |
| ------------- | ------------- | ------- | --------------- | ------------- | -----| ---- |
| Africa | ??? | x.x.x.z | v 0.13.0.2 |  MAP archival node | unassigned | Does not yet exist |
| Asia | Tokyo | x.x.106.43 | v 0.13.0.2 | MAP archival node | maptokyo.neptuneresearch.org | Linode, extant |
| Europe | Frankfurt | x.x.150.100 | v 0.13.0.2 | MAP archival node | unassigned | Linode, extant |
| North America | NYC | x.x.?.? | v 0.13.0.2 | MAP archival node | unassigned | Volunteer |
| South America | ??? | x.x.x.z | v 0.13.0.2 | MAP archival node | unassigned | Does not yet exist |
| (???) | (???) | x.x.x.z | v 0.13.* | Remote node | MAPnode.neptuneresearch.org | Logging remote node |
| Europe | London | x.x.114.43 | v 0.12.* | old-software version | unassigned | Linode, Watching other side of fork |