---
title: "Week 2 Worklog"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

**Migrate – Strategies for Migrating Systems to AWS**

* Assess the source environment and select migration approaches for servers, files and databases.
* Distinguish database schema conversion from data replication.
* Identify post-migration checks and ways to minimize downtime.

### Tasks Completed During the Week

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | **Cloud migration overview** <br> - Examine the objectives and benefits of migrating systems to AWS. <br> - Study application and server migration strategies. <br> - Learn how to assess the current system and plan a migration. <br> - Identify security requirements, cost constraints and acceptable downtime. | 12/10/2026 | 12/10/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) <br> [AWS Pricing Calculator](https://calculator.aws/) |
| Tuesday | **Virtual machine migration with AWS VM Import/Export** <br> - Review the service’s capabilities and supported virtual machine formats. <br> - Examine the roles of Amazon S3, IAM roles and Amazon EC2 in migration. <br> - Study how to import a virtual machine and create an Amazon Machine Image (AMI). <br> - Review how to launch an EC2 instance from the AMI and perform post-migration checks. <br> - Summarize the key concepts and review resource cleanup. | 13/10/2026 | 13/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) <br> [Amazon S3](https://000057.awsfcaj.com/) <br> [IAM Role](https://000048.awsfcaj.com/) |
| Wednesday | **Selecting file storage and a target database** <br> - Compare S3, File Gateway and Amazon FSx for Windows File Server based on how the application accesses files. <br> - Learn how to choose a database engine, configure a DB instance and verify connectivity to Amazon RDS. | 14/10/2026 | 14/10/2026 | [File Storage Gateway](https://000024.awsfcaj.com/) <br> [Amazon FSx](https://000025.awsfcaj.com/) <br> [Amazon RDS](https://000005.awsfcaj.com/) |
| Thursday | **Database schema conversion with AWS SCT** <br> - Distinguish between homogeneous and heterogeneous database migrations. <br> - Review how to connect to the source and target databases. <br> - Study methods for assessing compatibility between database engines. <br> - Examine how to convert schemas and database objects. | 15/10/2026 | 15/10/2026 | [AWS DMS and SCT](https://000043.awsfcaj.com/) |
| Friday | **Data migration with AWS DMS** <br> - Review replication instances, source endpoints and target endpoints. <br> - Study how to configure a database migration task. <br> - Compare Full Load and Change Data Capture (CDC). <br> - Learn how to monitor progress and verify data integrity after migration. | 16/10/2026 | 16/10/2026 | [AWS DMS and SCT](https://000043.awsfcaj.com/) |

### Week 2 Outcomes:

* **Servers:** I learned how to import a virtual machine, create an AMI and launch an EC2 instance, including the roles of S3 and IAM in this process.
* **Data:** I learned to distinguish file storage from object storage and examined how AWS SCT supports schema assessment and conversion.
* **Post-migration checks:** I learned how Full Load differs from Change Data Capture (CDC), how to track migration progress and how to verify data integrity.

### References

* [First Cloud Journey](https://cloudjourney.awsfcaj.com/)
* [AWS Pricing Calculator](https://calculator.aws/)
* [AWS VM Import/Export](https://000014.awsfcaj.com/)
* [Amazon S3](https://000057.awsfcaj.com/)
* [IAM Role](https://000048.awsfcaj.com/)
* [File Storage Gateway](https://000024.awsfcaj.com/)
* [Amazon FSx](https://000025.awsfcaj.com/)
* [Amazon RDS](https://000005.awsfcaj.com/)
* [AWS DMS and SCT](https://000043.awsfcaj.com/)
