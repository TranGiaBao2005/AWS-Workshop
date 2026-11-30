---
title: "Domain, HTTPS Delivery (Nginx) & GitHub Actions CI/CD"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

With **GitHub OIDC & the 2 S3 Artifact Buckets (`5.4`)**, **RDS (`5.5`)**, **SQS (`5.6`)**, **Cognito (`5.7`)**, **SSM Parameter Store (`5.8`)**, and the **online EC2 SSM runtime (`5.9`)** ready, this section (consolidating O4, O5, O6, and O7) configures HTTPS application delivery via **Nginx & Certbot** for `app.khaothiai.xyz` and executes the automated **GitHub Actions CI/CD** pipelines deploying Frontend and Backend releases to EC2 via S3 and SSM Run Command.

---

### 1. Active Delivery & CI/CD Architecture Overview

| Area | Active Deployed Configuration | Evidence & Mechanism |
| :--- | :--- | :--- |
| **HTTPS Entry Point** | `https://app.khaothiai.xyz/` DNS `A` record pointing to Elastic IP `13.251.22.203` | Nginx + Let's Encrypt (Certbot) on `aem-exammaker-ec2` (`docs/aws-o4-domain-https.md`) |
| **Artifact Storage (S3)** | `exam-maker-frontend-cloudmiracle` (Frontend) & `aem-dev-backend-artifacts-9d07a0f131` (Backend) | 2 private S3 buckets in `ap-southeast-1` (provisioned in Section 5.4) |
| **CI/CD Automation** | `GitHub Actions → S3 → SSM Run Command → EC2` | Keyless OIDC federation assuming `aem-github-frontend-deploy-role` & `aem-github-backend-deploy-role` |
| **Integrity & Rollback** | `SHA-256` checksum verification prior to extraction; atomic `current` symlink switch | Retains up to **5 recent releases** on EC2 for instant rollback |
| **CloudFront Decision** | No CloudFront / ALB / Route 53 Hosted Zone in active deployment | Removed on 27 Nov 2026 to preserve the \$200 budget and streamline operations |

---

### 2. Domain DNS, Nginx Reverse Proxy & HTTPS (Let's Encrypt) on EC2

1. **DNS Resolution:** Point the `A` record for **`app.khaothiai.xyz`** directly to the static Elastic IP **`13.251.22.203`** (`aem-exammaker-eip` associated with EC2 in Section 5.9).
2. **Nginx & Certbot Configuration on `aem-exammaker-ec2`:**
   - **Port `80` (HTTP):** Handles Certbot ACME challenges and redirects (`301 Redirect`) all user traffic to HTTPS.
   - **Port `443` (HTTPS):** Nginx terminates SSL/TLS using a Let's Encrypt certificate with an automated renewal hook:
     - Requests to **`/`** are served directly from the **`current`** symlink directory pointing to the active Next.js static export (`out/`).
     - Requests to **`/api/*`** are reverse-proxied internally to **`exammaker-api.service`** (.NET 10 API).

![EC2 host serving as the active HTTPS delivery origin](/images/5.12_2-ec2-instance-overview.png)

*Figure 5.10-1. The `aem-exammaker-ec2` instance (`13.251.22.203`) serving as the active HTTPS delivery host.*

{{% notice info %}}
**Architectural Record (CloudFront Removal on 27 Nov 2026):**
As documented in `docs/aws-o4-domain-https.md` and `docs/aws-o7-frontend-cicd.md`, CloudFront was intentionally removed from the active deployment. Consequently, the AWS account has no active CloudFront distribution, ACM certificate, or billable Route 53 Hosted Zone—HTTPS traffic terminates directly on EC2 Nginx while versioned release packages remain durably stored in the two private S3 buckets.
{{% /notice %}}

---

### 3. GitHub Actions CI/CD Execution (Backend & Frontend)

Whenever commits are pushed or merged to the **`main`** branch, **GitHub Actions** workflows execute the automated delivery pipeline:

1. **Keyless OIDC Authentication:** Each workflow exchanges a short-lived token with `token.actions.githubusercontent.com` to assume either **`aem-github-backend-deploy-role`** or **`aem-github-frontend-deploy-role`** (configured in Section 5.4).
2. **Artifact Packaging & S3 Upload:**
   - **Frontend Workflow:** Builds the Next.js Static Export into `out/`, packages a versioned archive with a **`SHA-256`** checksum file, and uploads both to **`exam-maker-frontend-cloudmiracle`**.
   - **Backend Workflow:** Compiles `.NET 10 API` and `.NET 10 Worker` for `linux-arm64` along with the `EF Core migration bundle` and uploads the release archive to **`aem-dev-backend-artifacts-9d07a0f131`**.

![Private S3 buckets storing frontend and backend release artifacts](/images/5.13_1-s3-buckets.png)

*Figure 5.10-2. Private S3 buckets storing versioned Frontend and Backend release archives.*

3. **Remote Deployment via SSM Run Command:**
   - After uploading to S3, GitHub Actions triggers **AWS Systems Manager Run Command (`AWS-RunShellScript`)** targeting `aem-exammaker-ec2`.
   - The EC2 instance downloads the release from S3, verifies the **SHA-256** checksum, extracts the build into a new release directory, applies database migrations (for Backend), and atomically flips the **`current`** symlink to the new version with zero downtime.

![GitHub Actions workflow run history](/images/5.14_3-actions-runs.png)

*Figure 5.10-3. GitHub Actions workflow history confirming successful CI, Backend, and Frontend deployments on `main`.*

---

### 4. Atomic Rollback Readiness

Instead of overwriting live directories in place or deleting all historical builds, the deployment pipeline preserves release archives in S3 and retains up to **5 recent releases** on the EC2 EBS volume:
- If a new release fails SHA-256 verification or post-start health checks, the deployment script keeps (or repoints) the `current` symlink to the last known-good version and reloads the service within seconds.

{{% notice tip %}}
**Section 5.10 Completion Checklist:**
1. `https://app.khaothiai.xyz/` serves valid HTTPS through Nginx/Certbot on Elastic IP `13.251.22.203`.
2. Versioned Frontend and Backend release packages are stored in the 2 private S3 buckets.
3. GitHub Actions completes both deployment workflows via OIDC & SSM Run Command with zero static AWS Access Keys.
{{% /notice %}}
