# 01-associate / 05-ec2 - Lab A: Public EC2 - Instance Connect + Session Manager

**Date:** Dec 9, 2026
**Cost:** $0.00 (t3.micro Free Tier)
**Status:** Done and Tested

## 1. Business Problem

A developer needs a test server reachable quickly without managing key files, and an admin needs a secure way to manage EC2 without opening SSH to the world.

## 2. Solution

- Instance: `nexapay-lab-a-public` (`i-0b37cafb535bdb35`)
- AMI: Amazon Linux 2023, Instance Type: t3.micro (2 vCPU, 1 GiB, Free Tier)
- Subnet: us-east-1a (`subnet-0a9096389c3e54884`), Auto-assign public IP: Enable
- Public IP: 44.195.25.193, Private IP: 172.31.4.174
- Key Pair: `nexapay-lab-a-key` (RSA, .pem, stored locally, not in GitHub)
- Security Group: `nexapay-lab-a-sg`
  - SSH 22 from My IP (154.72.169.208/32)
  - SSH 22 from EC2 Instance Connect us-east-1 range (18.206.107.24/29)
  - HTTP 80 from 0.0.0.0/0
  - Outbound: All traffic
- IAM Role: `NexaPay-EC2-S3-Reports-ReadOnly` + `AmazonSSMManagedInstanceCore` (added during lab, required for Session Manager)

## 3. Verification

### Instance Connect - WORKS
- Connect > EC2 Instance Connect > ec2-user > Connect
- Terminal opened: `[ec2-user@ip-172-31-4-174 ~]$`
- `whoami` -> `ec2-user`
- `aws sts get-caller-identity` -> `assumed-role/NexaPay-EC2-S3-Reports-ReadOnly`
- `aws s3 ls s3://nexapay-reports-jimbo945839/` -> `reports/` listing

### Session Manager - WORKS
- Connect > Session Manager > Connect
- Terminal opened: `sh-5.2$`, Session ID `admin-jimbo-kbkxft2vc9fti97qitshaq2hti`
- `whoami` -> `ssm-user`
- `aws sts get-caller-identity` -> `assumed-role/NexaPay-EC2-S3-Reports-ReadOnly`
- `aws s3 ls s3://nexapay-reports-jimbo945839/` -> `reports/` listing
- `curl -I https://example.com` -> `HTTP/2 200`

### Least-Privilege Proof
- Bare `aws s3 ls` (no bucket) -> `AccessDenied: s3:ListAllMyBuckets` - Expected. Role allows only ListBucket on `nexapay-reports-jimbo945839` + GetObject on `reports/*`, not ListAllMyBuckets.
- `aws s3 ls s3://nexapay-website-jimbo945839/` -> AccessDenied - Expected, Role not allowed to see website bucket.


- **Note on Auditor Role vs Cross-Account Auditor:** This Role is for NexaPay's own EC2 in the same account (Account 961341527302) to read S3 reports. It is distinct from the cross-account auditor flow in S3 Exercise 5, where an external auditor in another account assumes a Role in NexaPay's account from her laptop (no EC2). The policy name `NexaPay-Auditors-Reports-Only` is reused from IAM Exercise 4 because the permission (read reports only) is identical.

## 4. Key Concepts Verified

- **Instance Connect IS SSH:** Uses SSH protocol on port 22 + public IP, but with a temporary key valid 60s to start connection. No .pem file to manage. Proves SSH path works.
- **Instance Connect IP Range:** Browser-based Instance Connect originates from AWS service IP, not user IP. Security Group must allow `18.206.107.24/29` (us-east-1 EC2_INSTANCE_CONNECT range, from AWS ip-ranges.json / docs) in addition to My IP, otherwise error "Failed to connect - Error establishing SSH connection".
- **Port 0 Mistake:** When adding SG rule with Type Custom / All traffic, Port defaults to 0, not 22. Instance Connect fails until rule is Type SSH / Port 22. Fixed by editing rule to SSH / 22.
- **Session Manager:** Uses SSM Agent (pre-installed on AL2023) + IAM Role `AmazonSSMManagedInstanceCore`. No public IP required in theory, no port 22 required, no .pem file. Uses `ssm-user`, not `ec2-user`. Audit via CloudTrail + session logs.
- **IAM Role Propagation:** Adding `AmazonSSMManagedInstanceCore` to Role before launch is required. Without it, Session Manager fails with "instance is not connected".
- **VPN / My IP:** SG My IP captures IP at creation time. VPN IP change can mismatch, but Instance Connect failure here was due to missing Instance Connect IP range + Port 0, not VPN.

## 5. Cost & Cleanup

- **Cost:** $0.00 - t3.micro Free Tier, 8 GiB gp3 root volume auto-deleted on terminate.
- **Cleanup:** Instance terminated after verification. Key Pair + IAM Role + Security Groups retained for next EC2 exercises, to be deleted at end of EC2 module.
- **Next:** Lab B - Private EC2
