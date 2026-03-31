---
title: "Week 2 Worklog"
date: 2026-01-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### My Week 2 Objectives

In my second week, I shifted my focus towards mastering AWS identity management and diving deep into cloud networking concepts. My primary goals for the week were to understand access control and establish secure network architectures. The specific objectives included:

- **Mastering IAM (Identity and Access Management)**:
  - Creating and organizing IAM Users and Groups.
  - Attaching minimum privilege Policies.
  - Creating IAM Roles and practicing the **Switch Role** functionality securely.

- **Understanding VPC Networking**:
  - Grasping the overall architecture of a Virtual Private Cloud (VPC).
  - Differentiating between **Security Groups and Network ACLs**.
  - Preparing and configuring networking components for EC2 instances.

- **Deploying EC2 Instances**:
  - Launching EC2 instances within specific subnets.
  - Customizing Security Group rules for proper access.
  - Establishing secure SSH connections using Key Pairs.

- **Configuring Hybrid DNS with Route 53 Resolver**:
  - Creating and managing Key Pairs and Security Groups.
  - Setting up DNS capabilities by generating Outbound and Inbound Endpoints.
  - Defining Resolver Rules for cross-environment name resolution.
  - Performing post-lab resource cleanup to avoid unnecessary costs.

- **Implementing VPC Peering**:
  - Exploring the concepts of VPC Peering.
  - Using CloudFormation to quickly provision infrastructure.
  - Setting up EC2 instances and Security Groups as test beds.
  - Modifying Network ACLs and Route Tables to allow traffic.
  - Establishing the Peering Connection and enabling Cross-Peer DNS.

- **Deploying AWS Transit Gateway**:
  - Creating a centralized Transit Gateway.
  - Attaching multiple VPC environments to the Gateway.
  - Configuring and updating Route Tables for both the Transit Gateway and individual VPCs.

---

### Tasks Overview

Here is a breakdown of the tasks I accomplished during Week 2:

| Day | Task | Start Date | Completion Date | References |
| :-: |------|:----------:|:---------------:|------------|
|  2  | **IAM & EC2 Fundamentals**:<br>- Creating Users & Groups<br>- Managing Policies<br>- Role switching practice<br>- EC2 launch & SSH | 12/01/2026 | 12/01/2026 | [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/) |
|  3  | **VPC & Networking Basics**:<br>- Deep dive into VPCs<br>- SG vs NACL comparison<br>- Subnet layout preparation | 13/01/2026 | 13/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  4  | **Hybrid DNS Implementation**:<br>- Configuring Route 53 Resolver<br>- Handling Outbound/Inbound Endpoints<br>- Creating Resolver Rules | 14/01/2026 | 14/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  5  | **VPC Peering Setup**:<br>- Infra via CloudFormation<br>- EC2 & SG configuration<br>- Establishing Peering & Route Updates<br>- Enabling DNS support | 15/01/2026 | 15/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  6  | **Transit Gateway Deployment**:<br>- Provisioning TGW<br>- VPC Attachments<br>- Route configuration | 16/01/2026 | 16/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |

---

### Week 2 Achievements

#### What I Accomplished

- Gained hands-on experience with **IAM permissions** and successfully executed cross-account access via **Switch Role**.
- Deepened my knowledge of **VPC networking** and isolated traffic effectively using Security Groups versus Network ACLs.
- Successfully provisioned and securely mapped into an **EC2 instance via SSH**.
- Built out a **Hybrid DNS** architecture using Route 53 Resolver Endpoints for communication between environments.
- Connected separate development and staging environments using **VPC Peering**.
- Handled advanced networking by deploying an **AWS Transit Gateway** to act as a centralized router for multiple VPCs.
- Introduced myself to **Infrastructure as Code (IaC)** workflows using AWS CloudFormation templates to automate setups.
- Maintained a clean environment by practicing proactive **resource cleanup**.

#### Key Architecture Takeaways

- **IAM Structure**: Implemented the best practice hierarchy mapping (Users → Groups → Policies → Roles) to enforce least privilege.
- **VPC Security Layers**:
  - Security Groups serve as instance-level, stateful firewalls.
  - NACLs act as subnet-level, stateless firewalls.
- **Hybrid DNS Strategies**: Leveraged Route 53 Resolver Endpoints to bridge on-premises networks and AWS.
- **Networking Topologies**:
  - Recognized that VPC Peering is ideal for simple, point-to-point connections.
  - Understood that Transit Gateway handles complex, hub-and-spoke multi-VPC scaling seamlessly.
