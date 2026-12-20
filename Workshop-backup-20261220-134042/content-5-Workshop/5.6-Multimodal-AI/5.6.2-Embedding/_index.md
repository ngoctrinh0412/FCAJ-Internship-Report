---
title: "Build the embedding pipeline"
weight: 2
chapter: false
pre: "<b>5.6.2. </b>"
---

<!-- MEM 3 -->

Embeddings represent inputs as numeric vectors for similarity retrieval. Indexing and querying must use compatible representations.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Embedding model, region/inference profile, text/image/combined strategy, vector dimension, normalization, metadata and actual output are unconfirmed.
{{< /lostlink-warning >}}

### Amazon Bedrock {#bedrock}

The architecture in section [5.1.2](../../5.1-workshop-overview/5.1.2-architecture/) uses Nova Multimodal Embeddings through the Amazon Bedrock endpoint in N. Virginia (`us-east-1`).

The previous check found Nova Multimodal Embeddings invalid in Sydney (`ap-southeast-2`) and authorized in Virginia. The deployed model ID, Region and cross-region invocation remain unverified. Follow the [Bedrock checks](../5.6.1-image-analysis/#bedrock) for the embedding model.

### Lab procedure

1. Prepare text and image data.
2. Identify the actual embedding model.
3. Prepare model input.
4. Invoke the embedding model.
5. Extract the embedding vector.
6. Verify vector dimensions.
7. Normalize data for indexing.
8. Test the embedding pipeline.

### Recorded deployment context

Model, dimension and image/text combination strategy are not verified. Do not report Nova Multimodal Embeddings as deployed without evidence.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Model ID / Region / inference profile | **🟨 VERIFY** |
| Text/image/combined | **🟨 VERIFY** |
| Vector dimension | **🟨 VERIFY** |
| Input/output, normalization, metadata | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Build the embedding pipeline — evidence 1**

<!-- ![Build the embedding pipeline — evidence 1](/images/5-workshop/5.6.2/evidence-01.png) -->
