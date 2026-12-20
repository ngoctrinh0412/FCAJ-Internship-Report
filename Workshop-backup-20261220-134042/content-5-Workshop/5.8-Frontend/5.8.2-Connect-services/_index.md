---
title: "Configure Cognito and backend connections"
weight: 2
chapter: false
pre: "<b>5.8.2. </b>"
---

<!-- MEM 4 -->

Connect the frontend to Cognito and the backend using the settings prepared in sections [5.4](../../5.4-cognito/) and [5.7](../../5.7-api-gateway/).

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 4:** Verify the actual env file, keys, Cognito domain, HTTP/WebSocket endpoints, mock flag and connectivity. VITE_USE_MOCK=true was recorded in .env.example only; do not expose secrets/tokens in the browser.
{{< /lostlink-warning >}}

### Lab procedure

1. Prepare the frontend environment configuration file. **🟨 Verify against deployment.**
2. Configure the AWS Region.
3. Configure the Cognito user pool ID.
4. Configure the app client ID. **🟨 Verify against deployment.**
5. Configure the Cognito domain. **🟨 Verify against deployment.**
6. Configure the HTTP API endpoint. **🟨 Verify against deployment.**
7. Configure the WebSocket endpoint if deployed. **🟨 Verify against deployment.**
8. Check mock-data mode. **🟨 Verify against deployment.**
9. Test the backend connection. **🟨 Verify against deployment.**

### Recorded deployment context

Historical discussions reported `VITE_USE_MOCK=true` in .env.example; verify the current file. Do not invent endpoint variable names or expose secrets/tokens in frontend code.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Region / user pool ID / app client ID | From section [5.4](../../5.4-cognito/); verify deployed values |
| Cognito domain / HTTP endpoint | **🟨 VERIFY** |
| WebSocket endpoint | **🟨 VERIFY** |
| Mock flag, env keys | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Configure Cognito and backend connections — evidence 1**

<!-- ![Configure Cognito and backend connections — evidence 1](/images/5-workshop/5.8.2/evidence-01.png) -->
