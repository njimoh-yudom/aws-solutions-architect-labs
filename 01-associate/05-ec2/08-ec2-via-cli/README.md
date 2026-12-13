# 01-associate / 05-ec2 - Exercise 8: EC2 via CLI (Launch, Describe, Terminate)

**Date:** Dec 13, 2026
**Cost:** $0.00 (t3.micro Free Tier, running ~11 minutes, terminated same day)
**Status:** Done and Tested

## 1. Business Problem

Console clicking is slow and not repeatable. To launch 1 EC2 takes 5 minutes of clicking. To launch 20 takes 1 hour and risks typos. On-call at 2am needs a replacement EC2 in 1 minute, not 10 minutes of wizard clicks. Need a way to launch, check, and terminate EC2 from Terminal, scriptable and repeatable.

## 2. Solution

- Instance: `nexapay-ex8-cli-test`, InstanceId `i-0b7a6d9f03a3546b0`, Amazon Linux 2023, t3.micro, Subnet us-east-1a, Key nexapay-ex4-ssh-key, SG nexapay-ex4-ssh-sg, Role NexaPay-EC2-S3-Reports-ReadOnly
- LaunchTime: 2026-12-13T11:31:11+00:00, AvailabilityZone us-east-1a, VPC vpc-05f8ef8de601e4546
- Private IP: 172.31.8.127 (assigned instantly at launch), Public IP: 44.200.32.249 (assigned after running)
- Method: 100% AWS CLI v2.34.19 from Ubuntu laptop, user admin-jimbo, Account 961341527302, no Console clicks for launch/describe/terminate

## 3. Verification

- Identity: `aws sts get-caller-identity` -> Account 961341527302, Arn .../user/admin-jimbo
- Discover IDs (Investigation, not daily): 
  - `aws ec2 describe-images --owners amazon --filters Name=name,Values="al2023-ami-2023*-x86_64" Name=state,Values=available --query "sort_by(Images, &CreationDate)[-1].[ImageId,Name]" --output text` -> `ami-0f293769d5acd59b0  al2023-ami-2023.12.20261211.0-kernel-6.1-x86_64`
  - `aws ec2 describe-subnets --filters Name=availability-zone,Values=us-east-1a Name=default-for-az,Values=true` -> `subnet-0a9096389c3e54884  us-east-1a`
  - `aws ec2 describe-security-groups --filters Name=group-name,Values=nexapay-ex4-ssh-sg` -> `sg-01261ff2fafa2dc4d  nexapay-ex4-ssh-sg`
- Launch: `aws ec2 run-instances --image-id ami-0f293769d5acd59b0 --instance-type t3.micro --key-name nexapay-ex4-ssh-key --security-group-ids sg-01261ff2fafa2dc4d --subnet-id subnet-0a9096389c3e54884 --iam-instance-profile Name=NexaPay-EC2-S3-Reports-ReadOnly --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=nexapay-ex8-cli-test}]' --count 1` -> Reservation r-052c4c11ea6afa977f, InstanceId i-0b7a6d9f03a3546b0, State pending, PrivateIp 172.31.8.127. Note: First output is long JSON in pager (press q to exit). Use --query to get short output.
- Describe: `aws ec2 describe-instances --filters Name=tag:Name,Values=nexapay-ex8-cli-test Name=instance-state-name,Values=pending,running --query "Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress,PrivateIpAddress]" --output text` -> `i-0b7a6d9f03a3546b0  running  44.200.32.249  172.31.8.127`
- Terminate: `aws ec2 terminate-instances --instance-ids i-0b7a6d9f03a3546b0` -> CurrentState shutting-down (Code 32), PreviousState running (Code 16)
- Verify Terminated: `aws ec2 describe-instances --filters Name=tag:Name,Values=nexapay-ex8-cli-test --query "Reservations[].Instances[].[InstanceId,State.Name]" --output text` -> `i-0b7a6d9f03a3546b0  terminated`

## 4. Key Concepts Verified

- **CLI needs IDs, Console uses Names:** Console dropdown shows Name nexapay-ex4-ssh-sg, CLI needs ID sg-01261ff2fafa2dc4d. Same for AMI, Subnet. Key Pair and IAM Role use Names in CLI.
- **Private vs Public IP timing:** Private IP assigned instantly at launch, Public IP assigned after running. In pending JSON, PublicDnsName was empty, PrivateIpAddress already 172.31.8.127. After running, Public IP 44.200.32.249 appeared.
- **Pager trap:** `run-instances` without --query returns long JSON in pager (colon : at bottom). Press q to exit. Use --query + --output text for short, readable output.
- **Real-life vs Learning:** Learning uses describe-* to discover IDs once. Production avoids hardcoding IDs - uses Launch Templates, SSM Parameter Store for latest AMI (resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64), and Terraform / CloudFormation where names are used and IDs are resolved automatically. `aws configure` only sets identity + region, not AMI/SG/Subnet.
- **Investigation vs Daily:** describe-images / describe-subnets / describe-security-groups are investigation commands (join new company, debug, first script). Daily work uses Templates / IaC. See aws-investigation-playbook.md for full list.

## 5. Cost & Cleanup

- **Cost:** $0.00 - t3.micro Free Tier, ~11 min running, terminated same day. No EIP, no extra Volume, no NAT left.
- **Cleanup:** Terminated i-0b7a6d9f03a3546b0 via CLI, verified terminated. Root volume auto-deleted on termination (DeleteOnTermination true). Key Pair + SG retained for next modules, to be deleted at end of course if no longer needed.
- **Next:** EC2 Module Complete (Ex 2,3,6,4,5,7,8). Next: Git Clone Lesson (learn Git) OR VPC Module - user's choice.
