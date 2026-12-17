---
title: "Blog 1"
date: 2026-12-17
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# SAME SQL QUERY, DIFFERENT ATHENA COSTS? OPTIMIZING DATA LAKES WITH PARQUET AND PARTITIONING

### Article Information

- **Author:** Nguyen Thi Ngoc Trinh
- **Topic:** Data Engineering & Cost Optimization
- **Publication Date:** [Actual publication date]
- **Platform:** AWS Study Group
- **Original Article:** [View Facebook Post](https://www.facebook.com/share/p/154hCsocF3L/)

## Introduction

Amazon Athena enables users to query data directly from Amazon S3 using SQL without managing servers. However, an important aspect of its per-query pricing model is that costs are determined by the amount of data scanned.

This means that even when using the same dataset and analytical requirements, the way data is organized on Amazon S3 can create significant differences in query performance and costs.

![AWS Data Processing and Analytics Architecture](../../images/3-BlogsPosted/Blog1/architecture.jpg)

*Figure 1. Illustrative data processing and analytics architecture using Amazon S3, AWS Glue, and Amazon Athena.*

## 1. Why Is Parquet More Suitable Than CSV for Data Analytics?

CSV stores data in a row-based format, while Apache Parquet organizes data using columnar storage.

Consider a transaction table containing 20 columns, where a query only requires transaction dates and revenue. With CSV, Athena still needs to read data containing the remaining columns. In contrast, Parquet allows Athena to read only the required columns.

Furthermore, values within the same column often share similar characteristics, enabling more efficient compression and reducing storage requirements on Amazon S3.

## 2. Partitioning – Avoiding Unnecessary Data Scans

In addition to storage formats, the way data is partitioned on Amazon S3 directly affects query performance.

For example, transaction data can be organized by year and month:

- `transactions/year=2026/month=01/`
- `transactions/year=2026/month=02/`
- `transactions/year=2026/month=03/`

When a query contains the condition `WHERE year = '2026' AND month = '03'`, Athena can skip irrelevant partitions.

This mechanism is known as **Partition Pruning**. It reduces the amount of data that must be read rather than scanning the entire dataset before filtering the results.

## 3. Performance Comparison Based on AWS Experimental Results

In its Amazon Athena ETL documentation, AWS published a comparison between an original CSV dataset and data converted to Parquet, compressed using Snappy, and partitioned by year.

For a query analyzing weather data from 2018, the following results were reported:

| Metric | Original CSV | Parquet + Snappy + Partitioning |
| --- | --- | --- |
| Query execution time | 18.65 seconds | 1.92 seconds |
| Data scanned | 11.35 GB | 68 MB |

The query execution time decreased by approximately 90%, while the amount of data scanned decreased by approximately 99.4%.

The analytical requirements remained unchanged. The improvement resulted from optimizing the storage format, compression, and data organization.

**Benchmark Source:** [AWS – Use CTAS and INSERT INTO for ETL and data analysis](https://docs.aws.amazon.com/athena/latest/ug/ctas-insert-into-etl.html).

## 4. How Much Can Improved Performance Reduce Costs?

Assuming a reference price of USD 5 per TB of data scanned, the estimated cost of executing the query 1,000 times is:

| Data Format | Estimated Cost |
| --- | --- |
| CSV | USD 56.75 |
| Parquet with Partitioning | USD 0.34 |
| Cost difference | USD 56.41 |

This represents approximately 99.4% in query cost savings under this scenario.

For dashboards and reports that are refreshed frequently, optimizing data at the storage layer can provide significant long-term benefits.

These figures are estimates based on the amount of data scanned and the reference pricing rate. They exclude ETL, storage, and other related service costs.

## 5. Important Considerations When Optimizing Data Lakes

Converting all data to Parquet and creating numerous partitions does not necessarily guarantee better performance.

- **Over-partitioning:** Excessively granular partitions can increase metadata processing overhead.
- **Small Files Problem:** A large number of small files increases the number of Amazon S3 read operations.
- **Partition Key:** Partition keys should be selected based on frequently used query filters.
- **Conversion Costs:** ETL, storage, and related service costs should also be considered.

## 6. Personal Learning Experience and Lessons Learned

While studying Amazon Athena and Data Lake architectures on AWS, I realized that the efficiency of an analytics system depends not only on SQL query optimization but also significantly on how data is stored and organized.

Analyzing experimental results published by AWS helped me better understand the relationships between data formats, data scanned, query execution time, and operational costs.

From a Data Engineering perspective, this is an important lesson when designing data pipelines. Instead of focusing solely on data collection and processing, engineers should also consider appropriate storage formats, partitioning strategies, and user query requirements.

Through this article, I also gained a better understanding of the importance of balancing performance, cost, and scalability when building data platforms on AWS.

## 7. Conclusion

Data Lake optimization is not limited to writing efficient SQL queries. It also begins with how data is stored and organized.

In AWS data analytics architectures, combining Amazon S3, Apache Parquet, compression, and partitioning is a valuable approach to balancing performance and operational costs.

## 8. References

- [AWS – Use CTAS and INSERT INTO for ETL and data analysis](https://docs.aws.amazon.com/athena/latest/ug/ctas-insert-into-etl.html)
- [AWS – Top 10 Performance Tuning Tips for Amazon Athena](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena/)
- [AWS – Optimize data](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)
- [Amazon Athena Pricing](https://aws.amazon.com/athena/pricing/)

## 9. Publication Evidence

The article is shared with the AWS Study Group community.

![AWS Study Group Facebook Post](../../images/3-BlogsPosted/Blog1/facebook-post.png)

*Figure 2. Individual technical blog published in the AWS Study Group community.*

**Original Article:** [View Facebook Post](https://www.facebook.com/share/p/154hCsocF3L/)
