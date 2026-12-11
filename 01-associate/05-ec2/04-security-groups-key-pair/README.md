# 01-associate / 05-ec2 - Exercise 4: Security Groups + Key Pair (SSH with .pem)

**Date:** Dec 9-11, 2026
**Cost:** $0.00 (t3.micro Free Tier, terminated after lab)
**Status:** Done and Tested

## 1. Business Problem

Classic SSH with .pem is how devs, scripts, Ansible, and CI/CD connect to Linux EC2 - they cannot click Connect in browser. If SG allows SSH 22 from 0.0.0.0/0 (Anyone), the whole internet can brute-force SSH 24/7. If SG allows SSH only from My IP, only that laptop can SSH. If .pem is lost, AWS cannot re-download it - no SSH via that key again. Admin must know how to debug "SSH fails" - SG, Key, or IP change.

## 2. Solution

- Instance: `nexapay-ex4-ssh-test` (i-070081b3f62c2f317), Amazon Linux 2023, t3.micro, Subnet us-east-1a, Public IP 184.192.104.175, Private IP 172.31.4.162, IAM Role NexaPay-EC2-S3-Reports-ReadOnly, User Data EMPTY
- Key Pair (standalone, created from left menu, not Launch wizard): `nexapay-ex4-ssh-key`, RSA, .pem, downloaded to ~/Downloads/, chmod 400
- Security Group (standalone): `nexapay-ex4-ssh-sg`, VPC Default
  - Inbound Rule 1: SSH TCP 22 My IP 154.72.171.35/32 (only laptop can SSH)
  - Inbound Rule 2: HTTP TCP 80 Anywhere-IPv4 0.0.0.0/0 (anyone can see website)
  - Outbound: All traffic 0.0.0.0/0 (default)
- Note: Standalone SG+KP vs Launch-wizard SG+KP both produce same result. Standalone teaches SG+KP exist independent of EC2. Launch-wizard is faster for real work. Both ways valid.

## 3. Verification

### Test 1 - SSH works from My IP
- Command 1 (once): `chmod 400 ~/Downloads/nexapay-ex4-ssh-key.pem`
  - chmod = Change Mode, 400 = Read-only for owner only, 0 for group, 0 for others. SSH refuses key if too open (0644/0777) with "UNPROTECTED PRIVATE KEY FILE" warning.
- Command 2: `ssh -i ~/Downloads/nexapay-ex4-ssh-key.pem ec2-user@184.192.104.175`
  - ssh = Secure Shell, -i = Identity file (path to .pem), ec2-user = default user on Amazon Linux 2023, 184.192.104.175 = EC2 Public IP (NOT laptop IP 154.72.171.35)
- Mistake fixed: First attempt used `ssh -i ec2-user@154.72.171.35/32` - wrong IP (own laptop IP, not EC2 IP) + wrong syntax (-i needs .pem path, not ec2-user@). Error: "Identity file ec2-user@... not accessible" + usage.
- First success: Prompt "Are you sure you want to continue connecting (yes/no/[fingerprint])?" - typed `yes` (full word, not y). Result: "Permanently added 184.192.104.175 to known hosts" + `[ec2-user@ip-172-31-4-162 ~]$` - now typing on EC2. Warnings about post-quantum key exchange are normal (Ubuntu client newer than AL2023 server), not errors.

### Test 2 - SSH fails when IP not in SG
- Changed SG SSH rule: My IP 154.72.171.35/32 -> Custom 1.2.3.4/32 (fake IP) -> Save rules. Only change was SG, same .pem, same EC2, same command.
- Retried: `ssh -i ~/Downloads/nexapay-ex4-ssh-key.pem ec2-user@184.192.104.175`
- Result: Hung ~30 sec, then `ssh: connect to host 184.192.104.175 port 22: Connection timed out`
- Proof: SG is firewall. If IP not in list, locked out even with correct .pem.
- Restored SG: SSH rule back to My IP 154.72.171.35/32 -> Save -> SSH succeeded again.

## 4. Key Concepts Verified

- **SG = Stateful Firewall:** If you allow Inbound SSH, Return traffic is auto-allowed (no need for Outbound SSH rule). Outbound All is default. SG denies by default, allows only listed rules.
- **SSH vs HTTP in SG:** SSH 22 = My IP only (devs only). HTTP 80 = Anywhere (customers). If reversed, hackers can SSH, customers cannot see website.
- **Key Pair:** AWS keeps public lock on EC2, you keep private .pem. EC2 only accepts Key Pair it was launched with. Wrong key = "Permission denied (publickey)". Lost .pem cannot be re-downloaded - use Session Manager as backup door, or launch new EC2 with new Key Pair. Never upload .pem to GitHub, never email it.
- **SSH Debugging (Exam):** SSH worked yesterday, fails today, nothing changed on EC2 -> IP changed (ISP gave new IP), update SG My IP. SSH timeout = SG/NACL blocks port 22. SSH Permission denied (publickey) = Wrong .pem or wrong username (ec2-user vs ubuntu).
- **Instance Connect / Session Manager vs SSH:** Instance Connect + Session Manager work via AWS channel, even if SG blocks SSH 22. Classic SSH needs SG 22 + .pem + correct Public IP. All three are valid, SSH is needed for automation.

## 5. Cost & Cleanup

- **Cost:** $0.00 - t3.micro Free Tier, 8 GiB gp3 deleted on Terminate.
- **Cleanup:** Terminated `nexapay-ex4-ssh-test` after Test 1 + Test 2 + Restore. Key Pair `nexapay-ex4-ssh-key` (.pem kept locally in Downloads, not on GitHub) + SG `nexapay-ex4-ssh-sg` retained for reference, to be deleted at end of EC2 module. EC2 Dashboard shows 0 Running after cleanup.
- **Next:** Exercise 5 - EBS Volumes + Snapshots (Attach extra volume, format, mount, snapshot, detach)
