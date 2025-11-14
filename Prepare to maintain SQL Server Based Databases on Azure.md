## Design Azure SQL Database for cloud-native applications

### Purchasing model
#### vCore-based
Compute and storage resources are decoupled


| Service Tier      | Capability                                                          |
| ----------------- | ------------------------------------------------------------------- |
| General Purpose   | For small operations. Budget oriented. Compute and serverless tier  |
| Business Critical | In-memory OLTP* built-in-read-only replica. More memory, local SSD. |
| Hyperscale        | Horizontal Scaling features. Single Database                        |

#### DTU*-based
Basic, standard, Premium tiers.
Compute and Storage changes dependent on DTU tier.
Azure SQL Managed Instance is not supported.

#### Server less:
Autoscaling and autopause available.

### Deployment models:
- Single database
- Elastic Pool (Multiple Databases)

### Backup and restore
- Continuos backup: Databases are backed up regularly: full backup every day, differential backup on 12 to 24 hours, transaction log every 10 minutes
- Georestore: You can Configure Azure to different regions
- Point-in-time Restore: You can restore to a point between 1 and 35 days. Default is 7
- Long term retention: Disabled by default, but can be more than ten years.


DTU: Database Transaction Unit
OLTP: Online Transaction Process