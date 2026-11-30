---
title : "Amazon SNS Alerts & CloudWatch Monitoring Setup"
date : 2024-01-01
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

With the infrastructure (**RDS `5.5`**, **SQS `5.6`**, **EC2 & EBS `5.9`**) and application services (**API & Worker `5.10`**) running and streaming telemetry, we now configure a proactive monitoring and alerting stack (budgeted at **\$1.50/month** or **\$3.00/2 months** in `context.md` for logs, custom metrics, and alarms): an SNS Topic (`exammaker-dev-alerts`), a 7-day CloudWatch Log Group (`/exammaker/dev/app`) with 4 Metric Filters, and **10/10 Standard CloudWatch Alarms**.

{{% notice info %}}
**Why Section `5.11` Is Ordered After `5.4 (IAM)`, `5.5 (RDS)`, `5.6 (SQS)`, `5.9 (EC2)`, and `5.10 (CI/CD App)`:**
Application processes on EC2 require `logs:CreateLogStream` and `logs:PutLogEvents` permissions from the `aem-exammaker-ec2-role` Instance Profile (**Section 5.4**) to ship logs to `/exammaker/dev/app`. Furthermore, the 10 CloudWatch Alarms bind directly to the `DBInstanceIdentifier` of RDS (`exammaker-dev-pg`), `QueueName` of SQS (`exammaker-dev-ai-jobs` & `dlq`), `InstanceId` / `VolumeId` of EC2 & EBS, and the 4 Custom Metrics extracted from `/exammaker/dev/app`.
{{% /notice %}}

---

### 1. Create SNS Topic & Email Subscription

#### Step 1: Create the `exammaker-dev-alerts` SNS Topic

1. Open **Amazon SNS** in `ap-southeast-1` → select **Topics → Create topic**.
2. Configure:
  * *Type:* `Standard`
  * *Name:* `exammaker-dev-alerts`
  * *Display name:* `ExamMakerAlert` (Max message size: `256` KiB)
3. Click **Create topic**.

![Create Amazon SNS Topic exammaker-dev-alerts](/images/5-Workshop/5.6-CloudWatch-And-SNS/13.png)

#### Step 2: Subscribe Operations Team Emails

1. Inside the `exammaker-dev-alerts` topic, click **Create subscription**.
2. Select **Protocol:** `Email` and enter the operations team email addresses.
3. Click **Confirm subscription** in each confirmation email so the status transitions to `Confirmed`.

![Subscribe engineering emails to the SNS topic](/images/5-Workshop/5.6-CloudWatch-And-SNS/13.2.png)

---

### 2. Create 7-Day Log Group, Ship Logs from EC2 & Configure 4 Metric Filters

#### Step 1: Create `/exammaker/dev/app` Log Group with 7-Day Retention

1. Open **Amazon CloudWatch → Logs → Log groups → Create log group**.
2. Configure:
  * *Log group name:* `/exammaker/dev/app`
  * *Retention setting:* `1 week (7 days)` _(prevents long-term log accumulation costs)_
  * *Log class:* `Standard`

![Create CloudWatch Log Group /exammaker/dev/app with 7-day retention](/images/5-Workshop/5.6-CloudWatch-And-SNS/14.png)

#### Step 2: Log Ingestion from EC2 to `/exammaker/dev/app`

On `aem-exammaker-ec2` (Amazon Linux 2023), the `exammaker-api.service` and `exammaker-worker.service` systemd units emit structured operational logs that are forwarded to `/exammaker/dev/app` using the `logs:CreateLogStream` and `logs:PutLogEvents` permissions granted to `aem-exammaker-ec2-role` in **Section 5.4**:

```bash
# Install and start the CloudWatch Agent on EC2 via SSM Session Manager
sudo dnf install -y amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
```

#### Step 3: Create 4 Metric Filters Under Namespace `ExamMaker/Dev`

Inside `/exammaker/dev/app`, open **Metric filters → Create metric filter** to publish 4 operational metrics into namespace `ExamMaker/Dev` (`Unit = Count`):

| Metric Filter Name | Filter Pattern | Metric Name (`ExamMaker/Dev`) | Metric Value | Default Value | Operational Purpose |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`exammaker-dev-api-5xx-filter`** | `"HTTP_5XX"` *(or `{ $.StatusCode >= 500 }`)* | `Api5xxCount` | `1` | `0` | Counts HTTP 5xx server errors emitted by the `.NET 10 API` |
| **`exammaker-dev-worker-heartbeat-filter`** | `"WORKER_HEARTBEAT"` | `WorkerHeartbeat` | `1` | `0` | Periodic heartbeat verifying the `.NET 10 Worker` is alive |
| **`exammaker-dev-worker-stuck-jobs-filter`** | `"STUCK_RUNNING_JOB"` | `StuckRunningJobs` | `1` | `0` | Detects AI jobs stuck in `Running` state past lease expiration |
| **`exammaker-dev-worker-errors-filter`** | `"WORKER_ERROR"` | `WorkerErrorCount` | `1` | `0` | Counts Worker exceptions during Bedrock, SQS, or RDS calls |

![Configure CloudWatch Metric Filters in namespace ExamMaker/Dev](/images/5-Workshop/5.6-CloudWatch-And-SNS/14.2.png)

---

### 3. Configure & Verify 10 CloudWatch Alarms

#### Complete Set of 10/10 Standard CloudWatch Alarms (`Period = 300s`)

All 10 alarms route notifications to the `exammaker-dev-alerts` SNS Topic. Pay special attention to **`Treat missing data`**:
- For **`exammaker-dev-worker-heartbeat`**, set **`Treat missing data = breaching`** (if the Worker crashes and stops logging altogether, missing heartbeat datapoints over 5 minutes must trigger `ALARM`).
- For error-counting alarms (`Api5xxCount`, `WorkerErrorCount`, `StuckRunningJobs`), set **`Treat missing data = notBreaching`** so that during healthy operation (zero error logs emitted), the alarms remain in `OK` state rather than getting stuck in `INSUFFICIENT_DATA`.

| # | Alarm Name | Namespace & Dimension | Threshold Condition (`Period = 300s`) | Statistic | Treat Missing Data |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **1** | `exammaker-dev-worker-heartbeat` | `ExamMaker/Dev` | `WorkerHeartbeat < 1` over 5 minutes (`1/1` datapoint) | `Sum` | **`breaching`** |
| **2** | `exammaker-dev-worker-errors` | `ExamMaker/Dev` | `WorkerErrorCount >= 3` errors over 5 minutes | `Sum` | `notBreaching` |
| **3** | `exammaker-dev-api-5xx` | `ExamMaker/Dev` | `Api5xxCount >= 5` HTTP 5xx responses over 5 minutes | `Sum` | `notBreaching` |
| **4** | `exammaker-dev-worker-stuck-jobs` | `ExamMaker/Dev` | `StuckRunningJobs > 0` stuck jobs over 5 minutes | `Sum` | `notBreaching` |
| **5** | `exammaker-dev-ec2-cpu-high` | `AWS/EC2` (`InstanceId = <EC2_INSTANCE_ID>`) | `CPUUtilization > 80%` for 10 minutes (`2/2` datapoints) | `Average` | `notBreaching` |
| **6** | `exammaker-dev-ebs-stalled-io` | `AWS/EBS` (`VolumeId = <EBS_VOLUME_ID>`) | `VolumeStalledIOCheck > 0` on the root EBS volume | `Maximum` | `notBreaching` |
| **7** | `exammaker-dev-rds-connections-high` | `AWS/RDS` (`DBInstanceIdentifier = exammaker-dev-pg`) | `DatabaseConnections > 50` concurrent connections | `Average` | `notBreaching` |
| **8** | `exammaker-dev-rds-storage-low` | `AWS/RDS` (`DBInstanceIdentifier = exammaker-dev-pg`) | `FreeStorageSpace < 2,147,483,648` bytes (`2 GB`) | `Minimum` | `notBreaching` |
| **9** | `exammaker-dev-sqs-dlq-depth` | `AWS/SQS` (`QueueName = exammaker-dev-ai-jobs-dlq`) | `ApproximateNumberOfMessagesVisible > 0` messages in DLQ | `Maximum` | `notBreaching` |
| **10** | `exammaker-dev-sqs-oldest-msg` | `AWS/SQS` (`QueueName = exammaker-dev-ai-jobs`) | `ApproximateAgeOfOldestMessage > 600` seconds (10 minutes) | `Maximum` | `notBreaching` |

![Verify all 10/10 CloudWatch Alarms in OK state](/images/5-Workshop/5.6-CloudWatch-And-SNS/15.png)

---

### 4. Verification via AWS CLI

```bash
# Run the automated verification script for SNS, Log Group, 4 Metric Filters & 10 Alarms
./infra/cloudwatch/verify-cloudwatch.sh

# Or inspect all 10 CloudWatch Alarms directly
aws cloudwatch describe-alarms \
  --alarm-name-prefix exammaker-dev- \
  --region ap-southeast-1 \
  --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold,MissingData:TreatMissingData}' \
  --output table
```

{{% notice tip %}}
**Operational Excellence & Observability Cost Control:**
- Enforcing **7-day log retention** on `/exammaker/dev/app` and provisioning **10/10 Standard Alarms** (`Period = 300s`) keeps total CloudWatch costs (logs, custom metrics, and alarms) within the **\$1.50/month (\$3.00/2 months)** budget allowance defined in `context.md`.
- Explicitly pairing `TreatMissingData = breaching` on the `WorkerHeartbeat` alarm with `notBreaching` on error-count alarms prevents false `INSUFFICIENT_DATA` states while guaranteeing immediate alerting if the Worker process dies.
{{% /notice %}}
