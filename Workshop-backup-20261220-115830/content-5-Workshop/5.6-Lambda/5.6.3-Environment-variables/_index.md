---
title: "Configure environment variables"
weight: 3
chapter: false
pre: "<b>5.5.3. </b>"
---

<!-- MEM 2 -->

Environment variables provide Lambda with resource configuration without hard-coding settings into source.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Exact Lambda environment variable lists are missing. Get keys from source, values from deployed resources and redact secrets/tokens/credentials.
{{< /lostlink-warning >}}

### Lab procedure

1. Open the Lambda function.
2. Select Configuration.
3. Select Environment variables.
4. Select Edit.
5. Add keys and values required by the source code. **🟨 Verify against deployment.**
6. Save the configuration. **🟨 Verify against deployment.**
7. Review the environment variables. **🟨 Verify against deployment.**
8. Repeat for other functions. **🟨 Verify against deployment.**

### Recorded deployment context

Do not invent variable names or expose secrets/tokens in screenshots. The exact environment-variable list is unavailable.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Function name | **🟨 VERIFY** |
| Environment variable keys | **🟨 VERIFY** |
| Value / source | **🟨 VERIFY** — redact secrets |

### Evidence screenshots to add

> **Insert screenshot: Configure environment variables — evidence 1**

<!-- ![Configure environment variables — evidence 1](/images/5-workshop/5.5.3/evidence-01.png) -->
