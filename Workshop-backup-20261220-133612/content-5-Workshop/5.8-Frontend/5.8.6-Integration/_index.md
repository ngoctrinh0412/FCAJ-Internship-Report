---
title: "Complete service integration"
weight: 6
chapter: false
pre: "<b>5.8.6. </b>"
---

<!-- MEM 4 -->

After obtaining the hosting URL, finalize Cognito, API Gateway and frontend settings, then redeploy.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 4:** Verify callback/logout, CORS, both endpoints, JWT, mock status, build/redeploy and E2E results. Disable mock only after the real backend works.
{{< /lostlink-warning >}}

### Lab procedure

1. Update the callback URL in Cognito.
2. Update the logout URL.
3. Update CORS in API Gateway.
4. Verify the HTTP API endpoint.
5. Verify the WebSocket endpoint if deployed.
6. Verify JWT authentication.
7. Complete frontend integration.
8. Rebuild the application.
9. Redeploy to Amplify.
10. Retest all connections.

### Recorded deployment context

Do not report complete integration if only the demo website was tested.

### Evidence screenshots to add

> **Insert screenshot: Complete service integration — evidence 1**

<!-- ![Complete service integration — evidence 1](/images/5-workshop/5.8.6/evidence-01.png) -->

> **Insert screenshot: Complete service integration — evidence 2**

<!-- ![Complete service integration — evidence 2](/images/5-workshop/5.8.6/evidence-02.png) -->
