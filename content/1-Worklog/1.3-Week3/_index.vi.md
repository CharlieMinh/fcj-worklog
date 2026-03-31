---
title: "Worklog Tuần 3"
date: 2026-01-19
weight: 3 
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu Tuần 3 của tôi

Trong tuần 3, tôi chuyển trọng tâm sang việc phát triển các ý tưởng cho dự án cuối kỳ, song song với việc thực hành sâu hơn các dịch vụ cốt lõi của AWS như EC2, S3, IAM và RDS. Các mục tiêu chính của tôi bao gồm:

- **Xây dựng khung dự án cuối kỳ**:
  - Lên các ý tưởng khả thi cho dự án.
  - Phân tích và chọn lựa các dịch vụ AWS sẽ sử dụng.
  - Vẽ phác thảo sơ đồ kiến trúc hệ thống sơ bộ.

- **Nghiên cứu và thực hành EC2**:
  - Nắm bắt cấu trúc dịch vụ EC2.
  - Tự tay triển khai và cấu hình các máy chủ ảo.
  - Tạo và tái sử dụng các Amazon Machine Images (AMI) tùy chỉnh.

- **Quản lý quyền truy cập & Môi trường lập trình**:
  - Thực hành gán và sử dụng IAM Roles thực tế.
  - Khám phá và làm quen nền tảng lập trình Cloud9.

- **Lưu trữ tĩnh và quản lý dữ liệu (S3)**:
  - Thiết lập các bucket trên Amazon S3.
  - Cấu hình quyền truy cập (public access) và kiểm soát phiên bản đối tượng (versioning).

- **Thiết lập Cơ sở dữ liệu (RDS)**:
  - Cấu hình và tạo cơ sở dữ liệu quan hệ mới.
  - Quản lý và vận hành thông suốt instance RDS từ xa.

- **Củng cố kiến thức**:
  - Tổng hợp lại quy trình hoạt động của IAM, EC2, S3, RDS.
  - Ôn luyện lại các kiến thức từ Tuần 1 và 2 để xâu chuỗi luồng xử lý.

---

### Tổng quan các nhiệm vụ đã thực hiện

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|:----:|---------|:------------:|:---------------:|-------------------|
|  2   | **Định hướng dự án**:<br>- Đề xuất ý tưởng<br>- Chọn lọc dịch vụ hợp lý<br>- Lên sơ đồ hệ thống | 19/01/2026 | 19/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  3   | **Thực hành EC2 & AMI**:<br>- Chạy instance cá nhân<br>- Tuỳ chỉnh hệ thống<br>- Export AMI tuỳ chỉnh | 20/01/2026 | 20/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  4   | **IAM Role & Cloud9**:<br>- Gán quyền bằng Role<br>- Cài đặt Cloud9 Workspace | 21/01/2026 | 21/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  5   | **Vận hành Amazon S3**:<br>- Quản lý lưu trữ trên bucket<br>- Cấp quyền public an toàn<br>- Bật Versioning | 22/01/2026 | 22/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  6   | **Amazon RDS & Ôn tập**:<br>- Khởi tạo DB RDS<br>- Trải nghiệm vận hành cơ sở dữ liệu<br>- Tổng hợp kho kiến thức | 23/01/2026 | 23/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |

---

### Kết quả đạt được của bản thân

#### Những thành quả trong tuần

- Chuẩn bị thành công một kiến trúc logic và rõ ràng cho **dự án cuối kỳ**.
- Làm quen thao tác khởi tạo, giám sát và quản lý linh hoạt nhiều **máy ảo EC2**.
- Tự động hoá việc tái sử dụng máy chủ bằng cách **tạo AMI tùy chỉnh**.
- Triển khai **IAM Role** thực tiễn để tăng cường mức độ bảo mật.
- Thiết lập và biết cách dùng IDE **AWS Cloud9**.
- Hoàn thành bài Lab xây dựng và lưu trữ **website tĩnh hoàn toàn trên S3** với các tính năng nâng cao:
  - Cấu hình public access an toàn.
  - Sử dụng cơ chế Versioning để chống ghi đè dữ liệu.
  - Triển khai Replication (sao chép bucket multi-region).
- Phân bổ thành công cơ sở dữ liệu quan hệ mạnh mẽ thông qua **Amazon RDS**.
- Tổng hợp chặt chẽ các kiến thức cũ và mới.

#### Tóm tắt các dịch vụ kiến trúc đã dùng

- **Điện toán (Compute)**: EC2 kết hợp cùng AMI tùy chỉnh để backup.
- **Lưu trữ (Storage)**: S3 phục vụ (Static Website, Versioning, Replication).
- **Cơ sở dữ liệu (Database)**: Dịch vụ database được quản lý Amazon RDS.
- **Phân quyền (Access Control)**: Kiểm soát dịch vụ chéo cấp thông qua IAM Role.
- **Môi trường phát triển (Dev Environment)**: Trải nghiệm với Cloud9.
