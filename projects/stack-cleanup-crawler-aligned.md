---
layout: "project"
order: 2
title: "AWS CloudFormation Stack Cleanup Crawler"
label: "Enterprise / 05"
category: "cloud"
summary: "I built a reusable GitLab CI tool that cleaned up 100+ AWS CloudFormation stacks in one run. It uses configurable tags to find stacks, skips deployments in progress and runs cleanup pipelines in parallel."
technologies: [Python, Boto3, GitLab CI/CD, AWS CloudFormation, Ansible, IAM, Amazon S3, Amazon VPC]
workflow:
  mermaid: |
    %%{init: {"theme":"base","themeVariables":{"lineColor":"#8494a8","fontFamily":"Arial","fontSize":"15px"},"flowchart":{"padding":10,"nodeSpacing":20,"rankSpacing":24,"curve":"linear"}}}%%
    flowchart TD
        accTitle: Scheduled and on-demand stack cleanup
        accDescr: The crawler skips active deployments, runs parallel cleanup jobs and combines their S3 logs into one email.
        weekend["Weekend schedule"] --> scan["Find tagged stacks"]
        manual["Manual run"] --> scan
        scan --> check{"Deploying?"}
        check -->|Yes| skip["Skip stack"]
        check -->|No| match["Match repo and run ID"]
        match --> trigger["Parallel cleanup jobs"]
        trigger --> role["Restore IAM roles only"]
        role --> remove["Delete stacks, then roles"]
        remove --> report["S3 logs to email report"]
        classDef control fill:#2155a5,stroke:#194788,color:#fff
        classDef recovery fill:#6941b5,stroke:#553294,color:#fff
        classDef output fill:#047857,stroke:#065f46,color:#fff
        classDef caution fill:#fef3c7,stroke:#b45309,color:#78350f
        class weekend,manual,scan,match control
        class check,skip caution
        class trigger,role,remove recovery
        class report output
---

<style id="crawler-page-alignment">
body:has(#crawler-page-alignment) :is(section,article,div,header):has(h1):has(.mermaid) {
  align-items: start !important;
}
body:has(#crawler-page-alignment) :is(h1, div:has(h1), section:has(h1), header:has(h1), article:has(h1)) {
  align-self: start !important;
}
body:has(#crawler-page-alignment) h1 {
  font-size: clamp(2rem, 4.15vw, 3.75rem);
  letter-spacing: -0.045em;
  line-height: 1.06;
}
body:has(#crawler-page-alignment) .mermaid {
  margin: 0 auto;
  background: transparent;
}
body:has(#crawler-page-alignment) .mermaid svg {
  display: block;
  margin-inline: auto;
  max-width: 100%;
  height: auto;
}
</style>

## Project highlights

- **Cleaned up 100+ stacks in one run.** I used Python and Boto3 to identify leftover stacks and trigger their GitLab cleanup pipelines concurrently.
- **Reduced the risk of interrupting developers.** The crawler skipped stacks being deployed and ran on weekends, when development activity was typically low.
- **Restored missing permissions.** I added an Ansible cleanup mode that rebuilt only the IAM roles required for teardown.
- **Made cleanup reusable.** Configurable tag filters let engineers target other projects that follow the same tagging and cleanup conventions.

<!-- report -->

## The challenge

Consider an ElastiCache resource still stabilizing when teardown begins. If deletion fails but the pipeline removes its IAM role, the next cleanup attempt lacks the permissions it needs.

Cancelled pipelines, timeouts, AWS throttling, policy changes and unfinished development runs also left stacks behind. Unused resources continued to incur charges, and some held private IP addresses until the VPC subnets ran out of available addresses. That could block the next regression run.

## Why a normal rerun missed the stack

I had included the GitLab pipeline ID in each stack name so concurrent tests could create distinct resources. A fresh pipeline received a new ID, so its cleanup stage targeted a different set of stack names.

I had also made the ID overridable. An engineer could open the original repository, supply the earlier ID and let the pipeline recreate the missing IAM role and perform teardown. That worked for one or two stacks. With potentially hundreds left behind, finding and rerunning the right pipelines became the bottleneck.

## How the crawler finds the right pipeline

When I built the regression framework, I tagged each stack with the information a future cleanup process would need.

| Stack tag | How the crawler uses it |
| --- | --- |
| `env=regression` | Selects regression stacks for this use case. Engineers can change the tag filters for other projects. |
| `project_id` | Identifies the GitLab repository that owns the stack. |
| `pipeline_id` | Reconstructs the original stack names during cleanup. |

I built Stack Cleanup Crawler as a separate GitLab repository with five stages.

1. **Prelude.** Load account and Region configuration from the shared Foundation repository.
2. **Repository inventory.** Discover regression repositories and save their URLs. Refreshing the inventory on every run includes newly added tests.
3. **Stack discovery.** Use Python and Boto3 to find stacks matching the configured tags, skip deployments in progress and collect the remaining project and pipeline IDs.
4. **Cleanup orchestration.** Match each project ID to its repository URL, launch downstream pipelines concurrently in cleanup mode and pass each its original pipeline ID as an override. Wait for all pipelines to finish.
5. **Reporting.** Collect deletion logs from the central S3 bucket and reuse the regression framework’s Python reporting code to email the requester a consolidated summary.

## Restoring permissions without rebuilding resources

The existing Ansible playbook, `build-pb.yaml`, deployed IAM roles first and test resources second. It could skip a stack that still existed, but it would also recreate anything that had already been deleted. For example, recovering one remaining resource could bring back a KMS key or S3 bucket that the previous cleanup had successfully removed.

I introduced an `automation` variable to control which build tasks could run.

| Mode | Build behavior |
| --- | --- |
| `regression` | Build IAM roles, then provision the test resources. |
| `cleanup` | Run only build tasks for stacks whose names contain `iam`, following the framework’s IAM stack naming convention. |

The resource pipeline could then use its existing teardown logic to remove the remaining resources before deleting the IAM roles. This kept service-specific cleanup logic in the repositories that already maintained it.

## Scheduling and reuse

I scheduled routine cleanup for weekends, when developers were less likely to be running tests. Engineers could also start a run on demand. In either case, the crawler checked deployment status before selecting a stack for cleanup.

I made the tag filters configurable so teams could target stacks outside the regression environment. For the workflow described here, the crawler still needs enough metadata to identify the owning repository and the original run, plus a downstream pipeline that supports cleanup.

## Outcome

In one run, I removed **100+ CloudFormation stacks**. Engineers could review the results in one email without opening each repository to rerun its pipeline. Successful deletions freed private IP addresses and stopped further charges for the unused resources they removed.
