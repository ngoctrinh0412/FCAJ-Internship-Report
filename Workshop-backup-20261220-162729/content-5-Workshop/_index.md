---
title: "Workshop"
weight: 5
chapter: false
pre: "<b>5. </b>"
---

## LostLink – Intelligent Lost & Found Network using Multimodal AI on AWS

### Overview

Traditional lost-and-found workflows can be difficult because information is fragmented, item descriptions differ, and owners and finders may have trouble connecting.

This workshop guides the development of LostLink, a serverless AWS lost-and-found system with multimodal AI. It aims to support LOST/FOUND reports, text and image retrieval, automatic matching and notifications when a suitable candidate is found.

### Objectives

- Prepare the AWS Sydney environment and cost controls.
- Set up S3, DynamoDB, IAM and Cognito.
- Build Lambda, HTTP API and backend functionality.
- Integrate multimodal AI, retrieval and automatic matching.
- Configure WebSocket notifications if deployed by the team.
- Deploy the frontend on Amplify, test, monitor and clean up resources.

Procedures follow service dependencies, using a common workflow and resource-specific configuration for repeated operations.

{{< lostlink-warning >}}
🟨 **HIGHLIGHT LEGEND:** Yellow content flags configuration, data or results without sufficient evidence. Verify against the actual AWS Console and source code before finalizing the workshop. Historical values remain labeled; do not invent IDs, code or costs.
{{< /lostlink-warning >}}

Before creating resources, review [account access](5.1-workshop-overview/5.1.4-aws-services/) and [AWS Budgets](5.9-monitoring-and-testing/#budgets) to track costs.

### Contents

1. [System overview](5.1-workshop-overview/)
2. [Set up storage and database](5.2-storage-and-database/)
3. [Create and Configure IAM Execution Roles](5.3-iam/)
4. [Configure user authentication with Amazon Cognito](5.4-cognito/)
5. [Build AWS Lambda functions](5.5-lambda/)
6. [Build the multimodal AI system](5.6-multimodal-ai/)
7. [Configure Amazon API Gateway](5.7-api-gateway/)
8. [Build and deploy the frontend](5.8-frontend/)
9. [Monitor and test the system](5.9-monitoring-and-testing/)
10. [Resource cleanup](5.10-cleanup/)
