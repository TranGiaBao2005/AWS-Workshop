---
title: "Blog 2: Khi chưa có CloudFront: Phương án Triển khai Dự phòng với S3, Systems Manager và EC2"
menuTitle: "Blog 2: Khi chưa có CloudFront: Phương án Triển khai Dự phòng với S3, Systems Manager và EC2"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Amazon CloudFront thường là lựa chọn tiêu chuẩn để phân phối static frontend nhanh và ổn định. Tuy nhiên trong môi trường mới, việc khởi tạo distribution có thể bị trì hoãn do giới hạn quyền, cấu hình DNS/HTTPS, hạn mức tài khoản hoặc nhu cầu kiểm thử nhanh. Một luồng triển khai thay thế hiệu quả là:

**GitHub Actions → Amazon S3 → AWS Systems Manager → Amazon EC2 → Nginx → người dùng**

Amazon S3 lưu trữ các gói release có đánh phiên bản; EC2 tải gói được chọn về và phục vụ website qua Nginx — đảm bảo bản build không chỉ nằm duy nhất trên máy chủ.

![Sơ đồ triển khai frontend dự phòng qua GitHub Actions, S3, Systems Manager, EC2 và HTTPS](/images/3-BlogsPosted/3.2-Blog2/architecture.jpg)

*Hình 1. Quy trình build, lưu trữ artifact và triển khai frontend qua S3, Systems Manager và EC2 (HTTPS được cấu hình tại điểm vào phía người dùng).*

---

## 1. Tại sao cần phương án dự phòng?

Dù CloudFront mang lại lợi thế cache tại edge giúp giảm độ trễ và tải origin, việc áp dụng có thể chưa thực hiện được ngay khi:
- Nhóm chưa có quyền tạo/cập nhật CloudFront distribution.
- DNS hoặc chứng chỉ HTTPS chưa sẵn sàng.
- Kết nối truy cập giữa CloudFront và S3 origin chưa được thiết lập.
- Cần triển khai kiểm thử nhanh trong trần ngân sách hoặc giới hạn tài khoản hiện tại.

EC2 kết hợp Nginx đóng vai trò tuyến tạm thời nhưng vẫn giữ trọn khả năng build tự động, chạy HTTPS và rollback an toàn khi bản phát hành mới gặp lỗi.

---

## 2. Vai trò của từng thành phần

| Thành phần | Trách nhiệm |
| :--- | :--- |
| **GitHub Actions** | Build mã nguồn frontend và đóng gói bản release. |
| **Amazon S3** | Lưu trữ từng gói artifact trong bucket riêng tư (private). |
| **GitHub OIDC & IAM** | Cấp thông tin xác thực AWS tạm thời cho workflow, loại bỏ Access Key dài hạn. |
| **AWS Systems Manager Run Command** | Gửi lệnh triển khai xuống EC2 mà không cần mở cổng SSH cho GitHub Actions. |
| **EC2 & IAM instance profile** | Tải gói build, kiểm tra checksum, giải nén và kích hoạt bản mới. |
| **Nginx** | Phục vụ tệp HTML, CSS, JavaScript của bản release đang hoạt động. |
| **Symlink `current`** | Trỏ trực tiếp tới thư mục bản release đang phục vụ. |

Người dùng cuối không cần quyền truy cập S3; EC2 chỉ cần quyền đọc đúng prefix artifact cần thiết. Systems Manager chỉ phụ trách luồng quản trị và triển khai, không thay thế điểm truy cập công khai của website.

---

## 3. Luồng triển khai Frontend

- **Bước 1 — Build:** GitHub Actions cài dependencies và build ra thư mục tĩnh (ví dụ `out/`).
- **Bước 2 — Đóng gói:** Nén thành `frontend.tar.gz` kèm tệp mã kiểm tra `frontend.tar.gz.sha256` để EC2 phát hiện lỗi tải thiếu hoặc sai lệch dữ liệu.
- **Bước 3 — Tải lên S3:** Lưu cả hai tệp theo `release-id` duy nhất (kết hợp commit SHA, GitHub Run ID và Run Attempt để không ghi đè bản cũ):

```text
frontend/releases/<release-id>/frontend.tar.gz
frontend/releases/<release-id>/frontend.tar.gz.sha256
```

- **Bước 4 — Gọi Systems Manager:** Workflow lấy quyền tạm thời qua GitHub OIDC rồi gửi SSM Run Command tới EC2 mục tiêu — không dùng Access Key dài hạn và không mở cổng 22 SSH.
- **Bước 5 — Kích hoạt trên EC2:** Script tải hai tệp, kiểm tra `sha256sum -c`, giải nén vào thư mục release mới, cấp quyền đọc cho Nginx, tạo `current.next`, chuyển đổi symlink `current`, kiểm tra cấu hình & reload Nginx, rồi kiểm thử trang chủ và một tệp tĩnh trong `_next/`.

---

## 4. Tại sao sử dụng symlink `current`?

Giải nén đè trực tiếp lên thư mục đang phục vụ có thể làm hỏng giao diện trong lúc triển khai. Thay vào đó, tách riêng từng phiên bản:

```text
releases/release-1/
releases/release-2/
releases/release-3/
current -> releases/release-3/
```

Nginx luôn đọc từ `current` và chỉ chuyển symlink sau khi bản mới đã tải, kiểm tra checksum và chuẩn bị hoàn tất. Nếu bước kiểm thử sau chuyển đổi thất bại, chỉ cần trỏ `current` về lại bản trước và reload Nginx.

---

## 5. Quản trị qua Systems Manager & Bảo mật với GitHub OIDC

- **Systems Manager:** Điều khiển EC2 không cần khóa SSH hay mở cổng 22. Máy chủ cần chạy SSM Agent, gắn IAM instance profile hợp lệ, có kết nối HTTPS đi ra tới endpoint SSM/S3 và hiển thị trạng thái *Online*.
- **GitHub OIDC:** Cấp token tạm thời khóa chặt vào đúng repository, nhánh/môi trường, prefix S3 và EC2 mục tiêu — loại bỏ hoàn toàn AWS Access Key dài hạn trong GitHub Secrets.

---

## 6. Các lỗi thường gặp & Chiến lược Rollback

| Biểu hiện lỗi | Hạng mục cần kiểm tra |
| :--- | :--- |
| **CSS hoặc JavaScript báo 404** | Kiểm tra `_next/` có trong gói artifact không, Nginx đã trỏ đúng `current` và có quyền đọc tệp chưa. |
| **Sai lệch Checksum** | Kiểm tra tên tệp `.sha256`, tệp nén và `release-id` có thuộc cùng một lần build không. |
| **Run Command không tới được EC2** | Kiểm tra trạng thái *Online*, SSM Agent, instance profile và kết nối mạng tới endpoint. |
| **Lỗi `AssumeRoleWithWebIdentity`** | Kiểm tra OIDC audience, tên repo, nhánh/môi trường và điều kiện trong IAM trust policy. |

**Chiến lược Rollback:** Nếu lỗi xảy ra **trước** khi chuyển symlink, giữ nguyên bản cũ. Nếu lỗi xảy ra **sau** khi chuyển symlink, script tự động trỏ `current` về bản trước đó, reload Nginx và kiểm thử lại.

---

## 7. Đánh đổi thiết kế & Checklist trước triển khai

- **Đánh đổi so với CloudFront:** Dễ kiểm tra trực tiếp trên EC2, triển khai tự động và rollback tường minh không cần SSH; đổi lại EC2 phải luôn bật, nhóm tự vận hành Nginx/HTTPS/log và không có cache edge toàn cầu. Đây là **phương án tạm thời/dự phòng**; khi có CloudFront chỉ cần gắn thêm phía trước mà vẫn giữ nguyên pipeline build & S3.
- **Checklist trước triển khai:**
  - [ ] S3 bucket đặt riêng tư; EC2 chỉ đọc đúng prefix artifact.
  - [ ] IAM Role GitHub OIDC giới hạn chặt theo đúng repo & nhánh.
  - [ ] EC2 ở trạng thái *Online* trên Systems Manager và Nginx đọc được `current`.
  - [ ] Tệp nén và tệp checksum thuộc cùng một `release-id` duy nhất.
  - [ ] Workflow kiểm thử trang chủ + ít nhất 1 tệp tĩnh sau deploy và đã test rollback.
  - [ ] HTTPS phía người dùng đã cấu hình và xác thực hoạt động.

---

## Kết luận

Khi chưa thể dùng CloudFront, sự kết hợp giữa S3, GitHub OIDC, Systems Manager, EC2 và Nginx vẫn đảm bảo một quy trình triển khai frontend tự động, an toàn, có kiểm tra checksum và rollback tức thì bằng symlink.

---

### Tài liệu tham khảo & Bài đăng

- **AWS Docs:** [Uploading objects to Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)
- **AWS Docs:** [AWS Systems Manager Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- **AWS Docs:** [Configure instance permissions for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html)
- **AWS Docs:** [Create VPC endpoints for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
- **GitHub Docs:** [Configuring OIDC in Amazon Web Services](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
