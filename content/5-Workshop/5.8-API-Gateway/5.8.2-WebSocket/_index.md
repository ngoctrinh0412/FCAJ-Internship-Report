---
title: "Create a WebSocket API"
weight: 2
chapter: false
pre: "<b>5.8.2. </b>"
---

WebSocket was added to the outline to support notifications between the system and users. Actual implementation settings are unavailable.

1. Open **API Gateway → Create API**, choose **WebSocket API**.
2. Enter the API name and route selection expression from the team's WebSocket code.
3. Verify the actual connect, disconnect and message-handling routes; configure integrations using section 5.8.3.
4. Create a stage, deploy the API and record its WebSocket URL.
5. Verify authentication, connection management and notification-send permissions against Lambda code.
6. Integrate the frontend and test notification delivery only with verified API, routes and mappings.

| Setting to verify | Source |
| --- | --- |
| API name, stage and endpoint | WebSocket API Console |
| Route selection expression and routes | API Gateway and source |
| Integrations, authentication, connection management | Lambda and API Gateway |

Do not assume an HTTP API JWT authorizer also applies to WebSocket. SNS/SES or other notification mechanisms are not confirmed.

### Evidence screenshots to add

> **Insert screenshot: Create a WebSocket API — evidence 1**

<!-- ![Create a WebSocket API — evidence 1](/images/5-workshop/5.8.2/evidence-01.png) -->

> **Insert screenshot: Create a WebSocket API — evidence 2**

<!-- ![Create a WebSocket API — evidence 2](/images/5-workshop/5.8.2/evidence-02.png) -->
