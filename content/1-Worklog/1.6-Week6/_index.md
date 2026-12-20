---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

**Data & Analytics – Data Storage, Processing and Analysis**

* Select storage options based on data types and access requirements.
* Learn how to organize data in S3, prepare it with AWS Glue and analyze it with Amazon Athena.
* Distinguish data for analytical queries from operational data that requires event-driven updates.

### Tasks Completed During the Week

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | **Organizing data in Amazon S3** <br> - Distinguish buckets, objects and storage classes. Review how to group files by dataset and control access. <br> - Relate these concepts to how LostLink separates uploaded images from images used for AI processing. | 09/11/2026 | 09/11/2026 | [Amazon S3](https://000057.awsfcaj.com/) <br> [LostLink’s Two S3 Buckets](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/) |
| Tuesday | **Choosing a database** <br> - Review how to configure, connect to and back up a relational database in Amazon RDS. <br> - Compare storing report details in DynamoDB with storing image files in S3. Identify the required keys and query patterns. | 10/11/2026 | 10/11/2026 | [Amazon RDS](https://000005.awsfcaj.com/) <br> [LostLink DynamoDB Tables](../../5-workshop/5.2-storage-and-database/5.2.2-dynamodb/) <br> [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) |
| Wednesday | **Preparing data for a data lake** <br> - Trace the flow from S3 to AWS Glue in the Data Lake guide. Identify data sources, table structures and the role of the Data Catalog. <br> - Review read permissions and how encryption keys protect data. | 11/11/2026 | 11/11/2026 | [AWS Data Lake](https://000035.awsfcaj.com/) <br> [AWS KMS](https://000033.awsfcaj.com/) |
| Thursday | **Analyzing data with Amazon Athena** <br> - Study how to query S3 data using table definitions in the Data Catalog. <br> - Read about Parquet and data partitioning. Examine how column selection and partition filters affect the volume of data scanned. | 12/11/2026 | 12/11/2026 | [AWS Data Lake](https://000035.awsfcaj.com/) <br> [Amazon Athena Data Optimization](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html) |
| Friday | **Event-driven processing of data changes** <br> - Trace report creation and update events from DynamoDB Streams to Lambda. <br> - Distinguish the data needed to process individual images from aggregated data used in analytical queries. Identify what to check when an event is delivered again. | 13/11/2026 | 13/11/2026 | [DynamoDB Streams](../../5-workshop/5.6-multimodal-ai/5.6.2-dynamodb-streams/) <br> [Processing Lambda](../../5-workshop/5.6-multimodal-ai/5.6.2-dynamodb-streams/#4-open-the-processing-lambda-function) <br> [AWS Lambda](https://000022.awsfcaj.com/) |

### Week 6 Outcomes:

* **Storage:** I learned how storing objects in S3 differs from storing records in a database and how keys support report retrieval.
* **Analytics:** My research focused on S3, AWS Glue and the use of partitions and Parquet to limit the volume of data Athena reads.
* **Application to LostLink:** S3 stores report images. When data changes, the report details in DynamoDB identify which image to process.

### References

* [Amazon S3](https://000057.awsfcaj.com/)
* [LostLink’s Two S3 Buckets](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/)
* [Amazon RDS](https://000005.awsfcaj.com/)
* [LostLink DynamoDB Tables](../../5-workshop/5.2-storage-and-database/5.2.2-dynamodb/)
* [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/)
* [AWS Data Lake](https://000035.awsfcaj.com/)
* [AWS KMS](https://000033.awsfcaj.com/)
* [Amazon Athena Data Optimization](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)
* [DynamoDB Streams](../../5-workshop/5.6-multimodal-ai/5.6.2-dynamodb-streams/)
* [Processing Lambda](../../5-workshop/5.6-multimodal-ai/5.6.2-dynamodb-streams/#4-open-the-processing-lambda-function)
* [AWS Lambda](https://000022.awsfcaj.com/)
* [IAM Tag-based Access](https://000028.awsfcaj.com/)
* [IAM Permissions Boundary](https://000030.awsfcaj.com/)
* [IAM Role Conditions](https://000044.awsfcaj.com/)
