# Common Deployment Issues and Troubleshooting

## Purpose

This guide provides diagnostic procedures for potential failures when deploying the Book Review application on AWS using the [Manual Deployment SOP](../deployment/MANUAL-DEPLOYMENT.md). These are possible failure scenarios, not a record of incidents experienced during the original deployment. For actual incidents, root causes and resolutions, see the [Deployment Troubleshooting Log](./troubleshooting.md).

Replace placeholders such as `<RDS_ENDPOINT>` with actual values before running commands. Run commands on the instance indicated, using the Bastion for SSH access to the Web and App instances. Do not expose passwords, private keys, JWT secrets, authentication tokens or unredacted logs. The deployment uses HTTP for this lab; do not use real credentials or sensitive user data over public HTTP.

## 1. Diagnostic approach

Isolate the failing component before changing configuration. Start with the service closest to the failure, verify its local operation, then test the next network hop. Record the error, HTTP status, relevant logs, change made and retest result. Change one thing at a time.

Expected request paths:

```text
Browser -> Public ALB:80 -> Nginx:80 -> Next.js:3000
Browser -> Public ALB:80 -> Nginx:80 -> Internal ALB:3001
        -> Express:3001 -> RDS MySQL:3306
```

### Quick reference

| Symptom | First check | Section |
| --- | --- | --- |
| SSH timeout or permission denied | Bastion, security groups and key | 2 |
| `apt update` or `git clone` fails | DNS, routes and NAT | 3 |
| RDS timeout or access denied | Endpoint, port, security group, credentials | 4 |
| `npm ci` or production build fails | Working directory, Node version and lockfile | 5 |
| Backend fails to start | Environment configuration and logs | 6 |
| PM2 process offline or restarting | Process logs and listening ports | 7 |
| ALB target unhealthy | Health check reason and service response | 8 |
| Nginx 502/504 or default page | Upstream reachability and site configuration | 9 |
| Homepage loads but books are missing | Browser network requests and API paths | 10 |
| Registration/login fails | API response, origin and backend logs | 11 |
| Public ALB cannot be reached | Listener, scheme, subnets and target health | 12 |
| Resources cannot be deleted or costs continue | Dependencies and remaining resources | 13 |

## 2. SSH access fails

**Symptoms:** `Connection timed out`, `Permission denied (publickey)` or an unreachable private instance.

**Diagnosis:** From the administrator's machine, test Bastion access:

```bash
chmod 400 bookreview-key.pem
ssh -v -o ConnectTimeout=10 -i bookreview-key.pem ubuntu@<BASTION_PUBLIC_IP>
```

From the Bastion, following the key-handling procedure in Section 5.3 of the SOP, test the intended private instance:

```bash
ssh -v -o ConnectTimeout=10 -i bookreview-key.pem ubuntu@<APP_PRIVATE_IP>
```

For the Web instance, substitute its private IP address.

**Resolution:**

- Confirm the instances are running and have passed EC2 status checks.
- Confirm the Bastion has a public IP, is in a public subnet and has a route to the Internet Gateway.
- Confirm `bookreview-bastion-sg` permits TCP 22 from the current administrator public IP (`/32`).
- Confirm `bookreview-app-sg` and `bookreview-web-sg` permit TCP 22 from `bookreview-bastion-sg`.
- For authentication failures, verify the key pair, Ubuntu username and private-key permissions. Do not open SSH to the internet to bypass an error.

**Verify:** Run `hostname` and `hostname -I` after connecting to confirm the correct instance.

## 3. Package downloads or Git cloning fail

**Symptoms:** `Temporary failure resolving`, connection timeout, or inability to reach package repositories/GitHub.

**Diagnosis:** Run on the affected App or Web instance:

```bash
getent hosts github.com
ip route
curl -I --connect-timeout 10 https://github.com
```

**Resolution:**

- For the private App subnets, verify `bookreview-private-app-rt` has `0.0.0.0/0` targeting the available `bookreview-nat` gateway.
- Confirm the public NAT gateway has an Elastic IP and resides in `bookreview-web-a`, whose route table points to `bookreview-igw`.
- For the Web instance, verify its public IP and `bookreview-public-rt` route to the Internet Gateway.
- Check subnet associations, VPC DNS resolution, outbound security-group rules and any custom network ACLs (including return traffic).
- If the network works but installation fails, inspect the package-manager error and confirm the repository URL and package name.

**Verify:** Rerun `sudo apt update` or the failed download. Keep the App and DB tiers private.

## 4. RDS MySQL connection fails

**Symptoms:** `ERROR 2003` (connection failure), `ERROR 1045` (access denied) or `ERROR 1049` (unknown database).

**Diagnosis:** Run on the App instance:

```bash
getent hosts <RDS_ENDPOINT>
mysql --connect-timeout=10 -h <RDS_ENDPOINT> -P 3306 -u admin -p
```

If connected, run:

```sql
SHOW DATABASES;
USE book_review_db;
SELECT 1;
```

**Resolution:**

- For timeouts, confirm RDS is `Available`, the primary endpoint and port are correct, and `bookreview-db-sg` allows TCP 3306 from `bookreview-app-sg`. Check outbound rules and custom ACLs as needed.
- For access denied, verify the username and password; do not place the password on the command line or in documentation.
- If the database is missing, create `book_review_db` only when it is the intended new deployment and the connected account is authorized. Use `CREATE DATABASE book_review_db;`.
- Use the primary RDS endpoint for this application's reads and writes, not the read replica. Do not enable public access to resolve a private connection failure.

**Verify:** The MySQL client connects and `SELECT 1;` succeeds in the intended database.

## 5. Node.js dependencies or frontend build fail

**Symptoms:** `npm: command not found`, `npm ci` lockfile errors, unsupported Node.js version, missing modules, or build termination.

**Diagnosis:** Run in the affected backend or frontend directory:

```bash
pwd
node --version
npm --version
ls -l package.json package-lock.json
free -h
df -h
```

**Resolution:**

- Install the Node.js version used by the SOP (22.x), subject to the checked-out application's requirements.
- Confirm `package.json` and `package-lock.json` are from the same revision. If `npm ci` fails due to a mismatch, correct the lockfile in a development environment and commit the reviewed change; do not silently regenerate it on the deployment server.
- For missing packages, rerun `npm ci` after resolving the underlying error.
- If the Next.js build is killed, check memory and disk availability. Inspect `sudo journalctl -k -n 100 --no-pager` for out-of-memory messages. Increase capacity if necessary and account for additional AWS costs.

**Verify:** `npm ci` completes; on the Web instance, `npm run build` succeeds after the production API configuration is set.

## 6. Express backend fails to start

**Symptoms:** Database authentication errors, missing configuration, `EADDRINUSE`, or the backend does not listen on port 3001.

**Diagnosis:** On the App instance, from `~/book-review-app/backend`:

```bash
ls -l .env
sudo ss -ltnp | grep ':3001'
pm2 status
pm2 logs bookreview-backend --lines 50 --nostream
```

Use PM2 commands only if PM2 is installed and the process is registered. Otherwise, run `node src/server.js` in the foreground when no other backend process is using the port.

**Resolution:**

- Verify the `.env` settings locally without printing secrets in shared logs: `PORT=3001`, primary `DB_HOST`, `DB_PORT=3306`, `DB_NAME=book_review_db`, valid credentials and `JWT_SECRET`.
- Confirm the database connection independently using Section 4 of this guide.
- If the port is occupied, identify the owning process and stop the duplicate application gracefully. Do not kill an unidentified service.
- Confirm Express listens on a network-accessible interface, not only `127.0.0.1`, so the internal ALB can reach it.
- Restart the backend after correcting configuration. Avoid running both foreground and PM2 instances on port 3001.

**Verify:**

```bash
curl -i http://localhost:3001/
curl -i http://localhost:3001/api/books
```

Expect a successful root response and HTTP 200 with JSON book data from the API.

## 7. PM2 process fails or disappears after reboot

**Symptoms:** `errored`, repeated restarts, missing process, or application unavailable after an instance restart.

**Diagnosis:** On the affected instance, as the same OS user that started PM2:

```bash
pm2 status
pm2 logs --lines 50 --nostream
pm2 describe <PROCESS_NAME>
```

Use `bookreview-backend` on the App instance or `bookreview-frontend` on the Web instance.

**Resolution:** Check the working directory, command, environment, application logs and port conflicts. Resolve the application error before restarting. To persist the working process list across reboots, run `pm2 startup`, execute the generated command, then run `pm2 save`. Do not mix root-owned and Ubuntu-owned PM2 process lists.

**Verify:** `pm2 status` reports `online`, and a local HTTP request succeeds. Test reboot recovery separately if required, only after saving evidence and when a service interruption is acceptable.

## 8. Internal or public ALB target is unhealthy

**Symptoms:** Target status `Unhealthy` or `Unused`, `Target.Timeout` or `Target.ResponseCodeMismatch`.

**Diagnosis:** In EC2 > Target Groups, select the relevant target group and inspect target health and the reason code.

| Target group | Service | Port | Health check |
| --- | --- | --- | --- |
| `bookreview-app-tg` | Express | 3001 | `/` |
| `bookreview-web-tg` | Nginx | 80 | `/` |

Run on the target instance, using its own private IP to check whether the service accepts connections on the target interface:

```bash
# App instance
curl -i --max-time 10 http://<APP_PRIVATE_IP>:3001/

# Web instance
curl -i --max-time 10 http://<WEB_PRIVATE_IP>/
```

**Resolution:**

- Confirm the correct instance is registered, its AZ is enabled on the ALB, and the listener forwards to the intended target group.
- Check the health-check port, path and success-code matcher (normally 200). Correct the service or health-check configuration rather than accepting arbitrary error codes.
- Verify `bookreview-app-sg` permits TCP 3001 from `bookreview-alb-internal-sg` and `bookreview-web-sg` permits TCP 80 from `bookreview-alb-public-sg`. Verify ALB outbound rules and custom ACLs where applicable.
- If the local target test fails, troubleshoot Express, Next.js or Nginx before changing the ALB.

**Verify:** The registered target reports `Healthy` after the required successful checks. `Active` ALB status alone does not prove that the application is healthy.

## 9. Nginx configuration errors or upstream failures

**Symptoms:** Nginx welcome page instead of Book Review, `502 Bad Gateway`, `504 Gateway Timeout` or configuration validation failure.

**Diagnosis:** Run on the Web instance:

```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
sudo tail -n 50 /var/log/nginx/error.log
ls -l /etc/nginx/sites-enabled/
curl -i --max-time 10 http://127.0.0.1:3000/
curl -i --max-time 10 http://<INTERNAL_ALB_DNS>:3001/api/books
```

**Resolution:**

- Confirm the Book Review site is enabled and the default site does not intercept requests.
- Confirm Next.js is running on port 3000 and Nginx forwards `/` to `http://127.0.0.1:3000`.
- Confirm `/api/` is forwarded to `http://<INTERNAL_ALB_DNS>:3001` without a trailing URI slash, preserving `/api/` in the forwarded path.
- If the internal ALB test fails, check its DNS, listener, target health and `bookreview-alb-internal-sg` (TCP 3001 from `bookreview-web-sg`). This test belongs on the Web instance, not the laptop or Bastion.
- If Nginx reports a syntax error, correct the indicated file/line before reloading.

**Verify:** After any configuration correction:

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -I http://localhost/
curl -i http://localhost/api/books
```

## 10. Homepage loads but book data is missing

**Symptoms:** Empty book list, browser API errors, HTTP 404, or requests sent to the wrong host.

**Diagnosis:** Open browser Developer Tools > Network, reload the page, and inspect the failed API request URL, status and response. On the Web instance, compare:

```bash
curl -i http://localhost/api/books
cd ~/book-review-app/frontend
cat .env.production
grep -n 'axios.get' src/app/page.js
```

**Resolution:**

- Confirm `NEXT_PUBLIC_API_URL=/api` and the homepage appends `/books`, not `/api/books` to that value, as specified in SOP Section 7.5. Inspect other failing request paths individually; do not remove valid API prefixes indiscriminately.
- If requests go to localhost or the internal ALB, correct the frontend public API configuration. Check for conflicting values in the shell or other Next.js environment files.
- After changing the frontend source or public build-time variables, rebuild and restart the existing frontend process. Plan for a brief interruption if applicable:

```bash
npm run build && pm2 restart bookreview-frontend
```

- If the request is correctly formed but fails through Nginx, follow Section 9. If HTTP 200 returns an empty array, check the backend logs and the intended RDS database for expected data; do not reset or reseed an existing database blindly.

**Verify:** Reload the browser. The request goes to `/api/books`, returns HTTP 200 with the expected JSON data, and books appear on the homepage.

## 11. Registration, login or review requests fail

**Symptoms:** HTTP 400, 401, 403, 409 or 500, or a browser CORS error.

**Diagnosis:** Inspect the failed request URL, method, response status and sanitized response in browser Developer Tools. On the App instance, inspect `pm2 logs bookreview-backend --lines 50 --nostream`.

**Resolution:**

- For 400/409, check the request fields and whether a user or other conflicting record already exists; interpret the actual application response.
- For 401/403, check credentials, authentication token presence/validity and application authorization. Never share tokens in screenshots.
- For CORS errors, confirm the request uses the intended same-origin `/api` route. If a cross-origin request is intentional, verify the backend `ALLOWED_ORIGINS` contains the exact authorized frontend origin (scheme, host and port when applicable). Do not enable unrestricted CORS to conceal a routing issue.
- For 500 errors, check backend logs and database connectivity before changing frontend settings.
- If JWT configuration changed, sign in again to obtain a valid token.

**Verify:** Repeat the affected action with a test account and confirm the appropriate response and UI result. This lab uses HTTP; never enter real passwords or personal data.

## 12. Public ALB does not load the application

**Symptoms:** Browser timeout, HTTPS error, public ALB HTTP 503 or unexpected response.

**Diagnosis:** From the administrator's machine, use the actual public ALB DNS name:

```bash
curl -i --max-time 15 http://<PUBLIC_ALB_DNS>/
curl -i --max-time 15 http://<PUBLIC_ALB_DNS>/api/books
```

**Resolution:**

- Confirm the public ALB is internet-facing, `Active`, in `bookreview-web-a` and `bookreview-web-b`, with the intended public routes and security group.
- Confirm its HTTP listener on port 80 forwards to `bookreview-web-tg`. Use `http://` for this deployment, which does not configure TLS.
- Confirm `bookreview-alb-public-sg` permits inbound TCP 80 from the intended internet clients and the Web target is healthy.
- For HTTP 503, inspect whether targets are registered and usable; for 502/504, determine whether the error originates at the ALB or Nginx and check the corresponding upstream. A status code alone does not establish the root cause.
- If the homepage works but the API does not, follow Sections 9 and 10 rather than rebuilding the ALB.

**Verify:** The public homepage loads and `/api/books` returns HTTP 200 with expected JSON.

## 13. Teardown failures or unexpected charges

**Symptoms:** `DependencyViolation`, resources remain after cleanup, or ongoing AWS charges.

**Resolution:** Follow SOP Section 11. Verify deletion protection settings, remove the read replica before the primary RDS instance, delete ALBs before their target groups, terminate EC2 instances, and wait for dependent network interfaces to disappear. Remove security-group rules referencing groups being deleted before retrying deletion. After deleting the NAT gateway, explicitly release its disassociated Elastic IP if it is dedicated to this lab and no longer needed. Check route tables, subnet groups, subnets, the Internet Gateway and VPC in dependency order.

Before deleting data or snapshots, confirm that retention is not required. Do not delete unrelated account resources.

**Verify:** Check the relevant regional AWS consoles for remaining project resources, including unused Elastic IPs, EBS volumes and retained RDS snapshots. Review Billing/Cost Explorer for ongoing usage; billing updates can lag and previous charges remain payable after deletion.

## 14. References

- [AWS — Troubleshoot NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html)
- [AWS — RDS connection troubleshooting](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/connecting-troubleshooting.html)
- [AWS — ALB troubleshooting](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [AWS — ALB target health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Next.js — Environment variables](https://nextjs.org/docs/app/guides/environment-variables)
- [AWS — Work with NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-working-with.html)