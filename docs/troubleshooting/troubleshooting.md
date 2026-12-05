# Manual Deployment Troubleshooting Guide

*A record of deployment issues encountered during the manual AWS deployment of the Book Review application, including investigation, root causes, resolutions, and supporting evidence.*

---

# T-01: RDS DB Subnet Group Creation Failed - Both Subnets in the Same Availability Zone

<span style="display: inline-block; padding: 3px 9px; border-radius: 4px; background: #fce8e6; color: #b42318; font-size: 11px; font-weight: 600;">● DEPLOYMENT FAILED</span>

**Date:** 2 December 2026

**Affected resources:**
- VPC: `bookreview-vpc`
- DB subnet group: `bookreview-db-subnets`
- Database subnets: `bookreview-db-a`, `bookreview-db-b`

---

## 1. Problem Description

During RDS configuration, I attempted to create a DB subnet group named `bookreview-db-subnets`.

AWS rejected the configuration because both selected database subnets were located in the same Availability Zone (`us-east-1a`).

*AWS reported the invalid subnet group configuration:*

![RDS DB subnet group creation error](../images/error-subgroup.png)

**Screenshot** 📷 *RDS DB subnet group creation error (`error-subgroup.png`):*

>Although the subnets had different names and CIDR ranges, they were assigned to the same Availability Zone. The DB subnet group therefore lacked the required Availability Zone coverage.

---

## 2. Investigation

I opened the **AWS Management Console → VPC → Subnets** and inspected the two database subnets:

- `bookreview-db-a`
- `bookreview-db-b`

I checked the **Availability Zone** column for each subnet.

The investigation revealed that both subnets were assigned to `us-east-1a`.

**Original subnet configuration:**

| Database subnet | CIDR range | Availability Zone |
|---|---|---|
| `bookreview-db-a` | `10.0.21.0/24` | `us-east-1a` |
| `bookreview-db-b` | `10.0.22.0/24` | `us-east-1a` |

> This confirmed that the problem was the Availability Zone assignment, not the subnet names or CIDR ranges.

---

## 3. Root Cause

Both database subnets had initially been created in `us-east-1a`.

The DB subnet group therefore did not provide the required coverage across multiple Availability Zones.

---

## 4. Resolution


### Step 1: Confirmed the incorrect Availability Zone assignment

I returned to **VPC → Subnets** and selected `bookreview-db-b`.

I verified that its Availability Zone was `us-east-1a`, the same as `bookreview-db-a`.

### Step 2: Recreated the subnet in a different Availability Zone

>***Important:*** AWS does not allow you to change the Availability Zone of an existing subnet after it has been created.

Because `bookreview-db-b` was in the wrong Availability Zone, I could not simply edit its Availability Zone assignment.

I therefore:

1. I deleted the incorrectly placed `bookreview-db-b` subnet.
2. I created a replacement subnet in the same VPC.
3. I retained the original CIDR range of `10.0.22.0/24`.
4. I selected `us-east-1b` as the Availability Zone.

The replacement subnet was configured as follows:

| Setting | Value |
|---|---|
| Subnet name | `bookreview-db-b` |
| VPC | `bookreview-vpc` |
| IPv4 CIDR | `10.0.22.0/24` |
| Availability Zone | `us-east-1b` |

### Step 3: Created the DB subnet group again

I returned to the **Amazon RDS Console → Subnet groups** and created `bookreview-db-subnets`.

I selected:

- VPC: `bookreview-vpc`
- `bookreview-db-a` in `us-east-1a`
- `bookreview-db-b` in `us-east-1b`

This provided subnet coverage across two different Availability Zones.


![Created RDS DB subnet group](../images/bookreview-db-subnet-group.png)

**Screenshot** 📷 *Created DB subnet group with subnets in separate Availability Zones (`bookreview-db-subnet-group.png`):*

---

## 5. Before and After

**Before: Both database subnets in the same Availability Zone**

| Subnet | Availability Zone |
|---|---|
| `bookreview-db-a` | `us-east-1a` |
| `bookreview-db-b` | `us-east-1a` |

**After: Database subnets across two Availability Zones**

| Subnet | CIDR range | Availability Zone |
|---|---|---|
| `bookreview-db-a` | `10.0.21.0/24` | `us-east-1a` |
| `bookreview-db-b` | `10.0.22.0/24` | `us-east-1b` |

---

## 6. Final Outcome

<span style="display: inline-block; padding: 3px 9px; border-radius: 4px; background: #e6f4ea; color: #137333; font-size: 11px; font-weight: 600;">● RESOLVED</span>


The incorrectly placed subnet was replaced with a new subnet in `us-east-1b`.

The two database subnets now provide coverage across two different Availability Zones, allowing the DB subnet group to meet the required subnet placement configuration.

---

## 7. Lessons Learned

- I learned that subnets with different names and CIDR ranges can still belong to the same Availability Zone.
- I learned that an existing subnet's Availability Zone cannot be changed after creation.
- I learned that a subnet created in the wrong Availability Zone must be replaced with a new subnet in the correct Availability Zone.
- I learned to verify subnet Availability Zone assignments before creating an RDS DB subnet group.

---

## T-02: Internal ALB Target Unhealthy - Backend Startup Failure

<span style="display: inline-block; padding: 3px 9px; border-radius: 4px; background: #fce8e6; color: #b42318; font-size: 11px; font-weight: 600;">● DEPLOYMENT FAILED</span>

**Date:** 2026-12-03

**Section:** 6.1 : Internal ALB (App tier)

**Affected resources:**

- EC2 instance: `bookreview-app`
- Target group: `bookreview-app-tg`
- Backend process: `bookreview-backend`
- Database: `book_review_db`

### Preliminary Checks

Before investigating the backend process, I reviewed the internal ALB target group. I confirmed that `bookreview-app` was registered on HTTP port `3001` and that its health status was **Unhealthy**, with the detail `Health checks failed`.

### 1. Problem Description

**Symptom:**

The internal ALB target group showed the registered EC2 instance as **Unhealthy**, with the health status detail:

`Health checks failed`

The registered target was `bookreview-app`, listening on HTTP port `3001`, in `us-east-1a`.

![Internal ALB target marked unhealthy](../images/bookreview-app-tg-error.png)

**Screenshot** 📷 *Internal ALB target marked unhealthy (`bookreview-app-tg-error.png`):*

---

### 2. Investigation

#### Step 1: Checked the backend process using PM2 to verify whether the application was online

I connected to the private App EC2 instance through SSH and checked the application process:

```bash
pm2 status
```

The `bookreview-backend` process showed `online`, but its restart count was 927.

This indicated that the application had been restarting repeatedly, even though PM2 currently reported it as online.


#### Step 2: Inspected the application logs

I ran:

```bash
pm2 logs bookreview-backend --lines 30
```

The error logs revealed:

```text
code: 'ER_TOO_MANY_KEYS'
errno: 1069
sqlMessage: 'Too many keys specified; max 64 keys allowed'
```

The failing SQL statement was:

```sql
ALTER TABLE `Users`
CHANGE `email` `email` VARCHAR(255) NOT NULL UNIQUE;
```

The database connection itself was successful. The failure occurred during Sequelize database synchronization.

#### Step 3: Inspected the existing MySQL indexes

I connected to the RDS MySQL database from the App EC2 instance:

```bash
mysql -h <RDS_ENDPOINT> -P 3306 -u admin -p
```

I selected the application database:

```sql
USE book_review_db;
```

I inspected the indexes on the Users table:

```sql
SHOW INDEX FROM Users;
```

**Finding:**

The Users table already contained 64 indexes: one primary-key index and 63 unique indexes on the `email` column.

The repeated email indexes had names such as `email`, `email_2`, `email_3` and continued up to `email_63`.

MySQL had reached its maximum of 64 indexes for the table.

#### Step 4: Created a manual RDS snapshot

Before modifying the application configuration, I created a manual snapshot of the RDS database as a recovery point.

I waited until the snapshot status changed to:

`Available`

This provided a database recovery point before proceeding with the troubleshooting changes.

![Manual RDS snapshot details](../images/bookreview-db-snapshot.png)

**Screenshot** 📷 *Manual RDS snapshot details (`bookreview-db-snapshot.png`):*

### 3. Root Cause

#### Step 5: Inspected the backend startup configuration

I navigated to the backend source directory:

```bash
cd ~/book-review-app/backend/src
```

I inspected the relevant section of `server.js`:

```bash
sed -n "30,48p" server.js
```

The following Sequelize synchronization commands were present:

```javascript
await User.sync({ alter: true });
await Book.sync({ alter: true });
await Review.sync({ alter: true });
```

I inspected the User model:

```bash
sed -n "1,120p" models/User.js
```

The email field was configured as:

```javascript
email: {
  type: DataTypes.STRING,
  allowNull: false,
  unique: true
}
```

**Finding:**

The `unique: true` setting defines email as a unique field.

However, `alter: true` instructed Sequelize to compare the model definitions with the existing database tables and attempt schema alterations during application startup.

Repeated automatic alterations had resulted in duplicate unique indexes on the email column.

When Sequelize attempted another alteration, MySQL rejected the operation because the table had reached its index limit.

![Backend Sequelize synchronization configuration](../images/bookreview-serverjs-alt.png)

**Screenshot** 📷 *Backend Sequelize synchronization configuration (`bookreview-serverjs-alt.png`):*

---

### 4. Resolution

#### Step 6: Backed up server.js

Before making changes, I created a backup:

```bash
cp server.js server.js.bak-20261203
```

I verified the backup:

```bash
ls -l server.js*
```

The original file and backup were both present.

#### Step 7: Modified Sequelize synchronization

I opened the original file:

```bash
nano server.js
```

I replaced the three synchronization commands:

Original:

```javascript
await User.sync({ alter: true });
await Book.sync({ alter: true });
await Review.sync({ alter: true });
```

Updated:

```javascript
await User.sync();
await Book.sync();
await Review.sync();
```

This removed automatic table alteration during application startup.

The `unique: true` setting in `User.js` was retained.

![Updated Sequelize synchronization configuration](../images/bookreview-serverjs-alt-correction.png)

**Screenshot** 📷 *Updated Sequelize synchronization configuration (`bookreview-serverjs-alt-correction.png`):*

#### Step 8: Validated JavaScript syntax

I ran:

```bash
node --check server.js
```

**Result:** No output was returned, indicating that the file passed the JavaScript syntax check.

#### Step 9: Restarted the backend using PM2

I checked the running process:

```bash
pm2 status
```

I stopped the existing backend process:

```bash
pm2 stop bookreview-backend
```

I started the existing PM2 process again:

```bash
pm2 start bookreview-backend
```

I checked the process status:

```bash
pm2 status
```

**Result:** The backend process showed `online`. The restart count remained at 1144 during subsequent verification.

#### Step 10: Verified application startup through logs

I inspected the latest application logs:

```bash
pm2 logs bookreview-backend --lines 30
```

The output showed:

```text
Database 'book_review_db' connected successfully with SSL!

Database schema updated successfully!

Server running on port 3001
```

The earlier `ER_TOO_MANY_KEYS` error was still visible in the retained error log, but the new startup output confirmed successful initialization.

![Backend startup completed successfully](../images/bookreview-backend-startup.png)

**Screenshot** 📷 *Backend startup completed successfully (`bookreview-backend-startup.png`):*

#### Step 11: Tested the backend locally

From the private App EC2 instance, I tested the Express application directly:

```bash
curl -i http://localhost:3001/
```

**Result:** Express returned:

```text
HTTP/1.1 200 OK
```

This confirmed that the backend was responding successfully on port 3001.

### 5. Verification

#### Step 12: Verified the internal ALB target group

I returned to AWS Console:

EC2 → Target Groups → `bookreview-app-tg` → Targets.

I checked the registered EC2 instance:

`bookreview-app`

**Result:**

The target health status changed from:

`Unhealthy` → `Healthy`

The internal ALB could now successfully reach the Express backend.

![Internal ALB target group showing a healthy target](../images/bookreview-app-tg.png)

**Screenshot** 📷 *Internal ALB target group showing a healthy target (`bookreview-app-tg.png`):*

---

### 6. Final Outcome

<span style="display: inline-block; padding: 3px 9px; border-radius: 4px; background: #e6f4ea; color: #137333; font-size: 11px; font-weight: 600;">● RESOLVED</span>

The internal ALB target group became healthy after correcting the Sequelize synchronization configuration.

The backend successfully connected to RDS, completed initialization and responded to local HTTP requests with status `200 OK`.

No security group modifications were required during this resolution.

**Important note:** The public ALB had not yet been configured at the time of this verification. End-to-end traffic through the public ALB remained pending.

### 7. Lessons Learned

- I learned that an EC2 instance can be running while the application inside it is repeatedly crashing.
- I learned that PM2 showing `online` does not automatically mean the application is healthy.
- I used the PM2 restart count to help identify repeated application failures.
- I used application logs to find failures that were not visible in the PM2 status output.
- I learned that Sequelize's `alter: true` should not be used indiscriminately on an existing database during every application startup.
- I created a database snapshot as a recovery point before database-related troubleshooting.
- I learned that a successful local HTTP response does not automatically guarantee ALB health; the target group must also pass its own health checks.
- I traced the issue from the application process through logs and database investigation to load balancer verification.

---

## T-03: Frontend Installation Failed Due to Insufficient Memory

<span style="display: inline-block; padding: 3px 9px; border-radius: 4px; background: #fce8e6; color: #b42318; font-size: 11px; font-weight: 600;">● DEPLOYMENT FAILED</span>

### Troubleshooting: Frontend Dependency Installation Failure

**Date:** 2026-12-03

**Affected Component:** Web Tier – Frontend EC2 Instance

**Instance Type:** `t3.micro`

**Operating System:** Ubuntu

### 1. Problem Description

During the Web Tier deployment, I ran the frontend dependency installation, but it failed:

```bash
npm ci
```

The terminal returned:

```text
Killed
```

![Frontend dependency installation and build errors](../images/bookreview-frontend-install-build-error.png)

**Screenshot** 📷 *Frontend dependency installation and build errors (`bookreview-frontend-install-build-error.png`):*

I then attempted to run the production build:

```bash
npm run build
```

However, it failed with:

```text
sh: 1: next: not found
```

The `next` command was unavailable because the dependency installation had not completed successfully.

---

### 2. Investigation and Diagnosis

I investigated three possible causes: insufficient memory, Linux process termination, and insufficient disk space.

#### 2.1 Checked Available Memory

I ran:

```bash
free -h
```

The output showed approximately 908 MiB of available system RAM and no configured swap space.

This indicated that the instance had limited memory available for the frontend dependency installation.

![Available memory before swap was configured](../images/bookreview-frontend-memory-check.png)

**Screenshot** 📷 *Available memory before swap was configured (`bookreview-frontend-memory-check.png`):*

#### 2.2 Checked Linux Kernel Logs

To establish why the installation process had been terminated, I checked the kernel logs:

```bash
sudo dmesg -T | grep -i -E 'out of memory|oom|killed process' | tail -20
```

The logs contained messages confirming that the Linux Out-of-Memory (OOM) killer had terminated the `npm ci` process.

This established that the installation was being stopped because the instance was running out of memory.

![Kernel logs showing the OOM termination](../images/bookreview-frontend-oom-killer.png)

**Screenshot** 📷 *Kernel logs showing the OOM termination (`bookreview-frontend-oom-killer.png`):*

#### 2.3 Checked Available Disk Space

I also checked disk capacity:

```bash
df -h
```

The root filesystem showed approximately 3.9 GB of available space.

Disk capacity was therefore not the cause of the failure.

![Available disk space on the frontend instance](../images/bookreview-frontend-disk-space-check.png)

**Screenshot** 📷 *Available disk space on the frontend instance (`bookreview-frontend-disk-space-check.png`):*

---

### 3. Root Cause

The Web EC2 instance was running on a `t3.micro` instance type with approximately 908 MiB of RAM and no configured swap space.

The frontend dependency installation required more memory than the instance could provide at that time.

Linux responded by invoking the OOM killer, which terminated the npm installation process.

---

### 4. Resolution: Created and Configured Swap Memory

Rather than immediately increasing the EC2 instance size, I created a 1 GB swap file to provide additional virtual memory.

#### 4.1 Created the Swap File

I ran:

```bash
sudo fallocate -l 1G /swapfile
```

This allocated a 1 GB file on the root filesystem to be used as swap space.

#### 4.2 Restricted File Permissions

I secured the swap file:

```bash
sudo chmod 600 /swapfile
```

This ensured that only the root user could read and write to the file.

#### 4.3 Formatted the File as Swap Space

I initialized the file for use as swap:

```bash
sudo mkswap /swapfile
```

#### 4.4 Activated Swap

I enabled the swap file:

```bash
sudo swapon /swapfile
```

#### 4.5 Configured Swap to Persist After Reboot

I checked whether a swap entry already existed:

```bash
grep -n '/swapfile' /etc/fstab
```

After confirming that no entry existed, I added one:

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

This configured Linux to activate the swap file automatically after a reboot.

![Swap file creation, activation, and verification](../images/bookreview-frontend-swap-creation.png)

**Screenshot** 📷 *Swap file creation, activation, and verification (`bookreview-frontend-swap-creation.png`):*

### 5. Verification

I verified that the swap file was active:

```bash
sudo swapon --show
```

The output showed:

```text
NAME      TYPE  SIZE  USED  PRIO
/swapfile file  1024M 0B    -1
```

I also checked memory again:

```bash
free -h
```

The output showed approximately 1.0 GiB of swap space available.

The `0B` usage was normal because the system had not yet needed to move memory pages into swap.

**Verification Result:** The 1 GB swap file was successfully created, activated, and configured for persistence after reboot.

---

### 6. Final Status

At this point in the investigation, the retest was still pending. The later production build completed successfully after swap was configured; see Section 8. The existing record does not confirm a separate successful `npm ci` retest.

I addressed the immediate memory limitation by adding 1 GB of swap space.

At that stage, I planned to retry `npm ci` and confirm whether the frontend dependencies installed, then configure the production API endpoint and build the application.

### 7. Lessons Learned

- I learned that small EC2 instances have limited memory and may struggle with memory-intensive operations.
- I learned that the `Killed` message alone does not identify the cause; kernel logs help establish whether the OOM killer terminated a process.
- I checked both RAM and disk capacity to distinguish memory exhaustion from storage problems.
- I learned that swap provides additional virtual memory when physical RAM is under pressure, although it is slower than RAM.
- I verified that the system-level change was active and configured to persist after reboot.
- I noted that a successful swap configuration does not by itself establish that the original installation operation succeeded; the available record does not document a separate `npm ci` retest.

### 8. Final Status and Retest

<span style="display: inline-block; padding: 3px 9px; border-radius: 4px; background: #e6f4ea; color: #137333; font-size: 11px; font-weight: 600;">● RESOLVED</span>

After creating and activating the 1 GB swap file, I proceeded with the frontend production build.

The build command was:

```bash
npm run build
```

The production build completed successfully.

The output confirmed:

- Next.js compilation completed successfully.
- Linting and TypeScript checks passed.
- All seven static pages were generated.
- Build traces were collected.
- Production optimization completed.

**Result:** The frontend production build succeeded after the swap configuration was applied.

This confirmed that the additional virtual memory allowed the frontend build to complete on the existing `t3.micro` instance.

**Note:** The original `npm ci` failure was addressed by the swap configuration. The successful production build confirms that the frontend dependencies were available and the application could be built.

---

## T-04: Books Not Displaying Through the Public ALB

<span style="display: inline-block; padding: 3px 9px; border-radius: 4px; background: #fce8e6; color: #b42318; font-size: 11px; font-weight: 600;">● DEPLOYMENT FAILED</span>

### 🔧 Troubleshooting: Book Review Application

**Date:** 2026-12-03

**Affected components:** Frontend, Nginx reverse proxy, Public Application Load Balancer

### 1. Problem observed

I could access the Book Review homepage through the public Application Load Balancer, but the books were not appearing on the page.

I first investigated whether the problem was in the backend API or the frontend application.

![Original homepage showing the books display error](../images/bookreview-public-alb-browser-error.png)

**Screenshot** 📷 *Original homepage showing the books display error (`bookreview-public-alb-browser-error.png`):*

---

### 2. Tested the API through Nginx

I connected to the Web EC2 instance and ran:

```bash
curl -i http://localhost/api/books
```

**Observation:**

The request returned `HTTP/1.1 200 OK` and a JSON response containing the expected books.

This confirmed that the API was reachable through Nginx on the Web EC2 instance.

### 3. Tested the API through the Public ALB

I ran:

```bash
curl -i http://bookreview-public-alb-254848080.us-east-1.elb.amazonaws.com/api/books
```

**Observation:**

The request also returned `HTTP/1.1 200 OK` with the expected book data.

This confirmed that the request successfully passed through the public ALB, Nginx, internal ALB and Express backend.

The investigation therefore focused on how the frontend constructed its API request URL.

### 4. Inspected the frontend environment variable

I navigated to the frontend directory:

```bash
cd ~/book-review-app/frontend
```

I inspected the production environment file:

```bash
cat .env.production
```

The configuration was:

```env
NEXT_PUBLIC_API_URL=/api
```

**Observation:**

The frontend was configured to use the relative `/api` path. This was intentional because Nginx forwards API requests to the internal ALB.

### 5. Inspected the homepage API request

I opened the homepage source file:

```bash
nano src/app/page.js
```

The original request was:

```javascript
axios.get(`${process.env.NEXT_PUBLIC_API_URL}/api/books`)
```

**Problem identified:**

The environment variable already contained `/api`. Appending `/api/books` created an incorrect request path:

```text
/api/api/books
```

The expected path was:

```text
/api/books
```

### 6. Corrected the API request

I updated the request in `src/app/page.js` to:

```javascript
axios.get(`${process.env.NEXT_PUBLIC_API_URL}/books`)
```

I kept `"use client";` at the top of the file because the component uses React hooks.

I saved the file.

**Important:** The `.env.production` value remains `/api`. Only the duplicated `/api` in the homepage request was removed.

![Corrected frontend API request](../images/bookreview-axios-corrected.png)

**Screenshot** 📷 *Corrected frontend API request (`bookreview-axios-corrected.png`):*

---

### 7. Rebuilt the frontend

From the frontend directory, I ran:

```bash
npm run build
```

**Observation:**

The Next.js production build completed successfully.

This confirmed that the corrected frontend code compiled successfully.

![Successful frontend production build](../images/bookreview-frontend-production-build-success.png)

**Screenshot** 📷 *Successful frontend production build (`bookreview-frontend-production-build-success.png`):*

### 8. Restarted the frontend process

I restarted the frontend application managed by PM2:

```bash
pm2 restart bookreview-frontend
```

I checked its status:

```bash
pm2 status
```

**Observation:**

The frontend process was restarted so that the running application could serve the corrected production build.

---

### 9. Verified the application through the Public ALB

I opened the public ALB address in a browser:

```text
http://bookreview-public-alb-254848080.us-east-1.elb.amazonaws.com
```

**Final observation:**

The homepage loaded and the books were displayed successfully.

![Books displayed through the public ALB](../images/bookreview-public-alb-books-displayed.png)

**Screenshot** 📷 *Books displayed through the public ALB (`bookreview-public-alb-books-displayed.png`):*

<span style="display: inline-block; padding: 3px 9px; border-radius: 4px; background: #e6f4ea; color: #137333; font-size: 11px; font-weight: 600;">● RESOLVED</span>

The issue was resolved.

### 10. Lessons learned

- I learned that a successful backend API response does not necessarily mean the frontend is requesting the correct URL.
- I learned that relative API paths allow the browser to use the same host as the frontend.
- I learned to avoid duplicating path segments when combining environment variables with API routes.
- I tested the API at different points in the request path to isolate where the problem occurred.
- I rebuilt the Next.js application after changing frontend code used in the production build.
