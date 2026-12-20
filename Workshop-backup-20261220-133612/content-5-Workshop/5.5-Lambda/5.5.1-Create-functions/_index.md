---
title: "Create Lambda functions"
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

<!-- MEM 2 -->

AWS Lambda handles backend and AI tasks. Reuse one creation workflow for each function, varying settings according to the actual inventory.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Only lostlink-api and its role are recorded. Verify all other function names, runtimes, architecture, memory, timeout and execution roles with MEM 2/MEM 3.
{{< /lostlink-warning >}}

### Lab procedure

1. Open AWS Lambda.
2. Select Functions → Create function.
3. Choose the creation method.
4. Enter the function name. **🟨 Verify against deployment.**
5. Select the runtime. **🟨 Verify against deployment.**
6. Select the architecture. **🟨 Verify against deployment.**
7. Attach the execution role. **🟨 Verify against deployment.**
8. Create the function.
9. Configure memory and timeout as required. **🟨 Verify against deployment.**
10. Repeat for remaining Lambda functions. **🟨 Verify against deployment.**

### Recorded deployment context

Do not invent names, runtimes, timeouts or memory values for unconfirmed functions.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Backend function | `lostlink-api` |
| Execution role | `lostlink-api-lambda-role` |
| Runtime, architecture, handler | **🟨 VERIFY** |
| Memory, timeout | **🟨 VERIFY** |
| Processing/search/WebSocket functions | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Create Lambda functions — evidence 1**

<!-- ![Create Lambda functions — evidence 1](/images/5-workshop/5.5.1/evidence-01.png) -->

> **Insert screenshot: Create Lambda functions — evidence 2**

<!-- ![Create Lambda functions — evidence 2](/images/5-workshop/5.5.1/evidence-02.png) -->
