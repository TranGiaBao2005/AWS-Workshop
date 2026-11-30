---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Triển khai Hạ tầng AWS cho Hệ thống AI Exam Maker

#### Tổng quan

Trong bài Workshop này, chúng ta thiết kế, triển khai, kiểm thử và dọn dẹp trọn vẹn hạ tầng đám mây trên **AWS (`ap-southeast-1` — Singapore)** cho nền tảng tạo và quản lý ngân hàng câu hỏi / đề thi tự động bằng AI (**AI Exam Maker**), tuân thủ **AWS Well-Architected Framework** (bảo mật quyền tối thiểu _Least Privilege_, không dùng NAT Gateway, không mở cổng SSH 22, không dùng Access Key dài hạn) trong trần ngân sách **$200.00/Quý**.

#### Cấu trúc nội dung Workshop (chuẩn FCAJ)

1. [5.1. Tổng quan, Kiến trúc & Chi phí (Overview, Architecture & Cost)](5.1-Workshop-overview/)
2. [5.2. Điều kiện tiên quyết (Prerequisites)](5.2-Prerequisites/)
3. [5.3. Thiết lập Amazon Cognito (User Pool, SPA PKCE & 3 Groups)](5.3-Cognito/)
4. [5.4. Thiết lập Cơ sở dữ liệu Amazon RDS PostgreSQL 16](5.4-RDS-PostgreSQL/)
5. [5.5. Thiết lập Hàng đợi Amazon SQS & Dead-Letter Queue](5.5-SQS-And-DLQ/)
6. [5.6. Quản trị Cấu hình Tập trung với SSM Parameter Store](5.6-SSM-Parameter-Store/)
7. [5.7. Thiết lập Cảnh báo Amazon SNS & Giám sát CloudWatch](5.7-CloudWatch-And-SNS/)
8. [5.8. Kiểm soát Chi phí với AWS Budgets ($200/Quý)](5.8-AWS-Budgets/)
9. [5.9. Thiết lập Phân quyền IAM Roles & S3 Artifact Bucket cho CI/CD](5.9-IAM-And-S3-CD/)
10. [5.10. Kiểm thử, Đo lường & Minh chứng Demo (Testing, Validation & Live Demo)](5.10-Testing-And-Demo/)
11. [5.11. Bằng chứng mạng và bảo mật nền tảng (Foundation Network & Security Evidence)](5.11-foundation-network/)
12. [5.12. EC2, EBS, Elastic IP và SSM Runtime (EC2, EBS, Elastic IP & SSM Runtime)](5.12-ec2-ssm-runtime/)
13. [5.13. Domain, S3 và kiến trúc phân phối (Domain, S3 & Delivery Architecture)](5.13-domain-s3-delivery/)
14. [5.14. GitHub OIDC và bằng chứng CI/CD (GitHub OIDC & CI/CD Evidence)](5.14-github-oidc-cicd/)
15. [5.15. Xác thực và kiểm tra Cognito (Cognito Authentication & Verification)](5.15-cognito-auth-verification/)
16. [5.16. Dọn dẹp tài nguyên (Clean up)](5.16-Cleanup/)
