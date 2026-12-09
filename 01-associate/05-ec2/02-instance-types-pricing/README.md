# 01-associate / 05-ec2 - Exercise 2: Instance Types + Pricing - Stop vs Start vs Reboot vs Terminate

**Date:** Dec 9, 2026
**Cost:** $0.00 (t3.micro Free Tier, terminated after lab)
**Status:** Done and Tested

## 1. Business Problem

Choosing the wrong instance size wastes money or crashes the app. Clicking Terminate when you meant Stop loses data forever. Clicking Stop when you meant Terminate keeps charging for EBS. An admin must know exactly what each action does to Public IP, Private IP, EBS, and cost.

## 2. Solution

- Instance: `nexapay-ex2-instance-types` (`i-027dac192bc52c1e2`)
- AMI: Amazon Linux 2023, Instance Type: t3.micro (2 vCPU, 1 GiB Memory, Free Tier eligible)
- Subnet: us-east-1a, Auto-assign public IP: Enable
- Key Pair: `nexapay-lab-a-key` (reused)
- Security Group: `nexapay-lab-a-sg` (reused)
- IAM Role: `NexaPay-EC2-S3-Reports-ReadOnly` + `AmazonSSMManagedInstanceCore` (reused)
- Storage: 8 GiB gp3 root volume (`vol-01f942856ccf4b2b6`), Delete on termination: Yes (default)

## 3. Verification - Measured Values

### Initial - Running
- Public IPv4: 100.58.227.35
- Private IPv4: 172.31.14.21
- State: Running, Status check 2/2 passed

### Stop
- Action: Instance state > Stop instance > Confirm. AWS dialog: "You will still be billed for associated Elastic IP addresses and EBS volumes."
- Result: State Stopped
- Public IPv4: Blank (released to pool)
- Private IPv4: Still 172.31.14.21
- Storage tab: Volume `vol-01f942856ccf4b2b6`, 8 GiB, State In-use, Attachment status Attached. EBS NOT deleted.
- Meaning: Stop = Pause. No EC2 charge while Stopped, EBS still charges, data stays.

### Start
- Action: Instance state > Start instance
- Result: State Running, Status check 2/2 passed
- Public IPv4: NEW 100.58.174.78 (NOT 100.58.227.35)
- Private IPv4: Still 172.31.14.21
- Meaning: Start = Resume. Data stays, Private IP stays, Public IP changes. This is why Elastic IP exists (Exercise 7) for stable IP across Stop/Start.

### Reboot
- Action: Instance state > Reboot instance
- Result: State Running, Status check 2/2 passed
- Public IPv4: Still 100.58.174.78 (did NOT change)
- Private IPv4: Still 172.31.14.21
- Meaning: Reboot = Restart OS. Same computer, same Public IP, same Private IP, same data. EC2 charge keeps running (never stopped).

### Terminate
- Action: Instance state > Terminate instance
- Result: State Shutting-down > Terminated
- Public IPv4: Blank (released)
- Private IPv4: Blank (released) - unlike Stop, where Private stayed
- Storage tab: "No block devices attached to this instance" - Root volume auto-deleted (Delete on termination Yes). Data gone forever, cannot Start again.
- Meaning: Terminate = Delete. EC2 + EBS gone. Must launch brand new EC2 from scratch.

## 4. Key Concepts Verified

- **Stop vs Terminate:** Stop keeps Private IP + EBS + data, releases Public IP, pauses EC2 charge. Terminate releases both IPs, deletes EBS (if Delete on termination Yes), data gone, cannot restart.
- **Stop vs Reboot:** Stop releases Public IP, Reboot keeps Public IP. Stop pauses EC2 charge, Reboot does not.
- **Private IP Stability:** Private IP stays across Stop/Start and Reboot, for the life of the EC2. It is released only on Terminate.
- **Public IP Instability:** Public IP changes on every Stop/Start. It stays across Reboot. For stable public IP, use Elastic IP (Exercise 7).
- **Instance Types:** t3.micro = 2 vCPU, 1 GiB RAM, Free Tier eligible, On-Demand ~0.0104 USD/hr if outside Free Tier. Larger types (t3.small 2 vCPU/2 GiB, t3.medium 2 vCPU/4 GiB) cost more but handle more traffic. Choose size by vCPU/RAM needed, not by guessing. Pricing models: On-Demand (pay per hour, no commitment), Spot (up to 90% discount, can be interrupted), Reserved / Savings Plans (commit 1-3 years, discount, for steady workloads) - theory only, no purchase in this lab.
- **EBS Delete on Termination:** Root volume default Delete on termination Yes. Additional volumes default No. Check Storage tab before Terminate if data must be kept - snapshot first.

## 5. Cost & Cleanup

- **Cost:** $0.00 - t3.micro Free Tier, 8 GiB gp3 deleted on Terminate, no Elastic IP allocated, no extra volumes.
- **Cleanup:** Instance Terminated, root volume auto-deleted. Key Pair, IAM Role, Security Group `nexapay-lab-a-sg` retained for next exercises, to be deleted at end of EC2 module.
- **Next:** Exercise 3 - User Data (Bootstrap)
