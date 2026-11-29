---
title: "Chia sẻ, đóng góp ý kiến"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Kỳ thực tập tại chương trình **AWS – First Cloud AI Journey (FCAJ)** theo diện giới thiệu của **Đại học FPT** là một cột mốc đáng nhớ trong hành trình học tập chuyên ngành **Kỹ thuật phần mềm** của tôi. Dưới đây là những cảm nhận, đánh giá thực tế và một số đóng góp cá nhân nhằm giúp chương trình ngày càng hoàn thiện hơn cho các khóa thực tập sinh tiếp theo.

---

### 1. Đánh giá chung về trải nghiệm tại FCAJ

**1. Môi trường học tập và làm việc**  
Không gian làm việc tại văn phòng AWS Việt Nam (Tầng 26, Tòa nhà Bitexco Financial Tower) hiện đại, chuyên nghiệp và tạo động lực học tập rất lớn. Cộng đồng thực tập sinh và các anh chị AWS Community Builders luôn cởi mở, sẵn sàng trao đổi kỹ thuật khi gặp sự cố cấu hình hạ tầng.

**2. Sự hỗ trợ của Mentor và đội ngũ vận hành (Team Admin)**  
Các Mentor định hướng lộ trình thực hành rất bài bản từ nền tảng (IAM, VPC, EC2, S3, RDS) đến kiến trúc nâng cao (CloudWatch Observability, IaC, Serverless, Generative AI). Điều tôi đánh giá cao nhất là Mentor luôn khuyến khích sinh viên tự đọc tài liệu, tự dò log xử lý sự cố và kiểm soát chi phí thực tế trên tài khoản AWS thay vì chỉ đưa sẵn đáp án.

**3. Sự phù hợp giữa chương trình và chuyên ngành học**  
Nội dung của FCAJ bổ sung trực tiếp những mảng hạ tầng đám mây, bảo mật quyền tối thiểu (Least Privilege), tự động hóa CI/CD (GitHub OIDC, SSM) và vận hành giám sát mà trên giảng đường đại học ít có điều kiện thực hành sâu trên môi trường thật. Quá trình cùng nhóm thiết kế và triển khai dự án **AI Exam Maker** trong giới hạn ngân sách $200 giúp tôi liên kết chặt chẽ giữa lập trình phần mềm và kiến trúc Cloud.

**4. Cơ hội học hỏi & phát triển kỹ năng**  
Bên cạnh kỹ năng kỹ thuật AWS, tôi được rèn luyện thói quen ghi chép Worklog hằng ngày, viết tài liệu kỹ thuật song ngữ Anh – Việt, quản trị chi phí (FinOps) và kỹ năng thuyết trình bảo vệ giải pháp. Các sự kiện trực tiếp tại văn phòng như **Fireside Chat cùng Dr. Werner Vogels (CTO Amazon.com)**, **FCAJ Meetup** và **Workshop AgentCore** mang lại góc nhìn thực tiễn rất quý giá.

**5. Văn hóa cộng đồng & tinh thần đồng đội**  
Tinh thần chia sẻ tri thức trên nhóm **AWS Study Group** và sự phối hợp giữa các thành viên Dev – Ops trong nhóm dự án **AI Exam Maker** giúp mọi người tiến bộ rất nhanh, đồng thời rèn luyện tác phong làm việc có trách nhiệm và kỷ luật cao.

**6. Mức độ hài lòng tổng thể**  
Tôi đánh giá mức độ hài lòng là **Rất hài lòng (9.5/10)** đối với chất lượng lộ trình thực hành, cơ hội tham gia sự kiện chuyên môn cùng các chuyên gia đầu ngành và giá trị kiến thức thực tế thu nhận được sau 12 tuần.

---

### 2. Trả lời các câu hỏi phản hồi

- **Điều bạn hài lòng nhất trong thời gian thực tập?**  
  Điều tôi hài lòng nhất là được tự tay thiết kế, cấu hình và nghiệm thu trọn vẹn hạ tầng AWS thực tế cho dự án **AI Exam Maker** (từ Cognito, RDS Private Subnet, SQS + DLQ, SSM Parameter Store, 10 CloudWatch Alarms, AWS Budgets $200 cho đến GitHub OIDC CI/CD và quy trình Cleanup), đồng thời có cơ hội hiếm có được lắng nghe trực tiếp **Dr. Werner Vogels** chia sẻ về tư duy kỹ sư phần mềm hiện đại.

- **Điều bạn nghĩ chương trình cần cải thiện cho các thực tập sinh sau?**  
  Ở một số chủ đề nâng cao kết hợp nhiều dịch vụ cùng lúc (như mạng lai nhiều VPC, phân quyền chéo hoặc ước tính chi phí các tài nguyên chạy ngầm như Public IPv4/Elastic IP, WAF, RDS tự khởi động lại sau 7 ngày dừng), nếu có thêm một buổi **Checklist FinOps & Troubleshooting mẫu** ngay từ giữa kỳ sẽ giúp các bạn mới tránh được các khoản phí phát sinh ngoài ý muốn và rút ngắn thời gian gỡ lỗi.

- **Nếu giới thiệu cho bạn bè, bạn có khuyên họ tham gia chương trình không? Vì sao?**  
  **Chắc chắn có.** FCAJ là môi trường rất thực tế cho sinh viên CNTT / Kỹ thuật phần mềm muốn thoát khỏi việc học lý thuyết thuần túy để thực sự hiểu cách thiết kế, vận hành, giám sát và tối ưu chi phí một hệ thống phần mềm hoàn chỉnh trên nền tảng AWS.

---

### 3. Đề xuất & Mong muốn

- **Đề xuất cải thiện trải nghiệm:** Bổ sung thêm các buổi giao lưu kỹ thuật ngắn (lightning talks / architecture review 15 phút) giữa các nhóm dự án vào tuần 8–10 để các nhóm có thể học hỏi chéo về cách giải bài toán bảo mật và tối ưu chi phí trước khi chốt nộp Workshop.
- **Mong muốn tiếp tục đồng hành:** Tôi mong muốn tiếp tục tham gia các hoạt động cộng đồng của **AWS Study Group – First Cloud AI Journey**, tiếp tục ôn luyện chứng chỉ AWS và sẵn sàng chia sẻ lại kinh nghiệm thực hành cho các khóa sinh viên tiếp theo.
- **Lời cảm ơn:** Xin gửi lời cảm ơn chân thành đến đội ngũ Mentor, Team Admin của chương trình **First Cloud AI Journey**, **Đại học FPT** và các thành viên trong nhóm dự án **AI Exam Maker** đã luôn hỗ trợ và đồng hành trong suốt kỳ thực tập.
