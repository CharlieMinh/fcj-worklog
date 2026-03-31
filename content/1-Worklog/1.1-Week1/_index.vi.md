---
title: "Worklog Tuần 1"
date: 2026-01-05
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu Tuần 1 của tôi

Trong tuần thực tập đầu tiên, mục tiêu chính của tôi là làm quen với hệ sinh thái AWS, chuẩn bị môi trường lab cá nhân, đồng thời xây dựng kiến thức nền tảng về quản lý chi phí cũng như bảo mật đám mây. Các công việc cần đạt được bao gồm:

- **Nắm bắt nền tảng AWS**:
  - Tìm hiểu các khái niệm cơ bản về AWS và các mô hình triển khai Cloud.
  - Khám phá các dịch vụ trọng tâm như EC2, S3, IAM và VPC.

- **Làm quen với môi trường Lab**:
  - Nắm được cấu trúc tổng thể của các bài thực hành.
  - Làm quen với luồng công việc để chuẩn bị cho các bài lab sắp tới.

- **Làm việc nhóm (Teamwork)**:
  - Lập nhóm cùng các đồng nghiệp.
  - Giao lưu, kết nối với các thành viên và thống nhất cách thức làm việc.

- **Thiết lập tài khoản và Bảo mật AWS**:
  - Đăng ký tài khoản AWS cá nhân (sử dụng gói Free Tier).
  - Tăng cường bảo mật bằng cách bật **MFA cho quyền Root**.
  - Thiết lập IAM Admin User và tạo Group quản trị viên.
  - Trải nghiệm và làm quen với giao diện AWS Management Console.

- **Quản lý chi phí qua AWS Budgets**:
  - Thiết lập Cost Budget, Usage Budget, Reservation và Savings Plans Budget.
  - Cấu hình cảnh báo chi phí (billing alerts).
  - Thực hành quy trình dọn dẹp tài nguyên để tránh phát sinh phí.

---

### Tổng quan các nhiệm vụ đã thực hiện

Dưới đây là tóm tắt các công việc tôi đã làm trong tuần:

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|:----:|----------|:------------:|:---------------:|-------------------|
|  2   | **Nền tảng AWS**:<br>- Tổng quan AWS<br>- Mô hình Cloud<br>- Các dịch vụ chính | 05/01/2026 | 05/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  3   | **Chuẩn bị Lab**:<br>- Cấu trúc các bài thực hành<br>- Quy trình làm lab | 06/01/2026 | 06/01/2026 | [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/) |
|  4   | **Gắn kết nhóm**:<br>- Lập nhóm<br>- Họp mặt làm quen<br>- Thống nhất mục tiêu chung | 07/01/2026 | 07/01/2026 | Nội bộ |
|  5   | **Thiết lập AWS & IAM**:<br>- Tạo tài khoản Free Tier<br>- Kích hoạt Root MFA<br>- Khởi tạo IAM User & Admin Group<br>- Làm quen giao diện Console | 08/01/2026 | 08/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  6   | **Theo dõi chi phí**:<br>- Tạo budgets (Cost/Usage/Reservation...)<br>- Thiết lập cảnh báo email<br>- Dọn dẹp tài nguyên dư thừa | 09/01/2026 | 09/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |

---

### Kết quả đạt được của bản thân

#### Những thành quả trong tuần

- Xây dựng được tư duy và hiểu biết vững vàng về **các khái niệm AWS**.
- Nắm cách tiếp cận và xử lý **các bài thực hành lab** một cách bài bản.
- Tham gia thành công vào **nhóm học tập** và bước đầu có sự phối hợp ăn ý.
- Khởi tạo thành công tài khoản AWS cá nhân kèm theo **credit Free Tier (~$100)**.
- Bảo mật tài khoản tốt bằng việc kích hoạt **MFA cho quyền Root** và tạo một **IAM User** để sử dụng hàng ngày (thay vì dùng tài khoản Root).
- Sử dụng thành thạo và điều hướng tốt trên **AWS Management Console**.
- Thiết lập thành công **AWS Budgets** cùng hệ thống **cảnh báo chi phí**, đồng thời nắm rõ cách xoá bỏ tài nguyên không còn sử dụng.

#### Bài học kinh nghiệm (Best Practices)

- **Ưu tiên bảo mật**:
  - Tuyệt đối không dùng Tài khoản Root cho các thao tác hàng ngày.
  - Xác thực đa yếu tố (MFA) là yêu cầu bắt buộc.
- **Kiểm soát chi phí chặt chẽ**:
  - Luôn giám sát lượng tài nguyên tiêu thụ thông qua AWS Budgets.
  - Chủ động cài đặt ngưỡng cảnh báo để luôn nằm trong giới hạn Free Tier.
- **Kỹ năng làm việc**:
  - Tích cực làm việc nhóm và thực hành (hands-on) là chìa khoá để hiểu sâu hệ thống.
