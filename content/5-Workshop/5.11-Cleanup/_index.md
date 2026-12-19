---
title: "Resource cleanup"
weight: 11
chapter: false
pre: "<b>5.11. </b>"
---

Clean up only after completing the lab, backing up required data and collecting evidence. Confirm LostLink ownership. Do not delete the existing `precheck-reports` table or another team's resources.

1. Stop using the website and delete the Amplify app if no longer needed.
2. Disable stream event source mappings and Lambda triggers before deleting functions.
3. Delete HTTP and WebSocket APIs if created.
4. Delete project Lambda functions.
5. Delete vector indexes/buckets if actually used and results have been preserved.
6. Delete project DynamoDB tables and S3 data; inspect object versions if applicable before bucket deletion.
7. Delete Cognito domain, app client and pool when no users depend on them.
8. Delete unused CloudWatch log groups/alarms and IAM policies, roles and groups.
9. Review AWS Billing, Budgets and remaining resources.

### Verification

Record deleted resources, retained resources and post-cleanup costs. These are lab-end instructions, not evidence that the team already performed cleanup.
