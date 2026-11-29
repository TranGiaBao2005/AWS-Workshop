---
title : "Tổng quan, Kiến trúc & Chi phí"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

### 1. Giới thiệu AI Exam Maker

**AI Exam Maker** hỗ trợ giáo viên trung học phổ thông Việt Nam soạn câu hỏi và đề thi với sự trợ giúp của AI. Giáo viên chọn môn học, khối lớp, chương, dạng câu hỏi và mức độ nhận thức; nội dung AI sinh ra đi vào quy trình bản nháp (`Draft`) để giáo viên kiểm tra trước khi gửi duyệt và phê duyệt.

Dự án kết hợp **Next.js, ASP.NET Core .NET 10 và PostgreSQL** cùng các dịch vụ AWS, kết nối liền mạch các bước sinh câu hỏi, ngân hàng câu hỏi tái sử dụng, ghép đề, duyệt chéo và xuất đề trong khi vẫn giữ quyền quyết định học thuật thuộc về con người.

Bài Workshop này giải thích chi tiết kiến trúc và quy trình triển khai trong chương trình FCJ/FCAJ, dựa trên [mã nguồn commit `6acd772`](https://github.com/flwndyy/new-ai-exam-maker/blob/6acd772e1a2206689afb78286a713ed7711c39e6) và sơ đồ kiến trúc chính thức của nhóm.

---

### 2. Mục tiêu Workshop

Sau khi hoàn thành các phần thực hành, người đọc có thể:
- Giải thích cách static frontend, API và Worker vận hành cùng nhau trên một máy chủ EC2.
- Phân biệt rõ lưu lượng truy cập web, luồng xử lý AI bất đồng bộ và luồng triển khai CI/CD.
- Trình bày vai trò của Cognito, Security Groups, IAM và SSM Parameter Store.
- Theo dõi quy trình duyệt câu hỏi và phiên bản đề thi, bao gồm bước rà soát của con người và snapshot bất biến.
- Kiểm tra bản phát hành, nhật ký CloudWatch và hạn mức sử dụng AI trong giới hạn ngân sách phát triển/demo.

---

### 3. Kiến trúc AWS

![Sơ đồ kiến trúc AWS của AI Exam Maker đánh số 1–16: Cognito, Nginx, API & Worker trên EC2, SQS, Bedrock, RDS PostgreSQL, Parameter Store, CloudWatch và CI/CD qua S3 & SSM](/images/5-Workshop/5.1-Workshop-overview/ai-exam-maker-aws-numbered.png)

*Hình 1. Sơ đồ kiến trúc AI Exam Maker chính thức của nhóm (đánh số 1–16). EC2 `t4g.small` (ARM64) chạy frontend, API và Worker; RDS PostgreSQL 16 dùng `db.t4g.micro`, Single-AZ.*

Toàn bộ hạ tầng đặt tại **`ap-southeast-1` (Singapore)**. Máy chủ EC2 nằm trong Public Subnet gắn Elastic IP, còn RDS nằm trong Private Subnet. Tên miền ứng dụng trỏ về Elastic IP và Nginx xử lý HTTPS bằng chứng chỉ Let's Encrypt.

| Thành phần | Trách nhiệm trong hệ thống |
| :--- | :--- |
| **VPC, Subnets & Internet Gateway** | Tách biệt lớp truy cập công khai của EC2 khỏi lớp cơ sở dữ liệu riêng tư. |
| **EC2 `t4g.small`, ARM64** | Chạy Nginx, static frontend, .NET API và .NET Worker trên cùng 1 máy chủ gọn nhẹ. |
| **Nginx & Next.js** | Phục vụ bản Next.js static export và proxy `/api/*` vào API nội bộ. Cổng 80 xử lý ACME challenge & chuyển hướng HTTPS; cổng 443 phục vụ ứng dụng. |
| **ASP.NET Core API** | Xác thực người dùng, kiểm tra phân quyền, quản lý câu hỏi/đề thi, kiểm soát hạn ngạch request và tạo AI job. |
| **.NET Worker, SQS & DLQ** | Xử lý job AI tách khỏi HTTP request; quản lý retry, khôi phục và cách ly lỗi. |
| **Amazon Bedrock** | Sinh câu hỏi tự động và tùy chọn thực hiện thẩm định đáp án độc lập. |
| **Amazon RDS PostgreSQL 16** | Lưu người dùng, danh mục, câu hỏi, phiên bản đề thi, snapshot, job và audit log (`db.t4g.micro`, Single-AZ, Private Subnet). |
| **Amazon Cognito** | Cung cấp đăng nhập Authorization Code + PKCE; chỉ quản trị viên cấp tài khoản (tắt self-registration). |
| **S3 & GitHub Actions** | Lưu gói release trên S3 và build/deploy qua IAM Roles xác thực bằng OIDC. |
| **Systems Manager** | Dùng Session Manager quản trị không mở SSH và Run Command để triển khai lên EC2. |
| **Parameter Store & AWS KMS** | Lưu cấu hình & bí mật; bảo vệ `SecureString` bằng mã hóa KMS và quyền giải mã IAM. |
| **CloudWatch & SNS** | Thu thập log & metric, đánh giá 10 alarms và gửi thông báo email cho đội kỹ thuật. |

Bản triển khai hiện tại chủ động không dùng CloudFront, ALB, NAT Gateway hay RDS Multi-AZ để nằm gọn trong ngân sách **200 USD**. Dữ liệu ứng dụng lưu tại Singapore, nhưng profile `global.*` của Bedrock có thể định tuyến xử lý AI sang region khác — giao diện luôn cảnh báo giáo viên không nhập dữ liệu cá nhân hay tài liệu bản quyền vào ô ghi chú AI.

---

### 4. Luồng hoạt động chính của ứng dụng

1. **Đăng nhập:** Cognito xác thực giáo viên; API kiểm tra access token và tài khoản trong DB để xác định vai trò, tổ bộ môn và quyền sở hữu.
2. **Gửi yêu cầu sinh câu hỏi:** Giáo viên chọn tiêu chí; API kiểm tra quyền & hạn ngạch, tạo job `Queued` và gửi `jobId` vào SQS; frontend poll tiến độ.
3. **Sinh câu hỏi:** Worker khóa nhận job để tránh xử lý trùng, kiểm tra trần token trước mỗi lần gọi Bedrock, sau đó phân tích và kiểm tra schema đầu ra.
4. **Lọc trùng & thẩm định:** Tự động loại bỏ câu trùng trong lô hoặc trùng ngân hàng cùng môn/chương. Bước thẩm định đáp án độc lập áp dụng cho trắc nghiệm, đúng/sai và trả lời ngắn (tự luận do giáo viên đánh giá).
5. **Rà soát bản nháp:** Câu hỏi AI lưu ở trạng thái `Draft`; giáo viên kiểm tra nội dung, đáp án, lời giải, đánh dấu đã rà soát rồi gửi duyệt.
6. **Phê duyệt câu hỏi:** Tổ trưởng cùng bộ môn (hoặc quản trị viên) duyệt hoặc trả lại kèm góp ý; tác giả không được tự duyệt nội dung của mình.
7. **Ghép & duyệt đề thi:** Giáo viên nộp phiên bản gồm các câu hỏi đã `Approved`; thao tác nộp đóng băng nội dung thành snapshot bất biến kèm mã băm.
8. **Công bố & xuất đề:** Quản trị viên công bố phiên bản đã duyệt. Quy tắc phân quyền tách riêng đề học sinh khỏi bản đáp án & lời giải; hỗ trợ xuất PDF qua trình duyệt kèm công thức KaTeX.

---

### 5. Triển khai, Vận hành & Tóm tắt Chi phí

**Luồng CI/CD:** `GitHub Actions → S3 → SSM Run Command → EC2 → Nginx`

- Khi có thay đổi trên nhánh `main`, workflow frontend build Next.js ra `out/`, đóng gói kèm checksum SHA-256, tải lên S3 riêng tư và dùng SSM Run Command yêu cầu EC2 tải về, kiểm tra, giải nén và trỏ symlink `current` (giữ tối đa **5 bản release** để rollback nhanh).
- Workflow backend riêng biệt build API & Worker cho `linux-arm64` kèm EF Core migration bundle và triển khai qua S3 & SSM.
- **Dự toán & Kiểm soát chi phí (2 Tháng):** Tổng dự toán hạ tầng & Bedrock là **$101.30 tạm tính + $45.00 dự phòng = $146.30 ≤ $200.00** (~$166.90 nếu chạy EC2/RDS 24/7). Kết hợp hạn ngạch ứng dụng, trần token, AWS Budgets (`50%`, `80%`, `100%`, `Forecasted 80%`) và quy trình dọn dẹp triệt để (Mục 5.11).

---

### 6. Phạm vi, Trạng thái triển khai & Tài liệu tham khảo

Workshop tập trung vào quy trình soạn thảo, duyệt và xuất đề thi trên AWS. Tổ chức thi trực tuyến, nộp bài học sinh và chấm điểm tự động nằm ngoài phạm vi bài này.

- [Ngữ cảnh dự án: phạm vi, quy trình và kiến trúc](https://github.com/flwndyy/new-ai-exam-maker/blob/6acd772e1a2206689afb78286a713ed7711c39e6/docs/context.md)
- [AWS Runbook: mạng, EC2, RDS, DNS và HTTPS](https://github.com/flwndyy/new-ai-exam-maker/blob/6acd772e1a2206689afb78286a713ed7711c39e6/docs/aws-runbook.md)
- [Frontend CI/CD qua S3, SSM và EC2](https://github.com/flwndyy/new-ai-exam-maker/blob/6acd772e1a2206689afb78286a713ed7711c39e6/docs/aws-o7-frontend-cicd.md)
- [Worker sinh câu hỏi, lọc trùng và thẩm định đáp án](https://github.com/flwndyy/new-ai-exam-maker/blob/6acd772e1a2206689afb78286a713ed7711c39e6/backend/src/ExamMaker.Application/Ai/Worker/AiJobProcessor.cs)
- [Quy trình duyệt câu hỏi](https://github.com/flwndyy/new-ai-exam-maker/blob/6acd772e1a2206689afb78286a713ed7711c39e6/docs/a6-question-workflow.md) và [phiên bản đề thi, snapshot & công bố](https://github.com/flwndyy/new-ai-exam-maker/blob/6acd772e1a2206689afb78286a713ed7711c39e6/docs/a7-exam-workflow.md)
