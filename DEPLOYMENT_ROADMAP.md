# Book Review App: Deployment Roadmap

## 🎯 Project Objective

This project explores five deployment approaches using the same full-stack Book Review application. Each stage introduces new DevOps tools, automation practices, infrastructure improvements and engineering capabilities.

The objective is to demonstrate the evolution of an application from manual cloud deployment to automated infrastructure, containerization and cloud-native orchestration.

## 📍 Deployment Status

| Stage | Deployment Approach | Status |
|---|---|---|
| 01 | Manual AWS Deployment | 🟢 Completed |
| 02 | Terraform | 🟡 In Progress |
| 03 | Ansible | 🔴 Planned |
| 04 | Docker | 🔴 Planned |
| 05 | Kubernetes | 🔴 Planned |

---

## Stage 01: Manual AWS Deployment

**Status:** 🟢 Completed  
**Platform:** Amazon Web Services

**Overview:**

Manually provisioned and deployed the Book Review application on AWS using a three-tier architecture. This stage established the baseline infrastructure, including networking, compute, load balancing, database and web server components. The following stages build on this deployment by progressively automating and improving the same environment.

---

## Stage 02: Terraform: Infrastructure as Code

**Status:** 🟡  In Progress  
**Platform:** Amazon Web Services

**Overview:** Rebuild and enhance the existing AWS infrastructure using Terraform, introducing repeatable and version-controlled infrastructure provisioning.

**Key objectives:**

- Infrastructure as Code using reusable Terraform configurations.
- Improved IAM access management and least-privilege security.
- HTTPS using AWS Certificate Manager and content delivery using CloudFront.
- GitHub Actions for Terraform validation, planning and controlled deployment.
- AI-assisted infrastructure development using Claude Code and specialised agents, with human oversight.

---

## Stage 03: Ansible: Configuration Management

**Status:** 🟣 Planned  
**Platform:** AWS EC2

**Overview:** Automate server configuration, security hardening and application deployment using Ansible, building on the Terraform-managed AWS infrastructure.

**Key objectives:**

- Server hardening and secure SSH configuration.
- User, permission and privilege management.
- Automated security updates and system maintenance.
- Standardised Node.js, Nginx and PM2 configuration.
- Reusable Ansible playbooks and roles for application deployment.
- AI-assisted configuration management and troubleshooting.

---

## Stage 04: Docker: Application Containerisation

**Status:** 🟣 Planned  
**Platform:** Docker, Docker Compose and Amazon ECR

**Overview:** Containerise the frontend and backend services to introduce portable application deployment and container management, building on the Ansible-configured application.

**Key objectives:**

- Dockerfiles and multi-container management using Docker Compose.
- Container networking and configuration management.
- Amazon ECR for versioned container images.
- GitHub Actions for image building, scanning and publishing.
- Container security, optimisation and health checks.
- Prometheus, Grafana and centralised logging for monitoring and observability.

Amazon RDS remains a managed database service.

---

## Stage 05: Kubernetes: Container Orchestration

**Status:** 🟣 Planned  
**Platform:** Kubernetes and Amazon EKS

**Overview:** Deploy and manage the Docker-containerised application using Kubernetes, progressing from local environments to Amazon EKS.

**Key objectives:**

- Kubernetes workloads, Services, Ingress and configuration management.
- GitHub Actions for automated Kubernetes deployments.
- Workload scaling, rolling updates and self-healing.
- RBAC, network policies and secure workload access.
- Prometheus and Grafana for cluster and application monitoring.
- Centralised logging and AWS service integration.

## 🔄 Engineering Progression

Each stage builds on the infrastructure and implementation established in the previous stage.

| Stage | Primary Engineering Focus |
|---|---|
| 01 | Manual AWS deployment |
| 02 | Infrastructure as Code, CI/CD and AI-assisted engineering |
| 03 | Server hardening and configuration automation |
| 04 | Containerisation and observability |
| 05 | Container orchestration and cloud-native operations |

## 📌 Engineering Principles

- Build incrementally on the original manual AWS deployment.
- Infrastructure as Code and repeatable deployments.
- Security-first infrastructure design.
- Automation and operational efficiency.
- AI-assisted engineering with human oversight.
- Application and infrastructure validation.
- Cost-aware cloud resource management.
- Technical documentation and deployment evidence.

## Project Goal

Demonstrate the progressive evolution of one application, starting with a manual AWS deployment and building towards an automated, secure and observable cloud-native environment.
