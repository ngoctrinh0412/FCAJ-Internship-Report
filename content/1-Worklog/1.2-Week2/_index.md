
---
title: "Week 2 Worklog"
date: 2026-10-08
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Explore methods and strategies for migrating traditional infrastructure to the AWS Cloud.
* Understand workload assessment and cloud migration planning processes.
* Learn how AWS VM Import/Export can be used to migrate virtual servers to Amazon EC2.
* Study database schema conversion using AWS Schema Conversion Tool (SCT).
* Explore database migration processes using AWS Database Migration Service (DMS).
* Develop awareness of data integrity, downtime, security, and risk management during cloud migration.

### Tasks to be carried out this week:

| Day | Task | Start Date | Expected Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Thu | **Cloud Migration Overview** <br> - Explore the concept of cloud migration. <br> - Study server, application, and database migration strategies. <br> - Learn about workload assessment and migration planning. <br> - Identify security, cost, and system downtime requirements. | 08/10/2026 | 08/10/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Fri | **Introduction to AWS VM Import/Export** <br> - Explore the functionality and use cases of AWS VM Import/Export. <br> - Study supported virtual machine image formats. <br> - Understand the roles of Amazon S3, IAM Roles, and Amazon EC2 during virtual server migration. <br> - Identify migration prerequisites. | 09/10/2026 | 09/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) |
| Sat | **Virtual Server Migration to AWS** <br> - Study the virtual machine image preparation process. <br> - Explore how to upload virtual machine images to Amazon S3. <br> - Learn about importing virtual machines and creating Amazon Machine Images (AMIs). <br> - Study the process of launching EC2 instances from imported AMIs. <br> - Explore post-migration server validation procedures. | 10/10/2026 | 10/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) |
| Sun | **Database Migration Overview** <br> - Explore AWS Database Migration Service (DMS). <br> - Learn about AWS Schema Conversion Tool (SCT). <br> - Distinguish between homogeneous and heterogeneous database migrations. <br> - Understand the roles of DMS and SCT in database migration. | 11/10/2026 | 11/10/2026 | [AWS DMS and SCT](https://000043.awsfcaj.com/) |
| Mon | **Database Schema Conversion with AWS SCT** <br> - Study source and target database connection procedures. <br> - Explore compatibility assessment between database engines. <br> - Learn about converting schemas, tables, and database objects. <br> - Identify components requiring manual adjustments after conversion. | 12/10/2026 | 12/10/2026 | [AWS DMS and SCT](https://000043.awsfcaj.com/) |
| Tue | **Database Migration with AWS DMS** <br> - Learn about Replication Instances, Source Endpoints, and Target Endpoints. <br> - Study Database Migration Task configuration. <br> - Explore Full Load and Change Data Capture (CDC). <br> - Learn about migration progress monitoring and error detection. | 13/10/2026 | 13/10/2026 | [AWS DMS and SCT](https://000043.awsfcaj.com/) |
| Wed | **Post-Migration Validation and Assessment** <br> - Explore data integrity and consistency validation methods. <br> - Study post-migration system performance assessment. <br> - Learn about risk mitigation and rollback procedures. <br> - Consolidate knowledge of AWS VM Import/Export, DMS, and SCT. <br> - Explore resource cleanup procedures to avoid unnecessary costs. | 14/10/2026 | 14/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) <br> [AWS DMS and SCT](https://000043.awsfcaj.com/) |

### Week 2 Expected Achievements:

* **Cloud Migration Knowledge:**
  * Understand the objectives and benefits of migrating workloads to AWS.
  * Recognize the main stages of assessment, planning, execution, and post-migration validation.
  * Understand migration considerations, including cost, security, performance, and downtime.

* **Virtual Server Migration with AWS VM Import/Export:**
  * Understand the functionality and operating principles of AWS VM Import/Export.
  * Recognize the role of Amazon S3 in storing virtual machine images.
  * Understand the process of converting virtual machines into Amazon Machine Images (AMIs).
  * Understand how imported AMIs can be used to launch Amazon EC2 instances.
  * Recognize IAM permission and role configuration requirements during migration.

* **Database Schema Conversion with AWS SCT:**
  * Understand the role of AWS SCT in converting schemas between different database engines.
  * Understand compatibility assessment between source and target database schemas.
  * Recognize schema conversion procedures and database objects requiring manual adjustments.

* **Database Migration with AWS DMS:**
  * Understand the architecture and fundamental components of AWS DMS.
  * Distinguish between Replication Instances, Source Endpoints, Target Endpoints, and Migration Tasks.
  * Understand the differences between Full Load and Change Data Capture (CDC).
  * Understand migration monitoring, error detection, and post-migration data validation.

* **Risk Management and System Optimization:**
  * Recognize the importance of maintaining data integrity and consistency.
  * Understand methods for minimizing system downtime during migration.
  * Recognize the importance of rollback plans in the event of migration failures.
  * Understand how to identify and remove unused AWS resources to minimize unnecessary expenses.

### References

* [First Cloud Journey - Migrate to AWS](https://cloudjourney.awsfcaj.com/)
* [Migrate virtual servers with AWS VM Import/Export](https://000014.awsfcaj.com/)
* [Database Migration with AWS DMS and SCT](https://000043.awsfcaj.com/)
