# Solutions Architect Rules - Real-World Habits (Not AWS Docs)

**Owner:** Njimoh Yudom | **Account:** 961341527302
**Version:** v1 - EC2 Module Complete
**Last Updated:** Dec 13, 2026
**Rule:** Every time we learn a "in real life..." habit, add 1 rule here. One line + Why + NexaPay example. Keep it short - this is what you quote in interviews.

---

## VPC / Networking

**Rule 1: Delete Default VPC, build Custom VPC first.**
Why: Default VPC is shared layout, all subnets public, you don't control CIDR / routing. Production never runs in Default VPC.
NexaPay: Default VPC used for EC2 Ex 2-8 learning only. Real NexaPay VPC = nexapay-vpc 10.0.0.0/16, Public 10.0.1.0/24, Private 10.0.2.0/24.

**Rule 2: Never put a Database in a Public Subnet.**
Why: Public Subnet = has route to Internet Gateway + Public IP. DB with Public IP will be found and brute-forced.
NexaPay: DB / App servers -> Private Subnet only. Web servers -> Public Subnet only. Web talks to DB, internet never talks to DB directly.

**Rule 3: NAT Gateway - Create, Test, Delete Same Day (in labs).**
Why: NAT costs ~$32/month even if idle. In production it's needed, in labs it's a money leak.
NexaPay: VPC Ex 3 - create NAT, test Private EC2 can reach internet, delete NAT immediately.

## EC2 / Compute

**Rule 4: Never hardcode AMI / SG / Subnet IDs in production.**
Why: AMI IDs change monthly, SG/Subnet IDs change per account/region. Hardcoded IDs break when you move env/region.
NexaPay: Learning used ami-0f293769d5acd59b0, sg-01261ff2fafa2dc4d. Production uses Launch Templates + SSM Parameter Store (resolve:ssm:/aws/service/ami-amazon-linux-latest/...) + Terraform where names resolve to IDs automatically.

**Rule 5: Private IP assigned instantly, Public IP after running.**
Why: Explains why pending EC2 shows Private IP but empty Public IP/DNS.
NexaPay: Ex 8 - pending JSON showed PrivateIp 172.31.8.127, PublicDnsName empty. After running, Public IP 44.200.32.249 appeared.

**Rule 6: EIP must be Released, not just Disassociated.**
Why: Disassociate detaches but still charges ~$3.60/month for idle EIP. Release returns it to AWS pool and stops charge.
NexaPay: Ex 7 - Disassociate + Release + Terminate = 0 EIPs, $0 charge.

## Cost / Cleanup

**Rule 7: After every lab, check 5 things: EC2, EIP, NAT, Volumes, Snapshots.**
Why: Terminated EC2 does not auto-delete EIP, NAT, unattached Volumes, Snapshots. Those keep charging.
NexaPay: EC2 Module cleanup = 0 Running EC2, 0 EIPs, 0 NAT, 0 extra Volumes/Snapshots.

**Rule 8: `aws configure` is your badge, not your room numbers.**
Why: configure sets identity + region only. It does NOT set AMI/SG/Subnet. You still pass those per command / template.
NexaPay: Even after aws configure, run-instances still needed --image-id, --security-group-ids, --subnet-id.

## Investigation / Troubleshooting

**Rule 9: Describe / List / Get = Investigate. Run / Create / Terminate = Do.**
Why: 90% of SA job is Investigate first, then fix. Never fix before you prove what's broken.
NexaPay: See aws-investigation-playbook.md for Investigate commands. See my-aws-commands.txt for Do commands.

**Rule 10: When something breaks, check in this order: Identity -> SG -> Route -> IAM Role -> Logs.**
Why: Most failures are one of these 5. Checking in order saves hours.
NexaPay: SSH fails? Check SG SSH rule first. EC2 can't read S3? Check IAM Role + Bucket Policy. curl hangs? Check VPC Endpoint / NAT.

---

## What To Add Next

- [ ] VPC Module: Public vs Private Route Tables, IGW vs NAT, VPC Endpoints vs NAT
- [ ] IAM Module: Least Privilege, Roles vs Users, AssumeRole / STS
- [ ] RDS Module: Multi-AZ, Read Replicas, Private Subnet only
- [ ] S3 Module: Bucket Policy vs IAM Policy, Versioning, Lifecycle
- [ ] Interview Rules: How to answer "Design NexaPay VPC" in 2 minutes

*End of v1 - Add 1 rule per lesson. Never rewrite whole file.*
