---
title : "Kiểm thử, Đo lường & Minh chứng Demo"
date : 2024-01-01
weight : 13
chapter : false
pre : " <b> 5.13. </b> "
---

Sau khi đã hoàn tất toàn bộ 10 bước thiết lập hạ tầng AWS từ **`5.3` đến `5.12`**, phần này trình bày quy trình nghiệm thu tự động bằng chuỗi lệnh CLI, kiểm thử luồng hoạt động thực tế qua **CloudWatch Logs / Metrics / Alarms**, tổng hợp các bài học xử lý sự cố (*Troubleshooting*) và cung cấp minh chứng sản phẩm chạy thực tế (**Live Demo**).

---

### 1. Nghiệm thu Tự động Toàn bộ Hạ tầng (`5.3` → `5.12`) qua Chuỗi lệnh CLI

Chạy bộ script kiểm chứng tự động từ thư mục gốc mã nguồn (hoặc AWS CloudShell) để xác nhận toàn bộ các dịch vụ từ **VPC/SG (`5.3`), IAM/OIDC/S3 (`5.4`), RDS (`5.5`), SQS (`5.6`), Cognito (`5.7`), SSM (`5.8`), EC2/SSM (`5.9`), CI/CD (`5.10`), CloudWatch/SNS (`5.11`) đến AWS Budgets (`5.12`)** đều trả về **`PASSED`**:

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

### 2. Kiểm thử Luồng Nghiệp vụ & Đo lường Giám sát (End-to-End Validation)

#### A. Kiểm thử xác thực & phân quyền RBAC (Cognito → Nginx → .NET 10 API)
1. Truy cập `https://app.khaothiai.xyz/` và đăng nhập bằng tài khoản `teacher` qua Cognito Managed Login (PKCE).
2. Gửi request kiểm tra sức khỏe hệ thống và xác thực JWT:

```bash
# Kiểm tra Health Endpoint của Backend API qua Nginx HTTPS
curl -i https://app.khaothiai.xyz/api/health

# Kiểm thử truy cập trái phép không có JWT (kỳ vọng trả về HTTP 401 Unauthorized)
curl -i https://app.khaothiai.xyz/api/exams
```

#### B. Kiểm thử luồng sinh câu hỏi AI bất đồng bộ & kịch bản lỗi
1. **Luồng chuẩn (Happy Path):** Giáo viên gửi yêu cầu sinh 5 câu hỏi trắc nghiệm → API trả về `202 Accepted` ngay lập tức → job đi vào hàng đợi **`exammaker-dev-ai-jobs`** → Worker nhận job (Long Polling `20s`), gọi **Amazon Bedrock**, lọc trùng & thẩm định đáp án rồi ghi kết quả vào **`exammaker-dev-pg`** (`exammaker`).
2. **Kiểm thử kịch bản lỗi (Error & Quota Handling):**
   - Gửi quá **`5 requests/phút`** (`AiRateLimit`): Backend chặn kịp thời với mã **`429 Too Many Requests`**.
   - Nếu một job AI gặp lỗi không phục hồi sau **`3` lần thử**, SQS Redrive Policy đẩy message sang **`exammaker-dev-ai-jobs-dlq`**, đồng thời CloudWatch Alarm **`exammaker-dev-sqs-dlq-depth`** kích hoạt gửi email cảnh báo qua SNS Topic **`exammaker-dev-alerts`**.
3. **Kiểm tra Logs & Metrics trên CloudWatch:**
   - Mở **CloudWatch → Log groups → `/exammaker/dev/app`** để xem log cấu trúc JSON từ API & Worker.
   - Mở **CloudWatch → Alarms** kiểm tra trạng thái 10 alarms `exammaker-dev-*`.

---

### 3. Minh chứng Sản phẩm Chạy Thực tế (Live Demo & Video)

* *Đường dẫn sản phẩm thực tế (Live Production / Demo URL):* [https://app.khaothiai.xyz/](https://app.khaothiai.xyz/)
* *Video Demo vận hành thực tế:* *(Cập nhật link YouTube / Google Drive quay màn hình demo End-to-End của nhóm trước khi nộp cổng FCAJ Portal)*

{{% notice warning %}}
**Lưu ý tiêu chuẩn FCAJ:** Đảm bảo link Live Demo hoạt động ổn định hoặc đính kèm video quay toàn bộ luồng (đăng nhập Cognito → sinh câu hỏi AI qua SQS/Bedrock → duyệt câu hỏi & đề thi → xem log CloudWatch) trước khi gửi chấm bài.
{{% /notice %}}

---

### 4. Khó khăn Gặp phải & Bài học Xử lý Sự cố (Troubleshooting & Reflection)

| Vấn đề gặp phải khi triển khai | Nguyên nhân gốc rễ | Giải pháp đã áp dụng |
| :--- | :--- | :--- |
| **Lỗi `redirect_mismatch` khi đăng nhập Cognito từ Next.js** | Next.js Static Export cấu hình `trailingSlash: true`, trong khi Callback URL ban đầu thiếu dấu `/` ở cuối. | Chuẩn hóa toàn bộ Callback URLs thành `.../auth/callback/` trên App Client `exammaker-dev-spa` (Mục 5.7). |
| **Job AI chạy lâu làm timeout kết nối HTTP** | Gọi trực tiếp Amazon Bedrock đồng bộ mất 15–45 giây gây nghẽn thread và timeout phía client. | Chuyển sang kiến trúc bất đồng bộ với **Amazon SQS** (`Visibility timeout = 300s`, `Long Polling = 20s`) + **DLQ** (`maxReceiveCount = 3`) (Mục 5.6). |
| **Chi phí AWS Budgets không nhảy số khi có Credit** | Chọn bộ lọc chi phí sau khi trừ Credit khiến báo cáo luôn hiện `\$0`. | Chuyển sang tổng hợp theo **`Unblended costs`** với 4 ngưỡng cảnh báo (`50%`, `80%`, `100%`, `Forecasted 80%`) (Mục 5.12). |
| **Rủi ro lộ mật khẩu DB & khóa SSH trên EC2** | Quản trị truyền thống dùng SSH key và file `.env` dễ rò rỉ thông tin nhạy cảm. | Chuyển hoàn toàn sang **SSM Session Manager** (Mục 5.9), **GitHub OIDC** (Mục 5.4), và tách riêng `/exammaker-ops/dev/*` trên SSM Parameter Store (Mục 5.8). |
