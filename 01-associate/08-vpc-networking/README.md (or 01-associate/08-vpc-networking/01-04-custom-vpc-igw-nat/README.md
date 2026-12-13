# 01-associate / 08-vpc-networking - Exercises 1-4: Custom VPC + IGW + NAT + Public vs Private EC2

**Date:** Dec 13, 2026
**Cost:** ~$0.10 (NAT Gateway ~2 hrs at $0.045/hr + t3.micro Free Tier, NAT deleted same day, EIP released)
**Status:** Done and Tested

## 1. Business Problem

Default VPC is a rented apartment - all subnets public, no control. NexaPay bank needs: Web servers reachable from internet, Database / App servers NEVER reachable from internet, but able to download patches from internet. Need a Custom VPC with Public + Private subnets, different doors for each.

## 2. Solution

- VPC: `nexapay-vpc`, ID `vpc-01b08bc9fab2ff9c1`, CIDR `10.0.0.0/16`, Default VPC = No, State Available
- Public Subnet: `nexapay-public-subnet-1a`, ID `subnet-01b1d43227b912cfb`, CIDR `10.0.1.0/24`, AZ us-east-1a, Auto-assign Public IP = Enabled
- Private Subnet: `nexapay-private-subnet-1a`, ID `subnet-07b242c47b107ef49`, CIDR `10.0.2.0/24`, AZ us-east-1a, Auto-assign Public IP = Disabled
- Internet Gateway: `nexapay-igw`, Attached to nexapay-vpc
- Public Route Table: `nexapay-public-rt`, Routes: 10.0.0.0/16 -> local, 0.0.0.0/0 -> IGW nexapay-igw, Associated ONLY to Public Subnet
- NAT Gateway: `nexapay-nat-1a`, ID `nat-07f8911028264b021`, Subnet = Public Subnet, Connectivity = Public, Zonal, EIP 18.213.48.233 (eipalloc-06663d78a3f9a2fad), Private IP 10.0.1.162
- Private Route Table: `nexapay-private-rt`, ID `rtb-0d660e29506245b1b`, Routes: 10.0.0.0/16 -> local, 0.0.0.0/0 -> NAT nat-07f8911028264b021 (Active), Associated ONLY to Private Subnet
- Security Group: `nexapay-vpc-sg`, ID `sg-050f839efaa92f2a1`, Rules: SSH 22 My IP 154.72.169.150/32, HTTP 80 Anywhere 0.0.0.0/0
- Public EC2: `nexapay-vpc-public-test`, ID `i-0c23ec7b74ba81114`, t3.micro, AL2023, Public IP 3.235.155.225, Private IP 10.0.1.217, Role NexaPay-EC2-S3-Reports-ReadOnly, User Data Apache
- Private EC2: `nexapay-vpc-private-test`, ID `i-0ffa6cf4ebef855fc`, t3.micro, AL2023, Public IP BLANK, Private IP 10.0.2.163, Role NexaPay-EC2-S3-Reports-ReadOnly (attached AFTER launch via Modify IAM Role + Reboot - lesson: SSM needs Role)

## 3. Verification

- Ex 1: VPC + 2 Subnets created, both Available, both in nexapay-vpc. Note: Subnet CIDR field defaults to 10.0.0.0/20 - must type over it: Public 10.0.1.0/24, Private 10.0.2.0/24. VPC CIDR box 10.0.0.0/16 must be LEFT as is, only Subnet CIDR box is changed.
- Ex 2: IGW Attached, Public RT 0.0.0.0/0 -> IGW, Public Subnet associated, Auto-assign Public IP Enabled on Public only. SG fix: SSH must be My IP, not Anywhere (0.0.0.0/0). HTTP Anywhere is OK for web server.
- Ex 3: NAT - New AWS UI: Must choose Zonal (not Regional) to see Subnet box, then choose Public Subnet, then Method Manual to reuse EIP 18.213.48.233 (Automatic would create a 2nd EIP). NAT State Pending -> Available (2-3 min). Private RT 0.0.0.0/0 -> NAT Active, associated ONLY to Private Subnet.
- Ex 4 Public Test: Browser http://3.235.155.225 -> "NexaPay Public EC2 - VPC Works!" - proves IGW + Public RT + SG HTTP + User Data work.
- Ex 4 Private Test: Private EC2 Public BLANK, Private 10.0.2.163 - proves isolation. SSM initially failed: Ping -, IAM role -, "Systems Manager default role not enabled" because IAM Role was missed at launch. Fix: Actions -> Security -> Modify IAM Role -> Attach NexaPay-EC2-S3-Reports-ReadOnly -> Reboot -> Ping Online -> SSM Connect works.
- NAT Test (inside Private via SSM): `curl -I https://example.com` -> HTTP/2 200, `ping -c 3 8.8.8.8` -> 3 transmitted, 3 received, 0% packet loss, avg 1.55ms - proves Private can go OUT via NAT, internet cannot come IN.

## 4. Key Concepts Verified

- **Public vs Private:** Not a name, a Route. Public = Route 0.0.0.0/0 -> IGW + Auto-assign Public IP Enabled. Private = Route 0.0.0.0/0 -> NAT (or no route) + Auto-assign Disabled. Same CIDR size, different door.
- **IGW vs NAT:** IGW = Two-way door (IN + OUT), one per VPC, free. NAT = One-way mirror door (OUT only), lives in Public Subnet, costs ~$32/month, one per AZ for HA in production.
- **SSM needs IAM Role:** No Role = Ping -, SSM cannot connect, even if NAT + Route are correct. Always attach Role at launch, or Modify IAM Role + Reboot after.
- **Bastion / Jump Host:** To reach Private EC2 without SSM, SSH to Public EC2 first, then SSH from Public to Private Private IP (10.0.2.163). Public is the jump host.
- **Cost Trap:** NAT + EIP left overnight = $32/month + $3.60/month. Always Delete NAT + Release EIP same day in labs.

## 5. Cost & Cleanup

- **Cost:** ~$0.10 - NAT ~2 hrs, EC2s t3.micro Free Tier, EIP attached to NAT (free while NAT running).
- **Cleanup:** Terminated both EC2s, Deleted NAT nat-07f8911028264b021 (Wait Deleted), Released EIP 18.213.48.233. Kept: VPC, Subnets, Route Tables, IGW, SG for Ex 5 (VPC Endpoints). Verified: 0 Running EC2, 0 NAT, 0 EIPs.
- **Next:** Ex 5 - VPC Endpoints for S3 + STS (free alternative to NAT for AWS services), Ex 6 - Flow Logs + Reachability Analyzer
