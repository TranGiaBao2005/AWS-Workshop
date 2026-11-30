---
title: "Kiến trúc Phân phối Domain HTTPS (Nginx) & Pipeline CI/CD"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

Sau khi đã có **GitHub OIDC & 2 S3 Artifact Buckets (`5.4`)**, **RDS (`5.5`)**, **SQS (`5.6`)**, **Cognito (`5.7`)**, **SSM Parameter Store (`5.8`)** và **máy chủ EC2 `aem-exammaker-ec2` đã Online trên SSM (`5.9`)**, trong phần này (hợp nhất O4, O5, O6, O7) chúng ta hoàn thiện luồng phân phối HTTPS qua **Nginx & Certbot** cho tên miền `app.<your-domain>` và kích hoạt pipeline **GitHub Actions CI/CD** tự động triển khai Frontend/Backend xuống EC2 qua S3 & SSM Run Command.

---

### 1. Tổng quan Kiến trúc Phân phối & CI/CD Đang Vận hành

| Hạng mục | Cấu hình thực tế đang chạy | Minh chứng & Cơ chế |
| :--- | :--- | :--- |
| **Điểm vào HTTPS (Entry Point)** | `https://app.<your-domain>/` trỏ DNS `A` về Elastic IP `<ELASTIC_IP>` | Nginx + Let's Encrypt (Certbot) trên `aem-exammaker-ec2` (`docs/aws-o4-domain-https.md`) |
| **Kho lưu trữ gói cài đặt (S3)** | `aem-dev-frontend-artifacts-<unique-suffix>` (Frontend) & `aem-dev-backend-artifacts-<unique-suffix>` (Backend) | 2 S3 Buckets riêng tư tại `ap-southeast-1` (đã tạo ở Mục 5.4) |
| **Tự động hóa CI/CD** | `GitHub Actions → S3 → SSM Run Command → EC2` | Xác thực OIDC qua `aem-github-frontend-deploy-role` & `aem-github-backend-deploy-role` |
| **Kiểm toàn vẹn & Rollback** | Kiểm tra mã băm `SHA-256` trước khi giải nén; trỏ symlink `current` | Giữ lại tối đa **5 bản release** gần nhất trên EC2 để rollback tức thì |
| **Quyết định bỏ CloudFront** | Không dùng CloudFront / ALB / Route 53 Hosted Zone | Tối ưu ngân sách \$200 và giảm độ phức tạp vận hành cho môi trường demo |

---

### 2. Cấu hình Domain, Nginx Reverse Proxy & HTTPS (Let's Encrypt) trên EC2

1. **Cấu hình DNS:** Trỏ bản ghi `A` của tên miền **`app.<your-domain>`** trực tiếp về địa chỉ Elastic IP **`<ELASTIC_IP>`** (`aem-exammaker-eip` đã gắn cho EC2 ở Mục 5.9).
2. **Cài đặt Nginx & Certbot trên `aem-exammaker-ec2` (qua SSM Session Manager):**
   - **Cổng `80` (HTTP):** Xử lý ACME challenge cho Certbot và tự động chuyển hướng (`301 Redirect`) toàn bộ truy cập sang HTTPS.
   - **Cổng `443` (HTTPS):** Nginx kết thúc kết nối SSL/TLS (TLS termination) bằng chứng chỉ Let's Encrypt kèm hook tự động gia hạn:
     - Các request tới **`/`** được phục vụ trực tiếp từ thư mục symlink **`/var/www/exammaker-frontend/current`** chứa bản build tĩnh Next.js (`out/`).
     - Các request tới **`/api/*`** được Nginx reverse-proxy nội bộ vào dịch vụ **`exammaker-api.service`** (.NET 10 API chạy tại `http://127.0.0.1:5000`).

#### Mẫu cấu hình Nginx (`/etc/nginx/conf.d/exammaker.conf`)

```nginx
server {
    listen 80;
    server_name app.<your-domain>;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name app.<your-domain>;

    ssl_certificate     /etc/letsencrypt/live/app.<your-domain>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.<your-domain>/privkey.pem;

    root /var/www/exammaker-frontend/current;
    index index.html;

    # Phục vụ Next.js Static Export (trailingSlash: true)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Reverse proxy toàn bộ request /api/* vào .NET 10 API nội bộ
    location /api/ {
        proxy_pass         http://127.0.0.1:5000/api/;
        proxy_http_version 1.1;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

![Máy chủ EC2 aem-exammaker-ec2 đóng vai trò Delivery Host phục vụ HTTPS qua Nginx](/images/5.12_2-ec2-instance-overview.png)

*Hình 5.10-1. Máy chủ `aem-exammaker-ec2` đóng vai trò Origin & HTTPS Delivery Host hiện tại.*

{{% notice info %}}
**Ghi nhận quyết định kiến trúc (Không sử dụng CloudFront trong bản triển khai hiện tại):**
Trong tài liệu repository (`docs/aws-o4-domain-https.md` & `docs/aws-o7-frontend-cicd.md`), nhóm chủ động không sử dụng Amazon CloudFront trong kiến trúc vận hành hiện tại. Do đó, trên tài khoản AWS không phát sinh CloudFront Distribution, ACM Certificate hay Route 53 Hosted Zone trả phí — toàn bộ lưu lượng HTTPS đi thẳng vào Nginx trên EC2 và các gói release vẫn được lưu trữ bền vững, có đánh phiên bản trên 2 S3 Buckets riêng tư.
{{% /notice %}}

---

### 3. Vận hành Pipeline GitHub Actions CI/CD (Backend & Frontend)

Khi có commit mới được đẩy hoặc merge vào nhánh **`main`**, các workflows trên **GitHub Actions** sẽ tự động thực thi:

1. **Xác thực OIDC không khóa tĩnh:** Workflow yêu cầu token ngắn hạn từ `token.actions.githubusercontent.com` qua action `aws-actions/configure-aws-credentials@v4` để assume role **`aem-github-backend-deploy-role`** hoặc **`aem-github-frontend-deploy-role`** (đã cấu hình ở Mục 5.4):

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - name: Configure AWS credentials via GitHub OIDC
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::<AWS_ACCOUNT_ID>:role/aem-github-frontend-deploy-role
      aws-region: ap-southeast-1
```

2. **Đóng gói & Đẩy Artifact lên S3:**
   - **Frontend Workflow:** Chạy build Next.js Static Export ra thư mục `out/`, nén gói release kèm tệp mã băm **`SHA-256`** và tải lên S3 bucket **`aem-dev-frontend-artifacts-<unique-suffix>`**.
   - **Backend Workflow:** Biên dịch `.NET 10 API`, `.NET 10 Worker` cho kiến trúc `linux-arm64` cùng `EF Core migration bundle` và tải lên S3 bucket **`aem-dev-backend-artifacts-<unique-suffix>`**.

![Hai kho S3 Buckets lưu trữ gói phát hành Frontend và Backend](/images/5.13_1-s3-buckets.png)

*Hình 5.10-2. Hai S3 Buckets riêng tư lưu trữ các gói release có đánh phiên bản của Frontend và Backend.*

3. **Kích hoạt Triển khai qua SSM Run Command:**
   - Sau khi tải gói cài đặt lên S3 thành công, GitHub Actions gọi **AWS Systems Manager Run Command (`AWS-RunShellScript`)** xuống máy chủ `aem-exammaker-ec2`.
   - Máy chủ EC2 tải gói release từ S3 về, đối chiếu mã băm **SHA-256**, giải nén vào thư mục phiên bản mới, chạy migration CSDL (đối với Backend), khởi động lại `exammaker-api.service` / `exammaker-worker.service` và chuyển đổi nguyên tử (atomic switch) symlink **`current`** sang bản phát hành mới mà không gây gián đoạn dịch vụ.

![Lịch sử thực thi thành công của các workflows CI/CD trên GitHub Actions](/images/5.14_3-actions-runs.png)

*Hình 5.10-3. Lịch sử GitHub Actions xác nhận các workflows CI, Deploy Backend và Deploy Frontend chạy thành công trên nhánh `main`.*

---

### 4. Cơ chế Khôi phục Tức thì (Atomic Rollback)

Thay vì ghi đè trực tiếp vào thư mục web đang chạy hoặc xóa sạch các bản cũ, quy trình triển khai giữ lại các gói artifact trên S3 và duy trì tối đa **5 bản release gần nhất** trên đĩa EBS của EC2:
- Nếu bản phát hành mới gặp lỗi kiểm tra SHA-256 hoặc lỗi health check sau khi khởi động, script triển khai lập tức giữ nguyên (hoặc trỏ ngược) symlink `current` về phiên bản hoạt động ổn định liền trước và reload dịch vụ chỉ trong vài giây.

{{% notice tip %}}
**Checklist hoàn tất Bước 5.10:**
1. Tên miền `https://app.<your-domain>/` phản hồi HTTPS hợp lệ qua Nginx/Certbot trên Elastic IP `<ELASTIC_IP>`.
2. Các gói release Frontend và Backend được lưu trữ an toàn trong 2 S3 Buckets riêng tư.
3. GitHub Actions thực thi thành công cả 2 luồng deploy qua OIDC & SSM Run Command mà không dùng bất kỳ AWS Access Key tĩnh nào.
{{% /notice %}}
