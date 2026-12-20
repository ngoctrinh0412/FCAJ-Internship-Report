---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

**Solution Evaluation and Refinement**

* Review the LostLink architecture in light of team feedback and refine the infrastructure deployment plan.
* Clarify how to deploy the frontend from GitHub and coordinate authentication and authorization across AWS services.

### Tasks Completed During the Week

| Day | Tasks | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | - Review feedback on the LostLink proposal and examine the architecture diagram with the team.<br>- Identify changes needed in application deployment, authentication and service connectivity. | 07/12/2026 | 07/12/2026 | [LostLink Architecture](../../5-workshop/5.1-workshop-overview/5.1.2-architecture/) |
| Tuesday | - Evaluate GitHub Actions as an alternative to AWS CodeCommit and AWS CodeBuild.<br>- Study how source changes trigger workflows and how workflows authenticate to AWS through OIDC. | 08/12/2026 | 08/12/2026 | [GitHub Actions](https://docs.github.com/en/actions), [GitHub Actions and AWS OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| Wednesday | - Explore how to connect a GitHub repository to AWS Amplify.<br>- Study and configure user authentication in Amazon Cognito using a user pool, app client and domain. | 09/12/2026 | 09/12/2026 | [AWS Amplify Gen 3](../../5-workshop/5.8-frontend/5.8.4-amplify/), [Amazon Cognito](../../5-workshop/5.4-cognito/) |
| Thursday | - Set up frontend deployment on AWS Amplify Gen 3 with a direct GitHub connection and enable **Deploy on push** for the `main` branch.<br>- Coordinate with the frontend and backend team members to configure Cognito settings and the HTTP API and WebSocket API endpoints. | 10/12/2026 | 10/12/2026 | [AWS Amplify Gen 3](../../5-workshop/5.8-frontend/5.8.4-amplify/), [Frontend and Backend Connectivity](../../5-workshop/5.8-frontend/5.8.2-connect-services/) |
| Friday | - Review IAM roles, policies attached to Lambda execution roles and Cognito sign-in and sign-out redirects.<br>- Work with the team to check how the frontend sends JWTs to protected HTTP APIs through API Gateway and finalize the infrastructure deployment plan. | 11/12/2026 | 11/12/2026 | [IAM Execution Roles](../../5-workshop/5.3-iam/), [Callback URL and Logout URL](../../5-workshop/5.4-cognito/5.4.4-callback-logout/), [Authentication and CORS](../../5-workshop/5.7-api-gateway/5.7.2-authentication-cors/) |

### Outcomes

* I evaluated GitHub Actions during the research phase. LostLink uses AWS Amplify Gen 3 to build and deploy automatically when changes are pushed to the `main` branch on GitHub.
* I reviewed service permissions and worked with the team to identify the settings that need to match across Cognito, API Gateway and the frontend.
