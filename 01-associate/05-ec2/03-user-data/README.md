# 01-associate / 05-ec2 - Exercise 3: User Data (Bootstrap)

**Date:** Dec 9, 2026
**Cost:** $0.00 (t3.micro Free Tier, terminated after lab)
**Status:** Done and Tested

## 1. Business Problem

Manually configuring 1 EC2 is fine. Manually configuring 50 EC2s is impossible and error-prone. When Auto Scaling launches a new EC2 automatically, no human is available to SSH in and configure it. The new EC2 must configure itself on first boot.

## 2. Solution

- Instance: `nexapay-ex3-user-data`
- AMI: Amazon Linux 2023, Instance Type: t3.micro
- Subnet: us-east-1a, Auto-assign public IP: Enable, Public IP: 44.199.188.216
- Key Pair: `nexapay-lab-a-key` (reused, not used - no manual SSH)
- Security Group: `nexapay-lab-a-sg` (reused, HTTP 80 Anywhere + SSH My IP + SSH Instance Connect)
- IAM Role: `NexaPay-EC2-S3-Reports-ReadOnly` + `AmazonSSMManagedInstanceCore` (reused, for Session Manager log check if needed)
- User Data (in Advanced details > User data, runs once on first boot as root via cloud-init):
```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello NexaPay - User Data Works - Exercise 3</h1><p>EC2 configured automatically on first boot, no manual SSH.</p>" > /var/www/html/index.html
```

## 3. Verification

- EC2: Running, 2/2 checks passed, waited +1 min for User Data to finish (dnf install + httpd start in background).
- Browser test: `http://44.199.188.216` (HTTP, not HTTPS, port 80)
- Result: Displayed "Hello NexaPay - User Data Works - Exercise 3" + "EC2 configured automatically on first boot, no manual SSH."
- No SSH / Instance Connect / Session Manager used to configure - proof User Data worked.
- Optional log check (not needed, test passed): Via Session Manager, `sudo cat /var/log/cloud-init-output.log | tail -n 50` shows User Data execution, `sudo systemctl status httpd` shows httpd active.

## 4. Key Concepts Verified

- **User Data Runs Once on First Boot:** cloud-init runs User Data script as root on first boot only. It does NOT run on Reboot or Stop/Start (unless configured with cloud-init per-boot). If script has a typo, EC2 still boots but app is not configured - check `/var/log/cloud-init-output.log`.
- **User Data vs AMI:** User Data = "Configure on every boot from scratch" (flexible, slower, always latest). AMI = "Photo of already-configured EC2" (fast, identical, covered in Exercise 6). For 10 identical servers, User Data is sufficient. For 100 servers needing fast launch, AMI is better. For Auto Scaling, either works, AMI is faster.
- **httpd on Amazon Linux 2023:** Package is `httpd` (Apache), installed via `dnf install -y httpd` (not `apt`, not `yum` - AL2023 uses `dnf`). Web root is `/var/www/html/`. Service is `httpd`, enabled via `systemctl enable httpd` to survive reboot.
- **Security Group for Web:** HTTP 80 must be allowed from 0.0.0.0/0 (Anyone) for browser test. SSH not needed for this exercise, but SG reused from Lab A already had it.
- **User Data and IAM Role:** User Data does not need IAM Role to install httpd (dnf uses internet, not AWS API). Role was attached only to keep Session Manager available for log inspection.

## 5. Cost & Cleanup

- **Cost:** $0.00 - t3.micro Free Tier, 8 GiB gp3 deleted on Terminate.
- **Cleanup:** Instance Terminated after browser verification. Key Pair, IAM Role, Security Group retained for next exercises, to be deleted at end of EC2 module.
- **Next:** Exercise 4 - Security Groups + Key Pair (SSH with .pem, My IP vs 0.0.0.0/0)
