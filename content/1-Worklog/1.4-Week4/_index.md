
---
title: "Week 4 Worklog"
date: 2026-10-22
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Explore traditional application modernization strategies on AWS.
* Study the transformation of Java Spring Boot applications from monolithic architectures to microservices architectures.
* Learn about data restructuring, business workflow restructuring, and event-driven architectures.
* Understand the principles of building serverless applications using AWS managed services.
* Explore frontend development, API development, authentication, and authorization mechanisms.
* Study business workflow orchestration and the integration of AWS AI services.
* Explore automated deployment, monitoring, and security practices for serverless applications.

### Tasks to be carried out this week:

| Day | Task | Start Date | Expected Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Thu | **Monolithic Application Modernization and Microservices** <br> - Explore monolithic architectures and their scalability limitations. <br> - Study the process of migrating Java Spring Boot applications to AWS. <br> - Learn about application release automation. <br> - Explore methods for decomposing monolithic applications into independent microservices based on business capabilities. | 22/10/2026 | 22/10/2026 | [Application Migrate Monolith](https://000050.awsfcaj.com/) <br> [Auto-release Apps](https://000051.awsfcaj.com/) <br> [Create a Microservice](https://000052.awsfcaj.com/) |
| Fri | **Data Restructuring and Event-driven Architecture** <br> - Explore data restructuring methods during the transition to microservices. <br> - Study business workflow restructuring across services. <br> - Learn about synchronous and asynchronous communication between microservices. <br> - Explore event-driven architectures and messaging mechanisms to reduce dependencies between system components. | 23/10/2026 | 23/10/2026 | [Data and Workflow Restructuring](https://000053.awsfcaj.com/) <br> [Microservices Messaging and Eventing](https://000054.awsfcaj.com/) |
| Sat | **Web Applications, AI Services, and Workflow Orchestration** <br> - Explore Single Page Application (SPA) architecture. <br> - Study user authentication integration in web applications. <br> - Explore the integration of AWS managed AI services into applications. <br> - Study AWS Step Functions, State Machines, and business workflow orchestration. | 24/10/2026 | 24/10/2026 | [Single Page Application](https://000055.awsfcaj.com/) <br> [AI Services on AWS](https://000056.awsfcaj.com/) <br> [AWS Step Functions](https://000047.awsfcaj.com/) |
| Sun | **Serverless Application Development and API Integration** <br> - Explore the operating principles of serverless architectures. <br> - Study AWS Lambda integration with Amazon S3 and Amazon DynamoDB. <br> - Learn about granting Lambda permissions to access AWS services. <br> - Explore API development using Amazon API Gateway. <br> - Study frontend and backend integration through API Gateway. | 25/10/2026 | 25/10/2026 | [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) <br> [Frontend and API Gateway](https://000079.awsfcaj.com/) |
| Mon | **Serverless Application Deployment and Security** <br> - Explore AWS Serverless Application Model (SAM). <br> - Study serverless application definition, packaging, and deployment using SAM. <br> - Learn about user registration, sign-in, and authentication using Amazon Cognito. <br> - Explore authentication integration with APIs and web applications. <br> - Study SSL/TLS certificate configuration to secure serverless applications through HTTPS. | 26/10/2026 | 26/10/2026 | [AWS SAM](https://000080.awsfcaj.com/) <br> [Amazon Cognito](https://000081.awsfcaj.com/) <br> [SSL for Serverless Application](https://000082.awsfcaj.com/) |
| Tue | **Asynchronous Business Processing and CI/CD Automation** <br> - Explore message queuing mechanisms using Amazon SQS. <br> - Study the publish/subscribe model of Amazon SNS. <br> - Learn how SQS and SNS can be combined in order processing workflows. <br> - Explore methods for reducing dependencies between business processing components. <br> - Study serverless CI/CD pipeline development using AWS CodePipeline. | 27/10/2026 | 27/10/2026 | [Order Processing with SQS and SNS](https://000083.awsfcaj.com/) <br> [Serverless CI/CD with CodePipeline](https://000084.awsfcaj.com/) |
| Wed | **Monitoring and Advanced API Development** <br> - Explore serverless application logs and operational metrics using Amazon CloudWatch. <br> - Study request tracing and performance bottleneck identification using AWS X-Ray. <br> - Learn about GraphQL and its fundamental differences from REST APIs. <br> - Explore GraphQL API development using AWS AppSync. <br> - Consolidate knowledge of microservices, serverless architectures, and application modernization on AWS. | 28/10/2026 | 28/10/2026 | [CloudWatch and X-Ray](https://000085.awsfcaj.com/) <br> [AWS AppSync](https://000086.awsfcaj.com/) |

### Week 4 Expected Achievements:

* **Application Modernization and Microservices Architecture:**
  * Understand the differences between monolithic and microservices architectures.
  * Recognize the benefits and challenges of transforming traditional applications into cloud-native architectures.
  * Understand the migration and modernization process for Java Spring Boot applications on AWS.
  * Understand service decomposition principles based on business capabilities and responsibilities.
  * Recognize the importance of application release automation.

* **Data Architecture and Event-driven Systems:**
  * Understand data and business workflow restructuring in microservices architectures.
  * Distinguish between synchronous and asynchronous service communication.
  * Understand the operating principles of event-driven architectures.
  * Recognize the role of messaging mechanisms in reducing dependencies between system components.

* **Web Applications, AI, and Workflow Orchestration:**
  * Understand the architecture and operating principles of Single Page Applications.
  * Understand methods for integrating user authentication into web applications.
  * Recognize opportunities to integrate AWS AI services into application modernization.
  * Understand the functions of AWS Step Functions and State Machines in task and business workflow orchestration.

* **Serverless Application Development:**
  * Understand the operating principles and benefits of serverless architectures.
  * Understand how AWS Lambda interacts with Amazon S3 and Amazon DynamoDB.
  * Recognize the role of IAM Roles in granting permissions to Lambda functions.
  * Understand how Amazon API Gateway and AWS Lambda can be combined to develop backend APIs.
  * Understand frontend and backend integration through APIs.

* **Application Deployment and Security:**
  * Understand the role of AWS SAM in defining and deploying serverless applications.
  * Recognize the role of Amazon Cognito in identity management and user authentication.
  * Understand the importance of SSL/TLS and HTTPS in securing data in transit.
  * Understand fundamental security principles for application and API access control.

* **Business Processing and CI/CD Automation:**
  * Distinguish between Amazon SQS message queuing and the Amazon SNS publish/subscribe model.
  * Understand how SQS and SNS can be combined to implement asynchronous order processing workflows.
  * Recognize the role of AWS CodePipeline in automating serverless application deployment.
  * Understand the benefits of CI/CD for deployment consistency and application release efficiency.

* **Monitoring and Advanced API Development:**
  * Understand how Amazon CloudWatch supports application log, metric, and operational health monitoring.
  * Recognize the role of AWS X-Ray in request tracing and performance analysis.
  * Distinguish between the fundamental characteristics of REST APIs and GraphQL APIs.
  * Understand the functions of AWS AppSync in developing and managing GraphQL APIs.
  * Develop an architectural mindset focused on building scalable, secure, and maintainable cloud-native applications.

### References

* [First Cloud Journey - Modernize the Application](https://cloudjourney.awsfcaj.com/)
