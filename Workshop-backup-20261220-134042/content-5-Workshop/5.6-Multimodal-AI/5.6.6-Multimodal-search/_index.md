---
title: "Build multimodal search"
weight: 6
chapter: false
pre: "<b>5.6.6. </b>"
---

<!-- MEM 3 -->

Choose how to generate the query vector based on the input. Both methods use an [embedding pipeline](../5.6.2-embedding/) compatible with the [vector index](../5.6.3-vector-storage/).

### Text-to-Image Search

Text-to-image search retrieves candidates whose images or representations match a text query.

1. Prepare a text query.
2. Generate an embedding from the text.

### Image-to-Image Search

Image-to-image search uses a query image to find reports with similar features.

1. Prepare a query image.
2. Process the input image.
3. Generate the image embedding.

### Query the index and rank results

1. Query the vector index.
2. Retrieve similar vectors.
3. For text queries, apply the filters.
4. Retrieve associated report details.
5. Rank search results.
6. Return results to the backend.
7. Test using actual data.

### Deployment configuration to verify

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Search Lambda code, API route, query model, vector index, Top-K, metric, threshold, filters, ranking and real test results are unverified.
{{< /lostlink-warning >}}

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Image preprocessing, embedding model, index, request/response, Top-K and real image-search results are unverified.
{{< /lostlink-warning >}}

| Setting | Recorded value / missing information |
| --- | --- |
| Search Lambda / API route | **🟨 VERIFY** |
| Model / region / vector index | **🟨 VERIFY** |
| Top-K, threshold, filter, ranking | **🟨 VERIFY** |
| Query / test results | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Build text-to-image search — evidence 1**

<!-- ![Build text-to-image search — evidence 1](/images/5-workshop/5.6.6/evidence-01.png) -->

> **Insert screenshot: Build image-to-image search — evidence 1**

<!-- ![Build image-to-image search — evidence 1](/images/5-workshop/5.6.6/evidence-02.png) -->
