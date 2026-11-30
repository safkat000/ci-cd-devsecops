# Expense Tracker — End-to-End DevSecOps CI/CD Pipeline

[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/safkat000/ci-cd-devsecops/actions)
[![Trivy Security](https://img.shields.io/badge/Security-Trivy%20Scanner-1904DA?logo=aquasecurity&logoColor=white)](https://github.com/aquasecurity/trivy-action)
[![Docker](https://img.shields.io/badge/Containers-Docker%20%26%20Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js%2022%20%2B%20Express-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite%20%2B%20Nginx-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB%207-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![AWS EC2](https://img.shields.io/badge/Deploy-AWS%20EC2-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/ec2/)

> A containerized full-stack **Expense Tracker** (React/Vite + Nginx, Node.js/Express, MongoDB) paired with a gated **DevSecOps CI/CD pipeline** using **GitHub Actions**, **Trivy**, **Docker Hub**, and **AWS EC2**.

---

## Why This Project Matters

Modern CI/CD isn't just about automating deployments — it's about **enforcing quality and security gates before anything reaches production**. This project demonstrates:

- **Shift-Left Quality Gates:** Automated ESLint checks, unit tests (`node --test`), and Vite production build validation on every pull request and push to `main`.
- **Dual-Layer Trivy Security Scanning:**
  1. **Repository Scan (`fs`)** — scans source code for vulnerabilities, misconfigurations, and exposed secrets (`vuln,misconfig,secret`).
  2. **Container Image Scan** — scans built backend and frontend Docker images for `CRITICAL` CVEs **before** pushing to Docker Hub.
- **Immutable Image Tagging:** Every production image is tagged with `${{ github.sha }}` instead of mutable `latest` tags, ensuring traceable and repeatable deployments.
- **Hardened Continuous Deployment (CD):** Deploys to AWS EC2 over SSH using strict `ED25519` host-key fingerprint verification (`ssh-keyscan` + `SHA256` match), passes Docker Hub credentials over encrypted SSH `stdin`, and validates live health via `/api/health`.

---

## Architecture & CI/CD Pipeline

```mermaid
flowchart LR
    subgraph Trigger["GitHub Event (PR or Push to main)"]
        A[Code Commit]
    end

    subgraph Gate1["Stage 1: Parallel CI & Repo Security"]
        B["quality<br/>Backend & Frontend Lint,<br/>Unit Tests, Vite Build"]
        C["trivy-repository<br/>Trivy FS Scan<br/>(vuln, misconfig, secret)<br/>CRITICAL = exit 1"]
    end

    subgraph Gate2["Stage 2: Build, Image Scan & Publish (main only)"]
        D["Build Docker Images<br/>expense-backend:ci<br/>expense-frontend:ci"]
        E["Trivy Image Scans<br/>CRITICAL CVEs block push"]
        F["Push to Docker Hub<br/>tagged with git SHA"]
    end

    subgraph Gate3["Stage 3: Hardened CD to AWS EC2"]
        G["Verify EC2 ED25519<br/>SHA256 Fingerprint"]
        H["Upload docker-compose.prod.yml<br/>& Pull SHA-tagged Images"]
        I["Health Check Loop<br/>GET /api/health (x30)"]
    end

    A --> B & C
    B & C --> D --> E --> F --> G --> H --> I
```

### Runtime Architecture on EC2

```text
Browser (HTTP :80)
   └──► Nginx Container (expense-frontend, port 80)
           ├── /       ──► Static React/Vite bundle (/usr/share/nginx/html)
           └── /api/   ──► Express API Container (expense-backend, port 5000)
                              └──► MongoDB Container (mongo:7, port 27017, mongo-data volume)
```

- MongoDB is isolated on the internal `expense-net` Docker bridge network and **never exposed** to the public internet.
- Persistent storage is backed by the `mongo-data` named volume.

---

## Real-World Debugging & Security Gate Evidence

While building and testing the pipeline exercises, the CI/CD gates caught real failures — validating that misconfigured actions and `CRITICAL` vulnerabilities block downstream jobs as intended.

### 1. Resolving CI Action Version Failure (`trivy-repository`)

During initial pipeline runs, the `trivy-repository` job failed at setup because `aquasecurity/trivy-action@0.33.1` could not be resolved by the runner:

![GitHub Actions Trivy action resolution error](screenshots/Issue%201.png)

- **Root Cause:** Invalid/unavailable action tag (`aquasecurity/trivy-action@0.33.1`).
- **Fix (commit `c8f8b92`):** Upgraded all Trivy steps in [`.github/workflows/devsecops.yml`](.github/workflows/devsecops.yml) to `aquasecurity/trivy-action@v0.36.0`.

### 2. Trivy Blocking a `CRITICAL` Vulnerability (`CVE-2026-59873`)

When scanning the Node.js environment, Trivy detected a `CRITICAL` vulnerability in `tar` (`6.2.1`, fixed in `7.5.19`) — **Denial of Service via crafted gzip bomb (`CVE-2026-59873`)** — and exited with code `1`, blocking Docker Hub push and EC2 deployment:

![Trivy Critical CVE-2026-59873 blocking the pipeline](screenshots/Issue%202.png)

- **Root Cause:** Outdated Node base image carrying a vulnerable `tar` package (`6.2.1`).
- **Fix (commit `d25a72a`):** Upgraded both [`backend/Dockerfile`](backend/Dockerfile) and [`frontend/Dockerfile`](frontend/Dockerfile) to `node:22-alpine`, bringing in the patched dependency tree and passing the `CRITICAL` gate.

---

## Tech Stack & Repository Structure

| Layer | Technology |
|---|---|
| **Frontend** | React 19, Vite 6, Lucide Icons, Nginx (`nginx:alpine` multi-stage build) |
| **Backend** | Node.js 22, Express 4, Mongoose 8, Morgan, CORS |
| **Database** | MongoDB 7 (`mongo:7`) |
| **Testing & Linting** | Node.js built-in test runner (`node --test`), ESLint 9 |
| **Security** | Aqua Security Trivy (`aquasecurity/trivy-action@v0.36.0`) |
| **CI/CD & Hosting** | GitHub Actions, Docker Hub, AWS EC2 (Ubuntu + Docker Compose v2) |

```text
.
├── .github/workflows/
│   └── devsecops.yml          # 4-job CI/Security/CD pipeline
├── backend/
│   ├── src/
│   │   ├── models/Expense.js  # Mongoose schema
│   │   ├── routes/expenses.js # REST API endpoints
│   │   ├── app.js             # Express app (exported for isolated unit tests)
│   │   └── server.js          # MongoDB connection & HTTP server entrypoint
│   ├── tests/api.test.js      # Ephemeral-port API unit tests
│   ├── Dockerfile             # node:22-alpine image
│   ├── eslint.config.js
│   └── package.json
├── frontend/
│   ├── nginx/default.conf     # Reverse proxy (/api/ -> backend:5000) & SPA routing
│   ├── src/
│   │   ├── main.jsx           # React application UI
│   │   └── styles.css
│   ├── tests/project.test.js  # Frontend project tests
│   ├── Dockerfile             # Multi-stage build (node:22-alpine -> nginx:alpine)
│   ├── eslint.config.js
│   ├── index.html
│   └── package.json
├── screenshots/
│   ├── Issue 1.png            # Trivy action version resolution failure
│   └── Issue 2.png            # Trivy CRITICAL CVE-2026-59873 gate trigger
├── docker-compose.yml         # Local development stack
├── docker-compose.prod.yml    # Production stack pulling SHA-tagged images
├── .env.example
└── README.md
```

---

## Learning Objectives & Security Model

Students/engineers build a pipeline that runs **lint + tests**, performs **Trivy Critical-only repository scanning**, builds frontend/backend images, performs **Trivy Critical-only image scanning**, pushes versioned images to Docker Hub, and deploys automatically to EC2. A failed required step blocks downstream jobs. Pull requests only run quality and repository scanning; only pushes to `main` publish and deploy.

> **Important:** Trivy detects known issues using its available databases and rules; a clean scan is not proof of security. `HIGH`/`MEDIUM`/`LOW` findings are not blocking. Scanner errors **are** blocking. A secret detection's severity behavior is scanner-defined; do not commit secrets regardless of the threshold. This training example uses Docker Hub credentials and SSH; use protected GitHub environments, least privilege, and short-lived credentials where feasible.

---

## Hands-On Setup Guide

### 1 — Requirements

- GitHub repository containing this project (default branch **main**).
- Docker Desktop locally, or Docker Engine + Docker Compose plugin.
- Node.js 22 and npm for local lint/tests.
- Docker Hub account; create repositories **expense-backend** and **expense-frontend** (public or private).
- AWS Ubuntu EC2 instance with a public IP/DNS and SSH key pair.
- Security group inbound **TCP 22** from trusted GitHub runner egress IPs or your managed runner; **TCP 80** from intended users. For a classroom demo with GitHub-hosted runners, IP allowlisting is challenging because runner IPs change; prefer a self-hosted runner or an approved secure access mechanism. Never leave SSH open to the world as a long-term solution.
- EC2 outbound internet access for Docker Hub pulls.

### 2 — Test locally before GitHub

From the project root:

```bash
cd backend
npm install
npm run lint
npm test
cd ../frontend
npm install
npm run lint
npm test
npm run build
cd ..
docker compose up -d --build
docker compose ps
curl -f http://localhost/api/health
```

Open **http://localhost**. MongoDB data is persisted in the `mongo-data` named volume. Stop without deleting the database using `docker compose down`. **Never use `docker compose down -v`** unless you intend to delete the database.

> **Note:** For repeatable CI, after `npm install` succeeds, commit the generated `backend/package-lock.json` and `frontend/package-lock.json` and upgrade `npm install` to `npm ci`.

### 3 — Create Docker Hub token

1. Sign in to Docker Hub → Account settings → Personal access tokens.
2. Generate a token with repository push permissions.
3. Create Docker Hub repositories `expense-backend` and `expense-frontend` under your account.
4. Store token in GitHub Actions secret `DOCKERHUB_TOKEN`. Do **not** put the token in YAML or commit it.

Images are tagged with the Git commit SHA, e.g. `YOURUSER/expense-backend:<commit-sha>`, avoiding mutable `latest` deployments.

### 4 — Prepare EC2 (Ubuntu)

1. Launch Ubuntu EC2 (for example `t3.small` or larger, depending on workload), with an SSH key pair. Note the public DNS/IP.
2. Configure inbound TCP 80 and narrowly controlled SSH TCP 22. Use HTTPS and a domain for production; this lab demonstrates HTTP only.
3. Connect from your computer:

```bash
chmod 400 ~/Downloads/your-ec2-key.pem
ssh -i ~/Downloads/your-ec2-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

4. Install Docker and ComposeV2:

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
docker --version
docker compose version
```

5. Allow your EC2 SSH user to run Docker (note: membership in the `docker` group is effectively root-equivalent):

```bash
sudo usermod -aG docker "$USER"
exit
```

Reconnect via SSH, then verify `docker ps` works without sudo. Create the deployment folder:

```bash
mkdir -p ~/expense-tracker
```

6. **Verify the server host key independently before trusting it.** On EC2, get the ED25519 fingerprint:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub -E sha256
```

Copy only the `SHA256:...` string to the GitHub variable `EC2_HOST_FINGERPRINT`. The workflow retrieves the public host key using `ssh-keyscan` but **refuses to connect unless its fingerprint matches the trusted value**. Do not copy an unverified fingerprint from a network scan.

### 5 — Configure GitHub Actions variables and secrets

Repository → **Settings → Secrets and variables → Actions**.

| Name | GitHub type | Example / what to enter |
|---|---|---|
| `EC2_HOST` | Variable | `ec2-xx-xx-xx-xx.compute.amazonaws.com` or public IP |
| `EC2_USER` | Variable | `ubuntu` |
| `EC2_SSH_KEY` | Secret | **Complete PEM/OpenSSH private key contents**, including BEGIN/END lines |
| `EC2_HOST_FINGERPRINT` | Variable | Verified `SHA256:...` ED25519 host key fingerprint |
| `DOCKERHUB_USERNAME` | Variable | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Secret | Docker Hub personal access token |

To get the private key content locally, run `cat ~/Downloads/your-ec2-key.pem` and copy the entire output to the secret. **Never commit or share the key**. `EC2_HOST_FINGERPRINT` authenticates the **server**, whereas `EC2_SSH_KEY` authenticates the **client**.

In **Settings → Environments**, create `production` if you want environment protection rules. The deployment job uses that environment.

### 6 — Push and observe pipeline

```bash
git add .
git commit -m "Add Trivy CI/CD pipeline"
git push -u origin main
```

Open **GitHub → Actions → Expense Tracker - CI Security CD**.

1. `quality`: backend/frontend lint, unit tests, frontend production build.
2. `trivy-repository`: scans the repository for `CRITICAL` findings (`vuln,misconfig,secret`).
3. `image-build-scan-push`: builds both images, scans each for **CRITICAL** vulnerabilities, then logs into Docker Hub and pushes images **only if scans pass**.
4. `deploy`: checks the trusted EC2 fingerprint, copies `docker-compose.prod.yml`, authenticates Docker Hub, pulls the new commit-tagged images, starts containers, and checks `http://127.0.0.1/api/health` up to 30 times.

The pipeline blocks on any lint/test failure, any Critical Trivy finding, Docker build/push error, SSH failure, or failed deployment health check. A post-deployment health-check failure means the new version may already be running; this lab **does not automatically roll back**.

### 7 — Verify EC2 deployment

```bash
ssh -i ~/Downloads/your-ec2-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
cd ~/expense-tracker
docker compose -f docker-compose.prod.yml ps
curl -f http://localhost/api/health
```

In your browser, open `http://YOUR_EC2_PUBLIC_IP`.

---

## Classroom Exercises

- **Exercise A — Lint failure:** Add an undefined variable in `backend/src/server.js`, e.g. `console.log(notDefined);`, commit and push. Verify the `quality` job fails and nothing is deployed. Remove it and push again.
- **Exercise B — Test failure:** Change `assert.equal(response.status, 200)` to `assert.equal(response.status, 201)` in `backend/tests/api.test.js`. Commit and push. Verify tests fail and deployment is blocked. Restore it.
- **Exercise C — Trivy Critical finding:** In a **temporary training branch**, use a deliberately vulnerable dependency or test image with a **currently confirmed Critical CVE**. Run Trivy locally to verify the finding before pushing. Never deploy the vulnerable image. Verify the image scan exits nonzero and Docker Hub push is skipped; fix the vulnerability and repeat. *(See [Issue 2](screenshots/Issue%202.png) above for a real example caught in this project.)*
- **Exercise D — Successful CD:** Change a visible frontend heading, commit to `main`, and verify the new image SHA appears on Docker Hub and EC2 serves the update.

---

## Troubleshooting & Implementation Notes

<details>
<summary>Pipeline & Deployment Troubleshooting</summary>

- **Trivy fails with database download/network errors:** This is a scanner failure, not a vulnerability result. Retry; do not bypass the gate.
- **SSH timeout:** Check EC2 is running, security group inbound 22, route/NACL and runner reachability.
- **Fingerprint mismatch:** Stop and independently verify the EC2 host ED25519 fingerprint. Do not disable `StrictHostKeyChecking`.
- **Permission denied (publickey):** Verify the EC2 username, authorized key, and full private key contents.
- **Docker permission denied:** Reconnect after `usermod -aG docker`; check `docker ps`.
- **Docker Hub pull denied:** Verify username/token, repositories, and Docker Hub permissions.
- **Health check fails:** Run `docker compose -f docker-compose.prod.yml logs --tail=100`; verify backend can reach MongoDB and frontend can reach backend.
- **Port 80 busy:** Stop the other web server or change the published port in `docker-compose.prod.yml` and health check accordingly.
- **GitHub workflow not triggered:** Check branch name is `main`, workflow is under `.github/workflows/`, and Actions are enabled.

</details>

<details>
<summary>ESLint & Test Isolation Notes</summary>

- **ESLint `fetch is not defined`:** Node.js 22 includes global `fetch`, and both backend and frontend ESLint configs declare `fetch: 'readonly'`. Do not disable `no-undef`.
- **Backend test process isolation:** The backend is separated into `backend/src/app.js` (Express routes and middleware) and `backend/src/server.js` (MongoDB connection and port 5000 listener). Tests in `backend/tests/api.test.js` import `app.js` and bind to an ephemeral port, closing it in `finally` so `npm test` exits cleanly without needing a live MongoDB instance.

</details>

---

## Production Hardening Roadmap

This is a learning deployment. For production workloads, consider:

- Terminating **TLS/HTTPS** (e.g., Let's Encrypt / ALB) with a custom domain.
- Restricting SSH via a trusted network/bastion or adopting **AWS SSM Session Manager** / OIDC-based deployments.
- Enforcing **GitHub `production` environment** required reviewers.
- Pinning GitHub Actions to **immutable commit SHAs** and container base images by **digest**.
- Committing `package-lock.json` and switching to `npm ci`.
- Enabling MongoDB authentication, automated backups, and automated deployment rollback on health-check failure.
