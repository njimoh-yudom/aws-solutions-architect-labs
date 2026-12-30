# AWS Monitoring with CloudWatch, SNS and Dashboard — NexaPay Lab

## Overview
Built an EC2 CPU monitoring and alerting pipeline for the NexaPay project: CloudWatch watches CPUUtilization, an alarm evaluates a threshold, SNS delivers an email alert, and a dashboard visualizes CPU history. Lab was performed, verified, and fully cleaned up in the same session.

## Architecture
EC2 (nexapay-monitor-test) -> CloudWatch Metric (CPUUtilization) -> CloudWatch Alarm (nexapay-cpu-high) -> SNS Topic (nexapay-alerts) -> Email (Gmail)
CloudWatch Dashboard (nexapay-dashboard) visualizes the same metric.

See Diagram-11-Monitoring.png and Diagram-11-Monitoring-Notes.md.

## Resources Built
| Resource | Name / ID | Configuration |
|---|---|---|
| EC2 instance | nexapay-monitor-test / i-0ebc983e3931eece1 | t3.micro, 2 vCPU, us-east-1a, detailed monitoring enabled |
| Private / Public IP | 10.0.1.30 / 13.219.224.3 | Public IP mapped at Internet Gateway via NAT |
| SNS topic | nexapay-alerts | Standard, Email subscription confirmed |
| CloudWatch alarm | nexapay-cpu-high | CPUUtilization, Average, Period 1 minute, Static, Greater than 50, 1 out of 1 datapoints, In alarm -> SNS |
| Dashboard | nexapay-dashboard | Line widget, CPUUtilization Percent |

## Steps Performed
1. Launched EC2 with detailed monitoring (1-minute metrics).
2. Connected via SSH to the public IP using a .pem key with 400 permissions. Prompt showed private hostname ip-10-0-1-30.
3. Verified identity and capacity inside the instance with hostname and nproc (2).
4. Created SNS Standard topic and confirmed the email subscription before creating the alarm.
5. Created CloudWatch alarm by selecting EC2 > Per-Instance Metrics > CPUUtilization for the specific InstanceId. Metric search does not support EC2 name tags.
6. Generated CPU load inside EC2. One busy core of two produced 50 percent, which did not breach a Greater than 50 threshold.
7. Added a second timed load (timeout 180). Alarm datapoint reached 74.62, state changed OK -> ALARM, SNS email was delivered.
8. Created and saved a dashboard line widget showing idle, 50 percent plateau, spike, and recovery.
9. Stopped load, verified no stress process remained, then cleaned up.

## Key Lessons
- Metric = number watched; Dimension = which resource; Statistic = how readings are aggregated; Period = bucket size; Threshold = breach line.
- Alarm states: OK, ALARM, INSUFFICIENT_DATA.
- SNS email subscriptions must be confirmed before delivery.
- EC2 memory utilization is not a default CloudWatch metric; it requires the CloudWatch Agent.
- Detailed monitoring provides 1-minute metrics; basic monitoring provides 5-minute metrics.
- A dashboard must be explicitly saved.
- Greater than 50 is not breached by exactly 50.

## Verification
- Alarm email received: datapoint 74.62 > threshold 50.0, 1 out of 1 datapoints, period 60 seconds.
- Dashboard graph showed idle near 0, flat 50 percent, spike about 79.86 percent, then recovery.

## Cleanup
Deleted alarm, dashboard, and SNS topic. Terminated EC2 instance. Retained shared VPC and security group for subsequent labs. No lab resources left running.

## Skills Demonstrated
Amazon EC2, SSH key management, VPC public/private IP addressing and NAT, Amazon CloudWatch metrics/alarms/dashboards, Amazon SNS pub/sub alerting, Linux process management, cost-conscious cleanup.
