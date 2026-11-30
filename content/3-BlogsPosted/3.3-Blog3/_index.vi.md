---
title: "Blog 3: Giới thiệu AI Exam Maker: Sinh Câu hỏi bằng AI và Quản lý Đề thi trên AWS"
menuTitle: "Blog 3: Giới thiệu AI Exam Maker: Sinh Câu hỏi bằng AI và Quản lý Đề thi trên AWS"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## 1. Bối cảnh & Bài toán chuẩn bị đề thi

Chuẩn bị một đề thi không chỉ đơn giản là viết câu hỏi. Giáo viên phải chọn đúng chủ đề, cân đối mức độ nhận thức, kiểm tra đáp án và phối hợp rà soát trong tổ bộ môn. Khi câu hỏi và đề thi nằm rải rác ở nhiều tệp riêng lẻ, việc tái sử dụng nội dung và xác định phiên bản đã duyệt trở nên rất khó khăn.

Trí tuệ nhân tạo tạo sinh (Generative AI) có thể tăng tốc khâu soạn nháp câu hỏi, nhưng đầu ra vẫn cần kiểm tra kỹ lưỡng vì câu hỏi sinh ra có thể chứa đáp án sai, lời giải không khớp hoặc lệch mục tiêu học tập.

Nhóm chúng tôi xây dựng **AI Exam Maker** nhằm kết nối việc soạn nháp bằng AI với một quy trình chuẩn bị đề thi có kiểm soát: sinh câu hỏi, ngân hàng câu hỏi tái sử dụng, duyệt câu hỏi, quản lý phiên bản đề thi, công bố và xuất đề dành cho giáo viên THPT Việt Nam. Dự án được phát triển trong chương trình FCJ/FCAJ với **ngân sách 200 USD AWS Credit**, định hình trực tiếp kiến trúc triển khai và các cơ chế kiểm soát tiêu thụ AI.

---

## 2. Thiết kế kiến trúc: Cách AI Exam Maker vận hành

AI Exam Maker kết hợp static frontend, .NET 10 API, background worker bất đồng bộ và PostgreSQL, bao phủ toàn bộ quy trình từ sinh câu hỏi đến công bố và xuất đề thi.

![Kiến trúc AWS của AI Exam Maker đánh số 1–16](/images/3-BlogsPosted/3.3-Blog3/ai-exam-maker-aws-numbered.png)

*Hình 1. Kiến trúc AI Exam Maker triển khai tại AWS Asia Pacific (Singapore).*

Kiến trúc gồm 5 thành phần cốt lõi:

- **Phục vụ Static Frontend:** Frontend xây dựng bằng Next.js App Router, TypeScript và Tailwind CSS theo dạng static export. Nginx trên EC2 phục vụ trực tiếp các tệp tĩnh và chuyển tiếp `/api/*` tới .NET API giúp web và API dùng chung một tên miền. Amazon S3 lưu các gói release phục vụ triển khai.
- **Xác thực & Phân quyền:** Amazon Cognito xử lý đăng nhập. Backend API xác thực access token và kiểm tra vai trò, tổ bộ môn, trạng thái kích hoạt trong PostgreSQL kèm quyền sở hữu tài nguyên và trạng thái quy trình.
- **Backend & Lưu trữ bền vững:** ASP.NET Core Web API (.NET 10) và Entity Framework Core xử lý nghiệp vụ và lưu trữ. API và .NET Worker dùng chung một EC2 instance; Amazon RDS PostgreSQL chạy Single-AZ trong Private Subnet.
- **Sinh câu hỏi AI bất đồng bộ:** API khởi tạo job và gửi mã job vào Amazon SQS. Worker gọi Amazon Bedrock, kiểm tra đầu ra và lưu câu hỏi dưới dạng nháp (`draft`). Frontend poll trạng thái job từ API; cơ chế retry có giới hạn và Dead-Letter Queue đảm bảo khả năng phục hồi lỗi.
- **Triển khai & Kiểm soát vận hành:** CI/CD dùng GitHub Actions với OIDC và SSM Run Command, không dùng Access Key dài hạn và không mở SSH. SSM Parameter Store cung cấp cấu hình nhạy cảm, IAM giới hạn quyền tối thiểu, còn CloudWatch Alarms kết nối Amazon SNS gửi cảnh báo qua email.

Người dùng truy cập qua tên miền trỏ về Elastic IP của EC2, với Nginx xử lý HTTPS bằng chứng chỉ Let's Encrypt. Để phù hợp ngân sách demo $200, hệ thống chủ động không dùng CDN, ALB, NAT Gateway hay Multi-AZ — đây là đánh đổi có kiểm soát cần cân nhắc lại khi nâng lên production quy mô lớn.

---

## 3. Hành trình quy trình: Từ câu hỏi AI đến đề thi chính thức

**Bước 1 — Cấu hình yêu cầu sinh câu hỏi**
Giáo viên chọn môn học, khối lớp, chương, dạng câu hỏi, mức độ nhận thức và ghi chú bổ sung. Trước khi nhận yêu cầu, API kiểm tra quyền và hạn ngạch ngày (**10 request/người dùng/ngày, tối đa 10 câu/request**); Worker cũng kiểm tra trần token cá nhân và toàn hệ thống **trước mỗi lần gọi model**. Giao diện hiển thị cảnh báo không nhập dữ liệu cá nhân hoặc tài liệu bản quyền do inference profile `global.*` của Bedrock có thể định tuyến xử lý ngoài Singapore.

**Bước 2 — Xử lý tác vụ ở nền (Background Processing)**
API lưu job và gửi message vào SQS. Worker nhận khóa job, gọi Bedrock, kiểm tra schema đầu ra và lưu kết quả. Do SQS có thể giao trùng message, Worker áp dụng cơ chế claim lũy đẳng và ràng buộc cơ sở dữ liệu để tránh xử lý hoặc ghi trùng.

**Bước 3 — Rà soát câu hỏi AI sinh ra**
Mọi câu hỏi AI đều bắt đầu ở trạng thái `draft`. Hệ thống tự động lọc bỏ câu hỏi trùng lặp trong lô vừa sinh và trùng với ngân hàng câu hỏi cùng môn/chương. Giáo viên phải tự kiểm tra nội dung, công thức toán và bấm xác nhận **"Đã rà soát" ("Reviewed")** trước khi gửi duyệt. Hệ thống hỗ trợ thêm bước **thẩm định đáp án độc lập** bằng một lần gọi model khác (áp dụng cho **trắc nghiệm, đúng/sai, trả lời ngắn**; tự luận do giáo viên tự đánh giá).

**Bước 4 — Duyệt câu hỏi trong tổ bộ môn**
Tổ trưởng bộ môn duyệt hoặc trả lại kèm góp ý. Người dùng không được tự duyệt nội dung của mình; nếu tác giả là tổ trưởng, một tổ trưởng khác cùng bộ môn (hoặc quản trị viên) sẽ duyệt thay. Câu hỏi được duyệt sẽ sẵn sàng tái sử dụng trong toàn tổ bộ môn.

**Bước 5 — Ghép đề & Nộp duyệt phiên bản đề thi**
Giáo viên chọn câu hỏi từ ngân hàng để ghép đề. Trước khi nộp duyệt, **mọi câu hỏi trong đề đều phải ở trạng thái đã duyệt (`approved`)**. Khi nộp, nội dung phiên bản được đóng băng thành snapshot bất biến để các chỉnh sửa sau này trên câu hỏi gốc không làm thay đổi âm thầm đề đang duyệt.

**Bước 6 — Công bố & Xuất đề thi**
Quản trị viên công bố phiên bản đã duyệt thành bản chính thức (**mỗi đề thi chỉ có tối đa 1 phiên bản `published` tại một thời điểm**). Chỉ các phiên bản `submitted`, `approved` hoặc `published` mới được phép xuất PDF (qua chức năng in trình duyệt kết hợp KaTeX cho công thức toán). Đề học sinh được tạo từ **whitelist các trường cho phép**, loại bỏ hoàn toàn đáp án và lời giải; tài liệu đáp án được phục vụ ở luồng riêng theo phân quyền.

---

## 4. Thách thức kỹ thuật & Các đánh đổi thiết kế

- **Giữ đầu ra AI dưới sự kiểm soát của con người:** Kết hợp kiểm tra schema, lọc trùng tự động, tùy chọn thẩm định đáp án độc lập, bắt buộc giáo viên rà soát và tổ trưởng phê duyệt.
- **Bảo toàn tính toàn vẹn của đề thi:** Tách biệt duyệt câu hỏi, duyệt đề và công bố; dùng snapshot bất biến cho phiên bản đã nộp và quy tắc 1 bản công bố duy nhất.
- **Bảo vệ nội dung riêng tư & chống lộ đáp án:** Phân quyền theo vai trò, tổ bộ môn, quyền sở hữu, trạng thái ở backend kết hợp xuất đề học sinh theo whitelist trường dữ liệu.
- **Xử lý retry không sinh dữ liệu trùng:** Kết hợp claim job lũy đẳng, ràng buộc unique trong DB, retry có giới hạn và DLQ.
- **Cân bằng khả năng gọi model và vị trí dữ liệu:** Minh bạch phạm vi định tuyến của profile `global.*` trên Bedrock bằng cảnh báo trực tiếp trên giao diện.
- **Kiểm soát chi phí trong hạ tầng gọn nhẹ:** Dùng chung EC2 cho API & Worker và RDS Single-AZ giúp giảm chi phí cố định; hạn ngạch request, trần token và AWS Budgets kiểm soát chặt ngân sách $200.

---

## 5. Bài học rút ra cho kỹ sư Cloud & Ứng dụng

1. **Sinh nội dung bằng AI cần quy trình trách nhiệm rõ ràng:** Soạn nháp, rà soát, duyệt độc lập, quản lý phiên bản và công bố đều có vai trò riêng biệt.
2. **Xử lý bất đồng bộ cần quy tắc phục hồi tường minh:** Hàng đợi tách rời tác vụ AI khỏi request tương tác, nhưng đòi hỏi cơ chế xử lý lũy đẳng khi nhận trùng hoặc retry.
3. **Bảo mật bao gồm cả phân quyền lẫn cách cấu tạo dữ liệu đầu ra:** Kiểm soát quyền cấp tài nguyên kết hợp whitelist khi xuất đề giúp triệt tiêu nguy cơ lộ đáp án.
4. **Mọi lựa chọn hạ tầng cần minh bạch sự đánh đổi:** Hạ tầng gọn tối ưu ngân sách demo nhưng cần ghi rõ giới hạn về tính sẵn sàng và vùng xử lý dữ liệu.

Hướng mở rộng tiếp theo gồm sinh câu hỏi từ tài liệu tải lên, tự động tạo đề từ ma trận (blueprint), sinh nhiều mã đề và xuất tệp DOCX.

---

### Tài liệu tham khảo & Bài đăng

- **Link bài đăng cộng đồng:** [Facebook AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2351215095643449/)
- **Kho mã nguồn:** [AI Exam Bank project repository](https://github.com/flwndyy/new-ai-exam-maker.git)
- **AWS Docs:** [Amazon SQS Standard Queue Delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- **AWS Docs:** [AWS Budgets Alerts and Actions](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html)
