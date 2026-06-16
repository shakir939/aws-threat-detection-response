# Automated Threat Detection & Response — AWS

## Overview
A fully automated security monitoring pipeline that detects threats in real-time and triggers automated response actions — no manual intervention required.

## Architecture
AWS Account Activity

↓

GuardDuty (threat detection)

↓

EventBridge (event routing)

↓

Lambda (auto-remediation + alerting)

↓

SNS (email notification)
Security Hub (centralized findings dashboard)

AWS Config (compliance monitoring)

## What I Built
- Enabled GuardDuty for continuous threat detection across the AWS account
- Enabled Security Hub with AWS Foundational Security Best Practices and CIS Benchmark standards
- Enabled AWS Config for configuration change tracking and compliance monitoring
- Built an EventBridge rule that captures GuardDuty findings in real-time
- Wrote a Lambda function that processes findings and triggers SNS alerts
- Configured SNS for email-based security alerting
- Tested the full pipeline using GuardDuty's sample findings generator

## Services Used
| Service | Purpose |
|---|---|
| GuardDuty | Continuous threat detection (API anomalies, malware, reconnaissance) |
| Security Hub | Centralized security findings and compliance scoring |
| AWS Config | Configuration change tracking and compliance rules |
| EventBridge | Event-driven trigger from GuardDuty to Lambda |
| Lambda | Automated finding processing and alert generation |
| SNS | Email notification delivery |
| IAM | Least privilege roles for Lambda |

## How It Works
1. GuardDuty continuously analyzes CloudTrail, VPC Flow Logs, and DNS logs for threats
2. When a finding is generated, EventBridge captures the event in real-time
3. EventBridge triggers the Lambda function with the finding details
4. Lambda parses the finding, determines severity, and formats an alert
5. Lambda publishes the alert to an SNS topic
6. SNS delivers the alert via email instantly

## Security Value
This demonstrates a core SOC (Security Operations Center) pattern — detect, alert, and respond automatically rather than relying on someone manually checking dashboards. In a real environment, the Lambda function could be extended to automatically isolate compromised resources, revoke IAM credentials, or block malicious IP addresses.

## Screenshots
### GuardDuty Findings
![GuardDuty](guardduty.png)

### Security Hub Dashboard
![Security Hub](security-hub.png)

### AWS Config
![Config](config.png)

### SNS Topic
![SNS](sns.png)

### Lambda Function
![Lambda](lambda.png)

### EventBridge Rule
![EventBridge](eventbridge.png)

### Email Alert Received
![Email Alert](email-alert.jpeg)
