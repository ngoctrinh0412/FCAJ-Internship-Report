---
title: "Check Amazon Bedrock models"
weight: 1
chapter: false
pre: "<b>5.6.1. </b>"
---

<!-- MEM 3 -->

Amazon Bedrock provides models for AI processing. Availability and invocation permissions can differ by region and account; verify before selecting pipeline models.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Sydney checks found Nova Lite/Nova 2 Lite available and authorized; Nova Multimodal Embeddings was not valid in Sydney but authorized in Virginia. Final model ID/region and cross-region invocation are unverified.
{{< /lostlink-warning >}}

### Lab procedure

1. Open Amazon Bedrock.
2. Check the Region. **🟨 Verify against deployment.**
3. Open the model catalog.
4. Review available foundation models. **🟨 Verify against deployment.**
5. Check model-access permissions. **🟨 Verify against deployment.**
6. Identify the model IDs actually used. **🟨 Verify against deployment.**
7. Test model invocation. **🟨 Verify against deployment.**

### Recorded deployment context

The historical check listed Nova Pro, Nova Lite, Nova Micro and Nova 2 Lite. Nova Multimodal Embeddings was not confirmed available in Sydney at that time; the final pipeline model remains unverified.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Main region | Sydney `ap-southeast-2` |
| Actual caption/classification model | **🟨 VERIFY** |
| Actual embedding model / region | **🟨 VERIFY** |
| Model ID/inference profile | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Check Amazon Bedrock models — evidence 1**

<!-- ![Check Amazon Bedrock models — evidence 1](/images/5-workshop/5.6.1/evidence-01.png) -->
