---
title: "Create and configure API Gateway"
weight: 1
chapter: false
pre: "<b>5.7.1. </b>"
---

<!-- MEM 1 -->

In **Amazon API Gateway**, select **Create API** for each API you need.

### 1. HTTP API {#http-api}

HTTP API exposes backend Lambda operations to the frontend. Record API ID and stage for consistent endpoint configuration.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** HTTP API lostlink-http-api, ID 7xkx679s4k, stage $default in Sydney were recorded. Verify current invoke URL, integrations and operational routes.
{{< /lostlink-warning >}}

1. Choose HTTP API.
2. Enter the API name.
3. Configure an initial integration if required. **🟨 Verify against deployment.**
4. Configure the stage. **🟨 Verify against deployment.**
5. Create the HTTP API.
6. Check the API ID. **🟨 Verify against deployment.**

The API was created historically; operation of all routes is not confirmed. AWS generates new IDs and URLs for a new lab.

| Setting | Recorded value / missing information |
| --- | --- |
| API name | `lostlink-http-api` |
| Historical API ID | `7xkx679s4k` |
| Historical stage | `$default` |
| Region | `ap-southeast-2` |
| Invoke URL / routes / integration | **🟨 VERIFY** |

### 2. WebSocket API {#websocket}

<!-- MEM 2 -->

WebSocket is included in the design for match notifications. Follow these steps only if the team actually deploys WebSocket.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** The entire WebSocket configuration is unverified: name/ID, region, stage, endpoint, route selection expression/keys, connection storage, Lambda integrations, auth and send permissions. Do not assume HTTP JWT authorization applies to WebSocket.
{{< /lostlink-warning >}}

1. Select WebSocket API.
2. Enter the API name.
3. Configure the route selection expression.
4. Configure routes according to the deployed source.
5. Choose a stage, review the settings and create the WebSocket API.

Do not assume an HTTP API JWT authorizer also applies to WebSocket. SNS/SES or other notification mechanisms are not confirmed.

| Setting | Recorded value / missing information |
| --- | --- |
| WebSocket API name, ID, region | **🟨 VERIFY** |
| Route selection expression / stage | **🟨 VERIFY** |
| WebSocket URL / route keys | **🟨 VERIFY** |
| Connection storage, auth, Lambda, notification | **🟨 VERIFY** |

### 3. Lambda Integrations {#integrations}

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Actual route inventory, methods/paths, WebSocket keys, Lambda names and per-route authorization are missing. Earlier sample routes are not actual deployed routes.
{{< /lostlink-warning >}}

1. Select HTTP API or WebSocket API.
2. Open Integrations.
3. Check for an existing integration. If needed, create a Lambda integration and select the function used by the backend.

### 4. Routes {#routes}

The old guide illustrated /reports, /upload, /search and /matches. These examples are not verified deployed routes. Retrieve the actual route inventory from API Gateway and backend code.

1. Open Routes.
2. Configure HTTP method/path or the WebSocket route key.
3. Attach the integration to the route.
4. Repeat for remaining routes.
5. Verify routes and integrations.

#### Actual route inventory to complete

| API type | Method/route key | Resource path | Lambda integration | Authorization |
| --- | --- | --- | --- | --- |
| HTTP API | **🟨 VERIFY** | **🟨 VERIFY** | **🟨 VERIFY** | **🟨 VERIFY** |
| WebSocket API | **🟨 VERIFY** | — | **🟨 VERIFY** | **🟨 VERIFY** |

### 5. Stage {#stage}

1. Check each API stage. Before allowing access, [configure authorization in section 5.7.2](../5.7.2-authentication-cors/) for protected HTTP routes and for `$connect` if using WebSocket.
2. If automatic deployment is disabled, choose **Deploy API** after updating routes, integrations and authorization. Verify the deployment on the intended stage.
3. Record the invoke URL. **🟨 Verify against deployment.**
4. If WebSocket is deployed, record the stage’s WebSocket endpoint. Test connection, disconnection and sending and receiving notifications in [section 5.9.3](../../5.9-monitoring-and-testing/5.9.3-functional-testing/).

### Evidence screenshots to add

> **Insert screenshot: Create an HTTP API — evidence 1**

<!-- ![Create an HTTP API — evidence 1](/images/5-workshop/5.7.1/evidence-01.png) -->

> **Insert screenshot: Create a WebSocket API — evidence 1**

<!-- ![Create a WebSocket API — evidence 1](/images/5-workshop/5.7.1/websocket-evidence-01.png) -->

> **Insert screenshot: Create a WebSocket API — evidence 2**

<!-- ![Create a WebSocket API — evidence 2](/images/5-workshop/5.7.1/websocket-evidence-02.png) -->

> **Insert screenshot: Configure Lambda integrations and API routes — evidence 1**

<!-- ![Configure Lambda integrations and API routes — evidence 1](/images/5-workshop/5.7.1/routes-evidence-01.png) -->

> **Insert screenshot: Configure Lambda integrations and API routes — evidence 2**

<!-- ![Configure Lambda integrations and API routes — evidence 2](/images/5-workshop/5.7.1/routes-evidence-02.png) -->
