---
title: "Create a WebSocket API"
weight: 2
chapter: false
pre: "<b>5.7.2. </b>"
---

<!-- MEM 2 -->

WebSocket is included in the design for match notifications. Follow these steps only if the team actually deploys WebSocket.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** The entire WebSocket configuration is unverified: name/ID, region, stage, endpoint, route selection expression/keys, connection storage, Lambda integrations, auth and send permissions. Do not assume HTTP JWT authorization applies to WebSocket.
{{< /lostlink-warning >}}

### Lab procedure

1. Open Amazon API Gateway.
2. Select Create API.
3. Select WebSocket API.
4. Enter the API name.
5. Configure the route selection expression.
6. Configure routes according to the deployed source.
7. Configure connection authentication.
8. Configure the stage.
9. Deploy WebSocket API.
10. Record the WebSocket endpoint.
11. Test connect and disconnect.
12. Test sending and receiving notifications.

### Recorded deployment context

WebSocket was added to the outline to support notifications between the system and users. Actual implementation settings are unavailable.


Do not assume an HTTP API JWT authorizer also applies to WebSocket. SNS/SES or other notification mechanisms are not confirmed.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| WebSocket API name, ID, region | **🟨 VERIFY** |
| Route selection expression / stage | **🟨 VERIFY** |
| WebSocket URL / route keys | **🟨 VERIFY** |
| Connection storage, auth, Lambda, notification | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Create a WebSocket API — evidence 1**

<!-- ![Create a WebSocket API — evidence 1](/images/5-workshop/5.7.2/evidence-01.png) -->

> **Insert screenshot: Create a WebSocket API — evidence 2**

<!-- ![Create a WebSocket API — evidence 2](/images/5-workshop/5.7.2/evidence-02.png) -->
