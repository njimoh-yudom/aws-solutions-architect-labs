# NexaPay EFS Shared Storage Lab

## Goal
Share the same files between web servers in two Availability Zones.

## Architecture
- EFS: nexapay-shared, Regional (multi-AZ), Elastic File System
- Mount targets in private subnets in us-east-1a and us-east-1b
- EFS security group: nexapay-efs-sg, inbound NFS 2049 only from nexapay-vpc-sg
- Test EC2s in public subnets in 1a and 1b wearing nexapay-vpc-sg

## Test Results
- Mounted the same EFS file system at /mnt/efs on both EC2s
- Wrote receipt.txt on the 1a instance
- Read the same file successfully on the 1b instance
- Shared file storage across AZs proven

## Key Lessons
- EBS: Elastic Block Store, one EC2, one AZ
- EFS: Elastic File System, many EC2s, many AZs, NFS, Linux
- S3: Simple Storage Service, objects via API, not a mounted drive
- Security group source can be another security group (badge), not only an IP
- EC2s wear the web security group; EFS mount targets wear the EFS security group. Similar names, different badges
- CIDR: /32 one address, /24 256 addresses, /16 65536 addresses, /0 everybody

## Cleanup
- Terminate both test EC2s
- Delete the EFS file system
- Delete nexapay-efs-sg
