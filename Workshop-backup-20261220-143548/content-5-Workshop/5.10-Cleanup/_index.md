---
title: "Resource cleanup"
weight: 10
chapter: false
pre: "<b>5.10. </b>"
---

<!-- MEM 1 -->

After the lab, clean up unneeded LostLink resources. Review dependencies, back up data and coordinate with the team before deletion.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** This is the cleanup procedure, not evidence of completed cleanup. Delete only confirmed LostLink resources after the demo/report, backup and team approval; never delete precheck-reports or shared resources.
{{< /lostlink-warning >}}

### Lab procedure

1. Back up data, test results and evidence.
2. Delete the Amplify application if no longer used.
3. Disable DynamoDB Streams event source mappings.
4. Delete the HTTP API and WebSocket API.
5. Delete project Lambda functions.
6. Delete vector indexes, if used.
7. Delete vector buckets, if used.
8. Delete project DynamoDB tables.
9. Delete project S3 objects and buckets.
10. Delete Cognito domain, app client and user pool.
11. Delete related CloudWatch log groups and alarms.
12. Delete unused project IAM roles and policies.
13. Delete lab-specific IAM user groups if no longer needed.
14. Check remaining resources.
15. Check post-cleanup costs.

### Verification

Record deleted resources, retained resources and post-cleanup costs. These are lab-end instructions, not evidence that the team already performed cleanup.
