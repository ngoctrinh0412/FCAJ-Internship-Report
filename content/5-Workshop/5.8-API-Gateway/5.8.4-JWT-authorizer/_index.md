---
title: "Configure a JWT authorizer"
weight: 4
chapter: false
pre: "<b>5.8.4. </b>"
---

1. Open HTTP API → Authorization.
2. Create a JWT authorizer.
3. Configure identity source, issuer and audience using the actual pool/client from section 5.5.
4. Review and save the authorizer.
5. Attach it to protected HTTP routes.
6. Test requests with and without a valid token; inspect responses and logs.

The earlier guide proposed `$request.header.Authorization` as identity source and the app client ID as audience. Actual issuer, authorizer name, protected routes and results require verification. Do not include tokens in the workshop.

### Evidence screenshots to add

> **Insert screenshot: Configure a JWT authorizer — evidence 1**

<!-- ![Configure a JWT authorizer — evidence 1](/images/5-workshop/5.8.4/evidence-01.png) -->

> **Insert screenshot: Configure a JWT authorizer — evidence 2**

<!-- ![Configure a JWT authorizer — evidence 2](/images/5-workshop/5.8.4/evidence-02.png) -->
