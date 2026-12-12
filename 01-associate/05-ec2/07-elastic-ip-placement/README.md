# 01-associate / 05-ec2 - Exercise 7: Elastic IP + Placement (Stable Public IP)

**Date:** Dec 12, 2026
**Cost:** $0.00 (t3.micro Free Tier, EIP attached to Running EC2, released same day)
**Status:** Done and Tested

## 1. Business Problem

Normal Public IP is borrowed from AWS pool. On Stop, AWS takes it back. On Start, you get a different IP. If bank partner whitelists your IP, or DNS api.nexapay.com points to your IP, every Stop/Start breaks partner / DNS and needs manual update + hours of propagation. Need a Public IP that is yours, stays same across Stop/Start, and can move to a new EC2 in 30 seconds if old EC2 dies.

## 2. Solution

- Instance: `nexapay-ex7-eip-test` (i-0c566c271a010cbab), Amazon Linux 2023, t3.micro, Subnet us-east-1a, Private IP 172.31.8.65, Key nexapay-ex4-ssh-key, SG nexapay-ex4-ssh-sg, Role NexaPay-EC2-S3-Reports-ReadOnly
- Normal Public IP (before EIP): 44.200.162.56 (borrowed, would change on Stop/Start)
- Elastic IP (EIP): 52.21.228.42, Allocated from Amazon pool, Associated to Instance i-0c566c271a010cbab, Private IP 172.31.8.65, Reassociation UNCHECKED (safe default)
- Placement: Theory only, no Placement Group created in this exercise (see Key Concepts)

## 3. Verification

- Allocate: EC2 > Elastic IPs > Allocate Elastic IP > 52.21.228.42 reserved for account.
- Associate: Elastic IPs > 52.21.228.42 > Actions > Associate > Resource type Instance > Instance i-0c566c271a010cbab > Private IP 172.31.8.65 > Reassociation UNCHECKED > Associate. Result: EC2 Public IPv4 changed 44.200.162.56 -> 52.21.228.42. Old normal IP returned to pool. Elastic IP addresses field now shows 52.21.228.42.
- Stop -> Start test: Instance state > Stop > Wait Stopped (Public IPv4 still 52.21.228.42, EIP stays attached even when Stopped, unlike normal IP which goes blank). Instance state > Start > Wait Running 2/2 checks. Result: Public IPv4 still 52.21.228.42. Proof: EIP stays same across Stop/Start. Compare Ex 2 normal IP: Stop/Start changed 100.58.227.35 -> 100.58.174.78.
- Optional Test 3 (not run live): Disassociate EIP from EC2 A > Associate to EC2 B > EC2 B gets EC2 A's old IP, customers see no change. Reassociation checked would allow forcible move without Disassociate first (for disaster recovery / automation).

## 4. Key Concepts Verified

- **Normal vs Elastic IP:** Normal = Borrowed, changes on Stop/Start, free. Elastic = Reserved for your account, stays same across Stop/Start, can move to new EC2, free when attached to Running EC2, charged ~$0.005/hr (~$3.60/month) when allocated but not attached or attached to Stopped EC2.
- **Reassociation:** Unchecked = Safe, cannot steal EIP from running EC2 without Disassociate first. Checked = Allow forcible move to new EC2 even if still attached to old, for disaster recovery / automation. For lab, leave unchecked.
- **Cleanup is 3 steps, not 1:** Disassociate (detach from EC2) is NOT enough to stop charge. Must Release (return to AWS pool). Then Terminate EC2. If you only Disassociate, you still pay for idle EIP.
- **Placement Groups (Theory, SAA Exam):** Cluster = Same physical rack, fastest EC2-to-EC2 talk (HPC, gaming, trading), risk: rack failure kills all. Spread = Different racks / hardware, most reliable, if one rack fails others survive, for critical apps, max 7 instances per AZ per group. Partition = Different groups (partitions) on different racks, middle ground, for big data (Kafka, Hadoop, Cassandra), up to 7 partitions per AZ. Choose: Cluster = Speed, Spread = Reliability, Partition = Big Data. No Placement Group created in this lab - use Launch wizard > Placement Group to create when needed, cannot change after launch (must launch new EC2 in group).

## 5. Cost & Cleanup

- **Cost:** $0.00 - t3.micro Free Tier, EIP attached to Running EC2 (free), released same day, no idle EIP charge.
- **Cleanup:** Disassociated EIP 52.21.228.42, Released EIP (Elastic IPs page 0), Terminated nexapay-ex7-eip-test. Verified: 0 EC2 Running, 0 EIPs, 0 extra Volumes/Snapshots for Ex 7. Key Pair + SG retained for Ex 8, to be deleted at end of EC2 module.
- **Next:** Exercise 8 - EC2 via CLI (Launch, describe, terminate via aws cli, portfolio + cheat-sheet)
