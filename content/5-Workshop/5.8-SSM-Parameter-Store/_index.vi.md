---
title : "Quản trị Cấu hình Tập trung với SSM Parameter Store"
date : 2024-01-01
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

Sau khi đã khởi tạo xong **S3 Buckets (`5.4`)**, **RDS PostgreSQL 16 (`5.5`)**, **SQS & DLQ (`5.6`)** và **Amazon Cognito (`5.7`)**, trong phần này chúng ta gom toàn bộ các thông số kết nối, URL, định danh và thông tin bí mật của các dịch vụ trên vào **AWS Systems Manager Parameter Store** ở phân tầng **Standard (\$0/tháng)** — cam kết không hardcode secret trong mã nguồn và không lưu file `.env` nhạy cảm trên máy chủ EC2.

{{% notice info %}}
**Tại sao bước `5.8` đặt sau `5.4 → 5.7` và đứng trước `5.9 (EC2)`?**
Hệ thống Parameter Store cần lưu chính xác **Endpoint & mật khẩu của RDS (`5.5`)**, **Queue URL của SQS (`5.6`)**, **`UserPoolId` & `ClientId` của Cognito (`5.7`)** và **tên Bucket của S3 (`5.4`)**. Khi máy chủ **EC2 (`5.9`)** khởi chạy ứng dụng `.NET 10 API` và `.NET 10 Worker`, ứng dụng sẽ tự động đọc toàn bộ cấu hình từ nhánh `/exammaker/dev/*` vào bộ nhớ.
{{% /notice %}}

---

### 1. Khởi tạo Tham số Cấu hình Chuẩn

#### Bước 1: Tạo tham số theo cấu trúc đường dẫn `/exammaker/dev/*`

1. Mở **AWS Systems Manager → Application Management → Parameter Store → Create parameter**.
2. Cấu hình tham số mẫu `/exammaker/dev/Bedrock/ModelId` (cho phép ứng dụng .NET 10 nạp tự động vào `IConfiguration` lúc khởi động):
  * *Name:* `/exammaker/dev/Bedrock/ModelId`
  * *Description:* `Active Bedrock inference profile ID (Claude Haiku 4.5 for dev, Claude Sonnet 4.6 for demo)`
  * *Tier:* `Standard` (tối đa 10.000 parameters, kích thước ≤ 4 KB, chi phí **\$0**)

![Tạo tham số /exammaker/dev/Bedrock/ModelId ở Tier Standard](/images/5-Workshop/5.5-SSM-Parameter-Store/11.png)

#### Bước 2: Chọn Type (`String` / `SecureString`) & Giá trị

* *Type:* `String` (đối với các biến nhạy cảm như chuỗi kết nối và mật khẩu DB, chọn **`SecureString`** kèm KMS key mặc định `alias/aws/ssm` — chi phí **\$0**).
* *Data type:* `text`
* *Value:* `global.anthropic.claude-haiku-4-5-20251001-v1:0` (chuyển sang `global.anthropic.claude-sonnet-4-6` khi demo mà không cần sửa mã nguồn).
* Bấm **Create parameter**.

![Cấu hình Type String và giá trị Bedrock ModelId](/images/5-Workshop/5.5-SSM-Parameter-Store/11.2.png)

---

### 2. Kiểm tra Danh sách Tham số Phân tách 2 Nhánh Bảo mật

#### Kiểm tra danh sách `My parameters` trên AWS Console & AWS CLI

Hệ thống được nạp đầy đủ bộ tham số phân tách thành **2 nhánh phân quyền độc lập** (33 tham số tại thời điểm khởi tạo ban đầu, và **34 tham số** trên môi trường vận hành hiện tại sau khi bổ sung thêm tham số cấu hình ứng dụng):
- **31–32 tham số ứng dụng** dưới nhánh **`/exammaker/dev/*`** (kết nối RDS, Cognito `ap-southeast-1_<POOL_ID>`, SQS `exammaker-dev-ai-jobs`, S3, Bedrock, hạn ngạch AI & giới hạn tần suất) — cấp quyền đọc (`ssm:GetParametersByPath`) cho `aem-exammaker-ec2-role`.
- **2 tham số mật khẩu quản trị vận hành (`SecureString`)** cô lập riêng dưới nhánh **`/exammaker-ops/dev/*`** để máy chủ EC2 runtime hoàn toàn không thể đọc được mật khẩu admin gốc của cơ sở dữ liệu.

Các thông số kiểm soát chi phí AI quan trọng được khóa chặt trong SSM:
* *Hạn ngạch AI (`AiQuota`):*
  - `JobsPerUserPerDay = 10` · `MaxQuestionsPerJob = 10`
  - `TokensPerUserPerDay = 100,000` · `SystemTokensPerDay = 500,000`
  - `MaxNoteLength = 1,000` · `MaxAttempts = 3`
* *Giới hạn tần suất (`AiRateLimit`):*
  - `PermitLimit = 5` requests / `Window = 00:01:00` (1 phút)

![Xác nhận danh sách tham số trên SSM Parameter Store](/images/5-Workshop/5.5-SSM-Parameter-Store/12.png)

---

### 3. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động kiểm tra bộ tham số SSM
./infra/ssm/verify-ssm.sh

# Đếm số tham số dưới nhánh ứng dụng /exammaker/dev/ (hiện tại: 32 tham số)
aws ssm get-parameters-by-path \
  --path "/exammaker/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'

# Đếm số tham số mật khẩu vận hành dưới /exammaker-ops/dev/ (hiện tại: 2 tham số)
aws ssm get-parameters-by-path \
  --path "/exammaker-ops/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'
```

{{% notice tip %}}
**Bảo mật Quyền tối thiểu (Least Privilege):**
- Tách riêng 2 mật khẩu quản trị DB sang nhánh `/exammaker-ops/dev/*` giúp `aem-exammaker-ec2-role` chỉ được phép đọc `/exammaker/dev/*`, hoàn toàn không lộ mật khẩu admin ngay cả khi ứng dụng gặp sự cố.
- Lưu toàn bộ tham số ở phân tầng **Standard** và dùng KMS key mặc định `alias/aws/ssm` giữ chi phí quản trị cấu hình ở mức **\$0/tháng**.
{{% /notice %}}
