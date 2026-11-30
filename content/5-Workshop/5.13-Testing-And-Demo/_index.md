---
title : "Testing, Validation & Live Demo"
date : 2024-01-01
weight : 13
chapter : false
pre : " <b> 5.13. </b> "
---

After completing all 10 AWS infrastructure setup sections (**`5.3` through `5.12`**), this section documents the automated CLI validation suite, end-to-end functional and failure testing via **CloudWatch Logs / Metrics / Alarms**, key **Troubleshooting** lessons, and **Live Demo** verification.

---

### 1. Automated Infrastructure Verification (`5.3` → `5.12`) via CLI

Run the automated verification scripts from the repository root (or AWS CloudShell) to confirm that **VPC/SG (`5.3`), IAM/OIDC/S3 (`5.4`), RDS (`5.5`), SQS (`5.6`), Cognito (`5.7`), SSM (`5.8`), EC2/SSM (`5.9`), CI/CD (`5.10`), CloudWatch/SNS (`5.11`), and AWS Budgets (`5.12`)** all report **`PASSED`**:

```bash
./infra/cognito/verify-cognito.sh && \
./infra/rds/verify-rds.sh && \
./infra/sqs/verify-sqs.sh && \
./infra/ssm/verify-ssm.sh && \
./infra/cloudwatch/verify-cloudwatch.sh && \
./infra/budgets/verify-budgets.sh && \
./infra/deploy/verify-backend-cd.sh
```

---

### 2. End-to-End Functional Testing & Observability Validation

#### A. Authentication & RBAC Enforcement (Cognito → Nginx → .NET 10 API)
1. Open `https://app.khaothiai.xyz/` and sign in with a `teacher` account through Cognito Managed Login (PKCE).
2. Validate API health and unauthorized request rejection:

```bash
# Check Backend API health endpoint over Nginx HTTPS
curl -i https://app.khaothiai.xyz/api/health

# Verify unauthenticated request is rejected (expected HTTP 401 Unauthorized)
curl -i https://app.khaothiai.xyz/api/exams
```

#### B. Asynchronous AI Generation & Failure Scenarios
1. **Happy Path:** A teacher submits a request to generate 5 multiple-choice questions → API responds immediately with `202 Accepted` → job enters **`exammaker-dev-ai-jobs`** → background Worker polls via Long Polling (`20s`), invokes **Amazon Bedrock**, deduplicates and verifies answers, and persists generated items to **`exammaker-dev-pg`** (`exammaker`).
2. **Error & Quota Scenarios:**
   - Exceeding **`5 requests/minute`** (`AiRateLimit`): Backend returns **`429 Too Many Requests`** to protect Bedrock quotas.
   - If a job fails **`3` consecutive times**, SQS Redrive Policy isolates the message in **`exammaker-dev-ai-jobs-dlq`** and CloudWatch Alarm **`exammaker-dev-sqs-dlq-depth`** sends an email alert via SNS Topic **`exammaker-dev-alerts`**.
3. **CloudWatch Logs & Metrics Verification:**
   - Inspect **CloudWatch → Log groups → `/exammaker/dev/app`** to confirm structured JSON telemetry from API and Worker.
   - Verify **CloudWatch → Alarms** across all 10 `exammaker-dev-*` alarms.

---

### 3. Live Product Verification (Live Demo & Video)

* *Live Production / Demo URL:* [https://app.khaothiai.xyz/](https://app.khaothiai.xyz/)
* *Demo Walkthrough Video:* *(Attach the team's YouTube / Google Drive End-to-End walkthrough video link before submitting to FCAJ Portal)*

{{% notice warning %}}
**FCAJ Submission Reminder:** Ensure the Live Demo URL is active or attach a full end-to-end demo video (Cognito login → async AI question generation via SQS/Bedrock → review workflow → CloudWatch logs/alarms verification) prior to final review.
{{% /notice %}}

---

### 4. Troubleshooting & Lessons Learned

| Issue Encountered | Root Cause | Resolution Applied |
| :--- | :--- | :--- |
| **`redirect_mismatch` during Cognito SPA login** | Next.js Static Export enforces `trailingSlash: true`, while initial Cognito Callback URLs omitted the trailing `/`. | Standardized all Callback URLs to `.../auth/callback/` on App Client `exammaker-dev-spa` (Section 5.7). |
| **HTTP timeouts on synchronous AI generation** | Direct Amazon Bedrock calls take 15–45 seconds, blocking API threads and timing out browser requests. | Decoupled via **Amazon SQS** (`Visibility timeout = 300s`, `Long Polling = 20s`) + **DLQ** (`maxReceiveCount = 3`) (Section 5.6). |
| **AWS Budgets showing `\$0` despite active usage** | Filtering net post-credit costs masked real burn rate until AWS Credits ran out. | Switched aggregation to **`Unblended costs`** with 4 email alert thresholds (`50%`, `80%`, `100%`, `Forecasted 80%`) (Section 5.12). |
| **Risk of exposed DB secrets & SSH keys on EC2** | Traditional SSH keys and local `.env` files increase credential leakage surface. | Adopted **SSM Session Manager** (Section 5.9), **GitHub OIDC** (Section 5.4), and isolated `/exammaker-ops/dev/*` in SSM Parameter Store (Section 5.8). |
