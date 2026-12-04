
---
title: "Week 5 Worklog"
date: 2026-10-29
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Strengthen foundational knowledge of container technologies, Docker, and application containerization.
* Explore container deployment and orchestration services on AWS.
* Study containerized application deployment using Amazon Lightsail Containers.
* Explore Kubernetes architecture and application management using Amazon Elastic Kubernetes Service (Amazon EKS).
* Study the transformation of monolithic applications into microservices using Docker and AWS Fargate.
* Explore CI/CD pipeline development using AWS CodePipeline and GitHub integration.
* Enhance knowledge of security, monitoring, scalability, and cost optimization for containerized systems.

### Tasks to be carried out this week:

| Day | Task | Start Date | Expected Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Thu | **Container Fundamentals and Amazon Lightsail Containers** <br> - Review Docker, Docker Images, and container fundamentals. <br> - Explore the role of container registries in storing and managing images. <br> - Study the functionality and use cases of Amazon Lightsail Containers. <br> - Explore application containerization and deployment using Amazon Lightsail. <br> - Study resource configuration and application access after deployment. | 29/10/2026 | 29/10/2026 | [Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/) |
| Fri | **Introduction to Kubernetes and Amazon EKS** <br> - Explore Kubernetes architecture and operating principles. <br> - Study Control Planes, Worker Nodes, Pods, Deployments, and Services. <br> - Understand the role of Amazon EKS in managing Kubernetes clusters on AWS. <br> - Explore networking, IAM permissions, and resource requirements before deploying an EKS cluster. | 30/10/2026 | 30/10/2026 | [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/) |
| Sat | **Application Deployment and Management on Amazon EKS** <br> - Explore EKS cluster and node group provisioning. <br> - Study how to interact with Kubernetes clusters using kubectl. <br> - Learn about defining Kubernetes resources using YAML files. <br> - Explore application deployment using Deployments and Services. <br> - Study Pod status inspection, application logs, and system scalability. | 31/10/2026 | 31/10/2026 | [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/) |
| Sun | **CI/CD Automation with AWS CodePipeline** <br> - Review Continuous Integration and Continuous Delivery concepts. <br> - Explore AWS CodePipeline architecture and pipeline stages. <br> - Study automated source retrieval, application building, testing, and deployment workflows. <br> - Explore the role of AWS CodeBuild in application build processes. <br> - Study pipeline monitoring and deployment troubleshooting methods. | 01/11/2026 | 01/11/2026 | [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/) |
| Mon | **Monolith to Microservices with Docker and AWS Fargate** <br> - Review the differences between monolithic and microservices architectures. <br> - Explore methods for decomposing applications into independent services. <br> - Study containerization of individual microservices using Docker. <br> - Explore Amazon ECS Clusters, Task Definitions, Tasks, and Services. <br> - Study container execution using AWS Fargate without directly managing servers. <br> - Explore communication and independent scaling between microservices. | 02/11/2026 | 02/11/2026 | [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/) |
| Tue | **CI/CD Integration on Amazon EKS with CodePipeline and GitHub** <br> - Explore GitHub integration as a source repository for CI/CD workflows. <br> - Study Docker image building from application source code. <br> - Learn about storing container images in Amazon Elastic Container Registry (Amazon ECR). <br> - Explore automated application updates on Amazon EKS when source code changes. <br> - Study image version management, deployment status validation, and application rollback procedures. | 03/11/2026 | 03/11/2026 | [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/) |
| Wed | **Container System Review, Security, and Optimization** <br> - Compare Amazon Lightsail Containers, Amazon ECS, and Amazon EKS. <br> - Explore the role of AWS Fargate in simplifying container infrastructure management. <br> - Study Docker image size optimization and image version management principles. <br> - Explore container security, image vulnerability scanning, and access management concepts. <br> - Study the role of service meshes in traffic management, security, and service communication observability. <br> - Explore appropriate resource selection and unused resource cleanup to minimize unnecessary costs. <br> - Consolidate knowledge of container orchestration and CI/CD on AWS. | 04/11/2026 | 04/11/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Week 5 Expected Achievements:

* **Container Fundamentals:**
  * Understand the operating principles of Docker and container technologies.
  * Distinguish between Docker Images, Containers, and Container Registries.
  * Understand application containerization, image storage, and deployment workflows.
  * Recognize the importance of image size optimization and application version management.

* **Application Deployment with Amazon Lightsail Containers:**
  * Understand the functionality and use cases of Amazon Lightsail Containers.
  * Understand containerized application deployment procedures using Amazon Lightsail.
  * Understand resource configuration and application access after deployment.
  * Recognize the advantages of Amazon Lightsail for small-scale applications and simplified deployment requirements.

* **Container Orchestration with Kubernetes and Amazon EKS:**
  * Understand the overall architecture and operating principles of Kubernetes.
  * Distinguish between Control Planes, Worker Nodes, Pods, Deployments, and Services.
  * Recognize the role of Amazon EKS in managing Kubernetes clusters.
  * Understand how kubectl and YAML files are used to manage Kubernetes resources.
  * Understand container application status inspection, monitoring, and scaling methods.

* **Microservices Architecture and AWS Fargate:**
  * Understand methods for transforming monolithic applications into microservices.
  * Understand how independent services can be containerized using Docker.
  * Understand the fundamental architecture and container management components of Amazon ECS.
  * Recognize the role of AWS Fargate in running containers without directly managing servers.
  * Understand the benefits of microservices for application scalability and maintainability.

* **Deployment Automation with CI/CD:**
  * Understand continuous integration and continuous delivery workflows in software development.
  * Recognize the roles of AWS CodePipeline and AWS CodeBuild in deployment automation.
  * Understand GitHub integration with AWS CI/CD workflows.
  * Recognize the role of Amazon ECR in storing and managing container images.
  * Understand automated image building and application updates on Amazon EKS.
  * Recognize the importance of version management and application rollback when deployment failures occur.

* **Container Security, Monitoring, and Optimization:**
  * Distinguish between Amazon Lightsail Containers, Amazon ECS, and Amazon EKS.
  * Understand container platform selection principles based on application requirements.
  * Understand fundamental concepts of container security, image vulnerability scanning, and access management.
  * Recognize the role of service meshes in managing communication between microservices.
  * Recognize the importance of monitoring, appropriate resource selection, and operational cost optimization.
  * Develop an architectural mindset focused on scalable, secure, and automated containerized systems.

### References

* [First Cloud Journey - Container Services](https://cloudjourney.awsfcaj.com/)
* [Getting Started with Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/)
* [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/)
* [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/)
* [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
* [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/)
