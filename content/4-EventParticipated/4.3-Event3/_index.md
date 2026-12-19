
---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# CLOUD MASTERY x FCAJ – CLOUDOPS

## Event Information

- **Event Name:** Cloud Mastery x FCAJ – CloudOps.
- **Date & Time:** 09:00 – 12:00 December 12, 2026.
- **Location:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City, Vietnam.
- **Organizer:** FPT University in collaboration with First Cloud AI Journey (FCAJ).
- **Role:** Attendee.

## 1. Event Objectives

Cloud Mastery x FCAJ is a technology knowledge-sharing series organized through collaboration between FPT University and First Cloud AI Journey. The workshop on December 12 focused on CloudOps, providing practical insights into building, managing, and operating cloud systems in enterprise environments.

The event focused on the following objectives:

- Explore enterprise-level cloud operations practices.
- Understand how security can be integrated into the software development and deployment lifecycle.
- Discover infrastructure automation approaches that reduce dependency on manual operations.
- Explore Chaos Engineering and system fault tolerance testing.
- Understand AWS networking architectures in Multi-Account and Hybrid Cloud environments.
- Develop architectural thinking for high availability and system resilience.
- Connect with industry experts, mentors, and the AWS community.

## 2. Speakers

| Speaker | Organization | Session |
| --- | --- | --- |
| Duy Khanh | NAB | From Secure Code to Safe Release |
| Phuc Khang | FCAJ Member | Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS |
| Le Luc | LPC Co., Ltd | VPC Peering & Transit Gateway: Connecting the Sky |
| Duy Khiem | Styl Solutions | VPC Peering & Transit Gateway: Connecting the Sky |
| Do Hoang Hieu | LPC Co., Ltd | Collapse or Survive: When an Availability Zone Fails |

The event was hosted by Xuân An, combining technical presentations with interactive activities to create an engaging learning environment.

## 3. Key Topics and Activities

### 3.1. From Secure Code to Safe Release

The session presented by Duy Khanh focused on secure software development and deployment practices in enterprise environments.

One of the key concepts introduced was Shift-Left Security, an approach that integrates security assessments into the early stages of software development. Rather than waiting until implementation is complete, potential security issues can be identified earlier by integrating tools such as Snyk into development workflows.

The session also introduced deployment strategies designed to minimize service disruption:

- **Rolling Deployment:** Gradually updates application instances to a new version.
- **Blue/Green Deployment:** Maintains two environments to enable switching between current and new application versions.
- **Canary Deployment:** Releases a new version to a limited group of users before expanding the deployment.
- **Feature Flag:** Controls feature activation without necessarily redeploying the entire application.

These concepts highlighted the relationships between security, CI/CD, software quality, and continuous service availability.

### 3.2. Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS

The session presented by Phuc Khang addressed the limitations of traditional CloudOps workflows, where operations teams must manually process numerous infrastructure requests from developers.

As the number of projects increases, manual resource provisioning and environment management can become operational bottlenecks that affect development productivity.

The proposed approach focused on automating the operational lifecycle through three major activities: Build, Break, and Heal.

#### Build – Infrastructure Automation

Self-Service Infrastructure enables developers to independently provision working environments using standardized configuration templates.

The technologies introduced included:

- **Backstage:** An internal developer portal providing templates and self-service capabilities.
- **Terraform:** Infrastructure provisioning and management through Infrastructure as Code (IaC).
- **AWS IAM:** Access control and security guardrails for automated operations.
- **CI/CD Pipeline:** Automated application deployment and testing when source code changes.

A practical use case involved creating Preview Environments for individual Pull Requests. When a developer creates a Pull Request, the system automatically provisions an isolated testing environment, allowing reviewers to evaluate application changes before merging the source code.

After the Pull Request is closed, resources can be automatically removed through Terraform Destroy, with a Time to Live (TTL) mechanism helping prevent unexpected resource retention and additional costs.

#### Break – Fault Tolerance Testing with Chaos Engineering

Chaos Engineering is an approach that deliberately introduces controlled failures to evaluate system resilience.

The process was presented through four major steps:

1. **Define Steady State:** Establish normal system behavior using measurable indicators.
2. **Form a Hypothesis:** Predict how the system will respond to a failure.
3. **Inject Failure:** Introduce failures within a controlled scope.
4. **Observe and Validate:** Monitor the results and evaluate system resilience.

AWS Fault Injection Service (FIS) was introduced as a service supporting controlled fault injection experiments on AWS infrastructure.

Experiment Templates define affected resources, fault injection actions, and experiment stop conditions. Amazon CloudWatch monitors operational metrics and can trigger alarms when predefined safety thresholds are exceeded.

#### Heal – Toward Self-Healing Systems

Beyond automated deployment and testing, modern CloudOps approaches also aim to improve automatic incident detection, diagnosis, and recovery.

Autonomous Operations extends traditional Automated Operations by analyzing logs, monitoring data, and abnormal system behavior to identify potential incident causes.

Systems may recommend or execute recovery actions within predefined permission boundaries. Incidents with significant impact still require human assessment and decision-making.

This approach also provides a foundation for exploring Agentic Ops in cloud operations.

### 3.3. VPC Peering & Transit Gateway: Connecting the Sky

Le Luc and Duy Khiem presented networking challenges in AWS Multi-Account architectures through a practical banking system use case.

A single money transfer transaction may involve multiple components, including applications, payment services, databases, and internal banking systems. These components may operate across separate AWS Accounts and VPCs to satisfy security and management requirements.

#### Multi-Account Architecture

AWS Organizations supports centralized management of multiple AWS accounts, allowing enterprises to separate resources according to business functions, operational teams, and management responsibilities.

Account separation helps:

- Control access permissions and budgets.
- Limit the impact of system failures.
- Establish clear operational responsibilities.
- Improve governance as infrastructure grows.

#### VPC Peering and AWS Transit Gateway

VPC Peering enables direct communication between two VPCs through private IP addresses. However, in a Full Mesh architecture, the number of connections increases according to the formula n(n-1)/2.

| Number of VPCs | Full Mesh Connections |
| --- | --- |
| 4 | 6 |
| 10 | 45 |
| 20 | 190 |

AWS Transit Gateway addresses scalability challenges through a Hub-and-Spoke architecture, allowing VPCs to connect to a centralized routing hub instead of maintaining direct connections with every other VPC.

| Criteria | VPC Peering | AWS Transit Gateway |
| --- | --- | --- |
| Architecture | Point-to-Point | Hub-and-Spoke |
| Suitable Scope | Small numbers of VPCs | Multiple VPCs and AWS Accounts |
| Transitive Routing | Not supported | Supported through centralized routing |
| Network Management | Distributed | Centralized |
| Costs | Depends on traffic and architecture | Additional attachment and data processing costs |

#### Centralized Network Inspection and Hybrid Cloud

The session also introduced Inspection VPCs, which centralize network traffic inspection and security policy enforcement.

AWS Site-to-Site VPN and AWS Direct Connect were also discussed in the context of connecting AWS infrastructure with On-Premises systems.

This use case demonstrated that networking architecture decisions should consider security requirements, scalability, service costs, and operational effort.

### 3.4. Collapse or Survive: When an Availability Zone Fails

The session presented by Do Hoang Hieu focused on maintaining system availability when an Availability Zone experiences a failure.

Through architecture diagrams and interactive questions, the speaker demonstrated that implementing Multi-AZ, Elastic Load Balancing, and Auto Scaling alone does not guarantee high availability.

#### Multi-AZ Architecture and Static Stability

Multi-AZ architectures distribute resources across multiple Availability Zones to reduce dependency on a single infrastructure location.

However, when one AZ becomes unavailable, the remaining AZs must have sufficient capacity to handle the redirected traffic. Systems that depend entirely on provisioning new resources during an incident may still experience service disruption.

Static Stability emphasizes preparing sufficient capacity in advance so that systems can continue operating without excessive reliance on Control Plane operations during failures.

#### Resilience Metrics

| Metric | Description |
| --- | --- |
| Availability | Percentage of time a system remains available to provide services |
| RTO | Target time required to restore a service after an incident |
| RPO | Maximum acceptable data loss measured in time |
| SLO | Measurable service quality objective |

These metrics provide a foundation for defining redundancy requirements, recovery strategies, and appropriate resilience investments.

#### Gray Failure and Health Checks

Gray Failure occurs when a component experiences partial failures while monitoring mechanisms may still report it as healthy.

One example involved an Application Load Balancer configured with a Health Check Matcher accepting HTTP status codes from 200 to 499. Under this configuration, responses such as 401, 403, or 404 may still be considered successful health checks, even when users cannot access the intended functionality.

This example highlighted the importance of monitoring request success rates, latency, and actual user experience alongside infrastructure health checks.

#### Availability Zone Failure Testing and Recovery

AWS FIS was introduced through the AZ Availability: Power Interruption scenario to evaluate the resilience of Multi-AZ architectures.

Amazon Application Recovery Controller (ARC) Zonal Shift was also discussed as a mechanism for shifting traffic away from an impaired Availability Zone for supported resources.

These approaches highlighted the importance of proactive testing, sufficient standby capacity, and well-defined incident response procedures.

### 3.5. Interactive Activities and Community Engagement

In addition to technical sessions, the event included an interactive knowledge challenge using a platform developed by the FCAJ team.

According to the organizer's event recap, nearly 200 students participated in a collaborative question-and-answer challenge.

The activity reinforced CloudOps knowledge, encouraged collaboration, and created an engaging learning experience for participants.

## 4. Knowledge and Experience Gained

The event provided practical perspectives on cloud system operations, ranging from infrastructure provisioning and testing to incident management.

The key knowledge and experiences included:

- Understanding the role of Shift-Left Security in identifying security issues early.
- Differentiating Rolling, Blue/Green, and Canary Deployment strategies.
- Understanding how Backstage, Terraform, IAM, and CI/CD support Self-Service Infrastructure.
- Exploring automated provisioning and cleanup of Pull Request Preview Environments.
- Understanding Chaos Engineering workflows and fault tolerance testing with AWS FIS.
- Differentiating VPC Peering and Transit Gateway in Multi-Account networking architectures.
- Understanding the importance of Static Stability, Gray Failure, RTO, RPO, and SLO in resilient system design.
- Exploring the potential of AI-assisted cloud incident diagnosis and recovery.

From a Data Engineering perspective, these concepts can be applied to the development and operation of Data Pipelines, Data Lakehouses, and analytics platforms.

In particular, automated deployment, resource monitoring, access control, and resilience testing are important factors in improving the reliability of data systems in practical environments.

## 5. Learning from Speakers and Industry Experts

Through the practical scenarios presented during the workshop, I gained a broader perspective on the difference between learning individual AWS services and combining multiple services to solve real-world problems.

Examples involving automated testing environments, banking network architectures, and Availability Zone failures demonstrated that architectural decisions require careful consideration of performance, security, costs, and resilience.

One valuable recommendation from the speakers was to record unfamiliar technical concepts and technologies for further investigation after the event. Rather than simply memorizing how services work, learners should understand why particular architectural decisions are made and how systems respond to failures.

This learning approach provides a foundation for progressing from basic AWS knowledge toward designing and operating complete cloud systems.

## 6. Lessons Learned

The event highlighted several important lessons:

- Security should be integrated into the early stages of system design and software development.
- Automation improves operational efficiency, consistency, and reliability.
- Developers should be empowered to work independently within established security guardrails.
- System resilience should be validated through experiments rather than relying solely on theoretical designs.
- Multi-AZ architectures require sufficient standby capacity, effective monitoring, and appropriate recovery strategies.
- Networking architectures should be selected based on scalability, security requirements, and total cost of ownership.
- AI can support CloudOps automation but requires permission controls and human oversight.
- Cloud learning should combine foundational knowledge, practical workshops, and enterprise use cases.

The event broadened my perspective from building cloud systems to ensuring their stability, security, and operational efficiency throughout their lifecycle.

## 7. Event Photos

![Event 3](../../images/4-EventParticipated/Event3/01.jpg)
*Figure 1. Cloud Mastery x FCAJ – CloudOps event.*

![Event 3](../../images/4-EventParticipated/Event3/02.jpg)
*Figure 2. From Secure Code to Safe Release session.*

![Event 3](../../images/4-EventParticipated/Event3/03.jpg)
*Figure 3. Autonomous Cloud Operations.*

![Event 3](../../images/4-EventParticipated/Event3/04.jpg)
*Figure 4. VPC Peering and Transit Gateway architecture.*

![Event 3](../../images/4-EventParticipated/Event3/07.jpg)
*Figure 5. Group photo at the event.*
![Event 3](../../images/4-EventParticipated/Event3/05.png)