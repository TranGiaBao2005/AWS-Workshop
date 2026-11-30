---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Khu vực tổng hợp các bài viết phân tích, chia sẻ kiến thức chuyên sâu về công nghệ đám mây AWS được công bố chính thức trên cộng đồng [AWS Study Group - First Cloud Journey](https://www.facebook.com/groups/awsstudygroupfcj).

---

### [3.1. Blog 1: Giới thiệu AWS Continuum for Code Vulnerabilities](3.1-Blog1/)

- **Nguồn bài viết gốc:** [AWS News Blog (22/10/2026)](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/)
- **Tác giả:** Esra Kayabali (Principal Solutions Architect tại AWS)
- **Minh chứng bài đăng cộng đồng:** [Xem bài viết trên nhóm Facebook AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2319591015472524/)
- **Tóm tắt nội dung:** Bài viết giới thiệu dịch vụ bảo mật tự chủ **AWS Continuum for code vulnerabilities** vừa chính thức phát hành rộng rãi (GA) ngày 22/10/2026. Đây là bước đột phá mang tính thời đại trong lĩnh vực DevSecOps, kết hợp Đồ thị Ngữ cảnh (Context Graph) giữa mã nguồn và cấu hình hạ tầng AWS thực tế để loại bỏ báo động giả, tự động chạy kịch bản thử nghiệm tấn công (Proof-of-Concept) trong Sandbox biệt lập để chứng minh tính khả thi của lỗ hổng, và tự động dùng Frontier AI viết code mở **Pull Request (PR)** vá lỗi trên GitHub/GitLab. Đảm bảo an toàn tuyệt đối với cơ chế phê duyệt tối thượng thuộc về con người (Human-in-the-loop).

---

### [3.2. Blog 2: Khi chưa có CloudFront: Phương án Triển khai Dự phòng với S3, Systems Manager và EC2](3.2-Blog2/)

- **Tác giả nhóm:** Đội ngũ phát triển AI Exam Maker (First Cloud AI Journey).
- **Tóm tắt nội dung:** Phân tích kiến trúc triển khai static frontend dự phòng khi chưa thể sử dụng CloudFront theo luồng `GitHub Actions → Amazon S3 → AWS Systems Manager → Amazon EC2 → Nginx`, sử dụng GitHub OIDC không Access Key dài hạn, kiểm tra SHA-256 checksum và chuyển đổi/rollback an toàn bằng symlink `current`.

---

### [3.3. Blog 3: Giới thiệu AI Exam Maker: Sinh Câu hỏi bằng AI và Quản lý Đề thi trên AWS](3.3-Blog3/)

- **Tác giả nhóm:** Đội ngũ phát triển AI Exam Maker (First Cloud AI Journey).
- **Minh chứng bài đăng cộng đồng:** [Xem bài viết trên nhóm Facebook AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2351215095643449/)
- **Tóm tắt nội dung:** Giới thiệu kiến trúc và quy trình vận hành nền tảng **AI Exam Maker** trên AWS (`ap-southeast-1`) trong ngân sách 200 USD Credit — kết hợp Next.js static export, .NET 10 API & Worker, Amazon RDS PostgreSQL 16, Amazon SQS + DLQ, Amazon Bedrock và quy trình rà soát/phê duyệt đề thi cấp tổ bộ môn.
