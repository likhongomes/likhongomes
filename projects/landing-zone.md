---
layout: "project"
order: 1
title: "Distributed AWS Infrastructure Regression Testing Framework"
label: "Enterprise / 01"
category: "cloud"
summary: "Led the architecture and development of a self-service AWS regression testing platform as the primary developer, coordinating engineering contributions across approximately 40 AWS resource types and implementing two layers of parallelization (GitLab CI matrix and Ansible asynchronous execution) to reduce runtime by over 60% and enable new test development within one business day."
technologies: [Python, AWS, GitLab CI/CD, CloudFormation, Amazon EC2, Amazon ECS, AWS Fargate, Ansible, IAM, Amazon S3, Amazon RDS, AWS KMS, Asynchronous]
workflow:
  mermaid: |
    %%{init: {"theme":"base","themeVariables":{"lineColor":"#94a3b8","fontFamily":"Arial","edgeLabelBackground":"#ffffff"},"flowchart":{"subGraphTitleMargin":{"top":4,"bottom":36},"nodeSpacing":20,"rankSpacing":40}}}%%
    flowchart TD
        accTitle: System Architecture
        A[Deployment Engine] --> B[GitLab CI Matrix]
        T[Standalone Trigger] --> R

        subgraph PIPELINES["~40 Resource Pipelines · Up to 20 Concurrent"]
            direction LR
            C[EC2]
            D[Lambda]
            E[S3]

            subgraph RDS["RDS Pipeline"]
                direction TB
                AS[Ansible Async]
                AS --> M[MySQL]
                AS --> P[PostgreSQL]
                M --> J[RDS Results]
                P --> J
            end

            G["•••"]
        end

        B --> R[Resource Pipeline Execution]
        R --> PIPELINES
        A -. Clone .-> F[Foundation Repository]
        PIPELINES -. Clone .-> F
        PIPELINES --> H{Trigger Type}
        H -->|Standalone| I[Individual Email Report]
        H -->|Orchestrated| K[(Amazon S3)]
        K --> Q[Deployment Engine Aggregation]
        Q --> L[Consolidated Email Report]

        classDef primary fill:#2563eb,stroke:#1d4ed8,color:#fff
        classDef secondary fill:#475569,stroke:#334155,color:#fff
        classDef async fill:#7c3aed,stroke:#6d28d9,color:#fff
        classDef report fill:#059669,stroke:#047857,color:#fff
        classDef decision fill:#fef3c7,stroke:#f59e0b,color:#92400e
        classDef resource fill:#dbeafe,stroke:#93c5fd,color:#1e3a8a

        class A,B,R,T primary
        class F secondary
        class AS,M,P,J async
        class K,Q,L,I report
        class H decision
        class C,D,E,G resource

        style PIPELINES fill:#eff6ff,stroke:#93c5fd,color:#1e3a8a
        style RDS fill:#f5f3ff,stroke:#a78bfa,color:#5b21b6
---

## Project highlights

- **Caught a production risk.** The tests flagged a misconfigured S3 bucket policy during development.
- **Led framework development.** I built the core infrastructure and coordinated testing across AWS Regions and environments.
- **Made tests reusable.** Shared Ansible roles let engineers add tests for a new AWS service in a few hours to one business day.
- **Cut database setup time in half.** Provisioning MySQL and PostgreSQL in parallel took about 20 minutes instead of 40.
- **Simplified troubleshooting.** Engineers could rerun a single failed resource pipeline and get an email with the failure reason.
- **Tested AWS Fargate.** I ran a GitLab CI job in a Fargate task to explore ways to free up the shared EC2 runner. [Read the case study](#fargate-case-study).

## Performance metrics

| Metric | Result |
| --- | --- |
| Resource coverage | About 40 repositories |
| Concurrent pipelines | Up to 20 |
| Runtime reduction | More than 60% |
| Full suite | Under 1 hour |

<!-- report -->

## The challenge

Every AWS Landing Zone (ALZ) upgrade introduced the possibility of unintended changes to the developer experience. New or modified security guardrails, compliance policies, and infrastructure controls could inadvertently prevent developers from provisioning, configuring, or deleting AWS resources using existing deployment templates.

We needed a reliable and repeatable way to validate the Landing Zone after every upgrade by simulating real-world developer workflows. The objective was to ensure that developers could continue deploying and managing AWS resources without modifying their existing infrastructure code.

To address this, I developed an automated regression testing framework that replicated the resource deployment and teardown lifecycle across multiple AWS accounts, Regions, and environments, enabling engineers to identify breaking changes before they reached production.

## System architecture

The Deployment Engine orchestrates the suite. Each resource repository owns its GitLab CI pipeline and resource-specific CloudFormation code. The Foundation repository stores shared code and configuration. The engine and resource pipelines clone it during their Prelude stages.

The dashed arrows show which pipelines clone the Foundation repository. It never triggers a pipeline. The S3 resource test and the S3 bucket used for suite reports serve separate purposes.

I built reusable Ansible roles and wrappers for CloudFormation stack operations, log collection, data processing and reporting. With this toolkit, engineers could add tests for a newly approved AWS service in a few hours to one business day.

## How a resource test works

Every resource repository follows the same five stages, whether an engineer starts it directly or the Deployment Engine triggers it.

| Stage | What happens |
| --- | --- |
| 1. Prelude | Clone the Foundation repository and load shared modules, test variables and the configuration for the target AWS account and Region. |
| 2. Deploy | Run `build-pb.yaml` to create IAM roles first, then deploy the resource stacks using those roles. Save stack outputs, successes and failures to `build_output` in JSON format. |
| 3. Destroy | Run `delete-pb.yaml` to read the build results and reverse the dependency order. Delete resource stacks before IAM roles and record the cleanup results in `destroy_output`. |
| 4. Generate report | Use Python to combine deployment and cleanup results into `<resource_name>_test.json`. |
| 5. Deliver results | For a standalone run, email engineering directly. For a suite run, upload the report and logs to the centralized S3 bucket. |

### Passing dependencies between stacks

I used a shared Ansible module that wraps CloudFormation stack deployment and collects each stack’s outputs in a running list. Later deployments can retrieve an IAM role ARN, a KMS key ID or another resource identifier from that list.

For example, once the pipeline creates an IAM role, the next stack can use its ARN. During cleanup, the pipeline removes the dependent resources while the role is still available. Recording both stages lets engineers distinguish a provisioning failure from a cleanup failure.

## Where the time savings came from

### Across repositories

The Deployment Engine uses a GitLab CI matrix to trigger up to 20 resource pipelines concurrently. These jobs ran on a shared EC2 instance. Independent tests can make progress while slower services provision their resources. The engine waits for all child pipelines to finish before generating the suite report.

### Within a repository

The RDS pipeline provisions one MySQL instance and one PostgreSQL instance. Once their shared prerequisites are ready, neither database depends on the other. I used Ansible asynchronous tasks to start both builds and collect their results before cleanup.

| RDS provisioning | Approximate elapsed time |
| --- | ---: |
| Sequential builds | 40 minutes |
| Concurrent builds | 20 minutes |

These estimates cover database provisioning only. The full-suite runtime includes setup, deployment, teardown and reporting across all resource pipelines.

### Keeping overlapping runs separate

I included the GitLab pipeline ID in each resource name so overlapping runs could create distinct resources. GitLab passed build and cleanup artifacts between jobs through object storage. This let downstream jobs retrieve stack outputs without a shared local disk.

## How engineers receive results

**Standalone run.** An engineer investigating an EC2 issue can run just the EC2 repository. The shared Python script emails the engineering group directly with the overall status, resource outcomes and failure reasons. This path bypasses the centralized S3 report bucket.

**Full suite.** During Prelude, the Deployment Engine checks for the account’s report bucket and creates it if needed. After all child pipelines finish, the engine reads their reports from S3 and runs the same Python reporting script to send one consolidated email.

## Case study: AWS Fargate and the shared GitLab runner
{: #fargate-case-study }

The AWS account had one EC2-hosted GitLab runner with a limit of 20 concurrent jobs. When the regression suite occupied all 20 slots, other developers’ deployments queued. CPU, memory and disk usage also reached capacity. Under that load, **a Lambda deployment that usually took two minutes sometimes took 15**.

I wanted developers to be able to deploy during a regression run and to support overlapping suites. Increasing concurrency on an already saturated host would put more pressure on the same resources.

### Testing on-demand capacity

I considered moving to a larger EC2 instance. The existing host cost about $50 per month, and I estimated that upgrading it could roughly double that cost. Because demand peaked during regression runs, I explored running each CI job in a separate Fargate task that would release its compute capacity when the job finished.

**What I verified.** I configured GitLab CI to schedule and run a job on Fargate. This confirmed that the runner could launch a task and execute the job inside its container.

**Where the prototype stopped.** The task lacked the IAM permissions needed to deploy a CloudFormation stack. My next step was to configure a dedicated ECS task role and verify deployment and teardown end to end. I would then run overlapping suites alongside developer jobs and compare queue time, deployment latency and cost per suite against the EC2 baseline.

I did not measure the prototype’s effect on queue times or costs.

### Elastic CI/CD Infrastructure

```mermaid
%%{init: {"theme":"base","themeVariables":{"lineColor":"#94a3b8","fontFamily":"Arial","edgeLabelBackground":"#ffffff"},"flowchart":{"subGraphTitleMargin":{"top":4,"bottom":36},"nodeSpacing":20,"rankSpacing":40}}}%%
flowchart TD
    accTitle: Elastic GitLab CI Infrastructure

    A[Regression Suite A] --> Q
    B[Regression Suite B] --> Q
    C[Developer Pipelines] --> Q

    Q[GitLab CI Job Queue]
    Q --> R[GitLab Runner Manager]
    R -->|RunTask| F[AWS Fargate]

    subgraph ECS["Amazon ECS · On-Demand Compute"]
        direction LR

        T1[EC2 Test Job]
        T2[RDS Test Job]
        T3[Lambda Test Job]
        T4[Developer Job]
        T5["•••"]
    end

    F --> ECS

    S[(GitLab Artifact Storage)] <-->|Upload / Download| ECS

    IAM[Task IAM Role] -. Permissions .-> ECS

    ECS -. Deploy / Destroy .-> CF[AWS CloudFormation]

    ECS --> X[Task Completion]
    X --> Y[Compute Released]

    classDef primary fill:#2563eb,stroke:#1d4ed8,color:#fff
    classDef secondary fill:#475569,stroke:#334155,color:#fff
    classDef compute fill:#ea580c,stroke:#c2410c,color:#fff
    classDef task fill:#dbeafe,stroke:#93c5fd,color:#1e3a8a
    classDef success fill:#059669,stroke:#047857,color:#fff
    classDef planned fill:#f5f3ff,stroke:#8b5cf6,color:#5b21b6,stroke-dasharray:5 5

    class A,B,C,Q primary
    class R,S secondary
    class F compute
    class T1,T2,T3,T4,T5 task
    class X,Y success
    class IAM,CF planned

    style ECS fill:#eff6ff,stroke:#93c5fd,color:#1e3a8a
```

*Proposed architecture for elastic CI/CD execution. Fargate job
scheduling and execution were successfully validated through a
working proof of concept. IAM integration and end-to-end
CloudFormation deployment remained in progress.*

## Outcome

Parallelizing GitLab pipelines and Ansible tasks on EC2 cut the full suite’s runtime by **more than 60%, from several hours to under an hour**, giving engineers feedback on a Landing Zone change several hours sooner. When a resource fails, engineers can rerun that repository independently. The shared Foundation repository also gives maintainers one place to update common deployment, teardown and reporting logic for subsequent runs.
