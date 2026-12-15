---
layout: "project"
order: 3
title: "Cloud Security & Compliance Automation"
label: "Enterprise / 03"
category: "cloud"
summary: "Automated post-kernel-patch reboots across more than 1,000 EC2 instances using Systems Manager."
technologies: [Python, AWS Config, Lambda, AWS CDK, CloudFormation StackSets, Amazon SageMaker, AWS KMS, CloudWatch, Splunk]
# workflow: ["Kernel patch installed", "Systems Manager reboot", "EC2 runs updated kernel"]
---

## How it works

• Engineered automated security guardrails and remediation mechanisms across 300+ AWS accounts and multiple regions, enforcing enterprise security and compliance policies.

• Developed custom AWS Config rules backed by Python Lambda functions to extend compliance coverage beyond AWS-managed rules.

• Implemented security guardrails for Amazon SageMaker compilation and optimization jobs, enforcing AWS KMS encryption requirements for machine learning artifacts.

• Developed service-specific security controls for AWS Storage Gateway to enforce enterprise minimum TLS requirements.

• Implemented event-driven and scheduled remediation workflows to automatically correct noncompliant resource configurations, reducing manual security audits.

• Built reusable AWS CDK constructs and automated multi-account deployments through CloudFormation StackSets and AWS Landing Zone pipelines.

• Centralized compliance and remediation logs through CloudWatch and Splunk, improving troubleshooting and audit readiness.
