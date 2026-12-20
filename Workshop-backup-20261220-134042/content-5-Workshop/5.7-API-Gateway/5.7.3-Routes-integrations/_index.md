---
title: "Configure Lambda integrations and API routes"
weight: 3
chapter: false
pre: "<b>5.7.3. </b>"
---

<!-- MEM 2 -->

Create integrations and routes for each API type. Reuse the procedure and list route-specific settings in a table.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Actual route inventory, methods/paths, WebSocket keys, Lambda names and per-route authorization are missing. Earlier sample routes are not actual deployed routes.
{{< /lostlink-warning >}}

### Lab procedure

1. Open API Gateway.
2. Select HTTP API or WebSocket API.
3. Open Integrations.
4. Create a Lambda integration.
5. Select the Lambda function.
6. Open Routes.
7. Configure HTTP method/path or the WebSocket route key.
8. Attach the integration to the route.
9. Repeat for remaining routes.
10. Deploy the API.
11. Verify routes and integrations.

### Recorded deployment context

The old guide illustrated /reports, /upload, /search and /matches. These examples are not verified deployed routes. Retrieve the actual route inventory from API Gateway and backend code.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| HTTP API: method, path, integration | **🟨 VERIFY** |
| WebSocket: route key, integration | **🟨 VERIFY** |
| Authorization per route | **🟨 VERIFY** |

### Actual route inventory to complete

| API type | Method/route key | Resource path | Lambda integration | Authorization |
| --- | --- | --- | --- | --- |
| HTTP API | **🟨 VERIFY** | **🟨 VERIFY** | **🟨 VERIFY** | **🟨 VERIFY** |
| WebSocket API | **🟨 VERIFY** | — | **🟨 VERIFY** | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Configure Lambda integrations and API routes — evidence 1**

<!-- ![Configure Lambda integrations and API routes — evidence 1](/images/5-workshop/5.7.3/evidence-01.png) -->

> **Insert screenshot: Configure Lambda integrations and API routes — evidence 2**

<!-- ![Configure Lambda integrations and API routes — evidence 2](/images/5-workshop/5.7.3/evidence-02.png) -->
