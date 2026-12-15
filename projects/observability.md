---
layout: "project"
order: 2
title: "Enterprise Observability & Centralized Logging Platform"
label: "Enterprise / 02"
category: "cloud"
summary: "Multi-account log ingestion architecture connecting CloudWatch to Splunk through Kinesis Data Firehose."
technologies: [Amazon Data Firehose, CloudWatch, S3, SQS, Splunk, AWS KMS, IAM, CloudFormation StackSets]
workflow:
  image: /asset/observability.png
  alt: CloudWatch Logs flow through Firehose to encrypted S3. Splunk polls SQS for notifications and retrieves logs from S3.
---

## How it works

• Led the architecture, development, and delivery of a centralized logging platform across 300+ AWS accounts and multiple AWS regions,
collaborating with a cross-functional engineering partner to enable enterprise-wide observability.

• Designed and deployed approximately 4,800 Amazon Data Firehose delivery streams using CloudFormation StackSets and AWS Landing Zone
pipelines to automate distributed log ingestion.

• Engineered an event-driven logging architecture leveraging Amazon S3 event notifications and SQS to enable asynchronous log ingestion into
Splunk for centralized querying and analysis.

• Developed reusable CloudFormation templates for CloudWatch Logs subscription filters, enabling developers to independently onboard
application logs without provisioning custom ingestion infrastructure.

• Implemented AWS KMS encryption and resource-specific, least-privilege IAM policies to secure log storage and access across AWS
environments.

• Implemented retry mechanisms and dead-letter queues (DLQs) to improve fault tolerance and facilitate recovery from log processing failures.

• Established CloudWatch monitoring for log delivery performance and pipeline health, supporting proactive troubleshooting and operational
reliability.
