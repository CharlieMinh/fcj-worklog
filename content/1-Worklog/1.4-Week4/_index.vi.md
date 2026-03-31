---
title: "Worklog Tuần 4"
date: 2026-01-26
weight: 4 
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu Tuần 4 của tôi

Trong tuần 4, tôi bước vào giai đoạn vận hành hệ thống hướng theo tiêu chuẩn thực tế (production-ready). Tôi tập trung vào 5 trụ cột của **AWS Well-Architected Framework**: Vận hành xuất sắc, Bảo mật, Độ tin cậy, Hiệu năng và Tối ưu chi phí.

- **Vận hành (Operational Excellence)**:
  - Viết code tự động hóa các tác vụ quản trị bằng AWS Lambda (tự động tắt EC2 ngoài giờ làm, bắn thông báo vào Slack).
  - Tự tay xây dựng hệ thống giám sát và làm dashboard với CloudWatch, Grafana.
  - Phân loại và quản lý tài nguyên khoa học bằng thẻ (Tags).
  - Khám phá tính năng tự động hóa hệ thống qua AWS Systems Manager.

- **Bảo mật (Security)**:
  - Ứng dụng khéo léo IAM Permission Boundary để chặn sự leo thang quyền hạn.
  - Áp dụng các bài kiểm toán bảo mật thông qua AWS Security Hub.
  - Viết rule và triển khai AWS WAF để bảo vệ website khỏi các mã độc.

- **Độ tin cậy (Reliability)**:
  - Lập lịch sao lưu dữ liệu tự động, an toàn với AWS Backup.
  - Phân phối luồng dữ liệu mượt mà giữa các VPC thông qua VPC Peering.
  - Nâng cấp mô hình mạng sao mạng lưới bằng Transit Gateway.

- **Hiệu năng (Performance Efficiency)**:
  - Chuyển đổi ứng dụng sang vi dịch vụ (Containers) bằng Docker và triển khai lên ECS.
  - Trải nghiệm quy trình triển khai phần mềm liên tục (CI/CD) với AWS CodePipeline.
  - Sử dụng File Storage Gateway làm giải pháp lưu trữ.

- **Tối ưu chi phí (Cost Optimization)**:
  - Phân tích và quyết định thời điểm nên mua Savings Plans hoặc Reserved Instances.
  - Đánh giá chỉ số phần cứng để đổi size cấu hình (Right-sizing EC2).
  - Quản lý và theo dõi báo cáo chi phí.

---

### Tổng quan các nhiệm vụ đã thực hiện

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|:----:|---------|:------------:|:---------------:|-------------------|
|  2   | **Tự động hoá & Khảo sát**:<br>- Viết AWS Lambda<br>- Setup CloudWatch + Grafana<br>- Quản lý EC2 Tags<br>- Systems Manager | 26/01/2026 | 26/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  3   | **Triển khai bảo mật**:<br>- Chỉnh sửa IAM Permission Boundary<br>- Quét lỗi với Security Hub<br>- Chặn tấn công với AWS WAF | 27/01/2026 | 27/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  4   | **Kiến trúc bền bỉ**:<br>- Tạo lịch backup với AWS Backup<br>- Định tuyến VPC Peering<br>- Thiết lập Transit Gateway | 28/01/2026 | 28/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  5   | **Tối ưu hiệu năng**:<br>- Container hoá bằng Docker & ECS<br>- Viết quy trình CodePipeline<br>- Setup File Storage Gateway | 29/01/2026 | 29/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  6   | **Kiểm soát chi phí**:<br>- Nghiên cứu Savings Plans<br>- Đổi size EC2 (Right-sizing)<br>- Kiểm toán phí AWS trực quan | 30/01/2026 | 30/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |

---

### Kết quả đạt được của bản thân

#### Những thành quả trong tuần

- Cải tiến năng lực vận hành thông qua các bài lab nâng cao:
  - Xử lý mượt luồng Lambda tự động quản lý trạng thái máy ảo EC2 và cảnh báo qua ứng dụng tin nhắn.
  - Thiết kế dashboard hiển thị thông số server chuyên nghiệp bằng Grafana và CloudWatch.
  - Quản lý tài nguyên bằng Tags và Systems Manager.
- Nâng tầm lớp áo giáp hệ thống:
  - Áp dụng **IAM Permission Boundary**.
  - Triển khai **AWS WAF**.
  - Kiểm tra bảo mật với **Security Hub**.
- Đảm bảo dự phòng dữ liệu:
  - Thiết lập backup tự động với **AWS Backup**.
  - Kết nối mạng ổn định qua **VPC Peering** và Hub **Transit Gateway**.
- Tối ưu hiệu năng:
  - Triển khai ứng dụng container với **Docker + ECS**.
  - Xây dựng hệ thống CI/CD với pipeline cơ bản.
- Tối ưu chi phí:
  - Áp dụng **Savings Plans / Reserved Instances**.
  - Thực hiện **Right-sizing EC2**.
  - Theo dõi chi phí sử dụng hàng ngày qua biểu đồ trực quan.

#### Tóm tắt các công cụ kiến trúc đã dùng

- **Automation**: Lambda + Systems Manager
- **Monitoring**: CloudWatch + Grafana
- **Security**: IAM Boundary + WAF + Security Hub
- **Networking**: VPC Peering + Transit Gateway
- **Compute**: ECS (Docker containers)
- **CI/CD**: CodePipeline
- **Storage**: File Storage Gateway
- **Cost**: Savings Plans + Cost Monitoring
