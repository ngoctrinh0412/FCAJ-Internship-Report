---
title: "Create and configure Lambda functions"
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

<!-- MEM 2 -->

AWS Lambda handles backend and AI tasks. Reuse one creation workflow for each function, varying settings according to the actual inventory.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Only lostlink-api and its role are recorded. Verify all other function names, runtimes, architecture, memory, timeout and execution roles with MEM 2/MEM 3.
{{< /lostlink-warning >}}

### Function settings

| Lambda | Function name | IAM execution role |
| --- | --- | --- |
| Backend | `lostlink-api` | `lostlink-api-lambda-role` |
| Processing | **🟨 VERIFY** | **🟨 VERIFY** |
| Search | **🟨 VERIFY** | **🟨 VERIFY** |
| WebSocket | **🟨 VERIFY** | **🟨 VERIFY** |

| Setting | Recorded value / missing information |
| --- | --- |
| Runtime, architecture, handler | **🟨 VERIFY** |
| Memory, timeout | **🟨 VERIFY** |
| Source path, handler, dependencies | **🟨 VERIFY** |
| Commit/tag or deployment ZIP | **🟨 VERIFY** |
| Environment variable keys | **🟨 VERIFY** |
| Value / source | **🟨 VERIFY** — redact secrets |

Do not invent names, runtimes, timeouts or memory values for unconfirmed functions.

### 1. Create Lambda functions

1. Open AWS Lambda.
2. Select Functions → Create function.
3. Choose the creation method.
4. Enter the function name. **🟨 Verify against deployment.**
5. Select the runtime. **🟨 Verify against deployment.**
6. Select the architecture. **🟨 Verify against deployment.**
7. Attach the execution role. **🟨 Verify against deployment.**
8. Create the function.
9. Configure memory and timeout as required. **🟨 Verify against deployment.**

### 2. Deploy Lambda source code

Deploy the actual team backend/AI code. Confirm handler and runtime match the source before testing.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Retrieve each function’s actual code/package, handler, dependencies, packaging method and commit. Do not generate substitute application code.
{{< /lostlink-warning >}}

1. Open the Code tab.
2. Prepare source code and dependencies. **🟨 Verify against deployment.**
3. Update the code or upload the deployment package. **🟨 Verify against deployment.**
4. Configure the handler. **🟨 Verify against deployment.**
5. Deploy the code. **🟨 Verify against deployment.**
6. Verify deployment results. **🟨 Verify against deployment.**

Do not substitute generated backend/AI code for the team's implementation. Record actual handler paths and deployed source revisions.

### 3. Configure environment variables

Environment variables provide Lambda with resource configuration without hard-coding settings into source.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Exact Lambda environment variable lists are missing. Get keys from source, values from deployed resources and redact secrets/tokens/credentials.
{{< /lostlink-warning >}}

1. Select Configuration.
2. Select Environment variables.
3. Select Edit.
4. Add keys and values required by the source code. **🟨 Verify against deployment.**
5. Save the configuration. **🟨 Verify against deployment.**
6. Review the environment variables. **🟨 Verify against deployment.**

Do not invent variable names or expose secrets/tokens in screenshots. The exact environment-variable list is unavailable.

After saving the configuration, [test each Lambda function](../5.5.2-test-functions/).

### Evidence screenshots to add

> **Insert screenshot: Create Lambda functions — evidence 1**

<!-- ![Create Lambda functions — evidence 1](/images/5-workshop/5.5.1/evidence-01.png) -->

> **Insert screenshot: Create Lambda functions — evidence 2**

<!-- ![Create Lambda functions — evidence 2](/images/5-workshop/5.5.1/evidence-02.png) -->

> **Insert screenshot: Deploy Lambda source code — evidence 1**

<!-- ![Deploy Lambda source code — evidence 1](/images/5-workshop/5.5.1/evidence-03.png) -->

> **Insert screenshot: Configure environment variables — evidence 1**

<!-- ![Configure environment variables — evidence 1](/images/5-workshop/5.5.1/evidence-04.png) -->
