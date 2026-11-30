---
title: "Domain, HTTPS Delivery (Nginx) & GitHub Actions CI/CD"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

With **GitHub OIDC & the 2 S3 Artifact Buckets (`5.4`)**, **RDS (`5.5`)**, **SQS (`5.6`)**, **Cognito (`5.7`)**, **SSM Parameter Store (`5.8`)**, and the **online EC2 SSM runtime (`5.9`)** ready, this section (consolidating O4, O5, O6, and O7) configures HTTPS application delivery via **Nginx & Certbot** for `app.<your-domain>` and executes the automated **GitHub Actions CI/CD** pipelines deploying Frontend and Backend releases to EC2 via S3 and SSM Run Command.

---

### 1. Active Delivery & CI/CD Architecture Overview

| Area | Active Deployed Configuration | Evidence & Mechanism |
| :--- | :--- | :--- |
| **HTTPS Entry Point** | `https://app.<your-domain>/` DNS `A` record pointing to Elastic IP `<ELASTIC_IP>` | Nginx + Let's Encrypt (Certbot) on `aem-exammaker-ec2` (`docs/aws-o4-domain-https.md`) |
| **Artifact Storage (S3)** | `aem-dev-frontend-artifacts-<unique-suffix>` (Frontend) & `aem-dev-backend-artifacts-<unique-suffix>` (Backend) | 2 private S3 buckets in `ap-southeast-1` (provisioned in Section 5.4) |
| **CI/CD Automation** | `GitHub Actions → S3 → SSM Run Command → EC2` | Keyless OIDC federation assuming `aem-github-frontend-deploy-role` & `aem-github-backend-deploy-role` |
| **Integrity & Rollback** | `SHA-256` checksum verification prior to extraction; atomic `current` symlink switch | Retains up to **5 recent releases** on EC2 for instant rollback |
| **CloudFront Decision** | No CloudFront / ALB / Route 53 Hosted Zone in active deployment | Streamlines operations and preserves the \$200 budget ceiling |

---

### 2. Domain DNS, Nginx Reverse Proxy & HTTPS (Let's Encrypt) on EC2

1. **DNS Resolution:** Point the `A` record for **`app.<your-domain>`** directly to the static Elastic IP **`<ELASTIC_IP>`** (`aem-exammaker-eip` associated with EC2 in Section 5.9).
2. **Nginx & Certbot Configuration on `aem-exammaker-ec2` (via SSM Session Manager):**
   - **Port `80` (HTTP):** Handles Certbot ACME challenges and redirects (`301 Redirect`) all user traffic to HTTPS.
   - **Port `443` (HTTPS):** Nginx terminates SSL/TLS using a Let's Encrypt certificate with an automated renewal hook:
     - Requests to **`/`** are served directly from the **`/var/www/exammaker-frontend/current`** symlink directory pointing to the active Next.js static export (`out/`).
     - Requests to **`/api/*`** are reverse-proxied internally to **`exammaker-api.service`** (.NET 10 API listening on `http://127.0.0.1:5000`).

#### Sample Nginx Configuration (`/etc/nginx/conf.d/exammaker.conf`)

```nginx
server {
    listen 80;
    server_name app.<your-domain>;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name app.<your-domain>;

    ssl_certificate     /etc/letsencrypt/live/app.<your-domain>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.<your-domain>/privkey.pem;

    root /var/www/exammaker-frontend/current;
    index index.html;

    # Serve Next.js Static Export (trailingSlash: true)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Reverse proxy /api/* requests to the local .NET 10 API service
    location /api/ {
        proxy_pass         http://127.0.0.1:5000/api/;
        proxy_http_version 1.1;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

![EC2 host serving as the active HTTPS delivery origin](/images/5.12_2-ec2-instance-overview.png)

*Figure 5.10-1. The `aem-exammaker-ec2` instance serving as the active HTTPS delivery host.*

{{% notice info %}}
**Architectural Record (No CloudFront in Active Deployment):**
As documented in `docs/aws-o4-domain-https.md` and `docs/aws-o7-frontend-cicd.md`, CloudFront is intentionally excluded from the active deployment. Consequently, the AWS account incurs no CloudFront distribution, ACM certificate, or billable Route 53 Hosted Zone overhead—HTTPS traffic terminates directly on EC2 Nginx while versioned release packages remain durably stored in the two private S3 buckets.
{{% /notice %}}

---

### 3. GitHub Actions CI/CD Execution (Backend & Frontend)

Whenever commits are pushed or merged to the **`main`** branch, **GitHub Actions** workflows execute the automated delivery pipeline:

1. **Keyless OIDC Authentication:** Each workflow exchanges a short-lived token with `token.actions.githubusercontent.com` via `aws-actions/configure-aws-credentials@v4` to assume either **`aem-github-backend-deploy-role`** or **`aem-github-frontend-deploy-role`** (configured in Section 5.4):

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - name: Configure AWS credentials via GitHub OIDC
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::<AWS_ACCOUNT_ID>:role/aem-github-frontend-deploy-role
      aws-region: ap-southeast-1
```

2. **Artifact Packaging & S3 Upload:**
   - **Frontend Workflow:** Builds the Next.js Static Export into `out/`, packages a versioned archive with a **`SHA-256`** checksum file, and uploads both to **`aem-dev-frontend-artifacts-<unique-suffix>`**.
   - **Backend Workflow:** Compiles `.NET 10 API` and `.NET 10 Worker` for `linux-arm64` along with the `EF Core migration bundle` and uploads the release archive to **`aem-dev-backend-artifacts-<unique-suffix>`**.

![Private S3 buckets storing frontend and backend release artifacts](/images/5.13_1-s3-buckets.png)

*Figure 5.10-2. Private S3 buckets storing versioned Frontend and Backend release archives.*

3. **Remote Deployment via SSM Run Command:**
   - After uploading to S3, GitHub Actions triggers **AWS Systems Manager Run Command (`AWS-RunShellScript`)** targeting `aem-exammaker-ec2`.
   - The EC2 instance downloads the release from S3, verifies the **SHA-256** checksum, extracts the build into a new release directory, applies database migrations (for Backend), restarts `exammaker-api.service` / `exammaker-worker.service`, and atomically flips the **`current`** symlink to the new version with zero downtime.

![GitHub Actions workflow run history](/images/5.14_3-actions-runs.png)

*Figure 5.10-3. GitHub Actions workflow history confirming successful CI, Backend, and Frontend deployments on `main`.*

---

### 4. Atomic Rollback Readiness

Instead of overwriting live directories in place or deleting all historical builds, the deployment pipeline preserves release archives in S3 and retains up to **5 recent releases** on the EC2 EBS volume:
- If a new release fails SHA-256 verification or post-start health checks, the deployment script keeps (or repoints) the `current` symlink to the last known-good version and reloads the service within seconds.

{{% notice tip %}}
**Section 5.10 Completion Checklist:**
1. `https://app.<your-domain>/` serves valid HTTPS through Nginx/Certbot on Elastic IP `<ELASTIC_IP>`.
2. Versioned Frontend and Backend release packages are stored in the 2 private S3 buckets.
3. GitHub Actions completes both deployment workflows via OIDC & SSM Run Command with zero static AWS Access Keys.
{{% /notice %}}
