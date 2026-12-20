---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

**AI & Machine Learning – AI/ML Services and Amazon Bedrock**

* Learn how to select a model in Amazon Bedrock based on the input data and desired output.
* Distinguish image captioning, object classification and embedding-based multimodal search.
* Explore how to evaluate vector search results using ground truth, Hit@K and MRR.

### Tasks Completed During the Week

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | **Introduction to multimodal AI** <br> - Studied how to combine text and images in a single request. <br> - Compared the outputs of two tasks. Classification returns an item label, while search returns a ranked list of similar items. | 16/11/2026 | 16/11/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) |
| Tuesday | **Model selection in Amazon Bedrock** <br> - Reviewed the documentation on foundation models, supported AWS Regions and model invocation permissions. <br> - Compared using Nova Lite to generate text descriptions with using Nova Multimodal Embeddings to produce vectors. | 17/11/2026 | 17/11/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) <br> [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-read-the-image-and-generate-an-embedding-with-amazon-nova-2-multimodal-embeddings-in-cloudshell) |
| Wednesday | **Image captioning and classification** <br> - Trace how Lambda reads an image from S3, prepares an analysis request and receives a caption and an item category. <br> - Identify the information needed to link the analysis to the original report. | 18/11/2026 | 18/11/2026 | [Amazon S3](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/) <br> [Lambda Function Configuration](../../5-workshop/5.5-lambda/) |
| Thursday | **Embeddings and vector search** <br> - Studied how to represent text and images in a shared vector space for similarity comparisons. <br> - Examined the roles of vector buckets, vector indexes and metadata in storage, indexing and result filtering. | 19/11/2026 | 19/11/2026 | [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-read-the-image-and-generate-an-embedding-with-amazon-nova-2-multimodal-embeddings-in-cloudshell) <br> [Vector Bucket and Vector Index](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/) |
| Friday | **Evaluating search results** <br> - Explored how to use ground truth to evaluate text and image queries. <br> - Compared Hit@K and MRR to assess whether a relevant result appears in the top K and how high the first relevant result ranks. | 20/11/2026 | 20/11/2026 | [Multimodal Search](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/#search-and-notifications) <br> [System Monitoring and Testing](../../5-workshop/5.9-monitoring-and-testing/) |

### Week 7 Outcomes:

* I can distinguish between describing an image in natural language and assigning a category label to an item.
* I understand why query embeddings and indexed embeddings need to share the same vector space.
* I understand how Hit@K measures the proportion of queries with a relevant result in the top K and how MRR reflects the rank of the first relevant result.

### References

* [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/)
* [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-read-the-image-and-generate-an-embedding-with-amazon-nova-2-multimodal-embeddings-in-cloudshell)
* [Amazon S3](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/)
* [Lambda Function Configuration](../../5-workshop/5.5-lambda/)
* [Vector Bucket and Vector Index](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/)
* [Multimodal Search](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/#search-and-notifications)
* [System Monitoring and Testing](../../5-workshop/5.9-monitoring-and-testing/)
