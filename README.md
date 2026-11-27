# AWS Security Monitoring & Incident Detection

## Project Overview

This project demonstrates the implementation of AWS security monitoring and incident detection for unauthorized API activity.

I configured AWS CloudTrail to capture account activity, integrated CloudTrail with Amazon CloudWatch Logs, created a metric filter to detect `AccessDenied` and `UnauthorizedOperation` events, configured a CloudWatch alarm, and integrated Amazon SNS for automated security notifications.

A restricted IAM test user was used to intentionally generate a denied IAM API request. The event was detected, investigated, and documented as a controlled security incident.

## Architecture

![Security Monitoring Architecture](architecture/15-security-architecture.png)

## Security Monitoring Workflow

**Unauthorized API Request → CloudTrail → CloudWatch Logs → Metric Filter → CloudWatch Alarm → SNS → Security Alert → Investigation**

## AWS Services Used

- AWS IAM
- AWS CloudTrail
- Amazon CloudWatch Logs
- CloudWatch Metric Filters
- CloudWatch Alarms
- Amazon SNS

## Technologies and Tools

- AWS CLI
- IAM least privilege
- JSON log analysis
- CloudWatch custom metrics
- Email notifications
- GitHub
- draw.io

## Implementation

### 1. Configured AWS CloudTrail

A CloudTrail trail was created to capture AWS management activity.

![CloudTrail Trail](screenshots/01-cloudtrail-trail.jpeg)

### 2. Integrated CloudTrail with CloudWatch Logs

CloudTrail events were delivered to a centralized CloudWatch Logs log group.

![CloudWatch Integration](screenshots/02-cloudtrail-cloudwatch-integration.jpeg)

### 3. Verified Centralized Logging

CloudTrail log streams were successfully received in CloudWatch Logs.

![CloudTrail Log Group](screenshots/03-cloudtrail-log-group.jpeg)

### 4. Created Unauthorized API Detection

A CloudWatch Logs metric filter was configured to detect `AccessDenied` and `UnauthorizedOperation` activity.

![Metric Filter](screenshots/04-unauthorized-api-metric-filter.jpeg)

### 5. Configured Amazon SNS

An SNS topic and confirmed email subscription were configured for security notifications.

![SNS Subscription](screenshots/06-security-sns-subscription.jpeg)

### 6. Configured the CloudWatch Alarm

A CloudWatch alarm monitored the custom `UnauthorizedAPICallCount` metric and triggered when at least one unauthorized API event was detected.

![Alarm Configuration](screenshots/08-security-alarm-condition.jpeg)

### 7. Generated a Controlled Unauthorized API Event

A restricted IAM test user intentionally attempted an unauthorized `iam:CreateUser` API request.

AWS correctly denied the request with an `AccessDenied` error.

![Access Denied Event](screenshots/10-access-denied-event.jpeg)

### 8. Investigated the Security Event

CloudTrail and CloudWatch Logs were used to investigate the denied API request.

![CloudTrail Investigation](screenshots/11-cloudtrail-incident-investigation.jpeg)

![CloudTrail Investigation](screenshots/11-cloudtrail-incident-investigation-json.jpeg)

![CloudWatch Security Event](screenshots/12-cloudwatch-security-event.jpeg)

![CloudWatch Security Event](screenshots/12-cloudwatch-security-event-1.jpeg)

### 9. Security Alarm Triggered

The custom security metric caused the CloudWatch alarm to transition from OK to ALARM.

![Alarm Triggered](screenshots/13-security-alarm-triggered.jpeg)

### 10. Automated Security Notification

Amazon SNS executed the configured security notification when the alarm entered ALARM.

![Security Alert Email](screenshots/14-security-alert-email.jpeg)

## Incident Documentation

A detailed incident report documents the detection, investigation, alerting, and validation workflow.

[View Incident Report](incident-report.md)

## Security Controls Demonstrated

- Least-privilege IAM access
- Centralized AWS activity logging
- Unauthorized API detection
- CloudWatch log analysis
- Custom security metrics
- Automated alarm generation
- SNS security notifications
- Incident investigation
- Post-event validation

## Key Takeaways

Through this project I gained hands-on experience with:

- AWS CloudTrail
- CloudWatch Logs
- Metric filters
- Custom CloudWatch metrics
- CloudWatch alarms
- Amazon SNS
- IAM authorization failures
- AWS CLI
- Security event investigation
- Incident documentation

## Business Value

Centralized logging and automated security monitoring allow cloud teams to identify suspicious or unauthorized AWS activity quickly.

Combining CloudTrail, CloudWatch, and SNS creates a repeatable detection and alerting workflow that improves visibility and reduces the time required to investigate potentially unauthorized activity.

## Skills Demonstrated

`AWS` `CloudTrail` `CloudWatch` `IAM` `SNS` `Security Monitoring` `Incident Detection` `Log Analysis` `AWS CLI` `Least Privilege` `Incident Response`
