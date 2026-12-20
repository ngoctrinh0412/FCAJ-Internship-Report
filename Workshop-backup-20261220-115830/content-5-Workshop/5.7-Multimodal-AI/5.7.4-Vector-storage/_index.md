---
title: "Set up vector bucket and vector index"
weight: 4
chapter: false
pre: "<b>5.6.4. </b>"
---

<!-- MEM 3 -->

Vector storage holds embeddings and metadata. Create the bucket/index only for the actual storage technology and model used.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** S3 Vectors was discussed as the design. Listing in Sydney succeeded, but there is no evidence a vector bucket/index was created; Virginia/Singapore were SCP-denied. Confirm actual technology, region, bucket/index, dimension, metric, metadata and query output.
{{< /lostlink-warning >}}

### Lab procedure

1. Check S3 Vectors availability in the deployment Region.
2. Open Amazon S3 Vectors if available and selected.
3. Create the vector bucket.
4. Create the vector index.
5. Configure the index name.
6. Configure vector dimensions.
7. Configure the distance metric.
8. Configure access permissions.
9. Test vector writes and queries.
10. Review the results.

### Recorded deployment context

S3 Vectors was the original design. Verify availability and permissions in Sydney before creation.

Previous checks encountered SCP restrictions in Virginia/Singapore and did not confirm successful S3 Vectors deployment in Sydney. If a different storage technology was actually used, document that implementation without inventing one.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Actual vector storage / region | **🟨 VERIFY** |
| Vector bucket name | **🟨 VERIFY** |
| Vector index name/ARN | **🟨 VERIFY** |
| Dimension and distance metric | **🟨 VERIFY** |
| Metadata, access permissions | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Set up vector bucket and vector index — evidence 1**

<!-- ![Set up vector bucket and vector index — evidence 1](/images/5-workshop/5.6.4/evidence-01.png) -->
