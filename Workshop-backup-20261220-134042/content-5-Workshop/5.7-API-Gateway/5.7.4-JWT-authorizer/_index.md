---
title: "Configure a JWT authorizer"
weight: 4
chapter: false
pre: "<b>5.7.4. </b>"
---

<!-- MEM 1 -->

An HTTP API JWT authorizer validates Cognito tokens before invoking Lambda for protected routes.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** JWT authorizer attachment remains unconfirmed. Verify name, identity source, issuer, audience, protected routes and tests with/without tokens; never publish tokens.
{{< /lostlink-warning >}}

### Lab procedure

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
11. Test with a valid token. **🟨 Verify against deployment.**
12. Test without a token. **🟨 Verify against deployment.**

### Recorded deployment context

The earlier guide proposed `$request.header.Authorization` as identity source and the app client ID as audience. Actual issuer, authorizer name, protected routes and results require verification. Do not include tokens in the workshop.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Authorizer name | **🟨 VERIFY** |
| Identity source / issuer URL | **🟨 VERIFY** |
| Audience / protected routes | **🟨 VERIFY** |
| Test with / without token | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Configure a JWT authorizer — evidence 1**

<!-- ![Configure a JWT authorizer — evidence 1](/images/5-workshop/5.7.4/evidence-01.png) -->

> **Insert screenshot: Configure a JWT authorizer — evidence 2**

<!-- ![Configure a JWT authorizer — evidence 2](/images/5-workshop/5.7.4/evidence-02.png) -->
