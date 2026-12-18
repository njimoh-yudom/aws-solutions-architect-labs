# NexaPay ALB + Auto Scaling Lab

## Goal
Make NexaPay highly available across two Availability Zones so one server or one AZ failure does not take the bank down.

## Architecture
- VPC: nexapay-vpc (10.0.0.0/16)
- Public subnet 1a: 10.0.1.0/24 (us-east-1a)
- Public subnet 1b: 10.0.3.0/24 (us-east-1b)
- Application Load Balancer: nexapay-alb (internet-facing, both public subnets)
- Target Group: nexapay-web-tg (HTTP 80, health check GET /)
- Auto Scaling Group: nexapay-web-asg (Desired 2, Min 2, Max 4)
- Launch Template: nexapay-web-template (Amazon Linux 2023, t3.micro, Apache via User Data)

Note: Lab places ASG instances in public subnets because NAT gateways were deleted for cost. Production design places web instances in private subnets behind the ALB, with NAT for outbound updates.

## What I Built
1. Created a fresh Launch Template with no subnet locked in, so the ASG can place instances in either AZ.
2. Created an empty Target Group with HTTP health checks on /.
3. Created an internet-facing ALB across public subnets in us-east-1a and us-east-1b, listener HTTP 80 forwarding to the target group.
4. Created an Auto Scaling Group attached to the target group, ELB health checks on, 300 second grace period.

## Test Results
- ALB DNS served traffic from both instances on refresh: ip-10-0-1-166 (1a) and ip-10-0-3-176 (1b). Load balancing proven.
- Terminated the us-east-1a instance manually.
- ALB continued serving from us-east-1b with no downtime.
- ASG automatically launched a replacement instance in us-east-1a within about 2 minutes. Self-healing proven.

## Key Lessons
- ELB is the family name. ALB is the Application Load Balancer for HTTP/HTTPS. NLB is for TCP/UDP extreme performance. GWLB is for firewall appliances. CLB is legacy.
- ALB requires subnets in at least two AZs.
- Launch Template must not lock a single subnet if the ASG spans AZs.
- Target Group health checks decide where traffic goes. Unhealthy targets get no traffic.
- ASG Desired/Min/Max: Max can never be less than Min.
- ELB health check grace period must allow User Data time to install Apache.

## Cleanup
- Delete Auto Scaling Group (terminates its instances)
- Delete Application Load Balancer
- Delete Target Group
- Launch Template kept for reuse (no cost)
