---
title : "Thiết lập Cảnh báo Amazon SNS & Giám sát CloudWatch"
date : 2024-01-01
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

Sau khi các tài nguyên hạ tầng (**RDS `5.5`**, **SQS `5.6`**, **EC2 & EBS `5.9`**) và ứng dụng (**API & Worker `5.10`**) đã đi vào hoạt động và đẩy log về CloudWatch, trong phần này chúng ta thiết lập hệ thống giám sát và cảnh báo chủ động (dự trù **\$1.50/tháng** hay **\$3.00/2 tháng** trong bảng dự toán `context.md` cho log, metric và alarm): gồm SNS Topic `exammaker-dev-alerts`, CloudWatch Log Group `/exammaker/dev/app` lưu 7 ngày kèm 4 Metric Filters, và đúng **10/10 Standard CloudWatch Alarms**.

{{% notice info %}}
**Tại sao bước `5.11` đặt sau `5.4 (IAM)`, `5.5 (RDS)`, `5.6 (SQS)`, `5.9 (EC2)` và `5.10 (CI/CD App)`?**
Tiến trình ứng dụng trên EC2 cần quyền `logs:CreateLogStream` và `logs:PutLogEvents` từ Instance Profile `aem-exammaker-ec2-role` (**Mục 5.4**) để đẩy log vào `/exammaker/dev/app`. Đồng thời, bộ 10 CloudWatch Alarms cần liên kết trực tiếp với `DBInstanceIdentifier` của RDS (`exammaker-dev-pg`), `QueueName` của SQS (`exammaker-dev-ai-jobs` & `dlq`), `InstanceId` / `VolumeId` của EC2 & EBS, cùng 4 Custom Metrics trích xuất từ Log Group `/exammaker/dev/app`.
{{% /notice %}}

---

### 1. Tạo SNS Topic & Email Subscription

#### Bước 1: Tạo SNS Topic `exammaker-dev-alerts`

1. Mở **Amazon SNS** tại region `ap-southeast-1` → chọn **Topics → Create topic**.
2. Cấu hình:
  * *Type:* `Standard`
  * *Name:* `exammaker-dev-alerts`
  * *Display name:* `ExamMakerAlert` (Max message size: `256` KiB)
3. Bấm **Create topic**.

![Tạo Amazon SNS Topic exammaker-dev-alerts](/images/5-Workshop/5.6-CloudWatch-And-SNS/13.png)

#### Bước 2: Đăng ký Email Subscription cho đội kỹ thuật

1. Trong trang chi tiết topic `exammaker-dev-alerts`, chọn **Create subscription**.
2. Chọn **Protocol:** `Email` và nhập địa chỉ email nhận cảnh báo của đội vận hành.
3. Xác nhận link **Confirm subscription** trong hộp thư đến để chuyển trạng thái sang `Confirmed`.

![Đăng ký Email Subscription cho SNS Topic](/images/5-Workshop/5.6-CloudWatch-And-SNS/13.2.png)

---

### 2. Tạo Log Group 7 Ngày, Đẩy Log từ EC2 & Cấu hình 4 Metric Filters

#### Bước 1: Tạo CloudWatch Log Group `/exammaker/dev/app` lưu giữ 7 ngày

1. Mở **Amazon CloudWatch → Logs → Log groups → Create log group**.
2. Cấu hình:
  * *Log group name:* `/exammaker/dev/app`
  * *Retention setting:* `1 week (7 days)` (giới hạn dung lượng lưu trữ log ngắn ngày để tối ưu chi phí)
  * *Log class:* `Standard`

![Tạo CloudWatch Log Group /exammaker/dev/app với Retention 7 ngày](/images/5-Workshop/5.6-CloudWatch-And-SNS/14.png)

#### Bước 2: Cơ chế Đẩy Log từ Máy chủ EC2 lên `/exammaker/dev/app`

Trên máy chủ `aem-exammaker-ec2` (Amazon Linux 2023), hai dịch vụ systemd `exammaker-api.service` và `exammaker-worker.service` ghi log vận hành có cấu trúc và được chuyển tiếp lên CloudWatch Log Group `/exammaker/dev/app` (sử dụng quyền IAM `logs:CreateLogStream`, `logs:PutLogEvents` đã cấp trong `aem-exammaker-ec2-role` ở **Mục 5.4**):

```bash
# Cài đặt và kích hoạt CloudWatch Agent trên EC2 qua SSM Session Manager
sudo dnf install -y amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
```

#### Bước 3: Tạo 4 Metric Filters vào Namespace `ExamMaker/Dev`

Trong Log Group `/exammaker/dev/app`, chọn tab **Metric filters → Create metric filter** để trích xuất 4 chỉ số vận hành vào namespace `ExamMaker/Dev` (`Unit = Count`):

| Tên Metric Filter | Filter Pattern | Metric Name (`ExamMaker/Dev`) | Metric Value | Default Value | Ý nghĩa vận hành |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`exammaker-dev-api-5xx-filter`** | `"HTTP_5XX"` *(hoặc `{ $.StatusCode >= 500 }`)* | `Api5xxCount` | `1` | `0` | Đếm lỗi HTTP 5xx phát sinh từ tầng `.NET 10 API` |
| **`exammaker-dev-worker-heartbeat-filter`** | `"WORKER_HEARTBEAT"` | `WorkerHeartbeat` | `1` | `0` | Nhịp đập định kỳ xác nhận tiến trình `.NET 10 Worker` đang sống |
| **`exammaker-dev-worker-stuck-jobs-filter`** | `"STUCK_RUNNING_JOB"` | `StuckRunningJobs` | `1` | `0` | Phát hiện job AI bị kẹt ở trạng thái `Running` quá thời gian lease |
| **`exammaker-dev-worker-errors-filter`** | `"WORKER_ERROR"` | `WorkerErrorCount` | `1` | `0` | Đếm ngoại lệ khi Worker gọi Bedrock, SQS hoặc RDS |

![Cấu hình CloudWatch Metric Filters vào namespace ExamMaker/Dev](/images/5-Workshop/5.6-CloudWatch-And-SNS/14.2.png)

---

### 3. Thiết lập & Kiểm tra 10 CloudWatch Alarms

#### Bộ 10/10 Standard CloudWatch Alarms (`Period = 300s`)

Tất cả 10 cảnh báo đều gửi thông báo về SNS Topic `exammaker-dev-alerts`. Đặc biệt lưu ý cấu hình **`Treat missing data`**:
- Với **`exammaker-dev-worker-heartbeat`**, bắt buộc đặt **`Treat missing data = breaching`** (nếu dịch vụ Worker bị sập và ngừng ghi log, việc không có điểm dữ liệu trong 5 phút phải kích hoạt trạng thái `ALARM`).
- Với các alarm đếm sự kiện lỗi (`Api5xxCount`, `WorkerErrorCount`, `StuckRunningJobs`), bắt buộc đặt **`Treat missing data = notBreaching`** để khi hệ thống hoạt động bình thường (không có dòng log lỗi nào xuất hiện), alarm vẫn giữ trạng thái `OK` thay vì bị treo ở `INSUFFICIENT_DATA`.

| STT | Tên Alarm | Namespace & Dimension | Điều kiện Ngưỡng (`Period = 300s`) | Statistic | Treat Missing Data |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **1** | `exammaker-dev-worker-heartbeat` | `ExamMaker/Dev` | `WorkerHeartbeat < 1` trong 5 phút (`1/1` datapoint) | `Sum` | **`breaching`** |
| **2** | `exammaker-dev-worker-errors` | `ExamMaker/Dev` | `WorkerErrorCount >= 3` lỗi trong 5 phút | `Sum` | `notBreaching` |
| **3** | `exammaker-dev-api-5xx` | `ExamMaker/Dev` | `Api5xxCount >= 5` lỗi HTTP 5xx trong 5 phút | `Sum` | `notBreaching` |
| **4** | `exammaker-dev-worker-stuck-jobs` | `ExamMaker/Dev` | `StuckRunningJobs > 0` job bị treo trong 5 phút | `Sum` | `notBreaching` |
| **5** | `exammaker-dev-ec2-cpu-high` | `AWS/EC2` (`InstanceId = <EC2_INSTANCE_ID>`) | `CPUUtilization > 80%` trong 10 phút (`2/2` datapoints) | `Average` | `notBreaching` |
| **6** | `exammaker-dev-ebs-stalled-io` | `AWS/EBS` (`VolumeId = <EBS_VOLUME_ID>`) | `VolumeStalledIOCheck > 0` trên ổ EBS gốc | `Maximum` | `notBreaching` |
| **7** | `exammaker-dev-rds-connections-high` | `AWS/RDS` (`DBInstanceIdentifier = exammaker-dev-pg`) | `DatabaseConnections > 50` kết nối đồng thời | `Average` | `notBreaching` |
| **8** | `exammaker-dev-rds-storage-low` | `AWS/RDS` (`DBInstanceIdentifier = exammaker-dev-pg`) | `FreeStorageSpace < 2,147,483,648` bytes (`2 GB`) | `Minimum` | `notBreaching` |
| **9** | `exammaker-dev-sqs-dlq-depth` | `AWS/SQS` (`QueueName = exammaker-dev-ai-jobs-dlq`) | `ApproximateNumberOfMessagesVisible > 0` message trong DLQ | `Maximum` | `notBreaching` |
| **10** | `exammaker-dev-sqs-oldest-msg` | `AWS/SQS` (`QueueName = exammaker-dev-ai-jobs`) | `ApproximateAgeOfOldestMessage > 600` giây (10 phút) | `Maximum` | `notBreaching` |

![Xác nhận 10/10 CloudWatch Alarms ở trạng thái OK](/images/5-Workshop/5.6-CloudWatch-And-SNS/15.png)

---

### 4. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động cho SNS, Log Group, 4 Metric Filters & 10 Alarms
./infra/cloudwatch/verify-cloudwatch.sh

# Hoặc kiểm tra trạng thái 10 CloudWatch Alarms
aws cloudwatch describe-alarms \
  --alarm-name-prefix exammaker-dev- \
  --region ap-southeast-1 \
  --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold,MissingData:TreatMissingData}' \
  --output table
```

{{% notice tip %}}
**Tối ưu Vận hành & Chi phí Giám sát (Operational Excellence & Cost Control):**
- Đặt **Retention = 7 ngày** cho Log Group `/exammaker/dev/app` và thiết kế vừa khít **10/10 Standard Alarms** (`Period = 300s`) giúp giữ toàn bộ chi phí CloudWatch (log, custom metric và alarm) trong mức dự trù **\$1.50/tháng (\$3.00/2 tháng)** theo đúng bảng dự toán `context.md`.
- Phân biệt rõ `TreatMissingData = breaching` cho alarm nhịp đập (`WorkerHeartbeat`) và `notBreaching` cho các alarm đếm lỗi giúp hệ thống cảnh báo chính xác 100% mà không bị báo giả hoặc kẹt ở `INSUFFICIENT_DATA`.
{{% /notice %}}
