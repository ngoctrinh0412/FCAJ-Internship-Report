---
title: "System workflows"
weight: 3
chapter: false
pre: "<b>5.1.3. </b>"
---

<!-- MEM 2 -->

### Report workflow

1. Authenticate through Cognito.
2. Submit a LOST or FOUND report through the API.
3. Store images in S3 and report metadata in DynamoDB.
4. The intended AI workflow consumes stream events, analyzes images and generates a search representation.
5. Matching results are returned or stored for user review.

### Search and notifications

1. Supply a description or image.
2. The backend searches similar reports and ranks results using contextual, spatial and temporal information.
3. When a suitable candidate is found, the intended notification flow informs relevant users; WebSocket is covered in section [5.7.1](../../5.7-api-gateway/5.7.1-api-gateway/#websocket).
4. Users verify the item; similarity alone does not prove ownership.

These are intended business workflows, not evidence of a working automated notification channel.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Verify image upload (API or presigned URL), AI processing, match persistence, connection management and delivery. Complete E2E evidence is unavailable.
{{< /lostlink-warning >}}

### Evidence screenshots to add

> **Insert screenshot: System workflows — evidence 1**

<!-- ![System workflows — evidence 1](/images/5-workshop/5.1.3/evidence-01.png) -->

> **Insert screenshot: System workflows — evidence 2**

<!-- ![System workflows — evidence 2](/images/5-workshop/5.1.3/evidence-02.png) -->
