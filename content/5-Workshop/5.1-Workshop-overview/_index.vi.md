---
title : "Tổng quan, Kiến trúc & Chi phí"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

### 1. Bối cảnh & Mục tiêu bài toán (Problem Statement & Scope)

Việc biên soạn câu hỏi trắc nghiệm và đề thi định kỳ tại các trường học / trung tâm đào tạo hiện vẫn tốn nhiều thời gian thủ công, khó kiểm soát quy trình duyệt chéo giữa Giáo viên – Tổ trưởng bộ môn – Quản trị viên, và dễ phát sinh sai sót về định dạng hoặc chất lượng câu hỏi.

**AI Exam Maker** giải quyết trực tiếp bài toán này bằng một nền tảng đám mây trên **AWS (`ap-southeast-1`)** cho phép:
- **Phân quyền 3 cấp rõ ràng (`admin`, `head`, `teacher`)** qua **Amazon Cognito** (tắt tự đăng ký để kiểm soát chặt tài khoản nội bộ).
- **Sinh câu hỏi tự động bất đồng bộ bằng Generative AI (Amazon Bedrock — Claude Haiku 4.5 / Claude Sonnet 4.6)** thông qua hàng đợi **Amazon SQS + Dead-Letter Queue**, đảm bảo giao diện web không bị treo khi tác vụ AI mất 15–45 giây.
- **Vận hành an toàn, tiết kiệm chi phí:** không mở cổng SSH 22, không dùng Access Key dài hạn (triển khai CI/CD qua GitHub OIDC + SSM Run Command), cơ sở dữ liệu cô lập hoàn toàn trong Private Subnet, giám sát tập trung 10 CloudWatch Alarms và kiểm soát trần chi phí **$200.00/Quý**.

---

### 2. Kiến trúc hệ thống & Luồng dữ liệu (Architecture & Data Flow)

![Sơ đồ kiến trúc AWS của hệ thống AI Exam Maker](/images/5-Workshop/5.1-Workshop-overview/ai-exam-maker-architecture.jpg)

*Hình 1. Sơ đồ kiến trúc AWS tổng thể của hệ thống AI Exam Maker tại `ap-southeast-1` (Singapore).*

#### Luồng hoạt động End-to-End (Data Flow)
1. **Xác thực người dùng (Frontend SPA → Cognito):** Người dùng truy cập `https://app.khaothiai.xyz/` (tên miền trỏ bản ghi `A` về Elastic IP của EC2, **Nginx** xử lý HTTPS bằng Let's Encrypt và phục vụ trực tiếp Next.js Static Export), đăng nhập qua **Amazon Cognito** (`exammaker-dev-users`, luồng OAuth 2.0 Authorization Code + PKCE) và nhận JWT chứa nhóm quyền (`admin` / `head` / `teacher`).
2. **Tiếp nhận yêu cầu API (Frontend → EC2 Backend .NET 10):** Trình duyệt gửi request kèm JWT tới máy chủ backend **`aem-exammaker-ec2`** (`t4g.small` gắn Elastic IP `aem-exammaker-eip`) trong VPC **`aem-demo-vpc`** (`10.20.0.0/16`). Backend nạp cấu hình runtime từ **SSM Parameter Store** (`/exammaker/dev/*`) và đọc/ghi dữ liệu nghiệp vụ xuống **Amazon RDS PostgreSQL 16** (`exammaker-dev-pg`) nằm trong 2 Private Subnets (`10.20.11.0/24`, `10.20.12.0/24`) qua cổng TCP `5432`.
3. **Xử lý tác vụ AI bất đồng bộ (API → SQS → Worker → Amazon Bedrock):** Khi giáo viên yêu cầu sinh đề/câu hỏi bằng AI, Backend kiểm tra hạn ngạch (`AiQuota`: 10 jobs/user/ngày, `AiRateLimit`: 5 req/phút) rồi đẩy job vào hàng đợi **`exammaker-dev-ai-jobs`**. Tiến trình Worker dùng Long Polling (`20s`) nhận job, gọi **Amazon Bedrock** (Claude Haiku 4.5 / Sonnet 4.6), thẩm định đầu ra và lưu kết quả vào PostgreSQL. Job lỗi quá `3` lần tự động chuyển sang **`exammaker-dev-ai-jobs-dlq`**.
4. **Giám sát, Cảnh báo & CI/CD:** Toàn bộ log ứng dụng đẩy về **CloudWatch Log Group** (`/exammaker/dev/app`, giữ 7 ngày) kèm 4 Metric Filters và **10 CloudWatch Alarms** báo về **SNS Topic** (`exammaker-dev-alerts`). Mã nguồn từ GitHub Actions xác thực qua **OIDC IAM Roles** (`aem-github-*-deploy-role`), đẩy gói build lên **`aem-dev-backend-artifacts-9d07a0f131`** và tự động deploy qua **SSM Run Command**.

---

### 3. Lý do lựa chọn dịch vụ (AWS Well-Architected Alignment)

| Tầng hệ thống | Dịch vụ AWS lựa chọn | Lý do lựa chọn & Tối ưu Well-Architected |
| :--- | :--- | :--- |
| **Định danh & RBAC** | Amazon Cognito (`Essentials`) | Miễn phí ≤ 10.000 MAU, hỗ trợ OAuth 2.0 PKCE & Groups (`admin`, `head`, `teacher`), tắt Self-registration chống spam Bedrock. |
| **Compute & API** | Amazon EC2 (`t4g.small`, ARM64) | Chip Graviton tiết kiệm ~20% so với x86; quản trị qua SSM Session Manager không cần mở cổng 22 SSH; không cần ALB/NAT Gateway. |
| **Cơ sở dữ liệu** | Amazon RDS PostgreSQL 16 (`db.t4g.micro`) | Quản lý tự động (backup 3 ngày, mã hóa KMS `aws/rds` $0, ép SSL), cô lập 100% trong Private Subnets (`Public access = No`). |
| **Xử lý bất đồng bộ** | Amazon SQS + DLQ (`Standard`) | Tách rời tác vụ AI chạy lâu (15–45s) khỏi HTTP API; Long Polling `20s` + Visibility Timeout `300s`, nằm trọn trong Free Tier 1M req/tháng. |
| **Generative AI** | Amazon Bedrock (`Claude Haiku 4.5 / Sonnet 4.6`) | Gọi API Serverless trả tiền theo token, không tốn chi phí thuê GPU cố định; đổi model linh hoạt qua SSM Parameter Store. |
| **Cấu hình & Bí mật** | SSM Parameter Store (`Standard`) | Quản lý tập trung 33 tham số (31 app + 2 ops secrets), chi phí **$0/tháng**, không hardcode mật khẩu. |
| **Giám sát & Chi phí** | CloudWatch (10 Alarms), SNS, AWS Budgets | Vừa khít 10/10 alarms miễn phí, Log Retention 7 ngày, AWS Budgets $200/Quý đo trên `Unblended costs` với 4 ngưỡng cảnh báo. |

---

### 4. Bảng dự toán & tối ưu chi phí (Cost Estimation — AWS Pricing Calculator)

Dự toán chi phí vận hành môi trường Dev/Demo tại **`ap-southeast-1` (Singapore)** (kiểm chứng bằng [AWS Pricing Calculator](https://calculator.aws/)):

| Dịch vụ AWS | Cấu hình triển khai | Chi phí ước tính / tháng | Ghi chú tối ưu |
| :--- | :--- | :---: | :--- |
| **Amazon EC2** | `t4g.small` (2 vCPU, 2 GiB RAM) + `30 GiB gp3` | ~$17.50 | Dùng chip ARM64 Graviton; tắt máy ngoài giờ demo giảm thêm 50–60%. |
| **Elastic IP (Public IPv4)** | 1 địa chỉ (`aem-exammaker-eip`, $0.005/giờ) | ~$3.65 | Giải phóng ngay sau demo (xem Mục 5.11). |
| **Amazon RDS PostgreSQL** | `db.t4g.micro` Single-AZ + `20 GiB gp3` + 3-day backup | ~$16.80 | Tắt Multi-AZ & Extended Support; backup nằm trong 20 GB miễn phí. |
| **Amazon Bedrock** | Claude Haiku 4.5 (dev) / Sonnet 4.6 (demo) | ~$5.00 – $15.00 | Giới hạn cứng `AiQuota` (`500,000` tokens/ngày toàn hệ thống). |
| **Amazon S3** | 2 buckets (`frontend` + `backend-artifacts`, Lifecycle 30 ngày) | ~$0.50 | Tự động xóa artifact cũ sau 30 ngày. |
| **Cognito, SQS, SSM, SNS, CloudWatch, IAM, Budgets** | Essentials ≤ 10k MAU, Long Polling 20s, Standard Tier, 10 Alarms, 7-day logs | **$0.00** | Thiết kế nằm trọn trong **AWS Free Tier**. |
| **NAT Gateway / Load Balancer** | **0 NAT Gateways, 0 Load Balancers** | **$0.00** | Tiết kiệm >$50/tháng so với kiến trúc NAT + ALB truyền thống. |
| **TỔNG ƯỚC TÍNH** | **Toàn bộ hạ tầng AI Exam Maker** | **~$43 – $53 / tháng** | **~$130 – $160 / Quý — luôn nằm an toàn dưới trần ngân sách `$200.00/Quý`!** |
