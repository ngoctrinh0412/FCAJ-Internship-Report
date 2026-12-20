---
title: "Configure CORS"
weight: 5
chapter: false
pre: "<b>5.7.5. </b>"
---

<!-- MEM 1 -->

CORS permits browser requests to HTTP API from frontend origins. It does not replace authentication, so protected routes still need appropriate authorization.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Actual allowed origins, methods, headers, credentials and preflight/browser results are missing. A historical hosting URL does not imply CORS is configured.
{{< /lostlink-warning >}}

### Lab procedure

1. Open the HTTP API.
2. Select CORS.
3. Configure allowed origins. **🟨 Verify against deployment.**
4. Configure allowed methods. **🟨 Verify against deployment.**
5. Configure allowed headers. **🟨 Verify against deployment.**
6. Review related settings. **🟨 Verify against deployment.**
7. Save the configuration. **🟨 Verify against deployment.**
8. Update the origin after deploying Amplify. **🟨 Verify against deployment.**
9. Test requests from the frontend. **🟨 Verify against deployment.**

### Recorded deployment context

The historical hosting URL is https://lostlink-frontend.amplify.app/ ; actual allowed origins/methods/headers are unconfirmed. CORS does not replace API authentication.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Allowed origins, methods, headers | **🟨 VERIFY** |
| Allow credentials / max age (if used) | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Configure CORS — evidence 1**

<!-- ![Configure CORS — evidence 1](/images/5-workshop/5.7.5/evidence-01.png) -->
