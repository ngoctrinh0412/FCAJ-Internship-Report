
---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Receive feedback and evaluations on the LostLink project architecture.
* Refine the technical solution based on identified requirements.
* Transition the CI/CD approach from AWS CodeCommit and AWS CodeBuild to GitHub Actions.
* Explore security, cost optimization, and deployment efficiency.

### Tasks to Be Completed This Week

| Day | Tasks | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | - Receive evaluations and feedback on the LostLink project proposal.<br>- Identify areas requiring clarification, including architecture, Vector Search, post statuses, and notifications.<br>- Discuss improvement approaches with team members. | 07/12/2026 | 07/12/2026 | [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) |
| Tuesday | - Reevaluate the use of AWS CodeCommit and AWS CodeBuild.<br>- Explore GitHub Actions as an alternative CI/CD solution.<br>- Study Workflows, Jobs, Steps, Triggers, and Runners. | 08/12/2026 | 08/12/2026 | [GitHub Actions](https://docs.github.com/en/actions) |
| Wednesday | - Transition the source code management and deployment automation approach to GitHub Actions.<br>- Explore AWS authentication through OpenID Connect (OIDC) and IAM Roles.<br>- Consider least-privilege access in CI/CD workflows. | 09/12/2026 | 09/12/2026 | [GitHub Actions OIDC with AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| Thursday | - Review infrastructure, security, and system monitoring components.<br>- Coordinate with members responsible for APIs, Vector Search, and notifications to establish integration requirements.<br>- Evaluate access permissions and deployment costs. | 10/12/2026 | 10/12/2026 | [AWS IAM](https://docs.aws.amazon.com/iam/), [Amazon CloudWatch](https://docs.aws.amazon.com/cloudwatch/) |
| Friday | - Review the updated architecture and changes based on received feedback.<br>- Consolidate technical documentation for system integration.<br>- Research Amazon Athena query cost optimization using Parquet and partitioning in preparation for an individual technical blog. | 11/12/2026 | 11/12/2026 | [Amazon Athena Data Optimization](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html) |

### Team Project Collaboration

After receiving feedback, the team refined the system components according to individual responsibilities:

* **Trinh:** Transition the CI/CD approach from AWS CodeCommit and AWS CodeBuild to GitHub Actions; review infrastructure and security requirements.
* **Man:** Add post statuses to the API.
* **HGiang:** Research and clarify the Vector Search problem.
* **QDat:** Add notification functionality to the system.

### Achievements

* Identified areas requiring improvement in the LostLink architecture and functionality.
* Transitioned the CI/CD approach to GitHub Actions.
* Improved understanding of authentication between GitHub Actions and AWS through OIDC.
* Established coordination requirements between infrastructure, Backend, AI, and Frontend components.
* Strengthened knowledge of security, cost optimization, and deployment automation.
* Prepared research content for an individual technical blog about Amazon Athena.
