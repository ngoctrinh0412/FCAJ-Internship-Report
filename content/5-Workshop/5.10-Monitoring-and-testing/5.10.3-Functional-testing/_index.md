---
title: "Test system functionality"
weight: 3
chapter: false
pre: "<b>5.10.3. </b>"
---

Run the scenarios in order using the team's actual data. Record pass/fail and evidence after each test.

| Scenario | Historical result or status |
| --- | --- |
| Cognito sign-in/sign-out | Unverified |
| Public S3 access | AccessDenied |
| Lambda access to S3 via role | Tested |
| Lambda test event | Executed |
| Submit LOST/FOUND report | Unverified |
| Text-to-image / image-to-image | Unverified |
| Bidirectional automatic matching | Unverified |
| WebSocket notification if integrated | Unverified |
| Amplify Hosting | Sample DEMO MODE deployed |

For WebSocket, test connect/disconnect and receipt of notifications only by authorized users. End-to-end: authenticate → submit report → AI processing → matching → notification → view result. Mark pass only after a real test.

### Evidence screenshots to add

> **Insert screenshot: Test system functionality — evidence 1**

<!-- ![Test system functionality — evidence 1](/images/5-workshop/5.10.3/evidence-01.png) -->

> **Insert screenshot: Test system functionality — evidence 2**

<!-- ![Test system functionality — evidence 2](/images/5-workshop/5.10.3/evidence-02.png) -->
