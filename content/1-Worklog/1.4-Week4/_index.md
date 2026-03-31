---
title: "Week 4 Worklog"
date: 2026-01-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### My Week 4 Objectives

This week, I focused on operating systems in a production-ready environment. I aimed to understand and deploy concepts based on the AWS Well-Architected Framework: automation, security, reliability, performance, and cost optimization.

- **Operational Excellence**:
  - Automating daily tasks using AWS Lambda (e.g., auto-shutdown for EC2, Slack alert integrations).
  - Building customized monitoring dashboards utilizing CloudWatch and Grafana.
  - Applying systematic EC2 resource management using Tags.
  - Automating patching and operations with AWS Systems Manager.

- **Security**:
  - Utilizing IAM Permission Boundaries to delegate administration safely.
  - Auditing and monitoring security posture via AWS Security Hub.
  - Protecting web applications from exploits by deploying AWS WAF.

- **Reliability**:
  - Implementing robust disaster recovery strategies using AWS Backup.
  - Interconnecting multiple separate VPCs smoothly via VPC Peering.
  - Centralizing network structures by experimenting with AWS Transit Gateway.

- **Performance Efficiency**:
  - Containerizing legacy applications with Docker and deploying them gracefully onto ECS.
  - Setting up automated CI/CD pipelines through CodePipeline.
  - Integrating scalable, hybrid storage architectures using File Storage Gateway.

- **Cost Optimization**:
  - Analyzing usage to apply Savings Plans and Reserved Instances effectively.
  - Conducting EC2 right-sizing based on performance metrics.
  - Visualizing and managing my infrastructure bills to avoid overspending.

---

### Tasks Overview

Here is the progress of my tasks for the week:

| Day | Task | Start Date | Completion Date | References |
| :-: |------|:----------:|:---------------:|------------|
|  2  | **Automation & Monitoring**:<br>- Writing Lambda functions<br>- Grafana Dashboards<br>- Tagging strategies<br>- Exploring Systems Manager | 26/01/2026 | 26/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  3  | **Security Implementation**:<br>- IAM Permission Boundaries<br>- Setting up Security Hub<br>- WAF Rule definitions | 27/01/2026 | 27/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  4  | **Reliability Engineering**:<br>- AWS Backup Vaults<br>- VPC Peering configuration<br>- Transit Gateway setup | 28/01/2026 | 28/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  5  | **Performance Tuning**:<br>- Containerizing with Docker<br>- Deploying to ECS<br>- CI/CD via CodePipeline | 29/01/2026 | 29/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  6  | **Cost Control**:<br>- Savings Plans/RI analysis<br>- Rightsizing EC2<br>- Building Cost Dashboards | 30/01/2026 | 30/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |

---

### Week 4 Achievements

#### What I Accomplished

- Mastered automation for daily cloud operations:
  - Wrote Lambda functions to turn off unused EC2 instances at night.
  - Built comprehensive observability dashboards chaining CloudWatch and Grafana.
  - Simplified fleet management using AWS Systems Manager.
- Greatly enhanced system security:
  - Restricted blast radiuses utilizing **IAM Permission Boundaries**.
  - Protected web endpoints efficiently using **AWS WAF**.
- Improved system reliability and redundancy:
  - Set up automated lifecycle policies via **AWS Backup**.
  - Solidified and centralized networking via **Transit Gateway**.
- Optimized workload performance:
  - Successfully containerized and orchestrated a test app on **Docker + ECS**.
  - Deployed my first automated CI/CD pipeline using AWS Code services.
- Managed costs effectively:
  - Handled my instance sizes using **EC2 right-sizing**.
  - Applied fundamental strategies for Reserved Instances.

#### Architecture Summary

- **Automation**: Lambda + Systems Manager Fleet Manager
- **Monitoring**: CloudWatch Metrics + Grafana Visualization
- **Security**: IAM Boundaries + WAF Rules + Security Hub
- **Networking**: Peered networks scaling into a Transit Gateway model
- **Compute**: ECS (Dockerized applications)
- **CI/CD**: CodePipeline
- **Cost**: AWS Budgets & Rightsizing analytics
