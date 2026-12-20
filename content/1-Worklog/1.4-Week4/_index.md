---
title: "Week 4 Worklog"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

**Modernize – Application Modernization and Serverless Architecture**

* Analyze how to break a monolithic application into services organized by business function.
* Distinguish direct request handling from event-driven processing.
* Study frontend connectivity, user authentication and data storage in serverless applications.

### Tasks Completed During the Week

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | **Application modernization and microservices architecture** <br> - Examine the characteristics and limitations of monolithic architecture. <br> - Study the process of migrating a Java Spring Boot application to AWS. <br> - Learn how to separate an application into independent microservices by business function. <br> - Review how to restructure data and workflows across services. | 26/10/2026 | 26/10/2026 | [Application Migrate Monolith](https://000050.awsfcaj.com/) <br> [Create a Microservice](https://000052.awsfcaj.com/) <br> [Data and Workflow Restructuring](https://000053.awsfcaj.com/) |
| Tuesday | **Event-driven architecture and business workflow orchestration** <br> - Distinguish synchronous from asynchronous communication between microservices. <br> - Study event-driven architecture. <br> - Compare Amazon SQS message queues with the Amazon SNS publish/subscribe model. <br> - Examine how AWS Step Functions uses state machines to coordinate business tasks. | 27/10/2026 | 27/10/2026 | [Microservices Messaging and Eventing](https://000054.awsfcaj.com/) <br> [Order Processing with SQS and SNS](https://000083.awsfcaj.com/) <br> [AWS Step Functions](https://000047.awsfcaj.com/) |
| Wednesday | **Serverless backend development and API integration** <br> - Study the principles of serverless architecture. <br> - Explore how AWS Lambda interacts with Amazon S3 and Amazon DynamoDB. <br> - Learn how to build a backend API with Amazon API Gateway. <br> - Compare REST and GraphQL APIs. <br> - Review how AWS AppSync supports GraphQL API development. | 28/10/2026 | 28/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/) <br> [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) <br> [Frontend and API Gateway](https://000079.awsfcaj.com/) <br> [AWS AppSync](https://000086.awsfcaj.com/) |
| Thursday | **Frontend development and user authentication** <br> - Study single-page application (SPA) architecture. <br> - Explore how API Gateway connects the frontend to the backend. <br> - Review Amazon Cognito, user pools and app clients. <br> - Study user registration, sign-in and authentication. <br> - Learn how to integrate authentication and control API access. | 29/10/2026 | 29/10/2026 | [Single Page Application](https://000055.awsfcaj.com/) <br> [Frontend and API Gateway](https://000079.awsfcaj.com/) <br> [Amazon Cognito](https://000081.awsfcaj.com/) |
| Friday | **Serverless deployment and architecture review** <br> - Explore the AWS Serverless Application Model (SAM). <br> - Study the structure of a SAM template and how it defines resources. <br> - Review how to package, deploy and update serverless applications. <br> - Summarize how Lambda, API Gateway, Cognito, S3 and DynamoDB work together. <br> - Review criteria for selecting an architecture and procedures for cleaning up unused resources. | 30/10/2026 | 30/10/2026 | [AWS SAM](https://000080.awsfcaj.com/) <br> [AWS CloudFormation](https://000037.awsfcaj.com/) <br> [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Week 4 Outcomes:

* **Architecture:** I learned to distinguish monoliths from microservices, synchronous from asynchronous communication, and SQS queues from the SNS publish/subscribe model.
* **Backend:** I learned how API Gateway forwards requests to Lambda and how Lambda accesses S3 and DynamoDB. The LostLink design stores images separately from report details.
* **Authentication and deployment:** I learned how Cognito user pools, app clients and API permissions work, how a SAM template is structured and how to package an application.

### References

* [Application Migrate Monolith](https://000050.awsfcaj.com/)
* [Create a Microservice](https://000052.awsfcaj.com/)
* [Data and Workflow Restructuring](https://000053.awsfcaj.com/)
* [Microservices Messaging and Eventing](https://000054.awsfcaj.com/)
* [Order Processing with SQS and SNS](https://000083.awsfcaj.com/)
* [AWS Step Functions](https://000047.awsfcaj.com/)
* [AWS Lambda](https://000022.awsfcaj.com/)
* [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/)
* [Frontend and API Gateway](https://000079.awsfcaj.com/)
* [AWS AppSync](https://000086.awsfcaj.com/)
* [Single Page Application](https://000055.awsfcaj.com/)
* [Amazon Cognito](https://000081.awsfcaj.com/)
* [AWS SAM](https://000080.awsfcaj.com/)
* [AWS CloudFormation](https://000037.awsfcaj.com/)
* [First Cloud Journey](https://cloudjourney.awsfcaj.com/)
* [Lambda Function Configuration](../../5-workshop/5.5-lambda/)
* [AWS WAF](https://000026.awsfcaj.com/)
* [SSL for Serverless Application](https://000082.awsfcaj.com/)
* [IAM Execution Roles](../../5-workshop/5.3-iam/)
