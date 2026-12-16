# VPC Exercise 6 — Production 2-AZ Architecture (us-east-1b)

**Project:** NexaPay — Fictional Bank on AWS  
**Module:** VPC  
**Date:** 16 December 2026  
**Status:** ✅ Complete — Tested and Cleaned  
**Author:** Njimoh Yudom

---

## 1. Objective

Extend the NexaPay VPC from a single Availability Zone (us-east-1a) to a
production, highly-available 2-AZ architecture by adding a second public
subnet, a second private subnet, a second NAT Gateway, and two new route
tables in us-east-1b.

This exercise proves that NexaPay can survive the loss of one AZ.

## 2. Architecture — Final State (Kept)

| Resource | Name | CIDR / Detail |
|---|---|---|
| VPC | nexapay-vpc | 10.0.0.0/16 |
| Public Subnet 1a (kept) | nexapay-public-subnet | 10.0.1.0/24 |
| Private Subnet 1a (kept) | nexapay-private-subnet | 10.0.2.0/24 |
| Public Subnet 1b (NEW, kept) | nexapay-public-subnet-1b | 10.0.3.0/24 |
| Private Subnet 1b (NEW, kept) | nexapay-private-subnet-1b | 10.0.4.0/24 |
| Internet Gateway (kept) | nexapay-igw | Attached to nexapay-vpc |
| Public Route Table 1a | nexapay-public-rt | 0.0.0.0/0 → nexapay-igw |
| Private Route Table 1a | nexapay-private-rt | 0.0.0.0/0 → NAT 1a (deleted), pl-63a5400a → S3 Gateway Endpoint |
| Public Route Table 1b (NEW, kept) | nexapay-public-rt-1b | 0.0.0.0/0 → nexapay-igw |
| Private Route Table 1b (NEW, kept) | nexapay-private-rt-1b | 0.0.0.0/0 → NAT 1b (deleted after test), pl-63a5400a → S3 Gateway Endpoint, local |
| S3 Gateway VPC Endpoint (kept) | nexapay-s3-endpoint | vpce-03547b8bcb637b0e7, pl-63a5400a |
| Security Group (kept) | nexapay-vpc-sg | HTTP 80, HTTPS 443, SSH 22 (scoped) |

**Design rule proven:** One NAT Gateway per AZ. One Route Table per subnet.
A single NAT in 1a must never be the single point of failure for 1b.

## 3. What Was Built (Temporary — Deleted After Test)

| Resource | Name | Detail |
|---|---|---|
| NAT Gateway 1b | nexapay-nat-1b | In nexapay-public-subnet-1b, Public, Zonal |
| Elastic IP for NAT 1b | — | Allocated for NAT 1b, released in cleanup |
| Test EC2 Public 1b | nexapay-vpc-public-1b-test | t3.micro, Amazon Linux 2023, Public 1b, Apache, IP 10.0.3.166, Public IP 44.201.165.167 |
| Test EC2 Private 1b | nexapay-vpc-private-1b-test | t3.micro, Amazon Linux 2023, Private 1b, Private IP 10.0.4.61, no Public IP |

## 4. Implementation Steps

### Part A — Subnets in us-east-1b
1. VPC → Subnets → Create subnet in nexapay-vpc.
2. Public 1b: nexapay-public-subnet-1b, AZ us-east-1b, 10.0.3.0/24.
3. Private 1b: nexapay-private-subnet-1b, AZ us-east-1b, 10.0.4.0/24.
4. Enabled Auto-assign Public IPv4 on Public 1b ONLY. Left Private 1b Disabled.

### Part B — Route Tables
1. Created nexapay-public-rt-1b, associated ONLY nexapay-public-subnet-1b.
2. Added route 0.0.0.0/0 → nexapay-igw.
3. Created nexapay-private-rt-1b, associated ONLY nexapay-private-subnet-1b.
4. Left its routes to be completed after NAT 1b.

### Part C — NAT Gateway 1b + Routes
1. VPC → NAT gateways → Create nexapay-nat-1b in Public 1b, Public, Zonal.
2. Allocated new Elastic IP for NAT 1b. Waited for Available.
3. In nexapay-private-rt-1b, added 0.0.0.0/0 → nexapay-nat-1b, Active.
4. In nexapay-s3-endpoint → Route tables → Added nexapay-private-rt-1b (kept 1a checked).
5. Verified nexapay-private-rt-1b Routes showed 3 routes, all Active:
   - pl-63a5400a → vpce-03547b8bcb637b0e7
   - 0.0.0.0/0 → nat-... (1b)
   - 10.0.0.0/16 → local

### Part D — Tests

**Test 1 — Public 1b via IGW:**
Launched nexapay-vpc-public-1b-test with Apache User Data.
Browser to http://<PUBLIC-IP-1b> returned: "NexaPay Public EC2 1b - 2-AZ Works!"

**Test 2 — Private 1b via NAT 1b (Bastion / Jump Host):**
Because SSM Interface Endpoints were deleted in Ex 5, Private 1b was
tested via SSH Bastion: Laptop → Public 1b (10.0.3.166) → Private 1b (10.0.4.61).

Commands used:
```
# Laptop -> Bastion
ssh -i ~/Downloads/nexapay-ex4-ssh-key.pem ec2-user@44.201.165.167

# Copy key to Bastion (from laptop)
scp -i ~/Downloads/nexapay-ex4-ssh-key.pem ~/Downloads/nexapay-ex4-ssh-key.pem ec2-user@44.201.165.167:~/

# Bastion -> Private
chmod 400 ~/nexapay-ex4-ssh-key.pem
ssh -i ~/nexapay-ex4-ssh-key.pem ec2-user@10.0.4.61

# NAT test inside Private 1b
curl -I https://example.com --max-time 10
ping -c 3 8.8.8.8
```

**Test Results — PASS:**
```
curl: HTTP/2 200
date: Wed, 16 Dec 2026 09:43:20 GMT
server: cloudflare

ping: PING 8.8.8.8 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=1.39 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=116 time=0.735 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=116 time=0.701 ms
--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

## 5. Real Troubleshooting (What Actually Happened)

These are real production lessons, not textbook steps:

1. **Missing NAT route:** Private RT 1b initially showed only S3 + local.
   Fix: Edit routes → Add 0.0.0.0/0 → NAT 1b.

2. **Key not found:** `Identity file not accessible` — key was in ~/Downloads,
   not ~. Fix: use full path ~/Downloads/nexapay-ex4-ssh-key.pem.

3. **SSH timeout — SG missing Port 22:** nexapay-vpc-sg allowed HTTP only.
   Fix: Add SSH 22 → My IP.

4. **SSH timeout — Bastion to Private blocked:** SG allowed SSH from laptop
   IP only, not from inside VPC. Fix: Add SSH 22 → 10.0.0.0/16
   (any EC2 inside VPC can SSH to any EC2 inside VPC).

5. **Typo 1 — VPC CIDR:** Typed 0.0.0/16 instead of 10.0.0.0/16 in SG.
   Fix: Delete and re-type 10.0.0.0/16.

6. **Typo 2 — Laptop IP:** Typed 158.72.169.251 instead of 154.72.169.251.
   Fix: Correct first octet to 154, Save rules.

7. **ISP IP changed after power failure:** `curl ifconfig.me` showed
   154.72.169.251, SG still had old IPs. Fix: Update SG SSH rule to
   current IP. Lesson: after a power cut, always re-check your public IP
   before debugging SSH.

**Architect habit:** When SSH hangs at `Connecting to ... port 22`
in `ssh -vvv`, it is Security Group / network, not key. When it says
`Permission denied (publickey)`, it is key.

## 6. Cleanup — Done Same Day

- [x] Terminated nexapay-vpc-public-1b-test
- [x] Terminated nexapay-vpc-private-1b-test
- [x] Deleted nexapay-nat-1b (Type `delete`)
- [x] Released NAT 1b Elastic IP → EIPs back to 0
- [x] KEPT: VPC, 4 Subnets, 4 Route Tables, IGW, SG, S3 Gateway Endpoint

**Cost control:** NAT 1b (~$0.045/hr) and its EIP were deleted the same
day. No running EC2s or NATs left from this exercise.

## 7. Why This Matters — Exam + Real Job

- **Exam:** "Design for high availability / fault tolerance" → 2 AZs,
  1 NAT per AZ, 1 Route Table per AZ. Single NAT = single point of failure.
- **ALB / RDS:** AWS requires 2 AZs to create an Application Load Balancer
  or RDS Multi-AZ. Ex 6 unlocks both for later modules.
- **Real bank:** One AZ outage must not take NexaPay down. Public 1b keeps
  serving, Private 1b keeps reaching out via its own NAT.

## 8. Next

- VPC Module: Ex 1-6 complete → VPC Redo (Ex 1-6 rebuild for mastery)
- Diagram v3: 2-AZ + Endpoints + numbered traffic flows
- Next module per SAA sprint to Jan 31, 2027
