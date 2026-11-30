---
title: "Bản đề xuất: Nền tảng AI Exam Maker trên AWS"
menuTitle: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

> **Kiến trúc AWS Tối ưu Chi phí cho Quy trình Sinh Câu hỏi AI Bất đồng bộ và Phê duyệt Đề thi Cấp Tổ bộ môn**

---

### 1. Tóm tắt điều hành (Executive Summary)

#### 1.1. Giới thiệu
**AI Exam Maker** là ứng dụng web hỗ trợ giáo viên trung học phổ thông Việt Nam soạn thảo đề thi với sự trợ giúp của trí tuệ nhân tạo tạo sinh (Generative AI). Giáo viên chọn môn học, khối lớp, chương, loại câu hỏi, mức độ nhận thức và ghi chú ngắn (tùy chọn); hệ thống tự động sinh câu hỏi nháp ở nền thông qua **Amazon Bedrock**. Các câu hỏi sinh ra được kiểm tra cấu trúc (schema), lọc trùng lặp, tùy chọn thẩm định đáp án độc lập bằng lần gọi model thứ hai và lưu ở trạng thái bản nháp (`draft`) để giáo viên bắt buộc rà soát trước khi gửi duyệt.

Các câu hỏi đã duyệt hình thành ngân hàng câu hỏi dùng chung cho từng tổ bộ môn. Giáo viên lắp ghép đề thi từ ngân hàng đó và quản lý theo từng phiên bản: khi nộp duyệt, nội dung đề thi được đóng băng thành ảnh chụp (snapshot), tổ trưởng bộ môn duyệt nội dung và quản trị viên công bố phiên bản chính thức. Các phiên bản hợp lệ có thể xuất thành bản đề thi dành cho học sinh và bản đáp án tách biệt. Toàn bộ hệ thống vận hành trên AWS trong ngân sách **200 USD** Credit cho phát triển và trình diễn.

#### 1.2. Vai trò người dùng
- **Giáo viên (`teacher`):** Sinh câu hỏi bằng AI trong hạn mức ngày, quản lý câu hỏi/đề thi của mình và gửi duyệt.
- **Tổ trưởng bộ môn (`head`):** Có toàn bộ quyền của giáo viên, đồng thời duyệt câu hỏi và phiên bản đề thi do thành viên khác trong cùng tổ bộ môn tạo ra.
- **Quản trị viên (`admin`):** Quản lý tài khoản, tổ bộ môn, môn học và chương; công bố / gỡ công bố phiên bản đề thi; xem nhật ký kiểm toán (audit log) và mức sử dụng AI; duyệt dự phòng khi không có tổ trưởng khác. Quản trị viên không trực tiếp tạo câu hỏi hay đề thi.

#### 1.3. Phạm vi chức năng
- Đăng nhập qua **Amazon Cognito** (Authorization Code + PKCE), 3 nhóm quyền và phân quyền theo tổ bộ môn.
- Quản trị viên cấp phát tài khoản, tắt hoàn toàn tính năng tự đăng ký (`self sign-up`).
- Sinh câu hỏi AI theo môn học, khối lớp, chương, dạng câu hỏi, mức độ nhận thức và ghi chú giáo viên.
- Xử lý bất đồng bộ qua **Amazon SQS** và Worker riêng biệt kèm polling trạng thái job.
- Kiểm tra cấu trúc đầu ra, lọc câu hỏi trùng lặp và tùy chọn kiểm chứng đáp án độc lập.
- Ngân hàng câu hỏi có luồng trạng thái (`draft`, `submitted`, `approved`, `rejected`, `archived`) và theo dõi phiên bản chỉnh sửa.
- Lắp ghép đề thi, quản lý phiên bản kèm snapshot bất biến, phê duyệt và công bố.
- Xuất bản đề học sinh và bản đáp án riêng biệt (PDF qua trình duyệt, hiển thị công thức toán học bằng KaTeX).
- Audit log cho mọi chuyển trạng thái, theo dõi hạn ngạch & token AI, báo cáo ước tính chi phí.
- Triển khai trên AWS có CI/CD tự động, giám sát CloudWatch, cảnh báo SNS và AWS Budgets.

#### 1.4. Giới hạn phạm vi đề xuất
Giai đoạn này cung cấp môi trường demo tối ưu chi phí trong một AWS Region duy nhất (`ap-southeast-1`). Các tính năng tải tài liệu làm ngữ cảnh AI, tự động tạo đề từ ma trận (blueprint), sinh nhiều mã đề, xuất DOCX, tổ chức thi trực tuyến và chấm điểm tự động nằm ngoài phạm vi MVP. Hệ thống dùng 1 EC2 instance và RDS Single-AZ, không dùng Load Balancer, NAT Gateway hay CDN nên chưa hướng đến độ sẵn sàng cấp production quy mô lớn.

---

### 2. Mục tiêu dự án (Project Goals)

#### 2.1. Mục tiêu tổng quát
Xây dựng ứng dụng web chạy thực tế trên AWS cho phép giáo viên tạo câu hỏi nháp bằng AI, rà soát và phê duyệt trong tổ bộ môn, tổng hợp đề thi có phiên bản và xuất đề thi chính thức trong khi kiểm soát chặt chẽ chi phí AI và an toàn dữ liệu dưới trần **200 USD**.

#### 2.2. Mục tiêu cụ thể
- Sinh câu hỏi nháp bằng Amazon Bedrock qua tác vụ bất đồng bộ không làm treo giao diện web.
- Kiểm tra mọi phản hồi AI theo schema của từng dạng câu hỏi trước khi lưu cơ sở dữ liệu.
- Tự động loại bỏ câu hỏi trùng lặp trong lô sinh ra hoặc trùng với ngân hàng câu hỏi cùng môn/chương.
- Bắt buộc giáo viên đánh dấu đã rà soát (*"Đã rà soát"*) trước khi gửi duyệt câu hỏi do AI sinh ra.
- Áp dụng cơ chế duyệt chéo cấp tổ bộ môn: không người dùng nào được tự duyệt nội dung của chính mình.
- Đóng băng nội dung phiên bản đề thi bằng snapshot và mã băm (content hash) khi nộp duyệt.
- Giới hạn tối đa 01 phiên bản được công bố (`published`) cho mỗi đề thi tại một thời điểm.
- Xuất bản đề học sinh dựa trên danh sách trường cho phép (whitelist) để đáp án không bao giờ bị rò rỉ.
- Kiểm soát hạn ngạch request và trần token theo từng người dùng và toàn hệ thống trước mọi lần gọi model.
- Triển khai CI/CD bằng GitHub Actions với OIDC và SSM Run Command, không dùng Access Key dài hạn hay SSH.
- Giám sát toàn diện bằng 10 CloudWatch Alarms, thông báo email SNS và cảnh báo AWS Budgets.

#### 2.3. Tiêu chí hoàn thành

| Nhóm tiêu chí | Kết quả đầu ra mục tiêu |
| :--- | :--- |
| **Luồng nghiệp vụ** | Chạy thông suốt End-to-End: giáo viên sinh câu hỏi → rà soát → gửi duyệt; tổ trưởng duyệt; giáo viên ghép đề & nộp duyệt; tổ trưởng duyệt đề; quản trị viên công bố; xuất đề học sinh và bản đáp án. |
| **Xử lý AI** | Job chuyển đúng các trạng thái `Queued → Running → Succeeded / Failed`; nhận trùng message SQS không tạo trùng câu hỏi; hạn ngạch & trần token được thực thi nghiêm ngặt. |
| **Phân quyền** | 3 vai trò và phạm vi tổ bộ môn khớp ma trận quyền; chặn tự duyệt; bản đáp án chỉ hiển thị cho người có thẩm quyền. |
| **Toàn vẹn đề thi** | Phiên bản đã nộp là bất biến; mọi câu hỏi trong đề phải ở trạng thái `approved`; tối đa 1 phiên bản `published`/đề. |
| **Triển khai Cloud** | Cognito, EC2, RDS, SQS, Bedrock, Parameter Store chạy tại `ap-southeast-1`; CI/CD hoạt động; đã diễn tập khôi phục CSDL 1 lần. |
| **Vận hành & Chi phí** | 10 CloudWatch Alarms và cảnh báo ngân sách 50%, 80%, 100% hoạt động; tổng chi tiêu ≤ 200 USD. |

---

### 3. Tuyên bố vấn đề (Problem Statement)

1. **Soạn câu hỏi thủ công tốn thời gian:** Viết câu hỏi bám sát chương và mức độ nhận thức mất nhiều công sức; AI Exam Maker tạo bản nháp có cấu trúc giúp giáo viên khởi đầu nhanh hơn.
2. **Dữ liệu câu hỏi và đề thi phân tán:** Lưu rời rạc trong nhiều file Word/PDF gây khó tái sử dụng và quản lý phiên bản; hệ thống tập trung vào ngân hàng câu hỏi tìm kiếm được và đề thi đánh số phiên bản.
3. **Đầu ra AI chưa được kiểm chứng:** Câu hỏi AI có thể sai đáp án hoặc giải thích lệch nội dung; hệ thống kiểm tra schema, hỗ trợ thẩm định đáp án độc lập và bắt buộc duyệt hai cấp.
4. **Trạng thái duyệt không rõ ràng:** Áp dụng máy trạng thái (state machine) tường minh kèm audit log ghi nhận mọi thao tác chuyển trạng thái.
5. **Nguy cơ rò rỉ đáp án:** Xuất đề học sinh bằng whitelist trường hợp lệ và tách riêng endpoint lấy bản đáp án có kiểm tra quyền.
6. **Tác vụ AI chạy lâu:** Đẩy yêu cầu vào Amazon SQS để Worker xử lý nền kèm retry có giới hạn, Dead-Letter Queue và khôi phục job treo.
7. **Chi phí AI biến động trong ngân sách cố định:** AWS Budgets chỉ cảnh báo nên ứng dụng trực tiếp chặn hạn ngạch request và trần token trước mỗi lần gọi Bedrock.

---

### 4. Kiến trúc giải pháp (Solution Architecture)

AI Exam Maker triển khai kiến trúc gọn nhẹ trên AWS tại region **`ap-southeast-1` (Singapore)**. Một máy chủ EC2 duy nhất chạy Nginx, .NET 10 API và .NET Worker; Nginx phục vụ static frontend và chuyển tiếp `/api/*`; Amazon RDS PostgreSQL chạy trong Private Subnet; Amazon SQS tách rời job AI và Amazon Bedrock sinh câu hỏi. Load Balancer, NAT Gateway, CDN và Multi-AZ được lược bỏ có chủ đích để tối ưu trong ngân sách $200.

#### 4.1. Nguyên tắc thiết kế
- Frontend là static export không cần máy chủ Node.js; mọi dữ liệu đi qua REST API.
- Phân quyền được backend quyết định dựa trên bản ghi người dùng trong PostgreSQL (vai trò, tổ bộ môn, trạng thái kích hoạt), không chỉ dựa vào claim trong token.
- Mọi lời gọi AI đi qua SQS và Worker có tính lũy đẳng (idempotent); đầu ra AI luôn được xem là dữ liệu chưa tin cậy và chỉ lưu dưới dạng `draft`.
- Phiên bản đề thi đã nộp không sửa trực tiếp; tính năng xuất file chỉ đọc từ snapshot.
- Không dùng Access Key dài hạn, không mở cổng SSH; dịch vụ dùng IAM Role quyền tối thiểu (Least Privilege).
- Ưu tiên chi phí: tận dụng tối đa dịch vụ miễn phí/Always Free và ghi nhận rõ các đánh đổi về tính sẵn sàng.

#### 4.2. Các thành phần giải pháp

| Thành phần | Vai trò trong hệ thống |
| :--- | :--- |
| **Frontend** | **Next.js** App Router + TypeScript, Tailwind CSS, TanStack Query và **KaTeX**, build static export và phục vụ trực tiếp qua Nginx. |
| **DNS & Tên miền** | Bản ghi `A` tại nhà cung cấp tên miền trỏ `app.khaothiai.xyz` về **Elastic IP** của EC2; không dùng Route 53. |
| **Mạng (VPC)** | 1 **VPC** (`aem-demo-vpc`) gồm Public Subnet cho EC2, 2 Private Subnets cho RDS, **Internet Gateway** và **Security Groups**; 0 NAT Gateway. |
| **Máy chủ (EC2)** | **EC2 `t4g.small`** (ARM64) chạy **Nginx** (chứng chỉ **Let's Encrypt**), **.NET 10 API** và **.NET Worker** dưới `systemd`. |
| **Xác thực** | **Amazon Cognito** User Pool (`exammaker-dev-users`) với 3 nhóm quyền, Managed Login và tắt self sign-up. |
| **Cơ sở dữ liệu** | **Amazon RDS PostgreSQL 16** (`db.t4g.micro`, Single-AZ, mã hóa KMS, ép TLS, backup tự động 3 ngày). |
| **Hàng đợi bất đồng bộ** | **Amazon SQS** Standard queue (`exammaker-dev-ai-jobs`) kèm **Dead-Letter Queue** sau 3 lần nhận lỗi. |
| **Mô hình AI** | **Amazon Bedrock** Converse API (Claude Haiku 4.5 khi dev, Claude Sonnet 4.6 khi demo) qua inference profile `global.*`. |
| **Cấu hình & Bí mật** | **SSM Parameter Store** kết hợp AWS-managed **KMS** lưu connection string, model ID, hạn ngạch và Cognito IDs. |
| **Giám sát & Chi phí** | **Amazon CloudWatch** Logs (lưu 7 ngày) & 10 Alarms, **Amazon SNS** email alerts và **AWS Budgets**. |
| **CI/CD & Quản trị** | **GitHub Actions** OIDC roles, **Amazon S3** lưu gói release, **SSM Run Command** deploy và **Session Manager** thay SSH. |

#### 4.3. Luồng hoạt động chính
1. Người dùng truy cập `https://app.khaothiai.xyz`; tên miền phân giải về Elastic IP và đi vào VPC qua **Internet Gateway**.
2. **Nginx** trên EC2 xử lý HTTPS và trả về static frontend.
3. Người dùng đăng nhập qua **Amazon Cognito** và nhận Access Token.
4. Trình duyệt gọi `/api/*`; Nginx chuyển tiếp tới **.NET API** để xác thực token và tải vai trò/tổ bộ môn từ **RDS PostgreSQL**.
5. Khi giáo viên yêu cầu sinh câu hỏi, API kiểm tra quyền & hạn ngạch, tạo bản ghi job trong DB và gửi job ID vào **Amazon SQS**.
6. **.NET Worker** nhận message, khóa nhận job (claim) và gọi **Amazon Bedrock** sau khi kiểm tra trần token.
7. Worker kiểm tra schema, lọc trùng, tùy chọn kiểm chứng đáp án và lưu câu hỏi nháp + kết quả job trong 1 transaction; frontend poll trạng thái job.
8. Các bước rà soát, duyệt, ghép đề, công bố và xuất đề chạy qua API và PostgreSQL.
9. API và Worker nạp cấu hình từ **SSM Parameter Store** (mã hóa **KMS**) và đẩy log lên **CloudWatch**; khi vượt ngưỡng, Alarm gửi cảnh báo qua **SNS**.
10. Khi triển khai, **GitHub Actions** assume **IAM Role** qua OIDC, tải gói build lên **S3** và gọi **SSM Run Command** để EC2 tải bản mới, chạy migration và khởi động lại dịch vụ.

#### 4.4. Sơ đồ kiến trúc tổng thể

![Sơ đồ kiến trúc AWS của hệ thống AI Exam Maker đánh số 1–16](/images/2-Proposal/ai-exam-maker-aws-numbered.png)

*Hình 1. Sơ đồ kiến trúc AWS của hệ thống AI Exam Maker (đánh số 1–16)*

#### 4.5. Bảo mật, Giám sát & Kiểm soát chi phí
- Bắt buộc HTTPS với chứng chỉ Let's Encrypt tự động gia hạn trên Nginx.
- Security Group EC2 chỉ mở cổng 443 và 80; đóng hoàn toàn SSH 22, quản trị qua SSM Session Manager.
- RDS đặt trong Private Subnet, chỉ nhận kết nối cổng 5432 từ EC2 Security Group, bật mã hóa & bắt buộc TLS.
- Backend kiểm tra phân quyền trên mọi request theo vai trò, tổ bộ môn, quyền sở hữu và trạng thái nội dung.
- Ghi chú giáo viên và kết quả AI được xem là dữ liệu chưa tin cậy: cô lập ghi chú trong prompt, kiểm tra schema và làm sạch dữ liệu trước khi hiển thị.
- Giao diện hiển thị cảnh báo không nhập dữ liệu cá nhân/bản quyền do profile `global.*` của Bedrock có thể định tuyến xử lý ngoài Singapore.
- 10 CloudWatch Alarms miễn phí phủ đủ DLQ, API 5xx, Worker Heartbeat, Stuck Jobs, EC2, EBS và RDS.
- Kết hợp hạn ngạch request, trần token, AWS Budgets và lịch tắt EC2/RDS ngoài giờ làm việc.

---

### 5. Lộ trình triển khai (Project Timeline)

Dự án thực hiện trong **2 tuần** từ **17/11/2026** đến **01/12/2026** với 2 thành viên phát triển (Dev) và 2 thành viên vận hành (Ops) làm việc song song.

| Giai đoạn | Trọng tâm | Công việc chính | Sản phẩm bàn giao |
| :--- | :--- | :--- | :--- |
| **Giai đoạn 0 (17–19/11)** | Nền tảng | Thống nhất ERD & OpenAPI contract; thiết lập quy tắc repo & CI; lập bảng ngân sách; chốt quyết định AWS | ERD & API contract đã duyệt; protected branches; bảng ngân sách; decision log |
| **Giai đoạn 1 (20–24/11)** | Hạ tầng & Lõi | Solution .NET, EF Core migrations & seed data, Auth/User/Catalog API; Next.js static frontend & login; lõi sinh câu hỏi AI; VPC, EC2, Cognito, RDS, SQS, Parameter Store | Backend & Frontend chạy đăng nhập thật; DB đã migrate/seed; tài nguyên AWS lõi sẵn sàng |
| **Giai đoạn 2 (25–29/11)** | Tính năng | State machine câu hỏi & đề thi, audit log, màn hình duyệt; AI job API/worker; ghép đề & xuất đề; CloudWatch Alarms, Budgets, CI/CD | Luồng demo chính chạy End-to-End trên AWS; triển khai tự động |
| **Giai đoạn 3 (30/11–01/12)** | Hoàn thiện & Demo | Kiểm thử End-to-End, sửa lỗi, diễn tập khôi phục DB, kiểm tra ngân sách, chuẩn bị thuyết trình (không thêm tính năng mới) | Môi trường sẵn sàng demo & bài trình bày |

---

### 6. Dự toán ngân sách (Budget Estimation)

Dự toán tính cho **2 tháng** phát triển và trình diễn tại **`ap-southeast-1`** theo đơn giá On-Demand trên AWS Pricing Calculator (chỉ tính hạn mức Always Free, không giả định gói 12-month Free Tier).

#### 6.1. Giả định tính toán

| Tham số | Giả định |
| :--- | :--- |
| **Region & Thời gian** | `ap-southeast-1` (Singapore), 2 tháng |
| **Lịch vận hành** | EC2 & RDS chạy 07:00–23:00 hằng ngày (~480 giờ/tháng), tắt qua đêm |
| **Người dùng** | Tối đa 20 người dùng đồng thời, ~30 tài khoản giáo viên demo |
| **Hạn ngạch AI** | 10 request/user/ngày, tối đa 10 câu/request, 100.000 tokens/user/ngày, 500.000 tokens/ngày toàn hệ thống |
| **Lưu lượng AI** | ~4.000 input + 4.000 output tokens/job; 500 dev jobs/tháng (Claude Haiku 4.5) & 100 demo jobs/tháng (Claude Sonnet 4.6) |
| **Lưu trữ** | RDS `gp3` 20 GB + 5 GB manual snapshot; S3 tối đa 5 GB gói release |
| **Truy cập Internet đi ra** | Qua Internet Gateway + Public IPv4; không dùng NAT Gateway |
| **Tên miền & Thuế** | Dự trù một lần 10.00 USD cho tên miền trong tổng dự toán (có thể thanh toán riêng tùy nhà cung cấp); chưa gồm thuế |

#### 6.2. Bảng dự toán chi phí (2 Tháng)

| STT | Thành phần dịch vụ | Cơ sở ước tính | Chi phí (USD) |
| :--- | :--- | :--- | :--- |
| **1** | Amazon EC2 (`t4g.small`) | $0.0212/giờ × 480 giờ × 2 tháng | 20.36 |
| **2** | Amazon EBS (`gp3` 30 GB) | 30 GB × $0.096/GB-tháng × 2 tháng | 5.76 |
| **3** | Địa chỉ Public IPv4 (Elastic IP) | $0.005/giờ × 730 giờ × 2 tháng (tính phí cả khi tắt EC2) | 7.30 |
| **4** | Amazon RDS PostgreSQL (`db.t4g.micro`) | $0.020/giờ × 480 giờ × 2 tháng | 19.20 |
| **5** | Lưu trữ RDS & Snapshot | (20 GB × $0.138 + 5 GB × $0.095)/tháng × 2 tháng | 6.48 |
| **6** | Amazon S3 | Tối đa 5 GB và ~50.000 requests/tháng | 0.80 |
| **7** | Amazon CloudWatch | Log lưu 7 ngày, 10 alarms; dự phòng vượt nhẹ | 3.00 |
| **8** | Amazon Bedrock | Haiku 4.5: 500 jobs × $0.024; Sonnet 4.6: 100 jobs × $0.072; × 2 tháng | 38.40 |
| **9** | Cognito, SQS, SNS, Parameter Store, KMS | Trong hạn mức Always Free; Standard tier; AWS-managed KMS keys | 0.00 |
| | **Cộng vận hành (Subtotal)** | **50.65 USD/tháng × 2 tháng** | **101.30** |
| | **Domain** | Dự trù một lần cho tên miền | **10.00** |
| | **Dự phòng (22.5% ngân sách)** | Bù giờ chạy tăng thêm hoặc lượng gọi AI cao hơn | **45.00** |
| | **Tổng dự toán (Total)** | **Còn lại 43.70 USD so với hạn mức 200.00 USD** | **156.30 ≤ 200.00** |

Nếu chạy EC2 và RDS **24/7** (730 giờ/tháng) suốt 2 tháng, chi phí tăng thêm khoảng **20.60 USD** (**10.60 USD** EC2 + **10.00 USD** RDS), nâng tổng dự toán lên **176.90 USD** (đã gồm dự phòng 45.00 USD), còn lại **23.10 USD** so với hạn mức **200.00 USD**.

#### 6.3. Biện pháp kiểm soát chi phí
- AWS Budgets gửi cảnh báo email ở các mốc **50%, 80%, 100%** của 200 USD và mốc dự báo **80%**.
- Chặn hạn ngạch request/ngày và số câu/request ngay tại API trước khi đẩy vào hàng đợi.
- Worker kiểm tra trần token người dùng và hệ thống trước mọi lời gọi Bedrock (kể cả repair/verification).
- Dùng Claude Haiku 4.5 khi dev; chỉ bật Claude Sonnet 4.6 và thẩm định đáp án khi demo.
- Dừng EC2 & RDS ngoài khung 07:00–23:00 (kiểm tra hằng tuần vì RDS tự bật lại sau 7 ngày dừng).
- Log CloudWatch giữ 7 ngày, 10/10 alarms miễn phí, S3 Lifecycle xóa artifact sau 30 ngày.
- Sau demo, xóa toàn bộ snapshot, ổ EBS rời và giải phóng Elastic IP.

#### 6.4. Tài liệu tham khảo giá AWS
- Amazon EC2 On-Demand: [https://aws.amazon.com/ec2/pricing/on-demand/](https://aws.amazon.com/ec2/pricing/on-demand/)
- Amazon EBS: [https://aws.amazon.com/ebs/pricing/](https://aws.amazon.com/ebs/pricing/)
- Amazon VPC (Public IPv4): [https://aws.amazon.com/vpc/pricing/](https://aws.amazon.com/vpc/pricing/)
- Amazon RDS PostgreSQL: [https://aws.amazon.com/rds/postgresql/pricing/](https://aws.amazon.com/rds/postgresql/pricing/)
- Amazon Bedrock: [https://aws.amazon.com/bedrock/pricing/](https://aws.amazon.com/bedrock/pricing/)
- Amazon S3: [https://aws.amazon.com/s3/pricing/](https://aws.amazon.com/s3/pricing/)
- Amazon SQS: [https://aws.amazon.com/sqs/pricing/](https://aws.amazon.com/sqs/pricing/)
- Amazon Cognito: [https://aws.amazon.com/cognito/pricing/](https://aws.amazon.com/cognito/pricing/)
- Amazon CloudWatch: [https://aws.amazon.com/cloudwatch/pricing/](https://aws.amazon.com/cloudwatch/pricing/)
- AWS Systems Manager: [https://aws.amazon.com/systems-manager/pricing/](https://aws.amazon.com/systems-manager/pricing/)

---

### 7. Đánh giá rủi ro & Phương án giảm thiểu (Risk Assessment & Mitigation)

| STT | Mô tả rủi ro | Tác động | Xác suất | Mức độ | Biện pháp giảm thiểu & Dự phòng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | AI sinh sai đáp án hoặc lời giải thích | Nội dung sai lọt vào đề thi | Trung bình | **Cao** | Chỉ lưu ở trạng thái `draft`; kiểm tra schema; tùy chọn thẩm định độc lập; bắt buộc giáo viên đánh dấu đã rà soát và tổ trưởng duyệt chéo |
| **2** | Chi phí AI vượt ngân sách | Hết Credit trước buổi demo | Trung bình | **Cao** | Kiểm tra hạn ngạch request & trần token trước mọi lời gọi; dùng Haiku khi dev; tắt verification khi dev; bật AWS Budgets alerts |
| **3** | SQS giao trùng message hoặc Worker sập giữa chừng | Trùng câu hỏi hoặc treo job | Trung bình | **Trung bình** | Claim job lũy đẳng; ràng buộc unique theo job & thứ tự câu; lưu kết quả trong 1 transaction; heartbeat & cơ chế phục hồi; DLQ kèm alarm |
| **4** | Truy cập trái phép bản nháp hoặc file đáp án | Rò rỉ nội dung đề/đáp án | Thấp | **Nghiêm trọng** | Kiểm tra phân quyền từ DB ở backend cho mọi request; xuất đề học sinh theo whitelist; kiểm thử tự động ma trận quyền |
| **5** | Giáo viên nhập dữ liệu cá nhân/bản quyền vào ghi chú AI | Dữ liệu xử lý ngoài Singapore qua `global.*` | Trung bình | **Trung bình** | Cảnh báo cố định dưới ô ghi chú; prompt không chứa thông tin tài khoản; tắt model invocation logging; phổ biến quy tắc sử dụng |
| **6** | Prompt injection qua ghi chú giáo viên | Model bỏ qua chỉ dẫn hoặc trả nội dung không an toàn | Trung bình | **Trung bình** | Cô lập ghi chú trong khối dữ liệu riêng; kiểm tra schema nghiêm ngặt; lưu nháp và sanitize trước khi hiển thị |
| **7** | Sự cố trên 1 EC2 hoặc RDS Single-AZ | Gián đoạn dịch vụ lúc demo | Thấp | **Cao** | Đánh đổi có chủ đích cho demo; `systemd` tự khởi động lại; backup tự động RDS đã kiểm thử restore; lưu 5 bản release để rollback |
| **8** | EC2 mở trực tiếp Internet không qua CDN/WAF | Dễ bị quét cổng và spam request | Trung bình | **Trung bình** | Chỉ mở cổng 443/80; đóng SSH 22; bắt buộc HTTPS; giới hạn tần suất (rate limit) & hạn ngạch AI; bật CloudWatch 5xx alarm |
| **9** | Tiến độ 2 tuần gấp rút | Chưa kịp hoàn thiện tính năng demo | Cao | **Cao** | 4 thành viên làm song song; danh sách cắt giảm tính năng phụ định sẵn; ưu tiên luồng demo chính; không thêm tính năng ở giai đoạn cuối |
| **10** | Model Bedrock ngừng hỗ trợ | Tác vụ sinh câu hỏi gián đoạn | Thấp | **Trung bình** | Lưu Model ID trong Parameter Store; script kiểm tra profile hoạt động; đổi model qua cấu hình không cần sửa code |

---

### 8. Kết luận & Kết quả kỳ vọng (Conclusion & Expected Outcomes)

**AI Exam Maker** kết hợp sức mạnh sinh câu hỏi nháp của Generative AI với quy trình kiểm soát và phê duyệt nghiêm ngặt. Câu hỏi sinh từ Amazon Bedrock luôn trải qua kiểm tra cấu trúc, rà soát của giáo viên và phê duyệt của tổ trưởng trước khi đề thi được đóng băng phiên bản và công bố. Kiến trúc đảm bảo xử lý bất đồng bộ có khả năng phục hồi, phân quyền chặt chẽ ở backend và kiểm soát chi phí hiệu quả dưới ngân sách 200 USD.

| Nhóm bàn giao | Kết quả kỳ vọng |
| :--- | :--- |
| **Sản phẩm** | Ứng dụng web tiếng Việt hỗ trợ sinh câu hỏi AI, ngân hàng câu hỏi, quy trình duyệt, quản lý phiên bản đề thi, công bố và xuất đề cho 3 vai trò |
| **Kỹ thuật** | .NET 10 API & Worker, Next.js static frontend, schema PostgreSQL kèm migrations, bộ kiểm thử tự động cho workflow và phân quyền |
| **Vận hành** | CI/CD qua GitHub Actions OIDC & SSM; 10 CloudWatch Alarms gửi SNS email; cảnh báo ngân sách; runbooks và diễn tập khôi phục CSDL |
| **Hướng phát triển** | Sinh câu hỏi từ tài liệu tải lên, tạo đề từ ma trận & nhiều mã đề, xuất DOCX; nâng cấp độ sẵn sàng cao (ALB, Multi-AZ) khi đưa vào vận hành thực tế |
