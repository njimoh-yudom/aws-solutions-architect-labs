# AWS Solutions Architect Associate - Investigation Playbook
# NexaPay Labs - How to Investigate, Prove, and Troubleshoot (Not Just Launch)

**Owner:** Njimoh Yudom | **Account:** 961341527302 | **Region:** us-east-1 (default)
**Version:** v1 - S3 + EC2 + IAM + VPC Basics + Cost + Logs
**Last Updated:** Dec 13, 2026
**How to use:** This is NOT a launch sheet. Use it when you need to answer: What exists? What's broken? What's costing money? Who did what?
**How we update it:** After each new SAA module (VPC, RDS, Lambda, etc.), add a new section at the bottom and bump Version + Last Updated. Never rewrite the whole file.

> Rule: Describe / List / Get = Investigate. Run / Create / Put / Terminate = Do.
> This file is only Investigate commands. Do-commands live in my-aws-commands.txt.

---

## 0. Who Am I Right Now? (Always Start Here)

Use before any investigation. Proves which user / account / region your CLI is using.

```bash
aws sts get-caller-identity
aws --version
aws configure list
```

**What to look for:** `Account: 961341527302`, `Arn: .../user/admin-jimbo`
**NexaPay example:** If output shows a different account, STOP - you are in the wrong account. Do not run terminate/delete commands.

---

## 1. EC2 - What's Running? What's Broken?

### 1.1 List all EC2s (with Name, State, IPs)

```bash
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress,PrivateIpAddress,Tags[?Key=='Name'].Value|[0]]" --output table
```

**When to use:** First command when someone says "EC2 is down" or "What EC2s do we have?"
**What to look for:** State = running / stopped / terminated, PublicIpAddress = blank means Stopped or no EIP, Name tag = nexapay-ex*-test

### 1.2 One EC2 in detail

```bash
aws ec2 describe-instances --instance-ids i-0c566c271a010cbab
```

**NexaPay example:** i-0c566c271a010cbab = nexapay-ex7-eip-test (Ex 7). Check PublicIpAddress, SubnetId, SecurityGroups, IamInstanceProfile.

### 1.3 Why did EC2 fail to boot / User Data fail?

```bash
aws ec2 get-console-output --instance-id i-0xxx --latest
```

**When to use:** Apache page not loading (Ex 3), User Data script error, EC2 stuck in 0/2 checks.
**What to look for:** Last lines of boot log - cloud-init errors, yum / httpd errors.

### 1.4 Security Groups - Who can reach EC2?

```bash
aws ec2 describe-security-groups --filters Name=group-name,Values=nexapay-ex4-ssh-sg --query "SecurityGroups[0].[GroupId,GroupName]" --output text
aws ec2 describe-security-groups --group-ids sg-01261ff2fafa2dc4d
```

**NexaPay example:** sg-01261ff2fafa2dc4d = nexapay-ex4-ssh-sg. Rules: SSH 22 My IP + HTTP 80 Anywhere.
**What to look for:** 0.0.0.0/0 on port 22 = DANGER (open SSH to world). 1.2.3.4/32 = test block (Ex 4).

### 1.5 Volumes + Snapshots + AMIs (EC2 Storage)

```bash
aws ec2 describe-volumes --query "Volumes[].[VolumeId,State,Size,AvailabilityZone,Attachments[0].InstanceId]" --output table
aws ec2 describe-snapshots --owner-ids self
aws ec2 describe-images --owners self
aws ec2 describe-images --owners amazon --filters Name=name,Values="al2023-ami-2023*-x86_64" Name=state,Values=available --query "sort_by(Images, &CreationDate)[-1].[ImageId,Name]" --output text
```

**NexaPay examples:**
- Ex 5: vol-0433e0bdc9a5d1b84 (5 GiB data volume), snap-00485253e908d64c8, restored vol-0ab709528d610589f
- Ex 3/6: ami-03b9cb8f60ddc15df = nexapay-web-golden-v1 (deleted after lab)
- Ex 8: ami-0f293769d5acd59b0 = newest AL2023 at time of lab (Dec 12, 2026)

---

## 2. IAM - Who Can Do What?

### 2.1 Users, Roles, Policies

```bash
aws iam list-users
aws iam list-roles
aws iam get-role --role-name NexaPay-EC2-S3-Reports-ReadOnly
aws iam list-attached-role-policies --role-name NexaPay-EC2-S3-Reports-ReadOnly
aws iam list-role-policies --role-name NexaPay-EC2-S3-Reports-ReadOnly
```

**NexaPay example:** Role NexaPay-EC2-S3-Reports-ReadOnly + AmazonSSMManagedInstanceCore. Attached to EC2s in Ex 4-8.
**What to look for:** Does Role have S3 ReadOnly? Does it have SSM Managed? Is Trust Policy allowing ec2.amazonaws.com to assume it?

### 2.2 What can THIS EC2 do? (Instance Profile)

```bash
aws ec2 describe-instances --instance-ids i-0xxx --query "Reservations[0].Instances[0].IamInstanceProfile"
```

**When to use:** EC2 cannot read S3 bucket, SSM Session Manager cannot connect. 90% of time = Role missing or Trust Policy wrong.

---

## 3. S3 - What Buckets? What's Inside? Who Can Access?

```bash
aws s3 ls
aws s3 ls s3://nexapay-reports-jimbo945839 --recursive
aws s3api get-bucket-versioning --bucket nexapay-reports-jimbo945839
aws s3api get-bucket-policy --bucket nexapay-reports-jimbo945839
aws s3api get-bucket-acl --bucket nexapay-reports-jimbo945839
aws s3api get-public-access-block --bucket nexapay-reports-jimbo945839
```

**NexaPay example:** Bucket nexapay-reports-jimbo945839 (Lab A/B). Reports for EC2 Role to read.
**What to look for:** Versioning = Enabled? PublicAccessBlock = all True? Bucket Policy = allows Role ARN, not * ?

---

## 4. VPC / Networking - Where Is It? Can It Talk?

```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets --filters Name=availability-zone,Values=us-east-1a Name=default-for-az,Values=true --query "Subnets[0].[SubnetId,AvailabilityZone]" --output text
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-internet-gateways
aws ec2 describe-nat-gateways
aws ec2 describe-vpc-endpoints
aws ec2 describe-network-interfaces --filters Name=subnet-id,Values=subnet-0a9096389c3e54884
```

**NexaPay examples:**
- Default VPC, Subnet us-east-1a = subnet-0a9096389c3e54884
- Lab B: VPC Endpoints for S3 + STS (to avoid NAT charges, to fix STS/S3 hang)
**What to look for:** Route Table has 0.0.0.0/0 -> IGW for Public Subnet? VPC Endpoint for S3 exists? NAT Gateway running = $32/month if left on.

---

## 5. Cost - What's Costing Money Right Now?

```bash
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-13 --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
aws budgets describe-budgets --account-id 961341527302
aws ec2 describe-addresses  # List Elastic IPs - if any, check if attached or idle ($0.005/hr if idle)
```

**NexaPay rule:** EIP idle = $3.60/month. NAT Gateway idle = ~$32/month. Unattached EBS Volume = charged. Terminated EC2 = no charge, but check Volumes/Snapshots/EIPs left behind.
**Cleanup checklist after every lab:** 0 Running EC2? 0 EIPs? 0 NAT Gateways? 0 Unattached Volumes? Snapshots deleted if not needed?

---

## 6. Logs / Audit - Who Did What? Why Did It Fail?

### 6.1 CloudTrail - Who did what, when?

```bash
aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=admin-jimbo --max-results 20
aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-0xxx
```

**When to use:** "Who terminated this EC2?" "Who changed this SG?" "Who deleted the bucket?"
**What to look for:** EventName = TerminateInstances / DeleteBucket / AuthorizeSecurityGroupIngress, Username, EventTime.

### 6.2 CloudWatch Logs - App / System logs

```bash
aws logs describe-log-groups
aws logs describe-log-streams --log-group-name /aws/ec2/nexapay
```

**When to use:** After VPC / Lambda / RDS modules - app errors, not just EC2 boot errors.

---

## 7. Quick Troubleshooting Recipes (Use This First)

| Symptom | Investigate First | Command |
| --- | --- | --- |
| EC2 page not loading | SG + Public IP + Console Output | Sec 1.4 + 1.2 + 1.3 |
| SSH timeout / refused | SG SSH rule + Key + Public IP changed? | Sec 1.4 + 1.1 |
| SSM Session Manager cannot connect | IAM Role + SSM Agent + VPC Endpoint | Sec 2.2 + 4 |
| EC2 cannot read S3 | IAM Role + Bucket Policy + VPC Endpoint | Sec 2 + 3 + 4 |
| curl / AWS CLI hangs on EC2 | STS / S3 VPC Endpoint missing? NAT? | Sec 4 |
| Bill higher than expected | Cost by Service + EIP + NAT + Volumes | Sec 5 |
| Who changed / deleted something? | CloudTrail | Sec 6.1 |

---

## 8. What To Add Next (Do Not Add Yet - Add After Each Module)

- [ ] VPC Module: describe-route-tables detail, Flow Logs, Reachability Analyzer
- [ ] RDS Module: describe-db-instances, describe-db-snapshots, Performance Insights
- [ ] Lambda Module: list-functions, get-function, CloudWatch Logs for Lambda
- [ ] CloudFront / ALB Module: describe-load-balancers, describe-target-health
- [ ] Auto Scaling Module: describe-auto-scaling-groups, describe-scaling-activities
- [ ] Monitoring: describe-alarms, get-metric-statistics

**Update rule:** When we finish a module, add its section here, bump Version to v2, v3..., update Last Updated, and re-upload this file to GitHub (replace old file via Edit).

---

*End of v1 - Built from NexaPay Lab A, Lab B, EC2 Exercises 2-8. Next update: after VPC module.*
