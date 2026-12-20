---
title: "Configure callback and logout URLs"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

<!-- MEM 1 -->

Callback and logout URLs determine redirects during authentication. Revisit this step after obtaining the real hosting URL.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Callback/sign-out URLs, OAuth flows/scopes and sign-in/sign-out results are unverified. The historical hosting URL is not automatically the callback path; check React routes.
{{< /lostlink-warning >}}

### Lab procedure

1. Open the Cognito app client.
2. Open managed-login settings.
3. Configure allowed callback URLs. **🟨 Verify against deployment.**
4. Configure allowed sign-out URLs. **🟨 Verify against deployment.**
5. Review OAuth flows and scopes against the real source code. **🟨 Verify against deployment.**
6. Save the settings. **🟨 Verify against deployment.**
7. Update exact URLs after deploying Amplify. **🟨 Verify against deployment.**
8. Test sign-in and sign-out. **🟨 Verify against deployment.**

### Recorded deployment context

Historical hosting URL: https://lostlink-frontend.amplify.app/ . It is the website address, not necessarily a callback path. Exact callback/logout settings are unconfirmed.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Recorded hosting URL | https://lostlink-frontend.amplify.app/ |
| Allowed callback URLs | **🟨 VERIFY** |
| Allowed sign-out URLs | **🟨 VERIFY** |
| OAuth flows, scopes | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Configure callback and logout URLs — evidence 1**

<!-- ![Configure callback and logout URLs — evidence 1](/images/5-workshop/5.4.4/evidence-01.png) -->
