---
title: "Set up vector bucket and vector index"
weight: 3
chapter: false
pre: "<b>5.6.3. </b>"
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
4. Start creating a vector index and enter its name.
5. Check the dimension against the [embedding pipeline](../5.6.2-embedding/) output. The [design](../../5.1-workshop-overview/5.1.4-aws-services/) specifies 1024 dimensions. Verify the actual value before creating the index.
6. Configure the vector dimension and distance metric.
7. Create the vector index.
8. Configure access permissions.
9. Test vector writes and queries.
10. Review the results.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Actual vector storage / region | **🟨 VERIFY** |
| Vector bucket name | **🟨 VERIFY** |
| Vector index name/ARN | **🟨 VERIFY** |
| Dimension and distance metric | **🟨 VERIFY** |
| Metadata, access permissions | **🟨 VERIFY** |

**LostLink evidence** — Vector bucket and index if created.
