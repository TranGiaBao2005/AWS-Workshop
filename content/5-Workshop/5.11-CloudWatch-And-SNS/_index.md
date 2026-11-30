---
title : "Amazon SNS Alerts & CloudWatch Monitoring Setup"
date : 2024-01-01
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

With the infrastructure (**RDS `5.5`**, **SQS `5.6`**, **EC2 & EBS `5.9`**) and application services (**API & Worker `5.10`**) running and streaming telemetry, we now configure a proactive monitoring and alerting stack at **\$0/month** (100% within AWS Free Tier): an SNS Topic (`exammaker-dev-alerts`), a 7-day CloudWatch Log Group (`/exammaker/dev/app`) with 4 Metric Filters, and **10/10 Standard CloudWatch Alarms**.

{{% notice info %}}
**Why Section `5.11` Is Ordered After `5.5 (RDS)`, `5.6 (SQS)`, `5.9 (EC2)`, and `5.10 (CI/CD App)`:**
The 10 CloudWatch Alarms bind directly to the `DBInstanceIdentifier` of RDS (`exammaker-dev-pg`), `QueueName` of SQS (`exammaker-dev-ai-jobs` & `dlq`), `InstanceId` / `VolumeId` of EC2 & EBS, and the 4 Custom Metrics extracted from `/exammaker/dev/app` logs emitted by the deployed API and Worker.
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
2. Select **Protocol:** `Email` and enter the engineering team email addresses (**4 email subscribers**).
3. Click **Confirm subscription** in each confirmation email so the status transitions to `Confirmed`.

![Subscribe engineering emails to the SNS topic](/images/5-Workshop/5.6-CloudWatch-And-SNS/13.2.png)

---

### 2. Create 7-Day Log Group & 4 Metric Filters

#### Step 1: Create `/exammaker/dev/app` Log Group with 7-Day Retention

1. Open **Amazon CloudWatch → Logs → Log groups → Create log group**.
2. Configure:
  * *Log group name:* `/exammaker/dev/app`
  * *Retention setting:* `1 week (7 days)` _(keeps log storage well under the 5 GB free tier cap)_
  * *Log class:* `Standard`

![Create CloudWatch Log Group /exammaker/dev/app with 7-day retention](/images/5-Workshop/5.6-CloudWatch-And-SNS/14.png)

#### Step 2: Create 4 Metric Filters Under Namespace `ExamMaker/Dev`

Inside `/exammaker/dev/app`, open **Metric filters → Create metric filter** to publish 4 operational metrics into namespace `ExamMaker/Dev` (`Metric value = 1`, `Unit = Count`):

1. **`exammaker-dev-api-5xx-filter`** → Metric: `Api5xxCount` (tracks HTTP 5xx server errors from the backend API)
2. **`exammaker-dev-worker-heartbeat-filter`** → Metric: `WorkerHeartbeat` (verifies the background AI Worker process is alive)
3. **`exammaker-dev-worker-stuck-jobs-filter`** → Metric: `StuckRunningJobs` (detects jobs stuck in `Running` state)
4. **`exammaker-dev-worker-errors-filter`** → Metric: `WorkerErrorCount` (counts unhandled Worker exceptions during Bedrock / RDS calls)

![Configure CloudWatch Metric Filters in namespace ExamMaker/Dev](/images/5-Workshop/5.6-CloudWatch-And-SNS/14.2.png)

---

### 3. Configure & Verify 10 CloudWatch Alarms

#### Complete Set of 10/10 Standard CloudWatch Alarms (`Period = 300s` — Free Tier \$0)

All 10 alarms route notifications to the `exammaker-dev-alerts` SNS Topic across both application and infrastructure metrics:

1. `exammaker-dev-worker-heartbeat`: `WorkerHeartbeat < 1` over 5 minutes (fires if the Worker service stops emitting heartbeats)
2. `exammaker-dev-worker-errors`: `WorkerErrorCount >= 3` errors over 5 minutes
3. `exammaker-dev-api-5xx`: `Api5xxCount >= 5` HTTP 5xx responses over 5 minutes
4. `exammaker-dev-ebs-stalled-io`: `VolumeStalledIOCheck > 0` stalled I/O events on root EBS volume `vol-00d35c09d093a2927`
5. `exammaker-dev-worker-stuck-jobs`: `StuckRunningJobs > 0` stuck jobs over 5 minutes
6. `exammaker-dev-rds-connections-high`: `DatabaseConnections > 50` connections on `exammaker-dev-pg`
7. `exammaker-dev-sqs-dlq-depth`: `ApproximateNumberOfMessagesVisible > 0` messages in `exammaker-dev-ai-jobs-dlq`
8. `exammaker-dev-sqs-oldest-msg`: `ApproximateAgeOfOldestMessage > 600s` (10 minutes) in `exammaker-dev-ai-jobs`
9. `exammaker-dev-ec2-cpu-high`: `CPUUtilization > 80%` for 10 minutes (`2 x 5m`) on `aem-exammaker-ec2`
10. `exammaker-dev-rds-storage-low`: `FreeStorageSpace < 2 GB` (`2,147,483,648` bytes) on `exammaker-dev-pg`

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
  --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold}' \
  --output table
```

{{% notice tip %}}
**\$0/Month Operational Excellence (Free Tier Optimization):**
- Enforcing **7-day log retention** on `/exammaker/dev/app` keeps log storage comfortably below the 5 GB free tier limit.
- Provisioning exactly **10/10 Standard Alarms** (`Period = 300s`) maximizes the 10 free AWS CloudWatch Alarms while covering both application health (API 5xx, Worker Heartbeat, Stuck Jobs) and infrastructure metrics (EC2 CPU, EBS I/O, RDS, SQS DLQ).
{{% /notice %}}
