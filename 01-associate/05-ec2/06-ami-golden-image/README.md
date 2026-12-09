# 01-associate / 05-ec2 - Exercise 6: AMI Golden Image - Launch 20 Identical Servers

**Date:** Dec 9, 2026
**Cost:** < $0.01 (t3.micro Free Tier, AMI + Snapshot deleted same day after test)
**Status:** Done and Tested

## 1. Business Problem

User Data (Exercise 3) configures EC2 from scratch on every boot - slow, and if dnf repo is slow or script has typo, all servers fail. For 20 identical production servers, need a "photo" of an already-configured EC2 that launches in 1-2 min, byte-identical, with no install step.

## 2. Solution

- Source EC2: `nexapay-ex3-user-data` (i-01063587ad383e64c), Public IP 44.199.188.216, Apache + index.html via User Data
- AMI: `nexapay-web-golden-v1` (ami-03b9cb8f60ddc15df), Status Available, Private, Root device EBS /dev/xvda, x86_64
- Test EC2 from AMI: `nexapay-ex6-ami-test` (i-0e88f9158cfe4690e), Public IP 98.91.190.96, Private IP 172.31.12.241, Launched with EMPTY User Data
- Launch Template vs AMI confusion resolved: "Create template from instance" = Launch Template (recipe card, base AMI, needs User Data), "Create image" = AMI (photo of disk, no User Data needed)

## 3. Verification

- Create Image: Image name `nexapay-web-golden-v1`, Description "NexaPay web server - Apache + index.html via User Data - Exercise 3 - Golden image for 20 servers", Reboot instance CHECKED (snapshot at rest), Volume 8 GiB, Delete on termination Enable
- AMI Status: Pending -> Available (2-3 min), banner "Currently creating AMI ami-03b9cb8f60ddc15df"
- Launch from AMI: Launch instance from AMI, Name `nexapay-ex6-ami-test`, t3.micro, Key `nexapay-lab-a-key`, Subnet us-east-1a, SG `nexapay-lab-a-sg`, Role `NexaPay-EC2-S3-Reports-ReadOnly`, User Data EMPTY (intentionally)
- Browser test: `http://98.91.190.96` showed same page immediately, no 2-min wait: "Hello NexaPay - User Data Works - Exercise 3" + "EC2 configured automatically on first boot, no manual SSH."
- Proof: AMI works alone, no User Data needed. To launch 20, set Number of instances = 20 on Launch from AMI.

## 4. Key Concepts Verified

- **AMI vs Launch Template:** AMI = Photo of hard drive (Apache + index.html already inside). Launch Template = Recipe card (AMI ID + Type + SG + User Data) pointing to base AMI, NOT to configured disk. Template needs User Data to install Apache, AMI does not.
- **AMI vs User Data:** User Data = Configure on every boot (flexible, slower, always latest). AMI = Already configured photo (fast, identical, snapshot in time). For 20 identical servers, AMI is faster and more reliable. For 1-off test, User Data is simpler.
- **AMI Cost:** AMI object free, EBS Snapshot costs $0.05/GB/month in us-east-1. This snapshot ~1.5-2 GB used, ~$0.10/month if kept, ~$0.003 for 1 day, < $0.01 for test + delete same day. Free Tier includes 1 GB snapshot/month.
- **Reboot on Create Image:** Checked = AWS reboots EC2 so snapshot is consistent (no file being written mid-photo). Unchecked is faster but can be inconsistent. Keep checked for production.
- **Launching 20:** Launch instance from AMI, set Number of instances = 20, all 20 get same AMI, same config, different Public/Private IPs. For production with self-healing, use Launch Template + Auto Scaling Group (Module 07), not manual launch of 20.

## 5. Cost & Cleanup

- **Cost:** < $0.01 - Both EC2s t3.micro Free Tier, terminated same day. AMI + Snapshot deleted same day.
- **Cleanup:** Terminated `nexapay-ex6-ami-test` + `nexapay-ex3-user-data`, Deregistered AMI `nexapay-web-golden-v1` (ami-03b9cb8f60ddc15df), Deleted associated Snapshot. Verified: No EC2 Running, No AMIs, No Snapshots left. Key Pair, IAM Role, SG retained for next exercises, to be deleted at end of EC2 module.
- **Next:** Exercise 4 - Security Groups + Key Pair (SSH with .pem, My IP vs 0.0.0.0/0) - Note: Exercises done out of order: Ex 3 + Ex 6 done via AMI preview, Ex 4 next.
