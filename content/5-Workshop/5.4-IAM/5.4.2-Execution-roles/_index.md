---
title: "Create IAM execution roles"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

1. Open **IAM → Roles → Create role**.
2. Select **AWS service** as the trusted entity type and **Lambda** as the use case.
3. Attach logging and resource-specific policies from section 5.4.1.
4. Enter the role name and create it.
5. Inspect **Trust relationships** and **Permissions**.
6. Repeat for other roles if used.

| Role name | Function | Status |
| --- | --- | --- |
| lostlink-api-lambda-role | API Lambda | Created |
| lostlink-processing-lambda-role | Processing Lambda | Previously proposed |
| lostlink-search-lambda-role | Search Lambda | Previously proposed |

The earlier guide listed `AWSLambdaBasicExecutionRole` for logging; verify actually attached policies.

### Evidence screenshots to add

> **Insert screenshot: Create IAM execution roles — evidence 1**

<!-- ![Create IAM execution roles — evidence 1](/images/5-workshop/5.4.2/evidence-01.png) -->

> **Insert screenshot: Create IAM execution roles — evidence 2**

<!-- ![Create IAM execution roles — evidence 2](/images/5-workshop/5.4.2/evidence-02.png) -->
