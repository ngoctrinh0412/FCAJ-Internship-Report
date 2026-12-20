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

Check OAuth flows and scopes against the source and identify the application redirect paths. If the hosting URL is unavailable, complete the following steps during [Amplify deployment](../../5.8-frontend/5.8.4-amplify/#hosting).

1. Configure allowed callback URLs. **🟨 Verify against deployment.**
2. Configure allowed sign-out URLs. **🟨 Verify against deployment.**
3. Save the settings. **🟨 Verify against deployment.**

| Setting | Recorded value / missing information |
| --- | --- |
| Recorded hosting URL | https://lostlink-frontend.amplify.app/ |
| Allowed callback URLs | **🟨 VERIFY** |
| Allowed sign-out URLs | **🟨 VERIFY** |
| OAuth flows, scopes | **🟨 VERIFY** |

**LostLink evidence** — Allowed callback and sign-out URLs.
