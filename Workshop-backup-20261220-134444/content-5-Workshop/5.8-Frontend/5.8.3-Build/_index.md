---
title: "Build the frontend"
weight: 3
chapter: false
pre: "<b>5.8.3. </b>"
---

<!-- MEM 4 -->

Build the application into static hosting assets with the correct deployment environment settings.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 4:** npm run build and dist/ were recorded. Verify dependencies, Node version, commit, env, build log and actual ZIP for the current revision.
{{< /lostlink-warning >}}

Before each build, check Cognito settings, API endpoints and mock mode against [section 5.8.2](../5.8.2-connect-services/). If the hosting URL is pending, use the initial ZIP to create the app. After updating URL-dependent variables in [section 5.8.4](../5.8.4-amplify/#hosting), repeat the steps below and package the new build.

### Lab procedure

1. Open a terminal in the frontend directory.
2. Check environment variables. **🟨 Verify against deployment.**
3. Install dependencies. **🟨 Verify against deployment.**
4. Build the application.

   ```bash
   npm run build
   ```

5. Verify the `dist/` directory. **🟨 Verify against deployment.**
6. Package the build output into a ZIP file. **🟨 Verify against deployment.**

### Recorded deployment context

Check the build logs and required Node version against the actual source. Do not claim a current successful build without running it.

### Evidence screenshots to add

> **Insert screenshot: Build the frontend — evidence 1**

<!-- ![Build the frontend — evidence 1](/images/5-workshop/5.8.3/evidence-01.png) -->
