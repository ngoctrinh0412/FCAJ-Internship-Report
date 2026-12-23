---
title: "Blogs Posted"
date: 2026-12-14
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

During my First Cloud AI Journey (FCAJ) internship, I wrote three technical blog posts about data processing on AWS. They explore query costs, changes to administrative boundaries over time, and how to handle out-of-order events.

### 3.1. Same SQL query, why are Athena query costs different? Optimizing Data Lakes with Parquet and Partitioning

Why can the same SQL query cost different amounts in Amazon Athena? Using a monthly revenue query, the post explains how columnar storage with Parquet, Snappy compression, and partitioning on Amazon S3 reduce the amount of data Athena scans.

![AWS Data Processing and Analytics Architecture](/images/3-BlogsPosted/Blog1/architecture.jpg)

[Read more]({{< relref "3.1-Blog1" >}})

### 3.2. Geographical data changes over time: Designing an AWS architecture for administrative boundary and location management

When boundaries change, how can we tell which administrative area a location belonged to at the time of a transaction? The post proposes an AWS architecture that uses SCD Type 2 to record when each boundary version was valid and a spatial join to match coordinates to the corresponding boundaries.

![AWS geographical data management blog](/images/3-BlogsPosted/blog%202.jpg)

[Read more]({{< relref "3.2-Blog2" >}})

### 3.3. Handling out-of-order events in streaming systems with Apache Flink on AWS

Events can reach a streaming system in a different order from the one in which they occurred. The post explains how Apache Flink groups events by event time, uses watermarks to track progress, and updates results when late events arrive within the allowed interval.

![AWS Streaming Architecture](/images/3-BlogsPosted/blog%203.jpg)

[Read more]({{< relref "3.3-Blog3" >}})
