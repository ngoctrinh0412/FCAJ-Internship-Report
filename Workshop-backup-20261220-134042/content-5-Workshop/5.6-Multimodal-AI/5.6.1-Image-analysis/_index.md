---
title: "Build image captioning and classification"
weight: 1
chapter: false
pre: "<b>5.6.1. </b>"
---

<!-- MEM 3 -->

Captioning describes an image; classification identifies the item category. Outputs support data normalization and retrieval.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** This is the target workflow. Actual images, model ID, prompt, caption/classification response schema, data-field mapping and PoC/processing results are missing.
{{< /lostlink-warning >}}

### Amazon Bedrock {#bedrock}

The architecture in section [5.1.2](../../5.1-workshop-overview/5.1.2-architecture/) uses Nova Lite through the Amazon Bedrock endpoint in N. Virginia (`us-east-1`).

The Sydney (`ap-southeast-2`) check listed Nova Pro, Nova Lite, Nova Micro and Nova 2 Lite. The account was authorized to invoke Nova Lite and Nova 2 Lite.

Amazon Bedrock provides models for AI processing. Availability and invocation permissions can differ by region and account; verify before selecting pipeline models.

1. Open Amazon Bedrock.
2. Check the Region. **🟨 Verify against deployment.**
3. Open the model catalog.
4. Review available foundation models. **🟨 Verify against deployment.**
5. Check model-access permissions. **🟨 Verify against deployment.**
6. Identify the model IDs actually used. **🟨 Verify against deployment.**
7. Test model invocation. **🟨 Verify against deployment.**

### Lab procedure

1. Prepare a real test image.
2. Read the image from Amazon S3.
3. Prepare the image-analysis prompt.
4. Invoke the Bedrock model.
5. Extract the image caption.
6. Extract object classification.
7. Normalize the output.
8. Store processed results according to the system data structure.
9. Inspect the results.

### Recorded deployment context

Actual prompts, test images and caption/classification results are unavailable; do not invent evidence.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Main region | Sydney `ap-southeast-2` |
| Actual caption/classification model | **🟨 VERIFY** |
| Model ID/inference profile | **🟨 VERIFY** |
| Prompt, input image | **🟨 VERIFY** |
| Caption/classification output, JSON handling | **🟨 VERIFY** |
| Output storage and test results | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Check Amazon Bedrock models — evidence 1**

<!-- ![Check Amazon Bedrock models — evidence 1](/images/5-workshop/5.6.1/bedrock-evidence-01.png) -->

> **Insert screenshot: Build image captioning and classification — evidence 1**

<!-- ![Build image captioning and classification — evidence 1](/images/5-workshop/5.6.1/evidence-01.png) -->
