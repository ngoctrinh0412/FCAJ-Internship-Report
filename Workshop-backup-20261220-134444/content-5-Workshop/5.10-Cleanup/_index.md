---
title: "Resource cleanup"
weight: 11
chapter: false
pre: "<b>5.10. </b>"
---

<!-- MEM 1 -->

After the lab, clean up unneeded LostLink resources. Review dependencies, back up data and coordinate with the team before deletion.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** This is the cleanup procedure, not evidence of completed cleanup. Delete only confirmed LostLink resources after the demo/report, backup and team approval; never delete precheck-reports or shared resources.
{{< /lostlink-warning >}}

### Lab procedure

1. Back up data and test results.
2. Delete the Amplify application if no longer used.
3. Disable DynamoDB Streams event source mappings (if created and no longer required).
4. Delete the HTTP API and WebSocket API (if created).
5. Delete project Lambda functions (if created and no longer required).
6. Delete vector indexes, if used.
7. Delete vector buckets, if used.
8. Delete project DynamoDB tables (if created and no longer required).
9. Delete project S3 objects and buckets (if created and no longer required).
10. Delete Cognito domain, app client and user pool (if created and no longer required).
11. Delete related CloudWatch log groups and alarms (if created and no longer required).
12. Delete unused project IAM roles and policies (if created and no longer required).
13. Delete lab-specific IAM user groups if no longer needed.
14. Check remaining resources.
15. Check post-cleanup costs.

### Recorded deployment context

Clean up only after completing the lab, backing up required data and collecting evidence. Confirm LostLink ownership. Do not delete the existing `precheck-reports` table or another team's resources.

### Verification

Record deleted resources, retained resources and post-cleanup costs. These are lab-end instructions, not evidence that the team already performed cleanup.
