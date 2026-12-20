---
title: "Monitor and test the system"
weight: 9
chapter: false
pre: "<b>5.9. </b>"
---

- [Test system functionality](#functional)
- [Review security](#security)
- [Monitor with Amazon CloudWatch](#cloudwatch)
- [Track costs with AWS Budgets](#budgets)
- [Evaluate deployment results](#evaluation)

### Test system functionality {#functional}

Run the scenarios in order using the team's actual data. Record pass/fail and evidence after each test.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 4:** Actual end-to-end results for auth, reports, AI, search, matching and WebSocket are missing. Mark pass/fail only with evidence; S3/API Lambda/sample Amplify had separate tests.
{{< /lostlink-warning >}}

#### Check the website {#website}

1. Open the hosting URL.
2. Inspect the homepage.
3. Check page navigation.

The website https://lostlink-frontend.amplify.app/ previously displayed **DEMO MODE**; a past curl check also returned Connection was reset. Hosting alone does not prove backend/AI integration or current availability.

Check API connectivity and browser errors during each scenario. Record the current website status, including whether it only shows DEMO MODE.

#### Test application workflows and AI

| Scenario | Checks |
| --- | --- |
| Cognito | Register, sign in and check redirects. Sign out at the end of the session. |
| LOST and FOUND | Upload an image and submit each type of report. Check the API response and stored data. |
| AI | Check the image caption, classification and embedding for the report. |
| Search | Run both text and image queries. Compare results with the target item. |
| Automatic matching | Check both LOST → FOUND and FOUND → LOST matches. |
| WebSocket | If deployed, connect, send and receive a notification, verify delivery only to authorized recipients and disconnect. |
| Error handling | Compare browser errors, API responses and Lambda logs. |
| End-to-end | Authenticate → submit a report → run AI processing → match → notify if enabled → view the result. |

#### Recorded results

| Scenario | Historical result or status |
| --- | --- |
| Lambda test event | Executed |
| Amplify Hosting | Sample DEMO MODE deployed |

**LostLink evidence** — website and mode, sign-in, report, search results, matches and any notifications from the same run.

### Review security {#security}

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Current costs/credits, budget, IAM/JWT/CORS, WebSocket security and review outcomes are unverified. Do not use the historical balance as the current one.
{{< /lostlink-warning >}}

| Scope | Review |
| --- | --- |
| IAM | Compare each execution role’s permissions with the resources its function uses. |
| Cognito | Verify authentication, callback and sign-out redirects. |
| HTTP API | Review [JWT tests](../5.7-api-gateway/5.7.2-authentication-cors/#jwt) with and without a token. Check [CORS and preflight](../5.7-api-gateway/5.7.2-authentication-cors/#cors) from the Amplify origin. |
| WebSocket | If deployed, check [CUSTOM on $connect](../5.7-api-gateway/5.7.2-authentication-cors/#connect) and notification permissions. |
| Source code | Check source, logs and screenshots for sensitive data. |

#### Test S3 bucket security {#s3-security}

<!-- MEM 1 -->

Test both public and authorized Lambda access. The expected behavior is that private images are not publicly accessible. Access requires appropriate IAM permissions or a valid presigned URL issued by the system.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** AccessDenied and Lambda access through IAM were previously tested. Add actual screenshots, test-object name and a new run if recreating the lab.
{{< /lostlink-warning >}}

Check **Block all public access** before testing both access methods. Record the test object name.

1. Open the S3 bucket created in section [5.2.1](../5.2-storage-and-database/5.2.1-s3-bucket/).
2. Upload a test image. **🟨 Verify against deployment.**
3. Inspect the object details.
4. Copy the object URL.
5. Open the object URL in a browser without authorization.
6. Verify the `AccessDenied` response.
7. After creating Lambda in section [5.5.1](../5.5-lambda/5.5.1-create-functions/), test authorized S3 access via its execution role. **🟨 Verify against deployment.**

**Recorded historical result:** public access returned `AccessDenied`; Lambda access via an execution role was tested. Do not disable Block Public Access to fix an expected public-access denial.

**LostLink evidence** — uploaded S3 object, `AccessDenied` response and execution role access result.

### Monitor with Amazon CloudWatch {#cloudwatch}

Open Amazon CloudWatch in the Lambda function’s Region. For each function, use the same test window for logs and metrics.

#### CloudWatch Logs

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Execution logs for lostlink-api were recorded. Retrieve exact log group/stream, timestamp, actual logs and logs for other functions; avoid exposing tokens.
{{< /lostlink-warning >}}

Under **Logs → Log groups**, select the function’s log group and open the matching log stream. Compare timestamps, execution results and errors with the request.

#### CloudWatch Metrics

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Lambda metrics were available; measured values are missing. Capture Invocations/Errors/Duration for the test window; alarms are unconfirmed.
{{< /lostlink-warning >}}

Choose **Metrics → Lambda** and assess each function using the measured values.

| Lambda metric | Check during the test window |
| --- | --- |
| Invocations | Function invocation count. |
| Errors | Error count and corresponding logs. |
| Duration | Function execution time. |

**LostLink evidence** — redacted log stream and metric charts for `lostlink-api` during the test window.

### Track costs with AWS Budgets {#budgets}

AWS Budgets tracks usage against a budget and sends alerts. Set up cost controls before running billable workloads.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Confirm whether the budget exists, its name, period, amount, thresholds and recipients. USD 10 and earlier thresholds were proposals; USD 196.83 was a historical credit balance.
{{< /lostlink-warning >}}

1. Open Billing and Cost Management.
2. Review AWS Credits and costs by service. **🟨 Verify against deployment.**
3. Open AWS Budgets.
4. Select Create budget. **🟨 Verify against deployment.**
5. Configure budget name, period and amount. **🟨 Verify against deployment.**
6. Set alert thresholds. **🟨 Verify against deployment.**
7. Configure notification recipients. **🟨 Verify against deployment.**
8. Review and create the budget. **🟨 Verify against deployment.**

The proposed **USD 10 monthly** budget used actual thresholds of **50%, 80%, 100%** and a forecast threshold of **100%**. Creation remains unverified.

| Setting | Recorded value / missing information |
| --- | --- |
| Budget name, period, amount | **🟨 VERIFY** |
| Alert thresholds, recipient | **🟨 VERIFY** |
| Historical credits | USD 196.83 (not current) |

**LostLink evidence** — service costs, credits and alert settings for the budget if created.

### Evaluate deployment results {#evaluation}

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Ground truth, measured Hit@K/MRR, accuracy, latency, cost, load and security outcomes are missing. Do not fabricate metrics.
{{< /lostlink-warning >}}

Prepare a result table from actual runs, identifying test data and measurement scope. Recorded evidence presently covers S3, Lambda, CloudWatch and sample Amplify deployment; do not invent scores, latency or cost.

- Correct-item retrieval: Hit@K and MRR on ground truth.
- Actual processing/query latency and AI usage cost.
- Reliability: stream processing, retries, idempotency and duplicate notifications.
- Operations: authentication, data security, logs/metrics and end-to-end flow.
- Assess matching accuracy, scalability under load and total AWS costs. Record limitations and next steps.

| Setting | Recorded value / missing information |
| --- | --- |
| Ground truth / sample size | **🟨 VERIFY** |
| Hit@K / MRR | **🟨 VERIFY** |
| Latency / cost | **🟨 VERIFY** |
| End-to-end result | **🟨 VERIFY** |
