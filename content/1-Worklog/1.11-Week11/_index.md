---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

**System Integration and Workshop Development**

* Work with the team to integrate LostLink components and check the demo.
* Update the architecture diagram, proposal and workshop documentation to reflect the AWS configuration within my Cloud & Infrastructure responsibilities.

### Tasks Completed During the Week

| Day | Tasks | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | - Integrate the team’s contributions and check the LostLink demo together.<br>- Review connections from the frontend hosted on Amplify to Cognito and API Gateway, along with the integrations between API Gateway and Lambda. | 14/12/2026 | 14/12/2026 | [Frontend and Backend Connectivity](../../5-workshop/5.8-frontend/5.8.2-connect-services/), [API Gateway Integration](../../5-workshop/5.7-api-gateway/5.7.1-api-gateway/) |
| Tuesday | - Update the architecture diagram and annotate each service’s role. Identify Sydney (`ap-southeast-2`) as the primary Region and Northern Virginia (`us-east-1`) as the location of the Amazon Bedrock endpoint.<br>- Help finalize the proposal and review estimated costs for each service. | 15/12/2026 | 15/12/2026 | [LostLink Architecture](../../5-workshop/5.1-workshop-overview/5.1.2-architecture/), [AWS Pricing Calculator](https://calculator.aws/) |
| Wednesday | - Compile the AWS settings for the Cloud & Infrastructure section of the workshop.<br>- Write instructions for creating IAM execution roles, attaching policies and configuring Amazon Cognito for sign-in and sign-out. | 16/12/2026 | 16/12/2026 | [IAM Execution Roles](../../5-workshop/5.3-iam/), [Amazon Cognito](../../5-workshop/5.4-cognito/) |
| Thursday | - Refine the instructions for configuring Lambda, connecting API Gateway routes to Lambda and setting up authentication.<br>- Work with the team to verify deployed resources and compile information on CloudWatch Logs, metrics and access permissions. | 17/12/2026 | 17/12/2026 | [AWS Lambda](../../5-workshop/5.5-lambda/), [API Gateway](../../5-workshop/5.7-api-gateway/), [Monitoring and Testing](../../5-workshop/5.9-monitoring-and-testing/) |
| Friday | - Consolidate the workshop materials and compare the AWS configuration with the architecture diagram and cost estimates.<br>- Prepare screenshots and review the workshop website’s content, links and structure.<br>- Compile the team’s integration, monitoring and testing notes, identifying areas where evidence is still missing. | 18/12/2026 | 18/12/2026 | [LostLink Workshop](../../5-workshop/), [Monitoring and Testing](../../5-workshop/5.9-monitoring-and-testing/) |

### Team Collaboration

* **My responsibilities (Cloud & Infrastructure):** Review AWS settings, permissions and costs. Write the infrastructure deployment guide.
* **Team collaboration:** Check integration points with the backend, AI and frontend team members while reviewing the demo and compiling documentation.

### Outcomes

* I updated the infrastructure details in the architecture diagram and compiled the configuration instructions for IAM, Cognito, Lambda and API Gateway.
* I collected the team’s observations and compared them with the workshop documentation. Features without sufficient evidence still require testing and verification.
