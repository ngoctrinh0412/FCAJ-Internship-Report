---
title: "Blog 1"
date: 2026-12-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

### Article Information

- **Author:** Nguyen Thi Ngoc Trinh
- **Topic:** Data Engineering & Cost Optimization
- **Publication Date:** December 14, 2026
- **Platform:** AWS Study Group
- **Original Article:** [View the post on Facebook](https://www.facebook.com/share/p/154hCsocF3L/)

---

# SAME SQL QUERY, WHY ARE ATHENA QUERY COSTS DIFFERENT? OPTIMIZING DATA LAKES WITH PARQUET AND PARTITIONING

Amazon Athena allows users to query data directly on Amazon S3 using SQL without managing servers. However, one notable difference is that under the per-query pricing model, Athena charges based on the amount of data scanned.

This means that even with the same dataset and analytical requirements, the way data is organized on S3 can create significant differences in performance and cost.

**1. Why Is Parquet More Suitable Than CSV for Data Analytics?**

CSV stores data in rows (Row-based Storage), while Apache Parquet organizes data into columns (Columnar Storage).

Suppose a transaction table contains 20 columns, but a query only needs transaction dates and revenue. With CSV, Athena still has to read data containing the remaining columns. In contrast, Parquet allows only the required columns to be read.

Furthermore, values within the same column often share similar characteristics, allowing Parquet to compress data more efficiently and reduce the storage space required on S3.

**2. Partitioning – No Need to Scan the Entire Dataset**

In addition to storage formats, the way data is partitioned on S3 directly affects query performance.

For example, transaction data can be organized by year and month:

- transactions/year=2026/month=01/
- transactions/year=2026/month=02/
- transactions/year=2026/month=03/

When a query contains the condition WHERE year = '2026' AND month = '03', Athena can skip irrelevant partitions.

This mechanism is called **Partition Pruning**, which reduces the amount of data that needs to be read from the beginning instead of scanning the entire dataset before filtering the results.

**3. Performance Comparison Based on AWS Experiments (SEE IMAGE)**

In the Amazon Athena ETL documentation, AWS published a comparison between the original CSV data and data converted to Parquet, compressed using Snappy, and partitioned by year.

For a query analyzing weather data from 2018, the following results were recorded:

🔹 **Original CSV:**

- Query execution time: 18.65 seconds.
- Data scanned: 11.35 GB.

🔹 **Parquet Combined with Partitioning:**

- Query execution time: 1.92 seconds.
- Data scanned: 68 MB.

As a result, execution time decreased by nearly 90%, while the amount of data scanned decreased by approximately 99.4%.

The notable point is that the analytical requirements remained unchanged. The improvement came from optimizing data formats, compression, and organization.

![AWS Data Processing and Analytics Architecture](../../images/3-BlogsPosted/Blog1/architecture.jpg)

**4. How Much Can Improved Performance Reduce Costs?**

Assuming a reference price of USD 5 per TB of data scanned, the estimated costs for executing the above query 1,000 times are:

- CSV: approximately USD 56.75.
- Parquet combined with Partitioning: approximately USD 0.34.

The difference is approximately USD 56.41, equivalent to a 99.4% reduction in query costs in this scenario.

For dashboard or reporting systems that are updated frequently, optimizing data at the storage layer can provide significant long-term benefits.

**5. Important Considerations When Optimizing Data Lakes**

Converting all data to Parquet and creating a large number of partitions does not necessarily guarantee better performance.

- **Over-partitioning:** Excessively granular partitioning can increase metadata processing costs.
- **Small Files Problem:** Too many small files increase the number of read operations on S3.
- **Partition Key:** Partition keys should be selected based on frequently used query filtering conditions.
- **Conversion Costs:** ETL, storage, and other related service costs should also be considered.

Based on the experimental results above, Data Lake optimization is not only about writing efficient SQL queries but also begins with how data is stored and organized.

In AWS data analytics architectures, combining Amazon S3, Apache Parquet, Compression, and Partitioning is an approach worth considering to balance performance and operational costs.

**REFERENCES**

- AWS – Use CTAS and INSERT INTO for ETL and data analysis:  
  https://docs.aws.amazon.com/athena/latest/ug/ctas-insert-into-etl.html
- AWS – Top 10 Performance Tuning Tips for Amazon Athena:  
  https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena/
- AWS – Optimize data:  
  https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html
- Amazon Athena Pricing:  
  https://aws.amazon.com/athena/pricing/

**#AWS #AmazonAthena #AmazonS3 #ApacheParquet #Partitioning #DataLake #DataEngineering #CostOptimization #AWSStudyGroup #FCAJ #FirstCloudAIJourney**

---

### Publication Evidence

![AWS Study Group Facebook Post](../../images/3-BlogsPosted/Blog1/facebook-post.png)

*Individual technical article shared with the AWS Study Group community.*

**Original Article:** [View the post on Facebook](https://www.facebook.com/share/p/154hCsocF3L/)
