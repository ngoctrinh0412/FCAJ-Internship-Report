---
title: "Configure Lambda integrations and API routes"
weight: 3
chapter: false
pre: "<b>5.8.3. </b>"
---

### Common procedure

1. Open the API.
2. Create an integration to the actual Lambda.
3. Under Routes, specify HTTP method and resource path for HTTP API, or route key for WebSocket.
4. Attach the relevant integration to the route.
5. Configure appropriate authorization, deploy changes and test.
6. Repeat for every route in the actual source.

| API | Retrieve from the console |
| --- | --- |
| HTTP API | Method, path, Lambda, authorization |
| WebSocket API | Route key, Lambda, applicable authorization |

The old guide illustrated /reports, /upload, /search and /matches. These examples are not verified deployed routes. Retrieve the actual route inventory from API Gateway and backend code.

### Evidence screenshots to add

> **Insert screenshot: Configure Lambda integrations and API routes — evidence 1**

<!-- ![Configure Lambda integrations and API routes — evidence 1](/images/5-workshop/5.8.3/evidence-01.png) -->

> **Insert screenshot: Configure Lambda integrations and API routes — evidence 2**

<!-- ![Configure Lambda integrations and API routes — evidence 2](/images/5-workshop/5.8.3/evidence-02.png) -->
