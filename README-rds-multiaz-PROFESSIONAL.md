# Amazon RDS Multi-AZ Failover — NexaPay Lab

## Overview
Built a highly available MySQL database on Amazon RDS for the NexaPay project, verified automatic Multi-AZ failover, confirmed data persistence after failover, and cleaned up all resources in the same session.

## Architecture
Application / test EC2 (private) -> Amazon RDS MySQL (Primary, one AZ) <-> Synchronous standby replica (second AZ)
RDS endpoint DNS name stays the same during failover; AWS repoints it to the promoted standby.

See Diagram-07-RDS-MultiAZ and Diagram-07-RDS-MultiAZ-Notes.md.

## Resources Built
| Resource | Name | Configuration |
|---|---|---|
| RDS instance | nexapay-db | MySQL 8.4.13, db.t3.micro, 20 GiB storage |
| Availability | Multi-AZ | Primary and standby in different Availability Zones, private access |
| DB subnet group | nexapay-db-subnet-group | Private subnets across two AZs |
| Security group | nexapay-db-sg | MySQL port 3306 from application tier only |
| Test instance | nexapay-db-test | Used to connect and verify data before and after failover |

## Steps Performed
1. Created DB subnet group using private subnets in two Availability Zones. RDS requires subnets in at least two AZs for Multi-AZ.
2. Created security group allowing MySQL 3306 only from the application security group, not from the internet.
3. Launched RDS MySQL 8.4.13, db.t3.micro, 20 GiB, Multi-AZ enabled, publicly accessible = No.
4. Connected from test EC2 inside the VPC, created table and inserted test data.
5. Triggered failover using Reboot with failover.
6. Verified Availability Zone flipped from us-east-1b to us-east-1a. Hard-refreshed the console to confirm the new AZ.
7. Reconnected using the same RDS endpoint and ran SELECT query. Data persisted after failover.
8. Cleaned up: deleted RDS instance, test EC2, DB subnet group, and security group.

## Key Lessons
- Multi-AZ is for high availability, not read scaling. Standby is not readable. Read Replicas are for read scaling.
- Failover is automatic; application reconnects to the same endpoint DNS name.
- RDS belongs in private subnets. Publicly accessible = No for production databases.
- Deleting RDS: untick Create final snapshot and Retain automated backups for lab cleanup, tick acknowledgement, then Delete button enables.
- Console can show stale state after failover; hard refresh to verify AZ change.

## Verification
- AZ before failover: us-east-1b. AZ after failover: us-east-1a.
- SELECT query after failover returned the pre-failover data.
- Endpoint name unchanged throughout.

## Cleanup
Deleted nexapay-db, test EC2, DB subnet group, and nexapay-db-sg. No database resources left running. Shared VPC retained for subsequent labs.

## Skills Demonstrated
Amazon RDS, MySQL, Multi-AZ high availability, DB subnet groups, VPC private subnets, security groups, failover testing, data persistence verification, cost-conscious cleanup.
