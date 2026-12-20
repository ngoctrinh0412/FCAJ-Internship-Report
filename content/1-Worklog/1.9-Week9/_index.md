---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

**AWS Service Research and Setup**

* Evaluate AWS CodeCommit and AWS CodeBuild as options for managing source code and automating builds for LostLink.
* Identify access permissions and security requirements within my Cloud & Infrastructure responsibilities.

### Tasks Completed During the Week

| Day | Tasks | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | - Study how AWS CodeCommit manages Git repositories, branches and version history.<br>- Identify repository access requirements for the LostLink team. | 30/11/2026 | 30/11/2026 | [AWS CodeCommit](https://docs.aws.amazon.com/codecommit/) |
| Tuesday | - Explore build projects, build environments and buildspec files in AWS CodeBuild.<br>- Review how to install dependencies, run build commands and collect output files. | 01/12/2026 | 01/12/2026 | [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/) |
| Wednesday | - Explore using CodeCommit as the source for CodeBuild in a CI/CD workflow.<br>- Determine how to select a source revision, trigger a build and pass the output files to the deployment stage. | 02/12/2026 | 02/12/2026 | [AWS CI/CD](https://000017.awsfcaj.com/), [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/) |
| Thursday | - Study IAM roles and policies. Distinguish the permissions of a repository administrator from those a service needs to run a build.<br>- Review the scope of repository access, logging permissions and ways to protect sensitive information during deployment. | 03/12/2026 | 03/12/2026 | [AWS IAM](https://docs.aws.amazon.com/iam/), [IAM Execution Roles](../../5-workshop/5.3-iam/) |
| Friday | - Summarize the research on CodeCommit and CodeBuild. Assess their suitability for LostLink based on the GitHub repository, build requirements and costs.<br>- Prepare a deployment checklist covering the source branch, build environment, service permissions and logs. | 04/12/2026 | 04/12/2026 | [LostLink Source Code](../../5-workshop/5.8-frontend/5.8.1-source-code/), [Deployment on Amplify](../../5-workshop/5.8-frontend/5.8.4-amplify/) |

### Outcomes

* I identified how CodeCommit supports version control and how CodeBuild handles application builds.
* I summarized the access control, security and monitoring requirements for builds. CodeCommit and CodeBuild remained options under consideration.
