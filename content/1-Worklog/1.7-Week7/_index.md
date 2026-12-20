---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

**AI & Machine Learning – AI/ML Services and Amazon Bedrock**

* Distinguish image captioning, object classification and similarity search.
* Explore the role of Amazon Bedrock and how vectors represent text and images.
* Analyze how to identify candidates and evaluate matches between LOST and FOUND reports.

### Tasks for the Week:

| Day | Tasks | Start Date | Expected Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | **From data to an AI/ML problem** <br> - Identify the inputs and outputs of three tasks: image captioning, classification and similarity search. <br> - Compare predicting an item category with ranking reports by similarity. | 16/11/2026 | 16/11/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) <br> Image Captioning and Classification |
| Tuesday | **Exploring models in Amazon Bedrock** <br> - Read the Bedrock documentation on foundation models. Consider the AWS Region, invocation permissions and input type when selecting a model. <br> - Compare the roles of Nova Lite and Nova Multimodal Embeddings in the LostLink architecture. | 17/11/2026 | 17/11/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) <br> Image Captioning and Classification <br> [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-read-the-image-and-generate-an-embedding-with-amazon-nova-2-multimodal-embeddings-in-cloudshell) |
| Wednesday | **Image captioning and classification** <br> - Trace how Lambda reads an image from S3, prepares an analysis request and receives a caption and an item category. <br> - Identify the information needed to link the analysis to the original report. | 18/11/2026 | 18/11/2026 | Image Captioning and Classification <br> [LostLink’s Two S3 Buckets](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/) <br> [Lambda Function Configuration](../../5-workshop/5.5-lambda/) |
| Thursday | **Generating embeddings and storing vectors** <br> - Study how vectors represent text and images. Examine the compatibility of vectors used for indexing and querying. <br> - Review the vector bucket and vector index settings and the role of metadata in report retrieval. | 19/11/2026 | 19/11/2026 | [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-read-the-image-and-generate-an-embedding-with-amazon-nova-2-multimodal-embeddings-in-cloudshell) <br> [Vector Bucket and Vector Index](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/) |
| Friday | **Multimodal search and matching** <br> - Compare text and image queries from embedding generation to filtering and ranking results. <br> - Trace matching in both directions between LOST and FOUND reports. Study how ground truth, Hit@K and MRR support evaluation. | 20/11/2026 | 20/11/2026 | [Multimodal Search](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/#search-and-notifications) <br> Automatic Matching <br> [LostLink Monitoring and Testing](../../5-workshop/5.9-monitoring-and-testing/) |

### Week 7 Outcomes:

* **Image analysis:** In the LostLink design, captions describe images in words and classification identifies the item category.
* **Search:** The two query methods accept different inputs. Both compare vectors to retrieve similar reports.
* **Evaluation:** Ranked results provide candidates for review. Evaluating accuracy requires comparison with report pairs whose matching status is known.

### References

* [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/)
* Image Captioning and Classification
* [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-read-the-image-and-generate-an-embedding-with-amazon-nova-2-multimodal-embeddings-in-cloudshell)
* [LostLink’s Two S3 Buckets](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/)
* [Lambda Function Configuration](../../5-workshop/5.5-lambda/)
* [Vector Bucket and Vector Index](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/)
* [Multimodal Search](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/#search-and-notifications)
* Automatic Matching
* [LostLink Monitoring and Testing](../../5-workshop/5.9-monitoring-and-testing/)
