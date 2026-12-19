---
title: "Set up vector bucket and vector index"
weight: 4
chapter: false
pre: "<b>5.7.4. </b>"
---

S3 Vectors was the original design. Verify availability and permissions in Sydney before creation.

1. Inspect the deployment environment's vector buckets/indexes.
2. Only if available and actually selected by the team, create a vector bucket and index.
3. Configure name, dimensions and distance metric using the actual embedding model.
4. Verify write/query access using a real vector from section 5.7.3.
5. Record the index ARN/name for processing and search.

Previous checks encountered SCP restrictions in Virginia/Singapore and did not confirm successful S3 Vectors deployment in Sydney. If a different storage technology was actually used, document that implementation without inventing one.

### Evidence screenshots to add

> **Insert screenshot: Set up vector bucket and vector index — evidence 1**

<!-- ![Set up vector bucket and vector index — evidence 1](/images/5-workshop/5.7.4/evidence-01.png) -->
