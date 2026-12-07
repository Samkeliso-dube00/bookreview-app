
<div style="font-family: Arial, Helvetica, sans-serif; background-color: #000000; padding: 30px 25px;">

  <p style="margin: 0 0 18px;">
    <span style="display: inline-block; background-color: #003B2A; color: #00C853; padding: 6px 12px; border-radius: 20px; font-size: 12px; font-weight: 600;">
      AWS · CLOUD ENGINEERING · DEVOPS
    </span>
  </p>

  <h1 style="color: #FFFFFF; font-size: 26px; font-weight: 700; margin: 0 0 20px;">
    BOOK REVIEW APP
  </h1>

  <h3 style="color: #B8C5D1; font-size: 18px; font-weight: 500; margin: 0 0 20px;">
    One application. Five deployment approaches.
  </h3>

  <p style="color: #C4CDD5; font-size: 15px; line-height: 1.6;">
    A full-stack application demonstrating cloud infrastructure deployment, automation, containerization and orchestration.
  </p>



<div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 18px;">
  <span style="background-color: #003B2A; color: #00C853; padding: 6px 14px; border-radius: 20px; font-size: 12px; font-weight: 600;">AWS</span>
  <span style="background-color: #003B2A; color: #00C853; padding: 6px 14px; border-radius: 20px; font-size: 12px; font-weight: 600;">Terraform</span>
  <span style="background-color: #003B2A; color: #00C853; padding: 6px 14px; border-radius: 20px; font-size: 12px; font-weight: 600;">Ansible</span>
  <span style="background-color: #003B2A; color: #00C853; padding: 6px 14px; border-radius: 20px; font-size: 12px; font-weight: 600;">Docker</span>
  <span style="background-color: #003B2A; color: #00C853; padding: 6px 14px; border-radius: 20px; font-size: 12px; font-weight: 600;">Kubernetes</span>
</div>



</div>

---

## 🚀 Project Overview

The Book Review App is a full-stack web application deployed on AWS using a three-tier architecture.

The project covers cloud infrastructure, application deployment, networking, load balancing, Linux server configuration and database connectivity.

The deployment includes a public-facing web tier, a private application tier and a private database tier, with traffic routed through Application Load Balancers.

---

## 🏗️ AWS Architecture

![AWS Architecture Overview](docs/images/book-review-aws-overview.svg)

---

### Infrastructure components

| Tier | Components |
|:---|:---|
|Networking| VPC, public and private subnets, route tables, Internet Gateway, NAT Gateway
| Web | Internet-facing ALB, EC2, Nginx, Next.js |
| Application | Internal ALB, private EC2, Express.js |
| Database | Amazon RDS MySQL, Multi-AZ standby, read replica |
| Security & Access | Security groups, Bastion host and SSH |

The frontend is served through Nginx. API requests are forwarded through the internal load balancer to the backend application. The database is kept in the private database tier and accessed by the application tier.

---

## 🔍 What I Implemented

- Designed and configured AWS networking.
- Created public and private subnets.
- Configured security groups and network access.
- Deployed web and application EC2 instances.
- Configured public and internal Application Load Balancers.
- Deployed the frontend using Nginx and Next.js.
- Deployed the backend using Node.js and Express.
- Configured Amazon RDS MySQL connectivity.
- Used bastion-host access to reach private infrastructure.
- Documented the deployment and troubleshooting process.

## 📚 Deployment Evidence

The implementation is documented in the repository.

- [Application Documentation](APPLICATION_README.md)
- [Manual AWS Deployment Guide](docs/deployment/MANUAL-DEPLOYMENT.md)
- [Deployment Screenshots](docs/images/)
- [Common Deployment Issues and Troubleshooting Guide](docs/troubleshooting/COMMON-DEPLOYMENT-ISSUES.md)
- [Troubleshooting Log](docs/troubleshooting/troubleshooting.md)

The deployment guide contains the procedure and supporting technical details for the manual AWS stage.

## 🧰 Technology Stack

| Area | Technologies |
|:---|:---|
| Cloud | AWS |
| Networking | VPC, subnets, route tables, security groups |
| Compute | EC2 |
| Load Balancing | Application Load Balancer |
| Web Server | Nginx |
| Frontend | Next.js |
| Backend | Node.js, Express.js |
| Database | Amazon RDS MySQL |
| Operating System | Linux |
| Access | SSH, bastion host |
| Version Control | Git, GitHub |

## 🗺️ Deployment Roadmap

| Stage | Deployment Approach | Status |
|---|---|---|
| 01 | Manual AWS Deployment | 🟢 Completed |
| 02 | Terraform | 🟡  In Progress |
| 03 | Ansible | 🟣 Planned |
| 04 | Docker | 🟣 Planned |
| 05 | Kubernetes | 🟣 Planned |



See the [full deployment roadmap](DEPLOYMENT_ROADMAP.md) for the five deployment stages and their implementation plans.













