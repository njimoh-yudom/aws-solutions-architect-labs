# 01-associate / 08-vpc-networking - Exercise 5: VPC Endpoints for S3 + SSM + STS (No NAT)

**Date:** Dec 14, 2026
**Cost:** ~$0.05 (4 Interface Endpoints ~1 hr at $0.01/hr each, S3 Gateway free, EC2 t3.micro Free Tier, Interface Endpoints deleted same day)
**Status:** Done and Tested - PASSED 100%

## 1. Business Problem

Private EC2 needs AWS services (S3 reports, SSM management, STS credentials) every day. NAT costs $32/mo just to reach AWS's own services, and it also lets Private EC2 reach the whole internet (larger attack surface). NexaPay bank wants: Private EC2 can do its AWS job, but cannot reach internet at all.

## 2. Solution

- VPC: nexapay-vpc (vpc-01b08bc9fab2ff9c1), DNS resolution Enabled, DNS hostnames Enabled (FIXED during this lab - was Disabled, blocked Private DNS for Interface Endpoints)
- S3 Gateway Endpoint: nexapay-s3-endpoint, ID vpce-03547b8bcb637b0e7, Type Gateway, Service com.amazonaws.us-east-1.s3, Route Table nexapay-private-rt ONLY, Policy Full access, KEPT (free)
- SSM Interface Endpoints (deleted after test to save cost):
  - nexapay-ssm-endpoint, vpce-09266d132351908a0, com.amazonaws.us-east-1.ssm
  - nexapay-ssmmessages-endpoint, vpce-0967d0dff84308cfc, com.amazonaws.us-east-1.ssmmessages
  - nexapay-ec2messages-endpoint, vpce-07e9d37815324990d, com.amazonaws.us-east-1.ec2messages
  - All: VPC nexapay-vpc, Subnet nexapay-private-subnet-1a ONLY, SG nexapay-vpc-sg, Private DNS Enabled, Policy Full access
- STS Interface Endpoint (deleted after test): nexapay-sts-endpoint, vpce-0efc904dd61dc1e6b, com.amazonaws.us-east-1.sts, same VPC/Subnet/SG/DNS
- Security Group fix: nexapay-vpc-sg - ADDED Inbound HTTPS 443 from 10.0.0.0/16 (VPC CIDR) with description "Allow HTTPS from VPC to Interface Endpoints" - Interface Endpoints listen on 443
- Private Route Table: nexapay-private-rt - Routes: 10.0.0.0/16 -> local, pl-63a5400a (S3) -> vpce-03547b8bcb637b0e7 Active, 0.0.0.0/0 -> nat-... Blackhole (dead NAT, left as-is - Blackhole = no working internet route, deletion not required for proof)
- Test EC2: nexapay-vpc-private-endpoint-test, ID i-0b4e40f7c3aed1347, t3.micro, AL2023, Private Subnet, No Public IP, SG nexapay-vpc-sg, Role NexaPay-EC2-S3-Reports-ReadOnly, No User Data

## 3. Verification

- S3 Gateway Endpoint: Created, State Pending -> Available. Route Table fix: Initially Routes showed only 2 (local + Blackhole NAT), pl-xxx missing due to console lag. Fix: Endpoints -> Manage route tables -> Private RT already checked -> Modify route tables -> Refresh -> Routes (3) appeared: pl-63a5400a -> vpce-03547b8bcb637b0e7 Active.
- SSM Endpoints DNS fix: First SSM create failed: "Enabling private DNS requires both enableDnsSupport and enableDnsHostnames" - VPC had DNS resolution Enabled, DNS hostnames Disabled. Fix: VPC -> Your VPCs -> nexapay-vpc -> Actions -> Edit VPC settings -> Tick Enable DNS hostnames -> Save -> Retry succeeded. Lesson: Default VPC has both ON, Custom VPC from Ex 1 had hostnames OFF.
- SSM Connect: Worked with NO NAT - black terminal opened via Interface Endpoints. Proves SSM path.
- S3 test: `aws s3 ls s3://nexapay-reports-jimbo945839 --recursive` -> AccessDenied ListBucket (Role allows GetObject/list top-level, not recursive ListBucket). `aws s3 ls s3://nexapay-reports-jimbo945839` -> PRE reports/ - SUCCESS via Gateway Endpoint. Lesson: AccessDenied from S3 = network works, IAM denies. Timeout/hang = network broken.
- STS test BEFORE STS Endpoint: `aws sts get-caller-identity` -> Hung, no output, Ctrl+C needed. Proves every AWS service needs its own Endpoint if no NAT.
- STS test AFTER STS Endpoint: Same command -> Instant JSON: UserId AROA57VDLSUDHGVHA4UQA:i-0b4e40f7c3aed1347, Account 961341527302, Arn assumed-role/NexaPay-EC2-S3-Reports-ReadOnly/i-0b4e40f7c3aed1347. Proves STS via Interface Endpoint.
- Internet test: `curl -I https://example.com --max-time 10` -> curl: (28) Connection timed out after 10000 milliseconds. Proves NO internet route - Private subnet truly private.

## 4. Key Concepts Verified

- **Gateway vs Interface:** Gateway = Route Table entry, free, only for S3 + DynamoDB, no ENI, no SG. Interface = ENI in subnet, ~$0.01/hr per AZ, for most AWS services (SSM, STS, EC2, CloudWatch, etc.), needs SG 443 + Private DNS + VPC DNS hostnames ON.
- **AccessDenied vs Timeout:** AccessDenied = reached service, IAM said no (network OK). Timeout/hang = never reached service (network/Endpoint missing).
- **Private DNS:** Interface Endpoint + Enable private DNS + VPC DNS hostnames Enabled = ssm.us-east-1.amazonaws.com resolves to private ENI IP, never leaves AWS.
- **SG 443:** Interface Endpoints listen on HTTPS 443 - SG must allow 443 from VPC CIDR (10.0.0.0/16), otherwise Endpoint exists but traffic blocked.
- **Cost:** S3 Gateway = free forever, keep it. Interface = delete same day in labs, recreate when needed.

## 5. Cost & Cleanup

- **Cost:** ~$0.05 - 4 Interface Endpoints ~1 hr, EC2 Free Tier, S3 Gateway free.
- **Cleanup:** Terminated test EC2 i-0b4e40f7c3aed1347, Deleted 4 Interface Endpoints (SSM, SSMMessages, EC2Messages, STS). Kept: VPC, Subnets, Route Tables, IGW, SG (with 443 rule), S3 Gateway Endpoint vpce-03547b8bcb637b0e7.
- **Next:** Ex 6 - Flow Logs + Reachability Analyzer, then Diagram 2: Production 2-AZ + Endpoints with numbered flows (Step 2 in Recommended Order)
