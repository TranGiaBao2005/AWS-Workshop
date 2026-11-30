---
title : "IAM Roles, GitHub OIDC & S3 Artifact Buckets Setup"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

In this section, we establish the identity and artifact-storage foundation required before launching compute or CI/CD workflows: the **GitHub OIDC Identity Provider** (`token.actions.githubusercontent.com`), **3 Least-Privilege IAM Roles** (`aem-*`) with zero long-lived access keys and zero SSH exposure, and **2 private S3 Artifact Buckets** (`aem-dev-backend-artifacts-9d07a0f131` & `exam-maker-frontend-cloudmiracle`).

{{% notice info %}}
**Why IAM Roles & S3 Buckets Are Provisioned in Section `5.4`:**
The **EC2 instance (`5.9`)** must attach the **`aem-exammaker-ec2-role`** Instance Profile at launch so it can register with **SSM Fleet Manager**, read configuration from **SSM Parameter Store (`5.8`)**, invoke **SQS (`5.6`) / Bedrock**, and pull release packages from these **2 S3 Buckets**.
{{% /notice %}}

---

### 1. Configure GitHub OIDC Identity Provider (Zero Static Access Keys)

To eliminate long-lived AWS Access Keys in GitHub Secrets, configure **OpenID Connect (OIDC)** federation between GitHub Actions and AWS IAM:

1. Open **AWS IAM → Access management → Identity providers → Add provider**.
2. Enter the standard GitHub Actions OIDC settings:
   * *Provider type:* `OpenID Connect`
   * *Provider URL:* `https://token.actions.githubusercontent.com`
   * *Audience:* `sts.amazonaws.com`
3. Click **Add provider** and confirm `token.actions.githubusercontent.com` is listed:

![Verify GitHub OIDC Identity Provider in AWS IAM](/images/5.14_1-oidc-provider.png)

*Figure 5.4-1. IAM Identity Providers showing `token.actions.githubusercontent.com`.*

---

### 2. Configure 3 Least-Privilege IAM Roles (`aem-*`)

Open **AWS IAM → Roles** and filter by prefix `aem-` to create and verify all **3 project IAM Roles**:

1. **`aem-exammaker-ec2-role`** *(Trusted entity: `AWS Service: ec2.amazonaws.com`)*:
   - Attaches AWS managed policy **`AmazonSSMManagedInstanceCore`** for SSH-free administration via **SSM Session Manager & Run Command** (port 22 remains closed).
   - Scoped inline Least-Privilege policies granting access strictly to Amazon SQS (`exammaker-dev-ai-jobs`), 2 Amazon Bedrock inference profiles (`Claude Haiku 4.5` & `Claude Sonnet 4.6`), Cognito token verification, read-only SSM Parameter Store under `/exammaker/dev/*` (isolated from `/exammaker-ops/dev/*`), and S3 artifact downloads.
2. **`aem-github-backend-deploy-role`** *(Trusted entity: `Web identity: token.actions.githubusercontent.com`)*:
   - Trust Policy locked strictly to the project repository and `main` branch to upload `.NET 10` (`linux-arm64`) release packages to `aem-dev-backend-artifacts-9d07a0f131` and trigger deployments via **SSM Run Command**.
3. **`aem-github-frontend-deploy-role`** *(Trusted entity: `Web identity: token.actions.githubusercontent.com`)*:
   - Trust Policy locked to the project repository and `main` branch to upload packaged Next.js Static Export (`out/`) builds with SHA-256 checksums to `exam-maker-frontend-cloudmiracle` and trigger **SSM Run Command** to switch the Nginx `current` symlink on EC2.

![Verify all 3 aem-* IAM Roles in AWS IAM](/images/5.14_2-iam-roles.png)

*Figure 5.4-2. IAM Roles filtered by `aem-`, showing the EC2 runtime role and both GitHub OIDC deploy roles.*

![Detailed view of the 3 aem-* IAM Roles and their Trusted entities](/images/5-Workshop/5.8-IAM-And-S3-CD/18.png)

*Figure 5.4-3. Trusted entities verification (`AWS Service: ec2` and `OIDC token.actions.githubusercontent.com`).*

---

### 3. Create 2 Private S3 Artifact Buckets (Backend & Frontend)

The platform uses 2 private S3 buckets in **`ap-southeast-1`** to store versioned release packages for repeatable deployments and instant rollbacks:
* **`aem-dev-backend-artifacts-9d07a0f131`**: Stores `.NET 10 API`, `.NET 10 Worker`, and `EF Core migration bundle` release archives.
* **`exam-maker-frontend-cloudmiracle`**: Stores packaged `Next.js` static export (`out/`) release archives.

#### Step 1: Create the S3 Buckets in `ap-southeast-1`

1. Open **Amazon S3 → Create bucket**.
2. Configure the bucket identity:
   * *AWS Region:* `Asia Pacific (Singapore) ap-southeast-1`
   * *Bucket type:* `General purpose` · **Namespace:** `Global namespace`
   * *Bucket name:* `aem-dev-backend-artifacts-9d07a0f131` (and repeat for `exam-maker-frontend-cloudmiracle`).

![Create S3 bucket aem-dev-backend-artifacts-9d07a0f131 in ap-southeast-1](/images/5-Workshop/5.8-IAM-And-S3-CD/19.png)

*Figure 5.4-4. Creating the S3 Artifact Bucket in `ap-southeast-1`.*

#### Step 2: Enforce Block All Public Access, SSE-S3 & 30-Day Lifecycle

* *Object Ownership:* `ACLs disabled (recommended)` (`Bucket owner enforced`).
* *Block Public Access:* Enforce **`Block all public access = Enabled`** (100% private, accessible only via project IAM Roles).
* *Default encryption:* `Server-side encryption with Amazon S3 managed keys (SSE-S3)` (**\$0**).
* *Lifecycle rule:* Automatically expire old build artifacts after **`30 days`** to prevent storage bloat.

![Configure ACLs disabled, Block all public access, and SSE-S3](/images/5-Workshop/5.8-IAM-And-S3-CD/19.2.png)

*Figure 5.4-5. Securing the S3 Bucket with Block all public access and default SSE-S3 encryption.*

#### Step 3: Verify Both Project S3 Artifact Buckets

In **Amazon S3 → General purpose buckets**, confirm that both **`aem-dev-backend-artifacts-9d07a0f131`** and **`exam-maker-frontend-cloudmiracle`** are active in `ap-southeast-1`:

![Project S3 buckets showing frontend and backend artifact stores](/images/5.13_1-s3-buckets.png)

*Figure 5.4-6. S3 bucket inventory showing the frontend and backend artifact buckets in `ap-southeast-1`.*

---

### 4. Verification via AWS CLI

```bash
# Run the automated verification script for IAM Roles & S3 Artifact Bucket
./infra/deploy/verify-backend-cd.sh

# Verify GitHub OIDC Identity Provider
aws iam list-open-id-connect-providers

# List all project IAM Roles with prefix aem-
aws iam list-roles --query 'Roles[?starts_with(RoleName, `aem-`)].RoleName'

# Verify both project S3 Artifact Buckets
aws s3api list-buckets --query 'Buckets[?contains(Name, `aem`) || contains(Name, `exam-maker`)].Name'
```

{{% notice tip %}}
**Zero Long-Lived Credentials & Private Artifact Governance:**
- Both EC2 and GitHub Actions rely exclusively on **short-lived IAM Role / OIDC tokens**, eliminating static access-key leakage risks.
- Both S3 buckets enforce **Block All Public Access** and **SSE-S3 (\$0)**, accessed strictly via `aem-exammaker-ec2-role` and the two OIDC deploy roles.
{{% /notice %}}
