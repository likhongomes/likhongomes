---
layout: "project"
order: 7
title: "AWS Landing Zone VPC Subnet Expansion"
label: "Enterprise"
category: "cloud"
summary: "I coordinated a subnet expansion for shared VPC endpoints and traced deployed resources to their CloudFormation templates in GitLab."
technologies: [AWS Landing Zone, Amazon VPC, VPC Endpoints, Amazon EC2, AWS Lambda, AWS CloudFormation, GitLab, Infrastructure as Code]
workflow:
  mermaid: |
    %%{init: {"theme":"base","themeVariables":{"lineColor":"#8494a8","fontFamily":"Arial","fontSize":"15px"},"flowchart":{"padding":10,"nodeSpacing":20,"rankSpacing":24,"curve":"linear"}}}%%
    flowchart TD
        accTitle: Development subnet migration
        accDescr: The team moved resources in stages and checked for network interfaces before replacing the subnet through the Landing Zone pipeline.
        A["Inventory VPC resources"] --> T["Trace CloudFormation templates in GitLab"]
        T --> V["Locate the CIDR setting"]
        V --> B["Move noncritical resources"]
        B --> C["Pause production deployments"]
        C --> D["Remove remaining dependencies"]
        D --> E{"Any network interfaces left?"}
        E -->|Yes| F["Identify the owning resource"]
        F --> D
        E -->|No| G["Update the development CIDR"]
        G --> H["Replace subnet via ALZ pipeline"]
        H --> I["Rebuild affected resources"]
---

## The challenge

Our development and test environment mirrored the production AWS Landing Zone (ALZ), with a few configuration differences. One of those differences was the size of the subnet in the networking account that hosted shared VPC endpoints.

The original address range was sufficient when we set up the environment. As teams added AWS services, the subnet began running short of private IP addresses for new endpoints.

## My role

I coordinated the migration and helped build an inventory of the resources connected to the VPC. For each resource, I tracked down the CloudFormation template in GitLab that defined it. That gave us a way to look up the code we would need to rebuild resources after the cutover.

I also traced the VPC configuration to the CIDR variable we needed to update for the development environment. Locating that setting was important because development and production shared the same network design.

Over several weeks, we worked out which resources could move early and which needed to stay available until the maintenance window. I helped coordinate a temporary pause on production deployments while the team made the change in development and test.

## Why we replaced the subnet

Adding another subnet would have let us keep the existing resources in place. It would also have introduced a network layout unique to development, making it harder to use that environment to test changes intended for production.

The team chose to replace the existing subnet with a larger one. That decision meant more work during the cutover, but it kept the same subnet layout in both environments. We could express the capacity change through an existing configuration variable in the ALZ pipeline.

## The cutover

We moved noncritical resources ahead of time. During the maintenance window, we removed the remaining dependencies, including EC2 instances and Lambda functions that could tolerate an interruption in development.

**The final check was whether any elastic network interfaces (ENIs) remained in the subnet.** The resource inventory guided our planning, but checking the interfaces directly told us when the subnet was clear for replacement.

Once the subnet was clear, we updated the development subnet's CIDR block in configuration and ran the ALZ pipeline. The pipeline deleted the old subnet and provisioned its larger replacement. We then rebuilt the affected resources on the new subnet.

## Outcome

The larger address range gave the team room to add more VPC endpoints. Development and production retained the same network layout, and the team could continue managing subnet capacity through environment-specific configuration.
