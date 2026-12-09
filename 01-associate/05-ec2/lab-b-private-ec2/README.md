# 01-associate / 05-ec2 - Lab B: Private EC2 - Instance Connect FAILS, Session Manager WORKS

**Date:** Dec 9, 2026
**Cost:** $0.00 (t3.micro Free Tier + 3 VPC Endpoints for ~1 hour, deleted after lab)
**Status:** Done and Tested

## 1. Business Problem

Production servers hold customer data. They must not be reachable from the internet, but admins still need to manage them. SSH / Instance Connect require public IP + port 22, which violates this. Session Manager is the only method that works for private EC2.

## 2. Solution

- Instance: `nexapay-lab-b-private` (`i-05ead34faf74505e2`)
- AMI: Amazon Linux 2023, Instance Type: t3.micro
- Subnet: us-east-1a (`subnet-0a9096389c3e54884`), Auto-assign public IP: Disable
- Public IP: None (blank), Private IP: 172.31.x.x
- Key Pair: `nexapay-lab-a-key` (reused, not recreated)
- Security Group: `nexapay-lab-b-sg` - **0 inbound rules** (no SSH, no HTTP), Outbound: All traffic
- IAM Role: `NexaPay-EC2-S3-Reports-ReadOnly` + `AmazonSSMManagedInstanceCore` (added in Lab A, reused)
- VPC Endpoints (for SSM): 3 Interface Endpoints, VPC Default, Subnet us-east-1a (`subnet-0a9096389c3e54884`), SG `nexapay-vpce-sg` (HTTPS 443 from 172.31.0.0/16), Private DNS Enabled, Policy Full access
  - `nexapay-lab-b-ssm` (`com.amazonaws.us-east-1.ssm`)
  - `nexapay-lab-b-ssmmessages` (`com.amazonaws.us-east-1.ssmmessages`)
  - `nexapay-lab-b-ec2messages` (`com.amazonaws.us-east-1.ec2messages`)

## 3. Verification

### Instance Connect - FAILS (Expected, Proof)
- Connect > EC2 Instance Connect
- Warnings: "No public IPv4 or IPv6 address assigned" + "Port 22 (SSH) is not authorized"
- Connect button greyed out, cannot click. No public IP to connect to, no port 22 open.

### Session Manager - FAILS at first, then WORKS after fix
- First attempt: "i-05ead34faf74505e2 is not connected."
- Cause: Lab B booted before VPC Endpoints existed, SSM Agent could not call out to SSM (no public IP, no NAT, no endpoints). No outbound road to AWS.
- Fix: Created 3 VPC Endpoints (above) + Reboot instance (Instance state > Reboot). Reboot restarts SSM Agent fresh, with endpoints already Available.
- Second attempt: Connected. Session ID `admin-jimbo-jatjqrjeal8r9npbuxvd7g7zn4`, Terminal `sh-5.2$`, `whoami` -> `ssm-user`.

### Private Proof - STS / S3 / curl hang (Expected)
- `whoami` -> `ssm-user` (local, works)
- `aws sts get-caller-identity` -> Hung, cancelled with Ctrl+C. No STS VPC Endpoint, no internet, cannot reach STS.
- `aws s3 ls s3://nexapay-reports-jimbo945839/` -> Hung, cancelled with Ctrl+C. No S3 VPC Endpoint, no internet, cannot reach S3.
- `curl https://example.com` -> Not run to avoid hang, would timeout (no internet, no NAT). Proves truly private.
- Conclusion: Private EC2 can only talk to AWS services you explicitly build endpoints for. SSM works because we built SSM endpoints. STS/S3/internet do not, because we did not build endpoints for them. Optional fix (not done, lab proven as-is): Add S3 Gateway Endpoint (FREE) + STS Interface Endpoint.

## 4. Key Concepts Verified

- **Private EC2 Needs Outbound Road to SSM:** Session Manager requires EC2 to call OUT to SSM. With no public IP and no NAT, the only road is VPC Endpoints. Without endpoints, Session Manager fails with "not connected" even if Role + Agent are correct.
- **VPC Endpoint Details:** Interface type, same VPC + same Subnet AZ as EC2, SG allowing HTTPS 443 from VPC CIDR (172.31.0.0/16), Private DNS Enabled (so `ssm.us-east-1.amazonaws.com` resolves to private endpoint IP, not public IP). Subnet ID must be explicitly selected (`subnet-0a9096389c3e54884`), checking AZ box alone leaves Subnet ID empty -> error "Invalid Subnet Id: ''".
- **Reboot After Endpoints:** SSM Agent caches failed connection. Reboot forces fresh registration after endpoints are Available. Status check must return to 2/2 (then 3/3) passed before retry.
- **Instance Connect vs Session Manager:** Instance Connect needs public IP + port 22 + Instance Connect IP range. Session Manager needs SSM Agent + IAM Role + outbound to SSM (via internet, NAT, or VPC Endpoints). Only Session Manager works for private EC2.
- **Cost of Endpoints:** Interface Endpoints cost ~$0.01/hr each. Deleted immediately after lab to avoid ~$21/month charge. S3 Gateway Endpoint is FREE, Interface Endpoints are not.

## 5. Cost & Cleanup

- **Cost:** $0.00 EC2 (Free Tier) + ~$0.03 for 3 VPC Endpoints for ~1 hour, deleted after lab.
- **Cleanup:** Instance terminated, 3 VPC Endpoints deleted (Status Deleting -> Deleted). Key Pair + IAM Role + Security Groups (`nexapay-lab-a-sg`, `nexapay-lab-b-sg`, `nexapay-vpce-sg`) retained for next EC2 exercises, to be deleted at end of EC2 module.
- **Next:** Exercise 2 - Instance Types + Pricing (Stop vs Terminate vs Reboot)
