---
title: "Create DynamoDB tables"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

<!-- MEM 2 -->

DynamoDB stores report and business data according to the backend design. Identify keys and access patterns before creating tables.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** Actual LostLink table names, partition/sort keys and their types, GSI/LSI, capacity mode, ARNs and functions are unverified. Retrieve them from DynamoDB/backend source; do not use precheck-reports.
{{< /lostlink-warning >}}

### Lab procedure

1. Open Amazon DynamoDB.
2. Select Tables → Create table.
3. Enter the table name. **🟨 Verify against deployment.**
4. Configure the partition key. **🟨 Verify against deployment.**
5. Configure the sort key, if required. **🟨 Verify against deployment.**
6. Configure capacity mode. **🟨 Verify against deployment.**
7. Create the table. **🟨 Verify against deployment.**
8. Configure secondary indexes if needed. **🟨 Verify against deployment.**
9. Verify the table and indexes. **🟨 Verify against deployment.**
10. Repeat for the remaining tables. **🟨 Verify against deployment.**

### Recorded deployment context

Actual LostLink table names and schemas are unconfirmed. The pre-existing `precheck-reports` table is not assumed to belong to LostLink.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Table name and purpose | **🟨 VERIFY** |
| Partition key / type | **🟨 VERIFY** |
| Sort key / type | **🟨 VERIFY** |
| Capacity mode, secondary indexes | **🟨 VERIFY** |
| Table ARN / Region | **🟨 VERIFY** |

Repeat this configuration sheet for each actual DynamoDB table; do not invent table names.

### Evidence screenshots to add

> **Insert screenshot: Create DynamoDB tables — evidence 1**

<!-- ![Create DynamoDB tables — evidence 1](/images/5-workshop/5.2.2/evidence-01.png) -->
