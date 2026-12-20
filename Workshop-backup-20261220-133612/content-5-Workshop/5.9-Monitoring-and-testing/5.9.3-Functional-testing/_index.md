---
title: "Test system functionality"
weight: 3
chapter: false
pre: "<b>5.9.3. </b>"
---

<!-- MEM 4 -->

Test integration across user workflows and AI features. Record each scenario and measured outcome.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 4:** Actual end-to-end results for auth, reports, AI, search, matching and WebSocket are missing. Mark pass/fail only with evidence; S3/API Lambda/sample Amplify had separate tests.
{{< /lostlink-warning >}}

### Lab procedure

1. Test registration.
2. Test sign-in.
3. Test sign-out.
4. Test image uploads.
5. Test LOST report submission.
6. Test FOUND report submission.
7. Test image captioning and classification.
8. Test the embedding pipeline.
9. Test text search.
10. Test image search.
11. Test automatic matching.
12. Test WebSocket connectivity if deployed.
13. Test notification delivery and receipt.
14. Test error handling.
15. Run the end-to-end test.

### Recorded deployment context

Run the scenarios in order using the team's actual data. Record pass/fail and evidence after each test.

| Scenario | Historical result or status |
| --- | --- |
| Cognito sign-in/sign-out | **🟨 VERIFY** |
| Public S3 access | AccessDenied |
| Lambda access to S3 via role | Tested |
| Lambda test event | Executed |
| Submit LOST/FOUND report | **🟨 VERIFY** |
| Text-to-image / image-to-image | **🟨 VERIFY** |
| Bidirectional automatic matching | **🟨 VERIFY** |
| WebSocket notification if integrated | **🟨 VERIFY** |
| Amplify Hosting | Sample DEMO MODE deployed |

For WebSocket, test connect/disconnect and receipt of notifications only by authorized users. End-to-end: authenticate → submit report → AI processing → matching → notification → view result. Mark pass only after a real test.

### Evidence screenshots to add

> **Insert screenshot: Test system functionality — evidence 1**

<!-- ![Test system functionality — evidence 1](/images/5-workshop/5.9.3/evidence-01.png) -->

> **Insert screenshot: Test system functionality — evidence 2**

<!-- ![Test system functionality — evidence 2](/images/5-workshop/5.9.3/evidence-02.png) -->
