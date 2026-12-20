---
title: "Deploy the frontend on AWS Amplify"
weight: 4
chapter: false
pre: "<b>5.8.4. </b>"
---

<!-- MEM 1 -->

Amplify Hosting deploys the frontend. The project history recorded a sample manual ZIP-upload deployment.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Sample ZIP deployment of lostlink-frontend and historical hosting URL were recorded. Verify actual app/branch, deployment status and revision; do not claim automated GitHub CI/CD or completed backend integration.
{{< /lostlink-warning >}}

### 1. Create an Amplify application

1. Open AWS Amplify.
2. Create an Amplify application.
3. Choose manual deployment.
4. Enter the application name. **🟨 Verify against deployment.**
5. Upload the built ZIP file.
6. Deploy the application.
7. Verify deployment status. **🟨 Verify against deployment.**
8. Record the hosting URL. **🟨 Verify against deployment.**

A sample application deployment was recorded as successful. Do not report automated GitHub CI/CD without confirmation.

| Setting | Recorded value / missing information |
| --- | --- |
| Application name | `lostlink-frontend` |
| Recorded deployment | ZIP upload |
| Historical hosting URL | https://lostlink-frontend.amplify.app/ |
| Branch / revision / current deploy status | **🟨 VERIFY** |

### 2. Apply the hosting URL {#hosting}

<!-- MEM 4 -->

After obtaining the hosting URL, finalize Cognito, API Gateway and frontend settings, then redeploy.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 4:** Verify callback/logout, CORS, both endpoints, JWT, mock status, build/redeploy and E2E results. Disable mock only after the real backend works.
{{< /lostlink-warning >}}

1. Combine the current hosting URL with the paths from the source to determine the full callback and logout URLs. Update **Allowed callback URLs** and **Allowed sign-out URLs** on the [Cognito app client](../../5.4-cognito/5.4.4-callback-logout/).
2. Update **Allow origins** in [HTTP API CORS](../../5.7-api-gateway/5.7.2-authentication-cors/#cors). Use the site origin with its scheme, host and port if applicable. Omit callback and logout paths.
3. Update frontend redirect variables as required by the source. Recheck the HTTP API endpoint, JWT configuration and, if deployed, the WebSocket endpoint and `$connect` authorization.
4. [Rebuild and package a new ZIP](../5.8.3-build/), upload it to the intended Amplify app and branch, and check deployment status and the hosting URL.
5. Retest all connections in [section 5.9.3](../../5.9-monitoring-and-testing/5.9.3-functional-testing/#website).

Do not report complete integration if only the demo website was tested.

### Evidence screenshots to add

> **Insert screenshot: Create an Amplify application — evidence 1**

<!-- ![Create an Amplify application — evidence 1](/images/5-workshop/5.8.4/evidence-01.png) -->

> **Insert screenshot: Create an Amplify application — evidence 2**

<!-- ![Create an Amplify application — evidence 2](/images/5-workshop/5.8.4/evidence-02.png) -->

> **Insert screenshot: Complete service integration — evidence 1**

<!-- ![Complete service integration — evidence 1](/images/5-workshop/5.8.4/integration-evidence-01.png) -->

> **Insert screenshot: Complete service integration — evidence 2**

<!-- ![Complete service integration — evidence 2](/images/5-workshop/5.8.4/integration-evidence-02.png) -->
