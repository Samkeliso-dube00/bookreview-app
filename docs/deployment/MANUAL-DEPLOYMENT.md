# 📚  Book Review App: Manual AWS Deployment

| | |
|---|---|
| **Status** | In Progress |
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

### Current deployment status

| Workstream | Status | Evidence or remaining work |
|---|---|---|
| VPC, subnets, gateways and routes | Complete | AWS console screenshots are included below and in the deployment sections. |
| Security group creation | Complete | The groups exist; inbound rule review is pending. |
| RDS database and read replica | Deployed; configuration check pending | Both are available and the App instance connected to RDS. Verify the settings noted in Section 4.1. |
| Bastion access and private App instance | Complete | Bastion and App instance screenshots are available; the App instance has no public IPv4 address. |
| Backend deployment and database-backed API | Complete | Startup, PM2, RDS connectivity and `/api/books` responses are evidenced. |
| Internal ALB and App target | Complete | The ALB is Active and the App target is healthy. |
| Web tier, frontend build and Nginx | Complete | The production build, PM2 process, Nginx validation and API proxy response are evidenced. |
| Public ALB and homepage | Complete | The public ALB is Active, its Web target is healthy, and the page displays books. |
| Authentication, review workflows and security review | Pending | Registration, login, review submission, public-access checks and a review of security group rules are not evidenced yet. |
| Cleanup and teardown | Pending | Resources are still present in the available deployment evidence. |

---

## 🏗️ 2. Architecture Design

*Deployed architecture.*

### Architecture

```text
Internet
   │  HTTP 80
   ▼
Public ALB ────────────────────────────── bookreview-public-alb   (public subnets)
   │
   ▼
Web EC2 · Nginx :80 ───── Next.js :3000  (public subnet, outbound only)
   │  /api/ requests
   ▼
Internal ALB ──────────────────────────── bookreview-internal-alb (private App subnets)
   │  HTTP 3001
   ▼
App EC2 · Express :3001  (private subnet, PM2)
   │  MySQL 3306
   ▼
RDS MySQL · Multi-AZ primary + read replica  (private DB subnets)

Bastion EC2 (public subnet) ── SSH 22 from the administrator's IP only
```

### Tiers

| Tier | Components | Reachable from |
|---|---|---|
| Web | Nginx, Next.js | Public ALB only (port 80) |
| Application | Express, PM2 | Internal ALB only (port 3001) |
| Database | RDS MySQL, Multi-AZ, read replica | Application tier only (port 3306) |
| Access | Bastion host | Administrator's IP only (port 22) |

The read replica is provisioned for read scaling. The application does not send reads to it.

### 🌐 Network design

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

Auto-assign public IPv4 is off on every subnet. Only the Web instance and the bastion receive a public IP, set per instance at launch.

| Route table | Routes |
|---|---|
| `bookreview-public-rt` | `0.0.0.0/0` → `bookreview-igw` |
| `bookreview-private-app-rt` | `0.0.0.0/0` → `bookreview-nat` |
| `bookreview-private-db-rt` | Local only. No internet route. |

| Security group | Inbound | Source |
|---|---|---|
| `bookreview-alb-public-sg` | TCP 80 | `0.0.0.0/0` |
| `bookreview-web-sg` | TCP 80 | `bookreview-alb-public-sg` |
| `bookreview-web-sg` | TCP 22 | `bookreview-bastion-sg` |
| `bookreview-alb-internal-sg` | TCP 3001 | `bookreview-web-sg` |
| `bookreview-app-sg` | TCP 3001 | `bookreview-alb-internal-sg` |
| `bookreview-app-sg` | TCP 22 | `bookreview-bastion-sg` |
| `bookreview-db-sg` | TCP 3306 | `bookreview-app-sg` |
| `bookreview-bastion-sg` | TCP 22 | Administrator's IP, `x.x.x.x/32` |

Every tier-to-tier rule uses a security group as its source, not an IP address.

### Traffic flow

1. A user opens the public ALB on port 80.
2. The ALB forwards the request to Nginx on the Web instance.
3. Nginx serves pages from Next.js on port 3000.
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

![BookReview VPC](images/bookreview-vpc.png)

### 3.2 Subnets

1. Open **VPC → Subnets → Create subnet** with `bookreview-vpc` selected.
2. Create the six subnets from Section 2, one at a time, with the name, AZ and CIDR from the table.
3. Confirm auto-assign public IPv4 is off on all six.

> **Expected result:** Six subnets across two AZs, all with auto-assign public IP off.

![BookReview Subnets](images/bookreview-subnets.png)

### 3.3 Internet Gateway

1. Open **VPC → Internet Gateways** and create `bookreview-igw`.
2. Attach it to `bookreview-vpc`.

![BookReview Internet Gateway](images/bookreview-igw.png)

### 3.4 NAT Gateway

1. Open **VPC → NAT Gateways → Create NAT gateway**:
   - Name: `bookreview-nat`
   - Availability mode: **Zonal**
   - Subnet: `bookreview-web-a`
   - Connectivity type: **Public**
   - Elastic IP allocation: **Allocate Elastic IP**, which creates the address for the gateway
2. Wait until the state is **Available**.

Do not allocate a separate Elastic IP first. The NAT Gateway creates its own, and an extra unattached address is billed.

![BookReview NAT Gateway](images/bookreview-nat-gateway.png)

### 3.5 Route tables

1. Create `bookreview-public-rt`. Add `0.0.0.0/0` → `bookreview-igw`. Associate `bookreview-web-a` and `bookreview-web-b`.
2. Create `bookreview-private-app-rt`. Add `0.0.0.0/0` → `bookreview-nat`. Associate `bookreview-app-a` and `bookreview-app-b`.
3. Create `bookreview-private-db-rt`. Keep the local route only. Associate `bookreview-db-a` and `bookreview-db-b`.

> **Expected result:** Web subnets route to the Internet Gateway. App subnets route to the NAT Gateway. DB subnets have only the local route.

![BookReview Public Route Table](images/bookreview-public-rt.png)

![BookReview Private App Route Table](images/bookreview-private-app-rt.png)

![BookReview Private DB Route Table](images/bookreview-private-db-rt.png)

### 3.6 Security groups

1. Open **EC2 → Security Groups** and create the groups listed in Section 2, in `bookreview-vpc`.
2. Add the inbound rules from Section 2. Add the port 22 rules after the bastion exists (Section 5).
3. Confirm only `bookreview-alb-public-sg` accepts `0.0.0.0/0`.

**Expected result:** Five tier groups and the bastion group exist, each with only its planned rules.

![BookReview Security Groups](images/bookreview-security-groups.png)

---

## 🗄️ 4. Database Deployment

### 4.1 Intended database settings

| Setting | Value |
|---|---|
| Engine | MySQL 8.4 |
| Instance class | `db.t3.micro` |
| Deployment | Multi-AZ DB instance (primary in `us-east-1a`, standby in `us-east-1b`) |
| Storage | gp3, 20 GiB, storage autoscaling off |
| Public access | No |
| Initial database | `book_review_db` |
| Backups | Retention 1 day |
| Encryption | On, default `aws/rds` key |
| Credentials | Self managed master account (`admin`) |
| Intended read replica | `bookreview-db-replica`, single-AZ, `us-east-1b` |

**Observed configuration:** The captured RDS console shows encryption disabled and lists the replica in `us-east-1a`. During creation, `us-east-1b` was not offered as an available AZ selection. Confirm the replica's current AZ in RDS and enable encryption if it remains disabled before considering the database configuration fully validated.

### 4.2 Procedure

1. Open **RDS → Subnet groups → Create DB subnet group**: name `bookreview-db-subnets`, VPC `bookreview-vpc`, subnets `bookreview-db-a` and `bookreview-db-b`.
2. Open **RDS → Databases → Create database**, and choose **Full configuration** and **MySQL**.
3. Apply the settings in Section 4.1. Use the **Dev/Test** template and the **Multi-AZ DB instance deployment (2 instances)** option.
4. Set the security group to `bookreview-db-sg` and the subnet group to `bookreview-db-subnets`.
5. Store the master password in a password manager. Do not record it in this document.
6. Create the database and wait until it is **Available**. Multi-AZ provisioning can take 10 to 20 minutes.
7. Tick the primary, then choose **Actions → Create read replica**. Name it `bookreview-db-replica` and set the deployment to **Single-AZ**. The intended AZ is `us-east-1b`; if AWS does not offer it, select an available AZ and verify the created replica's AZ in RDS.

**Note:** Keep backup retention at 1 day or more. A read replica cannot be created from a source with backups off.

**Expected result:** The primary is Multi-AZ and Available, the replica is Available, and neither is public.

![BookReview RDS database and read replica](images/bookreview-database-and-replica.png)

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

![BookReview Bastion EC2 instance](images/bookreview-bastion-ec2.png)

### 5.2 App instance deployment

1. Launch `bookreview-app`: Ubuntu, `t3.micro`, key `bookreview-key`, subnet `bookreview-app-a`, **auto-assign public IP disabled**, security group `bookreview-app-sg`.
2. Record its private IP, which is expected in `10.0.11.x`.

![BookReview App EC2 instance](images/bookreview-app-ec2.png)

### 5.3 Connect to the App Instance

The Bastion instance provides SSH access to the private App instance. Since the App instance has no public IP address, we must connect through the Bastion.

**Step 1: Copy the SSH key to the Bastion**

From the local laptop terminal, navigate to the directory containing `bookreview-key.pem`.

In this deployment, the key is stored in `~/Downloads`.

Run:

```bash
scp -i bookreview-key.pem bookreview-key.pem ubuntu@<BASTION_PUBLIC_IP>:~/
```

Replace `<BASTION_PUBLIC_IP>` with the Bastion's public IPv4 address.

**Step 2: Connect to the Bastion**

From the local laptop terminal, run:

```bash
ssh -i bookreview-key.pem ubuntu@<BASTION_PUBLIC_IP>
```

You should now be connected to the Bastion EC2 instance.

**Step 3: Secure the copied SSH key**

Once connected to the Bastion, restrict access to the copied private key:

```bash
chmod 400 bookreview-key.pem
```

**Step 4: Connect to the private App instance**

From the Bastion terminal, connect to the App instance using its private IPv4 address:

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

**Step 6: Remove the temporary SSH key from the Bastion**

After confirming access to the App instance, exit back to the Bastion:

```bash
exit
```

Remove the temporarily copied private key:

```bash
rm -f bookreview-key.pem
```

The local copy of `bookreview-key.pem` remains on your laptop for subsequent SSH access.

### 5.4 Backend Deployment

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

Inspect the source directory to identify the application startup file:

```bash
cd src
ls
```

**Step 3: Install Node.js and backend dependencies**

Install Node.js LTS.

```bash
node --version
npm --version
```

Return to the backend directory and install the dependencies:

```bash
cd ~/book-review-app/backend
npm ci
```

**Step 4: Test the RDS connection**

Before configuring or starting the backend, independently verify that the App EC2 instance can connect to the RDS database.

Connect using the RDS endpoint:

```bash
mysql -h <RDS_ENDPOINT> \
-P 3306 \
-u admin \
-p
```

Enter the RDS master password when prompted.

After connecting, list the available databases:

```sql
SHOW DATABASES;
```

Check whether `book_review_db` exists.

If it does not exist, create it:

```sql
CREATE DATABASE book_review_db;
```

Verify the database:

```sql
SHOW DATABASES;
```

Exit the MySQL client:

```sql
exit
```

**Expected result:** The App EC2 instance successfully connects to RDS, the credentials are accepted, and `book_review_db` exists.

![Successful RDS connection and database verification](images/bookreview-rds-connection.png)

> If the connection fails, use the [troubleshooting guide](troubleshooting/troubleshooting.md) before proceeding.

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

Generate a secure JWT secret:

```bash
openssl rand -hex 32
```

Save the file and verify that it exists without displaying its secret values:

```bash
ls -l .env
```

Do not commit `.env` to GitHub or include its contents in screenshots.

**Step 6: Start the backend application**

Start the application in the foreground:

```bash
node src/server.js
```

Confirm that the startup output shows the expected services.

Check whether:
- The database connection succeeds.
- Database synchronization completes.
- Sample data is inserted, if the tables are empty.
- The Express server starts successfully.

Resolve any startup errors before continuing.

Keep the terminal session running for the initial application tests.

The output should show the database connected and `Server running on port 3001`.

![Backend application startup](images/bookreview-backend-startup.png)

7. From a second session, test both endpoints, then stop with `Ctrl+C`.

   ```bash
   curl -i http://localhost:3001/
   curl -i http://localhost:3001/api/books
   ```

8. Run the backend under PM2, from the `backend` folder:

   ```bash
   sudo npm install -g pm2
   pm2 start src/server.js --name bookreview-backend
   pm2 save
   pm2 startup
   ```

   Run the command `pm2 startup` prints, then run `pm2 save` again.

**Expected result:** `pm2 status` shows `bookreview-backend` online, and `/api/books` returns data from RDS.

![PM2 backend process status](images/bookreview-pm2-process.png)

---

## ⚖️ 6. Internal Load Balancer Configuration

The Internal Application Load Balancer provides a single point of access to the backend application tier, routing application traffic from the Web Tier to the registered application instances.

### 6.1 Internal ALB (App tier)

1. **EC2 → Target Groups → Create target group:** Instances, `bookreview-app-tg`, HTTP port `3001`, VPC `bookreview-vpc`, health check path `/`. Register `bookreview-app`.
2. **EC2 → Load Balancers → Create load balancer → Application:** `bookreview-internal-alb`, scheme **Internal**, subnets `bookreview-app-a` and `bookreview-app-b`, security group `bookreview-alb-internal-sg`.
3. Add an HTTP listener on port `3001` forwarding to `bookreview-app-tg`.
4. Wait until the ALB is **Active** and the target is **healthy**. Use the ALB DNS name in the Nginx configuration in the Web Tier deployment.

---

## 🖥️ 7. Web Tier Deployment

The Web tier hosts the frontend application and Nginx reverse proxy. It receives HTTP traffic from the public Application Load Balancer, serves the frontend application and forwards API requests to the internal Application Load Balancer.

### 7.1 Web instance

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

![Nginx service status on Web EC2](images/bookreview-nginx-status.png)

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

Confirm that the frontend uses `NEXT_PUBLIC_API_URL` to construct its API requests.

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

**Step 3: Verify the environment file**

```bash
cat .env.production
```

Expected result:

```env
NEXT_PUBLIC_API_URL=/api
```

The relative `/api` path ensures that browser requests use the same host as the frontend. Nginx will subsequently forward these requests to the internal ALB.

**Important:** Do not put the internal ALB DNS name or a hardcoded public ALB DNS name in this variable. The public ALB is created later in Section 8.



### 7.6 Install Node.js and frontend dependencies

1. **Check the Node.js version requirement:** Use the application's package configuration and any `.nvmrc` or `engines` declaration to determine the appropriate version.
2. **Install the required Node.js LTS version.**

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```
3. **Verify the installation:**

```bash
node --version
npm --version
```

1. **Navigate to the frontend directory:**

```bash
cd ~/book-review-app/frontend
```

5. **Install frontend dependencies:** If the repository contains `package-lock.json`, run:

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

![Successful frontend production build](images/bookreview-frontend-production-build-success.png)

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

![Frontend application started with PM2](images/bookreview-frontend-pm2-start.png)



### 7.8 Configure Nginx as a reverse proxy

Nginx will serve as the entry point for requests reaching the Web EC2 instance.

1. **Create the Nginx site configuration:**

```bash
sudo nano /etc/nginx/sites-available/bookreview
```

2. Configure Nginx to:
   - Forward normal web requests to the Next.js application on port `3000`.
   - Forward `/api/` requests to the internal ALB DNS name on port `3001`.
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

![Nginx site enabled and configuration validated](images/bookreview-nginx-site-enable-validation.png)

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

The Web tier is ready for integration with the public Application Load Balancer in Section 8.

![Nginx frontend and API route verification](images/bookreview-nginx-frontend-api-verification.png)

---

## ⚖️ 8. Public Load Balancer Configuration



### 8.1 Public ALB (Web tier)

1. **EC2 → Target Groups → Create target group:** Instances, `bookreview-web-tg`, HTTP port `80`, VPC `bookreview-vpc`, health check path `/`. Register `bookreview-web`.
2. **EC2 → Load Balancers → Create load balancer → Application:** `bookreview-public-alb`, scheme **Internet-facing**, subnets `bookreview-web-a` and `bookreview-web-b`, security group `bookreview-alb-public-sg`.
3. Add an HTTP listener on port `80` forwarding to `bookreview-web-tg`.
4. Wait until the ALB is **Active** and the target is **healthy**.

Open the public ALB with `http://`, not `https://`. The listener is HTTP only.

![Book Review application successfully loading through the public Application Load Balancer](images/bookreview-public-alb-books-displayed.png)

---

## 🧪 9. Testing and Validation

The results below reflect the deployment evidence currently available in the repository.

| # | Test | Expected result | Status |
|---|---|---|---|
| 1 | Open the public ALB homepage | Homepage loads | Complete |
| 2 | Request `/api/books` through the public ALB | HTTP 200 with JSON | Complete |
| 3 | Check `bookreview-web-tg` | Web target healthy | Complete |
| 4 | Check `bookreview-app-tg` | App target healthy | Complete |
| 5 | Request `/api/books` through the internal ALB | HTTP 200 with data | Complete |
| 6 | Confirm the backend reads from RDS | Data from `book_review_db` | Complete |
| 7 | Confirm App and RDS have no public access | No public IP, not publicly accessible | Pending |
| 8 | Register a user | Registration succeeds | Pending |
| 9 | Log in | Login succeeds | Pending |
| 10 | Open a book and its reviews | Details and reviews load | Pending |
| 11 | Submit a review | Review is saved and shown | Pending |
| 12 | Review security group rules | Only the rules in Section 2 | Pending |

**Acceptance:** Tests 1 to 6 are complete. Finish tests 7 to 12 and teardown before considering the deployment complete.

---

## 🔧 10. Troubleshooting

See the [troubleshooting guide](troubleshooting/troubleshooting.md) for documented deployment issues and resolutions.

---

## 🧹 11. Cleanup and Teardown

Delete in dependency order. Terminate, do not stop, the instances.

1. Turn off deletion protection on `bookreview-db` and `bookreview-db-replica`. Delete the replica, then the primary, without a final snapshot.
2. Delete `bookreview-public-alb` and `bookreview-internal-alb`.
3. Delete `bookreview-web-tg` and `bookreview-app-tg`.
4. Terminate `bookreview-web`, `bookreview-app` and `bookreview-bastion`.
5. Delete `bookreview-nat`, wait for **Deleted**, and confirm its Elastic IP is released.
6. Delete the DB subnet group `bookreview-db-subnets`.
7. Delete the security groups, starting with `bookreview-bastion-sg`.
8. Disassociate the subnets from the three route tables, then delete the route tables.
9. Delete the six subnets.
10. Detach and delete `bookreview-igw`, then delete `bookreview-vpc`.
11. Delete the key pairs. Keep the `.pem` files on your machine until the evidence is saved.
12. Check **Billing → Bills** and the EC2, RDS and VPC consoles for anything left.

**Expected result:** No resources remain, and the billing view shows no running charges.

---

## Appendix A: Deployment Evidence

The screenshots below provide evidence for completed work. Hide account IDs, IP addresses, passwords and secrets before sharing screenshots publicly.

- **Network:** [VPC and DNS](images/bookreview-vpc.png), [six subnets](images/bookreview-subnets.png), [Internet Gateway](images/bookreview-igw.png), [NAT Gateway](images/bookreview-nat-gateway.png), [route tables](images/bookreview-public-rt.png), [App](images/bookreview-private-app-rt.png) and [DB](images/bookreview-private-db-rt.png), [security group inventory](images/bookreview-security-groups.png).
- **Database:** [DB subnet group](images/bookreview-db-subnet-group.png), [RDS primary and replica](images/bookreview-database-and-replica.png), and [connection from the App instance](images/bookreview-rds-connection.png).
- **Instances and backend:** [Bastion](images/bookreview-bastion-ec2.png), [private App instance](images/bookreview-app-ec2.png), [backend startup](images/bookreview-backend-startup.png), [API responses](images/bookreview-backend-curl-tests.png), and [PM2 status](images/bookreview-pm2-process.png).
- **Load balancers:** [Internal ALB](images/bookreview-internal-alb.png), [healthy App target](images/bookreview-app-tg.png), [active public ALB](images/bookreview-public-alb.png), and [healthy Web target](images/bookreview-frontend-target-group.png).
- **Web tier:** [production build](images/bookreview-frontend-production-build-success.png), [frontend PM2 process](images/bookreview-frontend-pm2-start.png), [Nginx configuration](images/bookreview-nginx-sites-available-config.png), [Nginx validation and API response](images/bookreview-nginx-frontend-api-verification.png).
- **End-to-end:** [Book Review application through the public ALB](images/bookreview-public-alb-books-displayed.png).
