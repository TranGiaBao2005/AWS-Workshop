---
title : "Centralized Configuration with SSM Parameter Store"
date : 2024-01-01
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

With **S3 Buckets (`5.4`)**, **RDS PostgreSQL 16 (`5.5`)**, **SQS & DLQ (`5.6`)**, and **Amazon Cognito (`5.7`)** provisioned, we now centralize all connection strings, queue URLs, pool/client IDs, and operational secrets in **AWS Systems Manager Parameter Store** on the **Standard tier (\$0/month)** — eliminating hardcoded secrets in source code and avoiding plaintext `.env` files on the EC2 instance.

{{% notice info %}}
**Why Section `5.8` Comes After `5.4 → 5.7` and Before `5.9 (EC2)`:**
Parameter Store holds the live **RDS endpoint & password (`5.5`)**, **SQS queue URLs (`5.6`)**, **Cognito `UserPoolId` & `ClientId` (`5.7`)**, and **S3 bucket names (`5.4`)**. When the **EC2 runtime (`5.9`)** starts the `.NET 10 API` and `.NET 10 Worker` services, they load their entire runtime configuration directly from `/exammaker/dev/*`.
{{% /notice %}}

---

### 1. Create Standard Configuration Parameters

#### Step 1: Create Hierarchical Parameters Under `/exammaker/dev/*`

1. Open **AWS Systems Manager → Application Management → Parameter Store → Create parameter**.
2. Create the sample parameter `/exammaker/dev/Bedrock/ModelId` (automatically loaded into .NET 10 `IConfiguration` at startup):
  * *Name:* `/exammaker/dev/Bedrock/ModelId`
  * *Description:* `Active Bedrock inference profile ID (Claude Haiku 4.5 for dev, Claude Sonnet 4.6 for demo)`
  * *Tier:* `Standard` (up to 10,000 parameters, ≤ 4 KB each, **\$0**)

![Create parameter /exammaker/dev/Bedrock/ModelId on Standard Tier](/images/5-Workshop/5.5-SSM-Parameter-Store/11.png)

#### Step 2: Select Parameter Type (`String` / `SecureString`) & Value

* *Type:* `String` (for sensitive values such as DB credentials, select **`SecureString`** encrypted with the default KMS key `alias/aws/ssm` at **\$0** cost).
* *Data type:* `text`
* *Value:* `global.anthropic.claude-haiku-4-5-20251001-v1:0` (switch seamlessly to `global.anthropic.claude-sonnet-4-6` for live demos without code changes).
* Click **Create parameter**.

![Configure String type and Bedrock ModelId value](/images/5-Workshop/5.5-SSM-Parameter-Store/11.2.png)

---

### 2. Verify Parameters Split Across 2 Isolated Security Namespaces

#### Verify `My parameters` in AWS Console & AWS CLI

All configuration values are organized across **2 isolated security namespaces** (33 parameters at initial provisioning screenshot time, and **34 parameters** in the live account after adding one additional application parameter):
- **31–32 application parameters** under **`/exammaker/dev/*`** (RDS connection, Cognito `ap-southeast-1_<POOL_ID>`, SQS `exammaker-dev-ai-jobs`, S3, Bedrock, AI quotas, and rate limits) — readable via `ssm:GetParametersByPath` by `aem-exammaker-ec2-role`.
- **2 operational secret parameters (`SecureString`)** isolated under **`/exammaker-ops/dev/*`** so the EC2 runtime role cannot read administrative database credentials.

Key AI cost-guardrail parameters stored in SSM:
* *AI Quotas (`AiQuota`):*
  - `JobsPerUserPerDay = 10` · `MaxQuestionsPerJob = 10`
  - `TokensPerUserPerDay = 100,000` · `SystemTokensPerDay = 500,000`
  - `MaxNoteLength = 1,000` · `MaxAttempts = 3`
* *Rate Limiting (`AiRateLimit`):*
  - `PermitLimit = 5` requests / `Window = 00:01:00` (1 minute)

![Verify parameters in SSM Parameter Store](/images/5-Workshop/5.5-SSM-Parameter-Store/12.png)

---

### 3. Verification via AWS CLI

```bash
# Run the automated verification script for SSM parameters
./infra/ssm/verify-ssm.sh

# Count parameters under the application namespace /exammaker/dev/ (currently 32)
aws ssm get-parameters-by-path \
  --path "/exammaker/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'

# Count operational secrets under /exammaker-ops/dev/ (currently 2)
aws ssm get-parameters-by-path \
  --path "/exammaker-ops/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'
```

{{% notice tip %}}
**Least-Privilege Security Design:**
- Isolating 2 administrative DB secrets under `/exammaker-ops/dev/*` ensures `aem-exammaker-ec2-role` can only read `/exammaker/dev/*`, preventing runtime exposure of admin credentials.
- Keeping all parameters on the **Standard tier** with default KMS key `alias/aws/ssm` maintains **\$0/month** configuration management cost.
{{% /notice %}}
