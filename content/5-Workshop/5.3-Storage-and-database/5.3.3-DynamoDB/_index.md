---
title: "Create DynamoDB tables"
weight: 3
chapter: false
pre: "<b>5.3.3. </b>"
---

1. Open **DynamoDB → Tables → Create table**.
2. Enter the table name, partition key and sort key if required.
3. Choose capacity settings according to the backend configuration and create the table.
4. For secondary indexes, check keys and settings against source code before adding them.
5. Repeat for each real project table.
6. Record the table ARN for permissions.

| Per-table setting | Verification source |
| --- | --- |
| Table name and keys | DynamoDB Console and backend source |
| Indexes and capacity | DynamoDB Console |
| Streams | Section 5.7.5 |

Actual LostLink table names and schemas are unconfirmed. The pre-existing `precheck-reports` table is not assumed to belong to LostLink.

### Evidence screenshots to add

> **Insert screenshot: Create DynamoDB tables — evidence 1**

<!-- ![Create DynamoDB tables — evidence 1](/images/5-workshop/5.3.3/evidence-01.png) -->
