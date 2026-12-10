# 📚  Book Review App: Manual AWS Deployment

| | |
|---|---|
| **Status** | Completed |
| **Region** | `us-east-1` |
| **Architecture** | Three-tier: Web, Application, Database |
| **Database** | Amazon RDS for MySQL, Multi-AZ, with a read replica |
| **Access** | Bastion host, SSH to private instances |
| **Upstream source** | [`pravinmishraaws/book-review-app`](https://github.com/pravinmishraaws/book-review-app) |
| **Prepared by** | Samkeliso Dube |

## Contents

1. [Deployment Overview](#1-deployment-overview)
2. [Architecture Design](#2-architecture-design)
3. [AWS Infrastructure](#3-aws-infrastructure)
4. [Database Deployment](#4-database-deployment)
5. [Application Deployment](#5-application-deployment)
6. [Internal Load Balancer Configuration](#6-internal-load-balancer-configuration)
7. [Web Tier Deployment](#7-web-tier-deployment)
8. [Public Load Balancer Configuration](#8-public-load-balancer-configuration)
9. [Testing and Validation](#9-testing-and-validation)
10. [Troubleshooting](#10-troubleshooting)
11. [Cleanup and Teardown](#11-cleanup-and-teardown)

**Evidence:** [Deployment evidence](#appendix-a-deployment-evidence)

---

## 📖 1. Deployment Overview

**Purpose.** This document describes how the Book Review application is deployed on AWS by hand, using the console, SSH and terminal commands. It is the reference for the later stages of the project, where the same architecture is built with Terraform, Ansible, Docker and Kubernetes.

**Scope**

- **In scope:** VPC and networking, public and internal Application Load Balancers (ALB), EC2 instances, Amazon RDS for MySQL, bastion access, validation and teardown.
- **Out of scope:** HTTPS and custom domains, Auto Scaling, multi-region failover, production hardening, and the later IaC and container stages.

**Approach.** Each tier is built, checked and only then connected to the next. The database is created before the application, and the backend is tested against the database before the load balancer is added.

**Known limitations**

- The application connects with the RDS master account. A separate application user is recommended for real use.
- The frontend dependency audit reported two moderate vulnerabilities through Sequelize's dependency on `uuid`. A forced update was not applied to avoid a breaking change.
- Traffic is HTTP only. No TLS.

---

## 🏗️ 2. Architecture Design

*Deployed architecture.*

### 2.1 Architecture

![Book Review AWS architecture overview](../images/manual/book-review-aws-overview-.png)

---

### 2.2 Components and services

| Component | Infrastructure & Services |
|---|---|
| Web tier | Web EC2, Nginx, Next.js |
| Application tier | Private App EC2, Express, PM2 |
| Database tier | Amazon RDS for MySQL, Multi-AZ, read replica |
| Administrative access | Bastion EC2 |

>The read replica is provisioned for read scaling. The application does not send reads to it.

### 2.3 🌐 Network design

| Item | Value |
|---|---|
| VPC | `bookreview-vpc`, `10.0.0.0/16`, DNS resolution and DNS hostnames enabled |
| Availability Zones | `us-east-1a`, `us-east-1b` |

| Subnet | CIDR | AZ | Type | Route table |
|---|---|---|---|---|
| `bookreview-web-a` | `10.0.1.0/24` | `us-east-1a` | Public | `bookreview-public-rt` |
| `bookreview-web-b` | `10.0.2.0/24` | `us-east-1b` | Public | `bookreview-public-rt` |
| `bookreview-app-a` | `10.0.11.0/24` | `us-east-1a` | Private | `bookreview-private-app-rt` |
| `bookreview-app-b` | `10.0.12.0/24` | `us-east-1b` | Private | `bookreview-private-app-rt` |
| `bookreview-db-a` | `10.0.21.0/24` | `us-east-1a` | Private | `bookreview-private-db-rt` |
| `bookreview-db-b` | `10.0.22.0/24` | `us-east-1b` | Private | `bookreview-private-db-rt` |

>Auto-assign public IPv4 is off on every subnet. Only the Web instance and the bastion receive a public IP, set per instance at launch.

#### 2.3.1 Route Tables

| Route table | Destination | Target |
|---|---|---|
| `bookreview-public-rt` | `10.0.0.0/16` | local |
| `bookreview-public-rt` | `0.0.0.0/0` | `bookreview-igw` |
| `bookreview-private-app-rt` | `10.0.0.0/16` | local |
| `bookreview-private-app-rt` | `0.0.0.0/0` | `bookreview-nat` |
| `bookreview-private-db-rt` | `10.0.0.0/16` | local |

#### 2.3.2 Security Groups

| Security Group | Port | Source |
|---|---|---|
| `bookreview-alb-public-sg` | 80 | `0.0.0.0/0` |
| `bookreview-web-sg` | 80 | `bookreview-alb-public-sg` |
| `bookreview-web-sg` | 22 | `bookreview-bastion-sg` |
| `bookreview-alb-internal-sg` | 3001 | `bookreview-web-sg` |
| `bookreview-app-sg` | 3001 | `bookreview-alb-internal-sg` |
| `bookreview-app-sg` | 22 | `bookreview-bastion-sg` |
| `bookreview-db-sg` | 3306 | `bookreview-app-sg` |
| `bookreview-bastion-sg` | 22 | Administrator's IP, `x.x.x.x/32` |

>Every tier-to-tier rule uses a security group as its source, not an IP address.

### 2.4 Traffic flow

1. A user opens the public ALB on port 80.
2. The ALB forwards the request to Nginx on the Web instance.
3. Nginx forwards frontend requests to the Next.js application running on port 3000.
4. Nginx forwards `/api/` requests to the internal ALB on port 3001.
5. The internal ALB forwards to Express on the App instance, port 3001.
6. Express queries RDS MySQL on port 3306.

---

## ☁️ 3. AWS Infrastructure

### 3.1 VPC

1. Open **VPC → Your VPCs → Create VPC**, and choose **VPC only**.
2. Name `bookreview-vpc`, IPv4 CIDR `10.0.0.0/16`.
3. Open the VPC, choose **Actions → Edit VPC settings**, and enable **DNS resolution** and **DNS hostnames**.

> **Expected result:** VPC exists with both DNS settings enabled.

![BookReview VPC](../images/manual/bookreview-vpc.png)

### 3.2 Subnets

1. Open **VPC → Subnets → Create subnet** with `bookreview-vpc` selected.
2. Create the six subnets from Section 2, one at a time, with the name, AZ and CIDR from the table.
3. Confirm auto-assign public IPv4 is off on all six.

> **Expected result:** Six subnets across two AZs, all with auto-assign public IP off.

![BookReview Subnets](../images/manual/bookreview-subnets.png)

### 3.3 Internet Gateway

1. Open **VPC → Internet Gateways** and create `bookreview-igw`.
2. Attach it to `bookreview-vpc`.

![BookReview Internet Gateway](../images/manual/bookreview-igw.png)

### 3.4 NAT Gateway

1. Open **VPC → NAT Gateways → Create NAT gateway**:
   - Name: `bookreview-nat`
   - Availability mode: **Zonal**
   - Subnet: `bookreview-web-a`
   - Connectivity type: **Public**
   - Elastic IP allocation: **Allocate Elastic IP**, which creates the address for the gateway
2. Wait until the state is **Available**.

>During NAT Gateway creation, allocate a new Elastic IP or select an existing available one. Avoid creating an extra Elastic IP that you do not need, as it may incur additional charges.

![BookReview NAT Gateway](../images/manual/bookreview-nat-gateway.png)

### 3.5 Route tables

1. Create `bookreview-public-rt`. Add `0.0.0.0/0` → `bookreview-igw`. Associate `bookreview-web-a` and `bookreview-web-b`.
2. Create `bookreview-private-app-rt`. Add `0.0.0.0/0` → `bookreview-nat`. Associate `bookreview-app-a` and `bookreview-app-b`.
3. Create `bookreview-private-db-rt`. Keep the local route only. Associate `bookreview-db-a` and `bookreview-db-b`.

> **Expected result:** Web subnets route to the Internet Gateway. App subnets route to the NAT Gateway. DB subnets have only the local route.

![BookReview Public Route Table](../images/manual/bookreview-public-rt.png)

![BookReview Private App Route Table](../images/manual/bookreview-private-app-rt.png)

![BookReview Private DB Route Table](../images/manual/bookreview-private-db-rt.png)

### 3.6 Security Groups

1. Open **EC2 → Security Groups → Create security group**.
2. Create the following five security groups within `bookreview-vpc`:
   - `bookreview-alb-public-sg`
   - `bookreview-web-sg`
   - `bookreview-alb-internal-sg`
   - `bookreview-app-sg`
   - `bookreview-db-sg`
3. Configure their inbound application traffic rules as listed in **Section 2**, excluding the SSH rules.
4. Confirm that only `bookreview-alb-public-sg` allows inbound traffic from `0.0.0.0/0`.

The Bastion security group and associated SSH rules will be configured in **Section 5.1**.

**Expected result:** Five security groups are created with their respective inbound rules.

![BookReview Security Groups](../images/manual/bookreview-security-groups.png)

---

## 🗄️ 4. Database Deployment

### 4.1 Deployed Database Configuration

| Setting                        | Configuration           |
| ------------------------------ | ----------------------- |
| DB instance identifier         | `bookreview-db`         |
| Engine                         | MySQL 8.4.11            |
| Instance class                 | `db.t3.micro`           |
| Deployment type                | Multi-AZ DB instance    |
| Primary Availability Zone      | `us-east-1a`            |
| Storage                        | gp3, 20 GiB             |
| Storage autoscaling            | Disabled                |
| Public access                  | No                      |
| Initial database               | `book_review_db`        |
| Backup retention               | 1 day                   |
| Encryption at rest             | Disabled                |
| Master username                | `admin`                 |
| Credential management          | Self-managed            |
| DB subnet group                | `bookreview-db-subnets` |
| VPC                            | `bookreview-vpc`        |
| Security group                 | `bookreview-db-sg`      |
| Read replica identifier        | `bookreview-db-replica` |
| Read replica Availability Zone | `us-east-1a`            |

>Public accessibility, credential management, VPC association and security group association were not independently verified from the available screenshots.

### 4.2 Procedure

1. Open **RDS → Subnet groups → Create DB subnet group**: name `bookreview-db-subnets`, VPC `bookreview-vpc`, subnets `bookreview-db-a` and `bookreview-db-b`.

   **Expected result:** The `bookreview-db-subnets` group includes `bookreview-db-a` and `bookreview-db-b`.

   ![BookReview DB subnet group](../images/manual/bookreview-db-subnet-group.png)

2. Open **RDS → Databases → Create database**, and choose **Full configuration** and **MySQL**.
3. Apply the settings in Section 4.1. Use the **Dev/Test** template and the **Multi-AZ DB instance deployment (2 instances)** option.
4. Set the security group to `bookreview-db-sg` and the subnet group to `bookreview-db-subnets`.
5. Store the master password in a password manager. Do not record it in this document.
6. Create the database and wait until it is **Available**. Multi-AZ provisioning can take 10 to 20 minutes.
7. Select the primary, then choose **Actions → Create read replica**. Name it `bookreview-db-replica` and set the deployment to **Single-AZ**. The intended AZ is `us-east-1b`; however the replica was deployed in the us-east-1a.
8. Encryption at rest was disabled during the manual deployment. Future deployments should enable encryption using AWS KMS to improve data security.

**Note:** Keep backup retention at 1 day or more. A read replica cannot be created from a source with backups off.

**Expected result:** The primary is Multi-AZ and Available, the replica is Available, and neither is public.

![BookReview RDS database and read replica](../images/manual/bookreview-database-and-replica.png)

---

## 📚 5. Application Deployment

This tier has three parts: the bastion that gives access, the private App instance, and the Express backend running on it.

### 5.1 Bastion and access

1. Open **EC2 → Key pairs → Create key pair**: name `bookreview-key`, RSA, `.pem`. Download it immediately. AWS provides the private key only once.
2. Restrict the key on your machine: `chmod 400 bookreview-key.pem`.
3. Create `bookreview-bastion-sg`: inbound TCP 22 from your public IP as `x.x.x.x/32`. Check the IP with `curl https://checkip.amazonaws.com`.
4. Add the port 22 rules to `bookreview-app-sg` and `bookreview-web-sg`, sourced from `bookreview-bastion-sg`.
5. Launch `bookreview-bastion`: Ubuntu, `t3.micro`, key `bookreview-key`, subnet `bookreview-web-a`, **auto-assign public IP enabled**, security group `bookreview-bastion-sg`.
6. Connect to confirm access, then type `exit`:

   ```bash
   ssh -i bookreview-key.pem ubuntu@<BASTION_PUBLIC_IP>
   ```

![BookReview Bastion EC2 instance](../images/manual/bookreview-bastion-ec2.png)

### 5.2 App instance deployment

1. Launch `bookreview-app`: Ubuntu, `t3.micro`, key `bookreview-key`, subnet `bookreview-app-a`, **auto-assign public IP disabled**, security group `bookreview-app-sg`.
2. Record its private IP, which is expected in `10.0.11.x`.

![BookReview App EC2 instance](../images/manual/bookreview-app-ec2.png)

### 5.3 Connect to the App Instance

The Bastion instance provides SSH access to the private App instance. Since the App instance has no public IP address, we must connect through the Bastion.

**Step 1: Copy the SSH key to the Bastion**

From the local laptop terminal, navigate to the directory containing `bookreview-key.pem`.

In this deployment, the key is stored in `~/Downloads`.

```bash
cd ~/Downloads
```
Copy the private key to the Bastion instance:

```bash
scp -i bookreview-key.pem bookreview-key.pem ubuntu@<BASTION_PUBLIC_IP>:~/
```

Replace `<BASTION_PUBLIC_IP>` with the Bastion's public IPv4 address.

**Step 2: Connect to the Bastion**

From the local laptop terminal, run:

```bash
ssh -i bookreview-key.pem ubuntu@<BASTION_PUBLIC_IP>
```

> You should now be connected to the Bastion EC2 instance.

**Step 3: Restrict the copied SSH key permissions**

Once connected to the Bastion, restrict access to the copied private key:

```bash
chmod 400 bookreview-key.pem
```

**Step 4: Connect to the private App instance**

From the Bastion terminal, establish an SSH connection to the App instance:

```bash
ssh -i bookreview-key.pem ubuntu@<APP_PRIVATE_IP>
```

Replace `<APP_PRIVATE_IP>` with the private IPv4 address recorded for `bookreview-app`.

**Step 5: Verify the connection**

Once connected, confirm that you are on the App instance:

```bash
hostname
hostname -I
```

Confirm that the private IP matches the address recorded for `bookreview-app`.

>Expected result: The App instance is successfully accessed though the Bastion host and is ready for the backend deployment

**Security Note:** During this manual deployment, the SSH private key was copied to the Bastion host and reatined throughout the deployment .For improved security, future deployments should use SSH ProxyJump to avoid transferring private keys to remote instances.


### 5.4 Backend Deployment

From the App EC2 instance terminal, update the package lists, install Git and the MySQL client, and clone the upstream application repository.

**Step 1: Install the tools and clone the repository**

```bash
sudo apt update
sudo apt install -y git mysql-client
git clone https://github.com/pravinmishraaws/book-review-app.git
cd book-review-app
```

**Step 2: Inspect the backend configuration**

Navigate to the backend directory and inspect its contents:

```bash
cd ~/book-review-app/backend
ls
cat package.json
```

> Reviewing ```package.json``` helps identify the backend dependencies, available npm scripts and Node.js version requirements, if specified.

![Backend package.json configuration](../images/manual/bookreview-package.json-backend.png)

Inspect the source directory to identify the application startup file:

```bash
cd src
ls
```

> Inspecting the source directory helps identify the application entry point and understand the backend structure before deployment.

**Step 3: Install Node.js and backend dependencies**

Install Node.js LTS.

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

Verify installation:
```bash
node --version
npm --version
```

Return to the backend directory and install the dependencies:

```bash
cd ~/book-review-app/backend
npm ci
```
> The npm ci command installs the exact dependency versions recorded in package-lock.json, ensuring consistent and reproducible deployments without modifying the lock file.

**Step 4: Test the RDS connection**

Before configuring or starting the backend, independently verify that the App EC2 instance can connect to the RDS database.

Connect using the RDS endpoint:

```bash
mysql -h <RDS_ENDPOINT>  -P 3306 -u admin  -p
```

> Enter the RDS master password when prompted.

After connecting, list the available databases:

```sql
SHOW DATABASES;
```

If `book_review_db` does not exist, create it:

```sql
CREATE DATABASE book_review_db;
```

Verify the database again and exit:

```sql
SHOW DATABASES;
exit
```

**Expected result:** The App EC2 instance successfully connects to RDS, the credentials are accepted, and `book_review_db` exists.

![Successful RDS connection and database verification](../images/manual/bookreview-rds-connection.png)

> If the connection fails, use the [Common Deployment Issues and Troubleshooting Guide](../troubleshooting/COMMON-DEPLOYMENT-ISSUES.md) before proceeding.

**Step 5: Configure backend environment variables**

Create the `.env` file inside the backend directory:

```bash
cd ~/book-review-app/backend
touch .env
nano .env
```

Add the configuration below, replacing the placeholders with the actual deployment values:

```ini
PORT=3001

DB_HOST=<RDS_ENDPOINT>
DB_PORT=3306
DB_NAME=book_review_db
DB_USER=admin
DB_PASS=<MASTER_PASSWORD>
DB_DIALECT=mysql

JWT_SECRET=<LONG_RANDOM_STRING>

ALLOWED_ORIGINS=<FRONTEND_ORIGIN>,http://localhost:3000
```

From a seperate terminal on the App instance generate a secure JWT secret:

```bash
openssl rand -hex 32
```
> Replace <LONG_RANDOM_STRING> with the generated value in the `.env` file

Save the file and verify that it exists without displaying its secret values:

```bash
ls -l .env
```

**Security Note:** Do not commit `.env` to GitHub or include its contents in screenshots.

**Step 6: Start the backend application**

Start the application in the foreground:

```bash
node src/server.js
```

> Verify that the application startup output confirms the following:

- Successful database connection.
- Successful database synchronization .
- Sample data is inserted, if the tables are empty.
- The Express server running on port 3001.

> Keep the terminal session running for the initial application tests.

![Backend application startup](../images/manual/bookreview-backend-startup.png)

**Step 7: Test the backend endpoints**

Open a second SSH session on the App EC2 instance and run:

   ```bash
   curl -i http://localhost:3001/
   curl -i http://localhost:3001/api/books
   ```
> **Expected result:** Both endpoints should return HTTP 200 Ok, and /api/books return book data in JSON format

   ![Backend curl endpoint tests](../images/manual/bookreview-backend-curl-tests.png)

> After successful testing , return to the original terminal and stop the foreground application using `Ctrl+C`


To keep the backend application running after the SSH session is closed, use PM2 as a process manager. PM2 runs the application in the background and automatically restarts it if it crashes.

**1. Installation and startup**

> Install PM2 globally using npm and start the backend application under PM2:

   ```bash
   sudo npm install -g pm2
   pm2 start src/server.js --name bookreview-backend
   ```
**2. Process persistence**

>Save the current PM2 process list and configure PM2 to start automatically when EC2 instance reboots

   ```bash
   pm2 save
   pm2 startup
   ```

   Run the command `pm2 startup` prints, then run `pm2 save` again.

**Expected result:** `pm2 status` shows `bookreview-backend` online, and `/api/books` returns data from RDS.


![PM2 backend process status](../images/manual/bookreview-pm2-process.png)

---

## ⚖️ 6. Internal Load Balancer Configuration

The internal load balancer (ALB) provides a private entry point to the App tier, routing API requests from the Web tier to the registered backend application instances without exposing the backend directly to the internet.

### 6.1 Internal ALB (App tier)

1. **EC2 → Target Groups → Create target group:** Instances, `bookreview-app-tg`, HTTP port `3001`, VPC `bookreview-vpc`, health check path `/`. Register `bookreview-app` instance on port `3001` select **Include as pending below** and create the target group.

**Expected result:** The target group is created succesfully with the backend EC2 instance registered.

![Internal ALB target group](../images/manual/bookreview-app-tg.png)

2. **EC2 → Load Balancers → Create load balancer → Application:** `bookreview-internal-alb`, scheme **Internal**, subnets `bookreview-app-a` and `bookreview-app-b`, security group `bookreview-alb-internal-sg`.
3. Add an HTTP listener on port `3001` forwarding to `bookreview-app-tg`.
4. Wait until the internal ALB reaches the **Active** state and the registered targets become healthy. Record the ALB DNS name for use during the Nginx configuration in the Web tier deployment.

**Expected result:** The internal ALB is successfully provisioned and reaches the **Active** state.

![Internal ALB](../images/manual/bookreview-internal-alb.png)

---

## 🖥️ 7. Web Tier Deployment

The Web tier hosts the frontend application and Nginx reverse proxy. It receives HTTP traffic from the public Application Load Balancer, serves the frontend application and forwards API requests to the internal Application Load Balancer.

### 7.1 Launch and Connect to the Web instance

1. **Launch EC2 instance:** Name `bookreview-web`, Ubuntu Server, `t3.micro`, key pair `bookreview-key`, subnet `bookreview-web-a`, auto-assign public IP enabled, security group `bookreview-web-sg`.
2. **Connect to the Web instance:** Connect through the Bastion using the Web instance's private IP, following Section 5.3.

>The public IP allows the instance to access the internet for package installation, downloading application dependencies and cloning the GitHub repository. Inbound application traffic remains restricted by `bookreview-web-sg`.

Expected result: The Web EC2 instance is running and accessible through the Bastion.



### 7.2 Install prerequisites

1. **Update package lists:**

```bash
sudo apt update
```

2. **Install Git and Nginx:**

```bash
sudo apt install -y git nginx
```

3. **Verify Git installation:**

```bash
git --version
```

4. **Verify Nginx installation and service status:**

```bash
nginx -v
sudo systemctl status nginx
```

Expected result: Git and Nginx are installed successfully, and the Nginx service reports `active (running)`.

![Nginx service status on Web EC2](../images/manual/bookreview-nginx-status.png)

### 7.3 Clone the application repository

1. **Clone the upstream repository:**

```bash
git clone https://github.com/pravinmishraaws/book-review-app.git
```

2. **Navigate into the repository:**

```bash
cd book-review-app
```

3. **Inspect the repository contents:**

```bash
ls -la
```

Expected result: The repository is cloned successfully and its application directories are available on the Web EC2 instance.

### 7.4 Inspect the application structure

Before installing frontend dependencies or changing application configuration, inspect how the application is organised.

1. **Inspect the repository structure:**

```bash
find . -maxdepth 2 -type f | sort
```

2. **Navigate to the frontend directory:**

```bash
cd frontend
```

3. **List the frontend files:**

```bash
ls -la
```

4. **Inspect the frontend package configuration:**

```bash
cat package.json
```

5. **Inspect the backend package configuration for reference:**

```bash
cat ../backend/package.json
```

6. **Inspect the frontend API configuration:**

```bash
cat src/services/api.js
```

Review the framework, dependencies, available npm scripts, lockfile, build command, start command and API base URL.

Expected result: The frontend application structure and its runtime requirements are understood before making deployment changes.

### 7.5 Configure the frontend API endpoint

The frontend uses Axios to send HTTP requests to the Express backend. Configure the production API base URL so requests use the Nginx reverse-proxy route.

**Step 1: Confirm the API environment variable**

Inspect the API configuration:

```bash
cat src/services/api.js
```

Confirm that the frontend uses `NEXT_PUBLIC_API_URL` to construct its API requests. The `src/services/api.js` helper appends endpoint paths such as `/books` and `/reviews` to this base URL.

**Step 2: Create the production environment file**

From the frontend directory, create the production environment file:

```bash
nano .env.production
```

Add:

```env
NEXT_PUBLIC_API_URL=/api
```

Save the file and exit.

**Step 3: Correct the homepage API request**

The upstream homepage request in `src/app/page.js` appends `/api/books` directly to `NEXT_PUBLIC_API_URL`. Since the production value already includes `/api`, this creates the invalid path `/api/api/books`.

Open the homepage source:

```bash
nano src/app/page.js
```

Change:

```javascript
axios.get(`${process.env.NEXT_PUBLIC_API_URL}/api/books`)
```

To:

```javascript
axios.get(`${process.env.NEXT_PUBLIC_API_URL}/books`)
```

Save the file. Keep the `/api` prefix in `.env.production`; remove it only from the homepage request path. The authentication, book and review requests in `src/services/api.js` already append paths without a redundant `/api` prefix.

![Corrected homepage API request using /books](../images/manual/bookreview-axios-corrected.png)

**Step 4: Verify the configuration**

```bash
cat .env.production
grep -n 'axios.get' src/app/page.js
```

Expected result:

```env
NEXT_PUBLIC_API_URL=/api
```

The relative `/api` path ensures that browser requests use the same host as the frontend. Nginx will subsequently forward these requests to the internal ALB.

Confirm the homepage request ends in `/books`, so it resolves to `/api/books` with the production environment value. Complete these changes before running `npm run build` in Section 7.7.

This step checks the frontend configuration. Verify that the API responds at runtime in Section 7.9.

**Important:** Do not put the internal ALB DNS name or a hardcoded public ALB DNS name in this variable. The public ALB is created later in Section 8.



### 7.6 Install Node.js and frontend dependencies

**Step 1: Check the Node.js version requirement**

Use the application's package configuration and any `.nvmrc` or `engines` declaration to determine the appropriate version.

**Step 2: Install the required Node.js LTS version**

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```
**Step 3: Verify the installation**

```bash
node --version
npm --version
```

**Step 4: Navigate to the frontend directory**

```bash
cd ~/book-review-app/frontend
```

**Step 5: Install frontend dependencies**

If the repository contains `package-lock.json`, run:

```bash
npm ci
```

Expected result: Node.js and npm are available, and frontend dependencies install successfully.


### 7.7 Build and start the frontend application

1. **Build the frontend for production:**

```bash
npm run build
```

2. Review the build output and resolve any errors.

![Successful frontend production build](../images/manual/bookreview-frontend-production-build-success.png)

3. **Install PM2 if it is not already installed:**

```bash
sudo npm install -g pm2
```

4. **Start the frontend application:**

```bash
pm2 start npm --name bookreview-frontend -- run start
```

5. **Verify the PM2 process:**

```bash
pm2 status
```

6. **Save the PM2 process list:**

```bash
pm2 save
```

Expected result: The frontend builds successfully and the `bookreview-frontend` process reports `online`.

![Frontend application started with PM2](../images/manual/bookreview-frontend-pm2-start.png)



### 7.8 Configure Nginx as a reverse proxy

Nginx will serve as the entry point for requests reaching the Web EC2 instance.

1. **Create the Nginx site configuration:**

```bash
sudo nano /etc/nginx/sites-available/bookreview
```

2. Add this server configuration. Replace `<INTERNAL-ALB-DNS>` with the DNS name recorded for `bookreview-internal-alb` in Section 6.1:

```nginx
server {
    listen 80;
    server_name _;

    location /api/ {
        proxy_pass http://<INTERNAL-ALB-DNS>:3001;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

>This configuration forwards frontend requests to the Next.js application on port `3000` and `/api/` requests to the internal ALB on port `3001`.

Save the file and exit Nano.

3. Enable the site configuration:

```bash
sudo ln -sf /etc/nginx/sites-available/bookreview /etc/nginx/sites-enabled/bookreview
```

4. Remove the default site if it is no longer required:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

5. **Validate the Nginx configuration:**

```bash
sudo nginx -t
```

6. **Reload Nginx:**

```bash
sudo systemctl reload nginx
```

7. **Verify the Nginx service:**

```bash
sudo systemctl status nginx
```

Expected result: Nginx configuration passes validation and the service is running successfully.

![Nginx site enabled and configuration validated](../images/manual/bookreview-nginx-site-enable-validation.png)

---

### 7.9 Validate the Web tier

1. **Test the frontend through Nginx:**

```bash
curl -I http://localhost/
```

2. **Test the API route through Nginx:**

```bash
curl -i http://localhost/api/books
```

Run this on the Web instance. Expect `HTTP/1.1 200 OK` and a JSON response containing the book data. If the request fails or returns an unexpected response, use the [Common Deployment Issues and Troubleshooting Guide](../troubleshooting/COMMON-DEPLOYMENT-ISSUES.md), especially Sections 9 and 10.

3. **Verify the frontend process:**

```bash
pm2 status
```

4. **Check Nginx error logs if necessary:**

```bash
sudo tail -n 30 /var/log/nginx/error.log
```

Expected result:
- The frontend responds successfully through Nginx.
- API requests are forwarded to the internal ALB.
- The backend returns the expected book data.
- Nginx and the frontend process remain operational.

If the frontend or API checks fail, follow the [Common Deployment Issues and Troubleshooting Guide](../troubleshooting/COMMON-DEPLOYMENT-ISSUES.md). For issues actually encountered and resolved during this deployment, see the [Deployment Troubleshooting Log](../troubleshooting/troubleshooting.md).

The Web tier is ready for integration with the public Application Load Balancer in Section 8.

![Nginx frontend and API route verification](../images/manual/bookreview-nginx-frontend-api-verification.png)

---

## ⚖️ 8. Public Load Balancer Configuration



### 8.1 Public ALB (Web tier)

#### Step 1: Create the target group

In **EC2 → Target Groups → Create target group**, create `bookreview-web-tg` with target type **Instances**, protocol **HTTP**, port `80`, VPC `bookreview-vpc`, and health check path `/`. Register the `bookreview-web` instance.

![Healthy Web instance registered in the target group](../images/manual/bookreview-frontend-target-group.png)

#### Step 2: Create the public Application Load Balancer

In **EC2 → Load Balancers → Create load balancer → Application**, create `bookreview-public-alb` with scheme **Internet-facing**, subnets `bookreview-web-a` and `bookreview-web-b`, and security group `bookreview-alb-public-sg`. Add an HTTP listener on port `80` forwarding to `bookreview-web-tg`.

**Expected result:** The public ALB reaches the **Active** state, and the registered Web instance reports **Healthy** in `bookreview-web-tg`.

![Public ALB active with its DNS name and HTTP listener](../images/manual/bookreview-public-alb.png)



#### Step 3: Verify application accessibility in Safari

In **EC2 → Load Balancers → bookreview-public-alb**, copy the DNS name. Open Safari and navigate to `http://<PUBLIC-ALB-DNS-NAME>`. Use `http://` because the listener is configured for HTTP only.

Verify that the homepage loads and displays the book data.

**Expected result:** The Book Review application is accessible through the public ALB, and book data is retrieved from the backend.

![Book Review application and book data displayed through the public ALB in a browser](../images/manual/bookreview-public-alb-books-displayed.png)

---

## 🧪 9. Testing and Validation

Evidence labels distinguish results visible in repository screenshots from results confirmed during the manual deployment and recorded in its notes.

| # | Validation | Result | Evidence | Status |
|---|---|---|---|---|
| 1 | Open the application through the public ALB | Homepage displays book data | Screenshot: [public ALB application](../images/manual/bookreview-public-alb-books-displayed.png) | Complete |
| 2 | Request `/api/books` through the public ALB | HTTP 200 with book data | Deployment record: [public ALB API verification](../troubleshooting/troubleshooting.md#t-04-books-not-displaying-through-the-public-alb) | Complete |
| 3 | Check `bookreview-web-tg` | Web target is healthy | Screenshot: [healthy Web target](../images/manual/bookreview-frontend-target-group.png) | Complete |
| 4 | Check `bookreview-app-tg` | App target is healthy | Screenshot: [healthy App target](../images/manual/bookreview-app-tg.png) | Complete |
| 5 | Request `/api/books` through the internal ALB | HTTP 200 with book data | Confirmed during manual deployment | Complete |
| 6 | Verify backend connectivity to RDS | Backend returns records from `book_review_db` | Screenshots: [RDS connection](../images/manual/bookreview-rds-connection.png), [backend API response](../images/manual/bookreview-backend-curl-tests.png) | Complete |
| 7 | Check App and RDS public accessibility | App has no public IP; RDS is not publicly accessible | Screenshot: [App instance has no public IP](../images/manual/bookreview-app-ec2.png); RDS setting confirmed during deployment | Complete |
| 8 | Register a user through the application | Registration succeeds | Screenshot: [registration success](../images/manual/bookreview-registration-success.png) | Complete |

**Validation summary:** The deployment confirms successful infrastructure setup, public frontend access, backend API connectivity, RDS integration, and user registration. Evidence is identified above as screenshot-verified or confirmed during the manual deployment; no other application functionality is claimed as validated.

---

## 🔧 10. Troubleshooting

### 10.1 Common Deployment Issues

For potential deployment errors, diagnostic commands and recommended resolutions, refer to the [Common Deployment Issues and Troubleshooting Guide](../troubleshooting/COMMON-DEPLOYMENT-ISSUES.md).

### 10.2 Issues Encountered During Deployment

For actual issues encountered during the manual deployment, including root cause analysis, investigation and implemented resolutions, refer to the [Deployment Troubleshooting Log](../troubleshooting/troubleshooting.md).

---

## 🧹 11. Cleanup and Teardown

The listed project resources have been deleted. The table records the completed teardown.

| Step | Resource | Action and dependency | Done |
|---:|---|---|:---:|
| 1 | `bookreview-db-replica` | Turn off deletion protection if enabled, then delete the replica before the primary. | ✅ |
| 2 | `bookreview-db` | Turn off deletion protection if enabled. For this lab, choose **Skip final snapshot** and delete the Multi-AZ primary. | ✅ |
| 3 | `bookreview-public-alb` | Delete before `bookreview-web-tg`. | ✅ |
| 4 | `bookreview-internal-alb` | Delete before `bookreview-app-tg`. | ✅ |
| 5 | `bookreview-web-tg` | Delete after the public ALB. | ✅ |
| 6 | `bookreview-app-tg` | Delete after the internal ALB. | ✅ |
| 7 | `bookreview-web` | Terminate the EC2 instance; do not stop it. | ✅ |
| 8 | `bookreview-app` | Terminate the EC2 instance; do not stop it. | ✅ |
| 9 | `bookreview-bastion` | Terminate the EC2 instance; do not stop it. | ✅ |
| 10 | `bookreview-nat` | Remove the `0.0.0.0/0` route to the NAT Gateway from `bookreview-private-app-rt`, then delete the NAT Gateway and wait until its status is **Deleted**. | ✅ |
| 11 | NAT Elastic IP | Release the Elastic IP associated with `bookreview-nat` after the NAT Gateway is deleted. Check for other unattached Elastic IPs; release only ones belonging to this project. | ✅ |
| 12 | `bookreview-db-subnets` | Delete the DB subnet group after both RDS instances are gone. | ✅ |
| 13 | `bookreview-db-sg` | Delete first among the security groups; it contains a rule referencing `bookreview-app-sg`. | ✅ |
| 14 | `bookreview-app-sg` | Delete after the DB security group; it contains rules referencing the internal ALB and Bastion security groups. | ✅ |
| 15 | `bookreview-alb-internal-sg` | Delete after the App security group; it contains a rule referencing `bookreview-web-sg`. | ✅ |
| 16 | `bookreview-web-sg` | Delete after the internal ALB security group; it contains rules referencing the public ALB and Bastion security groups. | ✅ |
| 17 | `bookreview-alb-public-sg` | Delete after the Web security group. | ✅ |
| 18 | `bookreview-bastion-sg` | Delete after the App and Web security groups. | ✅ |
| 19 | `bookreview-public-rt` | Disassociate `bookreview-web-a` and `bookreview-web-b`, then delete the route table. | ✅ |
| 20 | `bookreview-private-app-rt` | Disassociate `bookreview-app-a` and `bookreview-app-b`, then delete the route table. | ✅ |
| 21 | `bookreview-private-db-rt` | Disassociate `bookreview-db-a` and `bookreview-db-b`, then delete the route table. | ✅ |
| 22 | Six project subnets | Delete `bookreview-web-a`, `bookreview-web-b`, `bookreview-app-a`, `bookreview-app-b`, `bookreview-db-a` and `bookreview-db-b` after the EC2 instances, RDS instances, ALBs and route table associations are gone. | ✅ |
| 23 | `bookreview-igw` | Detach it from `bookreview-vpc`, then delete it. | ✅ |
| 24 | `bookreview-vpc` | Delete last among the network resources, after its subnets, route tables, security groups and Internet Gateway are gone. | ✅ |
| 25 | `bookreview-key` | Delete the key pair from EC2 after saving deployment evidence. Keep the local `.pem` file until evidence is saved. | ✅ |
| 26 | `bookreview-key-2` | Delete only if this project key pair was created. Keep its local `.pem` file until evidence is saved. | ✅ |
| 27 | Budget alert | Keep it; it is an account-level setting, not a project build resource. | Keep |

If AWS reports a dependency error, inspect the resource references and clear the remaining dependency before retrying. Do not delete unrelated resources.

**Final check:** The EC2, RDS and VPC project resources have been deleted. Review **Billing → Bills** or Cost Explorer for ongoing usage; billing data can take time to update after deletion.

**Result:** Teardown is complete. The budget alert is retained. Charges already incurred may still appear in billing.

---

## Appendix A: Deployment Evidence

The screenshots below provide evidence for completed work. Hide account IDs, IP addresses, passwords and secrets before sharing screenshots publicly.

- **Network:** [VPC and DNS](../images/manual/bookreview-vpc.png), [six subnets](../images/manual/bookreview-subnets.png), [Internet Gateway](../images/manual/bookreview-igw.png), [NAT Gateway](../images/manual/bookreview-nat-gateway.png), [route tables](../images/manual/bookreview-public-rt.png), [App](../images/manual/bookreview-private-app-rt.png) and [DB](../images/manual/bookreview-private-db-rt.png), [security group inventory](../images/manual/bookreview-security-groups.png).
- **Database:** [DB subnet group](../images/manual/bookreview-db-subnet-group.png), [RDS primary and replica](../images/manual/bookreview-database-and-replica.png), and [connection from the App instance](../images/manual/bookreview-rds-connection.png).
- **Instances and backend:** [Bastion](../images/manual/bookreview-bastion-ec2.png), [private App instance](../images/manual/bookreview-app-ec2.png), [backend startup](../images/manual/bookreview-backend-startup.png), [API responses](../images/manual/bookreview-backend-curl-tests.png), and [PM2 status](../images/manual/bookreview-pm2-process.png).
- **Load balancers:** [Internal ALB](../images/manual/bookreview-internal-alb.png), [healthy App target](../images/manual/bookreview-app-tg.png), [active public ALB](../images/manual/bookreview-public-alb.png), and [healthy Web target](../images/manual/bookreview-frontend-target-group.png).
- **Web tier:** [production build](../images/manual/bookreview-frontend-production-build-success.png), [frontend PM2 process](../images/manual/bookreview-frontend-pm2-start.png), [Nginx configuration](../images/manual/bookreview-nginx-sites-available-config.png), [Nginx validation and API response](../images/manual/bookreview-nginx-frontend-api-verification.png).
- **End-to-end:** [Book Review application through the public ALB](../images/manual/bookreview-public-alb-books-displayed.png).
