---
title : "Thiết lập IAM Roles, GitHub OIDC & S3 Artifact Buckets"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

Trong phần này, chúng ta thiết lập nền tảng định danh bảo mật và kho lưu trữ gói cài đặt (Artifact Storage) trước khi khởi tạo máy chủ và ứng dụng: gồm **GitHub OIDC Identity Provider** (`token.actions.githubusercontent.com`), **3 IAM Roles** (`aem-*`) theo chuẩn **Least Privilege** (không dùng Access Key dài hạn, không mở SSH port 22) và **2 S3 Buckets riêng tư** (`aem-dev-backend-artifacts-9d07a0f131` & `exam-maker-frontend-cloudmiracle`).

{{% notice info %}}
**Tại sao phải thiết lập IAM Roles & S3 Buckets ở mục `5.4`?**
Máy chủ **EC2 (`5.9`)** cần gắn Instance Profile **`aem-exammaker-ec2-role`** ngay khi khởi tạo để kết nối với **SSM Fleet Manager**, đọc cấu hình từ **SSM Parameter Store (`5.8`)**, gọi **SQS (`5.6`) / Bedrock** và tải gói release từ **2 S3 Buckets** này. Đồng thời, tên bucket cũng cần có sẵn để khai báo vào SSM Parameter Store và pipeline CI/CD (`5.10`).
{{% /notice %}}

---

### 1. Thiết lập GitHub OIDC Identity Provider (Zero Static Access Keys)

Để loại bỏ hoàn toàn việc lưu AWS Access Key / Secret Key tĩnh trên GitHub, chúng ta cấu hình liên kết danh tính **OpenID Connect (OIDC)** giữa GitHub Actions và AWS IAM:

1. Mở **AWS IAM → Access management → Identity providers → Add provider**.
2. Cấu hình thông số OIDC chuẩn của GitHub Actions:
   * *Provider type:* `OpenID Connect`
   * *Provider URL:* `https://token.actions.githubusercontent.com`
   * *Audience:* `sts.amazonaws.com`
3. Bấm **Add provider** và xác nhận provider `token.actions.githubusercontent.com` đã xuất hiện trong danh sách:

![Xác nhận GitHub OIDC Identity Provider trên AWS IAM](/images/5.14_1-oidc-provider.png)

*Hình 5.4-1. IAM Identity Providers hiển thị `token.actions.githubusercontent.com`.*

---

### 2. Thiết lập 3 IAM Roles (`aem-*`) theo Nguyên tắc Least Privilege

Mở **AWS IAM → Roles** và lọc theo tiền tố `aem-` để khởi tạo và kiểm tra đầy đủ **3 IAM Roles** chuyên biệt của dự án:

1. **`aem-exammaker-ec2-role`** *(Trusted entity: `AWS Service: ec2.amazonaws.com`)*:
   - Gắn AWS managed policy **`AmazonSSMManagedInstanceCore`** để vận hành máy chủ qua **SSM Session Manager & Run Command** mà không cần mở cổng 22 SSH.
   - Các inline policies giới hạn quyền tối thiểu (Least Privilege): chỉ cho phép nhận/xóa message trên hàng đợi SQS (`exammaker-dev-ai-jobs`), gọi 2 inference profiles của Amazon Bedrock (`Claude Haiku 4.5` & `Claude Sonnet 4.6`), xác thực Cognito, chỉ đọc SSM Parameter Store dưới nhánh ứng dụng `/exammaker/dev/*` (cô lập khỏi nhánh `/exammaker-ops/dev/*`) và tải gói release từ S3 Artifact Buckets.
2. **`aem-github-backend-deploy-role`** *(Trusted entity: `Web identity: token.actions.githubusercontent.com`)*:
   - Khóa chặt điều kiện Trust Policy vào repository của dự án và nhánh `main` để đẩy gói build `.NET 10` (`linux-arm64`) lên S3 bucket `aem-dev-backend-artifacts-9d07a0f131` và kích hoạt triển khai tự động qua **SSM Run Command**.
3. **`aem-github-frontend-deploy-role`** *(Trusted entity: `Web identity: token.actions.githubusercontent.com`)*:
   - Khóa chặt điều kiện Trust Policy vào repository và nhánh `main` để tải gói build Next.js Static Export (`out/`) kèm mã kiểm tra SHA-256 lên S3 bucket `exam-maker-frontend-cloudmiracle` và kích hoạt **SSM Run Command** cập nhật symlink `current` cho Nginx trên EC2.

![Kiểm tra danh sách 3 IAM Roles aem-* trên AWS IAM](/images/5.14_2-iam-roles.png)

*Hình 5.4-2. Danh sách 3 IAM Roles tiền tố `aem-` gồm 1 EC2 runtime role và 2 GitHub OIDC deploy roles.*

![Chi tiết 3 IAM Roles aem-* với Trusted entities tương ứng](/images/5-Workshop/5.8-IAM-And-S3-CD/18.png)

*Hình 5.4-3. Đối chiếu Trusted entities (`AWS Service: ec2` và `OIDC token.actions.githubusercontent.com`).*

---

### 3. Khởi tạo 2 S3 Artifact Buckets Riêng tư (Backend & Frontend)

Hệ thống sử dụng 2 S3 Buckets riêng tư tại region **`ap-southeast-1`** để lưu trữ tập trung các gói phát hành có đánh phiên bản (hỗ trợ triển khai lặp lại và rollback tức thì):
* **`aem-dev-backend-artifacts-9d07a0f131`**: Lưu trữ gói release của `.NET 10 API`, `.NET 10 Worker` và `EF Core migration bundle`.
* **`exam-maker-frontend-cloudmiracle`**: Lưu trữ gói đóng gói bản build tĩnh của `Next.js` (`out/`).

#### Bước 1: Tạo S3 Bucket tại `ap-southeast-1`

1. Mở **Amazon S3 → Create bucket**.
2. Cấu hình thông tin định danh cho từng bucket:
   * *AWS Region:* `Asia Pacific (Singapore) ap-southeast-1`
   * *Bucket type:* `General purpose` · **Namespace:** `Global namespace`
   * *Bucket name:* `aem-dev-backend-artifacts-9d07a0f131` (và tương tự cho `exam-maker-frontend-cloudmiracle`).

![Khởi tạo S3 Bucket aem-dev-backend-artifacts-9d07a0f131 tại ap-southeast-1](/images/5-Workshop/5.8-IAM-And-S3-CD/19.png)

*Hình 5.4-4. Khởi tạo S3 Artifact Bucket tại region `ap-southeast-1`.*

#### Bước 2: Bật Block All Public Access, SSE-S3 & Lifecycle 30 Ngày

* *Object Ownership:* `ACLs disabled (recommended)` (`Bucket owner enforced`).
* *Block Public Access:* Bật **`Block all public access = Enabled`** 100% (chỉ cho phép truy cập thông qua IAM Roles của dự án).
* *Default encryption:* `Server-side encryption with Amazon S3 managed keys (SSE-S3)` (**\$0**).
* *Lifecycle rule:* Tự động xóa các gói artifact bản build cũ sau **`30 days`** để tránh tích lũy dung lượng lưu trữ vượt hạn mức miễn phí.

![Cấu hình ACLs disabled, Block all public access và mã hóa SSE-S3](/images/5-Workshop/5.8-IAM-And-S3-CD/19.2.png)

*Hình 5.4-5. Bảo mật S3 Bucket với Block all public access và mã hóa mặc định SSE-S3.*

#### Bước 3: Kiểm tra danh sách 2 S3 Artifact Buckets của dự án

Trong giao diện **Amazon S3 → General purpose buckets**, xác nhận cả 2 bucket **`aem-dev-backend-artifacts-9d07a0f131`** và **`exam-maker-frontend-cloudmiracle`** đã sẵn sàng tại `ap-southeast-1`:

![Danh sách S3 Buckets của dự án gồm kho lưu trữ Frontend và Backend artifacts](/images/5.13_1-s3-buckets.png)

*Hình 5.4-6. Danh sách S3 Buckets hiển thị kho lưu trữ gói cài đặt Frontend và Backend tại `ap-southeast-1`.*

---

### 4. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động cho IAM Roles & S3 Artifact Bucket
./infra/deploy/verify-backend-cd.sh

# Kiểm tra GitHub OIDC Identity Provider
aws iam list-open-id-connect-providers

# Kiểm tra 3 IAM Roles tiền tố aem-
aws iam list-roles --query 'Roles[?starts_with(RoleName, `aem-`)].RoleName'

# Kiểm tra 2 S3 Artifact Buckets của dự án
aws s3api list-buckets --query 'Buckets[?contains(Name, `aem`) || contains(Name, `exam-maker`)].Name'
```

{{% notice tip %}}
**Zero Long-Lived Credentials & Lưu trữ Artifact An toàn:**
- Toàn bộ máy chủ EC2 và pipeline GitHub Actions đều dùng **IAM Role / OIDC Token ngắn hạn**, loại bỏ 100% rủi ro rò rỉ khóa tĩnh.
- Cả 2 S3 Buckets đều khóa **Block All Public Access**, mã hóa **SSE-S3 (\$0)** và chỉ cho phép truy cập nội bộ qua `aem-exammaker-ec2-role` và 2 deploy roles.
{{% /notice %}}
