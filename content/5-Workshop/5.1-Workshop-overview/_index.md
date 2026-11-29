---
title : "Overview, Architecture & Cost"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

### 1. Problem Statement & Scope

Authoring multiple-choice question banks and periodic exams manually is time-consuming, hard to review consistently across Teachers, Department Heads, and Administrators, and prone to formatting or quality inconsistencies.

**AI Exam Maker** solves this through an **AWS (`ap-southeast-1`)** cloud-native platform delivering:
- **3-tier Role-Based Access Control (`admin`, `head`, `teacher`)** via **Amazon Cognito** (self-registration disabled so only authorized school accounts exist).
- **Asynchronous AI question generation using Amazon Bedrock (Claude Haiku 4.5 / Claude Sonnet 4.6)** decoupled through **Amazon SQS + Dead-Letter Queue**, preventing HTTP timeouts during 15–45 second LLM inference runs.
- **Secure, FinOps-optimized operations:** no open SSH port 22, zero static Access Keys (CI/CD via GitHub OIDC + SSM Run Command), database strictly isolated in Private Subnets, 10 CloudWatch Alarms, and a **$200.00/Quarterly** cost budget ceiling.

---

### 2. System Architecture & Data Flow

![AI Exam Maker AWS Architecture Diagram](/images/5-Workshop/5.1-Workshop-overview/ai-exam-maker-architecture.jpg)

*Figure 1. Overall AWS architecture of AI Exam Maker in `ap-southeast-1` (Singapore).*

#### End-to-End Workflow (Data Flow)
1. **Authentication (Frontend SPA → Cognito):** Users open `https://app.khaothiai.xyz/` (domain `A` record pointing to the EC2 Elastic IP; **Nginx** terminates HTTPS via Let's Encrypt and serves the Next.js Static Export directly), sign in via **Amazon Cognito** (`exammaker-dev-users`, OAuth 2.0 Authorization Code + PKCE), and receive JWTs carrying their RBAC group (`admin` / `head` / `teacher`).
2. **API & Data Persistence (Frontend → EC2 .NET 10 Backend → RDS):** Requests carrying JWTs hit **`aem-exammaker-ec2`** (`t4g.small` with Elastic IP `aem-exammaker-eip`) inside **`aem-demo-vpc`** (`10.20.0.0/16`). The backend loads runtime config from **SSM Parameter Store** (`/exammaker/dev/*`) and reads/writes domain data to **Amazon RDS PostgreSQL 16** (`exammaker-dev-pg`) isolated in 2 Private Subnets (`10.20.11.0/24`, `10.20.12.0/24`) over TCP port `5432`.
3. **Async AI Generation (API → SQS → Worker → Amazon Bedrock):** When a teacher triggers AI question generation, the API enforces quotas (`AiQuota`: 10 jobs/user/day, `AiRateLimit`: 5 req/min) and enqueues a job to **`exammaker-dev-ai-jobs`**. The background Worker consumes jobs with Long Polling (`20s`), invokes **Amazon Bedrock** (Claude Haiku 4.5 / Sonnet 4.6), validates outputs, and persists results to PostgreSQL. Jobs failing more than `3` times automatically move to **`exammaker-dev-ai-jobs-dlq`**.
4. **Observability & Keyless CI/CD:** Application logs stream to **CloudWatch Log Group** (`/exammaker/dev/app`, 7-day retention) with 4 Metric Filters and **10 CloudWatch Alarms** routing alerts to **SNS Topic** (`exammaker-dev-alerts`). GitHub Actions authenticates via **OIDC IAM Roles** (`aem-github-*-deploy-role`), uploads release bundles to **`aem-dev-backend-artifacts-9d07a0f131`**, and deploys via **SSM Run Command**.

---

### 3. Service Selection Rationale (AWS Well-Architected Alignment)

| Layer | Selected AWS Service | Rationale & Well-Architected Benefit |
| :--- | :--- | :--- |
| **Identity & RBAC** | Amazon Cognito (`Essentials`) | Free up to ≤ 10,000 MAU, OAuth 2.0 PKCE + Groups (`admin`, `head`, `teacher`), self-registration disabled to protect Bedrock quotas. |
| **Compute & API** | Amazon EC2 (`t4g.small`, ARM64) | Graviton saves ~20% vs x86; managed via SSM Session Manager with port 22 closed; zero ALB/NAT Gateway overhead. |
| **Database** | Amazon RDS PostgreSQL 16 (`db.t4g.micro`) | Managed backups (3 days), `aws/rds` KMS encryption ($0), enforced SSL (`rds.force_ssl = 1`), isolated in Private Subnets (`Public access = No`). |
| **Async Queueing** | Amazon SQS + DLQ (`Standard`) | Decouples 15–45s AI inference from HTTP requests; `20s` Long Polling + `300s` Visibility Timeout stays inside the 1M free requests/month tier. |
| **Generative AI** | Amazon Bedrock (`Claude Haiku 4.5 / Sonnet 4.6`) | Serverless pay-per-token inference with zero idle GPU cost; hot-swappable model ID via SSM Parameter Store. |
| **Config & Secrets** | SSM Parameter Store (`Standard`) | Centralizes 33 parameters (31 app + 2 isolated ops secrets) at **$0/month**, eliminating hardcoded secrets. |
| **Monitoring & FinOps** | CloudWatch (10 Alarms), SNS, AWS Budgets | Fits exactly within 10/10 free Standard Alarms, 7-day log retention, and a $200/Quarter `Unblended costs` budget with 4 alert thresholds. |

---

### 4. Cost Estimation & Optimization (AWS Pricing Calculator)

Estimated monthly Dev/Demo operating cost in **`ap-southeast-1` (Singapore)** (modeled via [AWS Pricing Calculator](https://calculator.aws/)):

| AWS Service | Provisioned Configuration | Est. Monthly Cost | Optimization Strategy |
| :--- | :--- | :---: | :--- |
| **Amazon EC2** | `t4g.small` (2 vCPU, 2 GiB RAM) + `30 GiB gp3` | ~$17.50 | ARM64 Graviton; stopping outside demo hours saves an extra 50–60%. |
| **Elastic IP (Public IPv4)** | 1 EIP (`aem-exammaker-eip`, $0.005/hour) | ~$3.65 | Released immediately during teardown (Section 5.11). |
| **Amazon RDS PostgreSQL** | `db.t4g.micro` Single-AZ + `20 GiB gp3` + 3-day backup | ~$16.80 | Single-AZ & Extended Support disabled; backups fit within 20 GB free allocation. |
| **Amazon Bedrock** | Claude Haiku 4.5 (dev) / Sonnet 4.6 (demo) | ~$5.00 – $15.00 | Hard-capped via `AiQuota` (`500,000` system tokens/day). |
| **Amazon S3** | 2 buckets (`frontend` + `backend-artifacts`, 30-day lifecycle) | ~$0.50 | Automatic expiration of old build artifacts after 30 days. |
| **Cognito, SQS, SSM, SNS, CloudWatch, IAM, Budgets** | Essentials ≤ 10k MAU, 20s Long Polling, Standard Tier, 10 Alarms, 7-day logs | **$0.00** | Engineered to stay 100% inside **AWS Free Tier**. |
| **NAT Gateway / Load Balancer** | **0 NAT Gateways, 0 Load Balancers** | **$0.00** | Saves >$50/month compared to traditional NAT + ALB topologies. |
| **ESTIMATED TOTAL** | **Complete AI Exam Maker Stack** | **~$43 – $53 / month** | **~$130 – $160 / Quarter — safely under the `$200.00/Quarterly` ceiling!** |
