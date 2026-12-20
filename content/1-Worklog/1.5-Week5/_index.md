---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

**Containers – Exploring Container Services Through Practical Exercises**

* Distinguish the roles of a Dockerfile, an image, a container and a registry in application packaging.
* Follow the deployment steps in the practical guides for Lightsail Containers, ECS and Fargate.
* Compare application management in ECS and Kubernetes before studying CI/CD.

### Tasks Completed During the Week

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | **Packaging applications with Docker** <br> - Read the Dockerfile in the exercise. Identify the base image, installation steps and application startup command. <br> - Distinguish building an image, running a container and storing an image in a registry. | 02/11/2026 | 02/11/2026 | [Docker](https://000015.awsfcaj.com/) |
| Tuesday | **Deploying with Amazon Lightsail Containers** <br> - Follow the exercise from image selection through container service configuration. <br> - Identify the application port and endpoint and review how to check deployment status. | 03/11/2026 | 03/11/2026 | [Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/) |
| Wednesday | **Orchestrating applications with Amazon ECS** <br> - Distinguish between a cluster, task definition, task and service. <br> - Review the image, CPU, memory and task count settings in the ECS exercise. | 04/11/2026 | 04/11/2026 | [Amazon ECS](https://000016.awsfcaj.com/) |
| Thursday | **Running microservices on AWS Fargate** <br> - Follow the exercise on converting a monolithic application into services packaged with Docker. <br> - Identify which settings the application manages and which infrastructure Fargate manages. | 05/11/2026 | 05/11/2026 | [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/) <br> [Create a Microservice](https://000052.awsfcaj.com/) |
| Friday | **Managing applications with Amazon EKS** <br> - Study the control plane, worker nodes and pods. Read the Deployment and Service definitions in the exercise’s YAML file. <br> - Review how to use `kubectl` to check status and adjust the pod count. Compare this with how ECS manages tasks and services. | 06/11/2026 | 06/11/2026 | [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/) <br> [Amazon ECS](https://000016.awsfcaj.com/) |

### Week 5 Outcomes:

* **Packaging:** I learned to distinguish a Dockerfile, an image and a container. I also learned how registries store and distribute images.
* **Orchestration:** I reviewed the core components of ECS, the role of Fargate and how Kubernetes manages applications through Deployments and Services.
* **Application to LostLink:** I can compare container packaging with the ZIP packages used to deploy Lambda functions in the workshop.

### References

* [Docker](https://000015.awsfcaj.com/)
* [Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/)
* [Amazon ECS](https://000016.awsfcaj.com/)
* [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
* [Create a Microservice](https://000052.awsfcaj.com/)
* [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/)
* [Lambda Function Configuration](../../5-workshop/5.5-lambda/)
