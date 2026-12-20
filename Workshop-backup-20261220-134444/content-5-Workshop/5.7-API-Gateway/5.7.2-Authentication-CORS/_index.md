---
title: "Configure authentication and CORS"
weight: 2
chapter: false
pre: "<b>5.7.2. </b>"
---

<!-- MEM 1 -->

### 1. HTTP API – JWT Authorizer {#jwt}

An HTTP API JWT authorizer validates Cognito tokens before invoking Lambda for protected routes.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** JWT authorizer attachment remains unconfirmed. Verify name, identity source, issuer, audience, protected routes and tests with/without tokens; never publish tokens.
{{< /lostlink-warning >}}

1. Open the HTTP API.
2. Select Authorization.
3. Select Create authorizer. **🟨 Verify against deployment.**
4. Select JWT authorizer. **🟨 Verify against deployment.**
5. Enter the authorizer name. **🟨 Verify against deployment.**
6. Configure identity source. **🟨 Verify against deployment.**
7. Configure issuer URL from Cognito. **🟨 Verify against deployment.**
8. Configure audience from the app client. **🟨 Verify against deployment.**
9. Create the authorizer. **🟨 Verify against deployment.**
10. Attach it to protected HTTP routes. **🟨 Verify against deployment.**

Apply the changes to the [stage](../5.7.1-api-gateway/#stage) before testing.

1. Test with a valid token. **🟨 Verify against deployment.**
2. Test without a token. **🟨 Verify against deployment.**

The earlier guide proposed `$request.header.Authorization` as identity source and the app client ID as audience. Actual issuer, authorizer name, protected routes and results require verification. Do not include tokens in the workshop.

| Setting | Recorded value / missing information |
| --- | --- |
| Authorizer name | **🟨 VERIFY** |
| Identity source / issuer URL | **🟨 VERIFY** |
| Audience / protected routes | **🟨 VERIFY** |
| Test with / without token | **🟨 VERIFY** |

### 2. WebSocket API – `CUSTOM` / `$connect` {#connect}

If using WebSocket, use a `REQUEST` Lambda authorizer during the connection handshake. Attach it only to the `$connect` route. The HTTP API JWT authorizer does not apply to WebSocket. LostLink’s deployed settings remain unverified.

1. In the WebSocket API, create or select a Lambda authorizer. Check the identity source against the frontend and Lambda code.
2. Open **Routes → `$connect`**, set authorization to `CUSTOM` and select the authorizer. Configure the connection handler separately as the route integration.
3. Deploy the changes to the stage and try new connections with valid, missing and invalid credentials. Record each outcome.

### 3. HTTP API – CORS {#cors}

CORS permits browser requests to HTTP API from frontend origins. It does not replace authentication, so protected routes still need appropriate authorization.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Actual allowed origins, methods, headers, credentials and preflight/browser results are missing. A historical hosting URL does not imply CORS is configured.
{{< /lostlink-warning >}}

Check methods, headers and credentials against frontend requests. Once the hosting URL is available in [section 5.8.4](../../5.8-frontend/5.8.4-amplify/#hosting), complete these steps for the Amplify origin.

1. Open the HTTP API.
2. Select CORS.
3. Configure allowed origins. **🟨 Verify against deployment.**
4. Configure allowed methods. **🟨 Verify against deployment.**
5. Configure allowed headers. **🟨 Verify against deployment.**
6. Review related settings. **🟨 Verify against deployment.**
7. Save the configuration. **🟨 Verify against deployment.**
8. Apply the changes to the stage and check the browser preflight request.
9. Test requests from the frontend. **🟨 Verify against deployment.**

The historical hosting URL is https://lostlink-frontend.amplify.app/ ; actual allowed origins/methods/headers are unconfirmed. CORS does not replace API authentication.

| Setting | Recorded value / missing information |
| --- | --- |
| Allowed origins, methods, headers | **🟨 VERIFY** |
| Allow credentials / max age (if used) | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Configure a JWT authorizer — evidence 1**

<!-- ![Configure a JWT authorizer — evidence 1](/images/5-workshop/5.7.2/jwt-evidence-01.png) -->

> **Insert screenshot: Configure a JWT authorizer — evidence 2**

<!-- ![Configure a JWT authorizer — evidence 2](/images/5-workshop/5.7.2/jwt-evidence-02.png) -->

> **Insert screenshot: Configure CORS — evidence 1**

<!-- ![Configure CORS — evidence 1](/images/5-workshop/5.7.2/cors-evidence-01.png) -->
