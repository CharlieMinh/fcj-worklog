---
title: "Worklog Tuần 2"
date: 2026-01-12
weight: 2 
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu Tuần 2 của tôi

Trong tuần thứ 2, tôi tập trung vào việc đi sâu hơn để xây dựng nền tảng về quản lý định danh, phân quyền và kiến trúc mạng trong AWS. Tôi đã đặt ra các mục tiêu từ cơ bản đến nâng cao như sau:

- **Quản lý danh tính và quyền truy cập (IAM)**:
  - Khởi tạo và quản lý Users, Groups.
  - Thực hành gắn các Policies với quyền hạn phù hợp.
  - Tạo và làm quen với IAM Roles.
  - Nắm vững tính năng **Switch Role** để thao tác linh hoạt.

- **Nắm vững kiến trúc mạng VPC (VPC Networking)**:
  - Tìm hiểu sâu về tổng quan kiến trúc mạng của VPC.
  - Phân biệt rõ điểm khác nhau giữa **Security Groups và Network ACLs**.
  - Chuẩn bị và thiết lập môi trường mạng an toàn để chạy EC2.

- **Triển khai máy chủ EC2**:
  - Khởi tạo (Launch) các instance EC2 trong các subnet cụ thể.
  - Cấu hình Security Group bảo vệ máy chủ.
  - Thực hành kết nối an toàn qua giao thức SSH sử dụng Key Pair.

- **Cấu hình Hybrid DNS với Route 53 Resolver**:
  - Tạo Key Pair và cấu hình Security Group tương ứng.
  - Cấu hình phân giải tên miền (DNS):
    - Khởi tạo Outbound Endpoint.
    - Cài đặt Resolver Rules.
    - Khởi tạo Inbound Endpoint.
  - Thực hành quy trình xoá/dọn dẹp tài nguyên sau lab để tối ưu chi phí.

- **Thiết lập kết nối VPC Peering**:
  - Tìm hiểu cơ chế và lợi ích của Peering.
  - Ứng dụng CloudFormation để tự động hoá việc tạo hạ tầng (IaC).
  - Thiết lập Security Group & cấu hình EC2 để kiểm thử.
  - Tùy chỉnh Network ACLs và cập nhật định tuyến (Route Tables).
  - Hoàn tất Peering Connection và bật tính năng Cross-Peer DNS.

- **Triển khai AWS Transit Gateway**:
  - Khởi tạo Transit Gateway làm bộ định tuyến trung tâm.
  - Thực hiện các Attachments kết nối với nhiều VPC khác nhau.
  - Cấu hình Route Tables cho Transit Gateway.
  - Điều chỉnh cập nhật Route Tables của từng VPC để giao thông mạng thông suốt.

---

### Tổng quan các nhiệm vụ đã thực hiện

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|:----:|---------|:------------:|:---------------:|-------------------|
|  2   | **IAM & EC2 cơ bản**:<br>- Khởi tạo Users, Groups<br>- Áp dụng Policies<br>- Thực hành Switch Role<br>- Launch EC2 & cấu hình SSH | 12/01/2026 | 12/01/2026 | [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/) |
|  3   | **Kiến thức VPC Networking**:<br>- Cấu trúc VPC<br>- So sánh SG và NACL<br>- Set up subnet chuẩn | 13/01/2026 | 13/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  4   | **Cấu hình Hybrid DNS**:<br>- Thiết lập Route 53 Resolver<br>- Cấu hình Outbound / Inbound Endpoints<br>- Định cấu hình Resolver Rules | 14/01/2026 | 14/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  5   | **Thực hành VPC Peering**:<br>- Khởi tạo qua CloudFormation<br>- Khởi tạo EC2, SG, Peering<br>- Cập nhật Route Tables & DNS | 15/01/2026 | 15/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |
|  6   | **Triển khai Transit Gateway**:<br>- Setup mô hình TGW Hub<br>- Thiết lập VPC Attachments<br>- Cấu hình định tuyến mạng | 16/01/2026 | 16/01/2026 | [AWS Docs](https://cloudjourney.awsstudygroup.com/) |

---

### Kết quả đạt được của bản thân

#### Những thành quả trong tuần

- Hiểu rất rõ cơ chế phân quyền cấu trúc cốt lõi qua hệ thống **IAM** và thuần thục việc thực thi **Switch Role** chéo.
- Nắm bản chất rành rọt về tổ chức không gian mạng **VPC** cũng như cách kiểm soát luồng dữ liệu an toàn kết hợp Security Group và NACL.
- Tự tay thiết lập và truy cập thành công từ xa vào **EC2 thông qua kết nối khóa SSH**.
- Cấu hình cầu nối phân giải tên miền lai **Hybrid DNS** bằng dịch vụ Route 53 Resolver.
- Thiết lập thành công hạ tầng mạng giao tiếp điểm-điểm bằng **VPC Peering** giữa các môi trường cô lập (như Dev và Staging).
- Nắm bắt phương pháp nâng cao để quản lý đường truyền trung tâm (Hub-and-Spoke) thông qua **AWS Transit Gateway**.
- Chạm ngõ kỹ thuật tự động hoá cơ sở hạ tầng (IaC) qua việc khai báo và sử dụng **CloudFormation**.
- Duy trì thói quen cẩn trọng thông qua việc chủ động **dọn dẹp tài nguyên** sau khi học.

#### Tóm tắt kiến thức kiến trúc mạng

- **Hệ thống phân quyền IAM**: Được phân bổ từ lớn tới nhỏ (Users → Groups → Policies → Roles).
- **Lớp bảo vệ không gian VPC**:
  - Security Group: Lớp tường lửa hoạt động cấp máy chủ (có tính quản lý trạng thái).
  - NACL: Lớp bảo vệ bao phủ phân nhỏ tại Subnet (vô hướng).
- **Mô hình Hybrid DNS**:
  - Giải quyết On-premise ↔ mạng AWS kết nối và phân mảnh chéo.
- **Topologies kết nối**:
  - VPC Peering: Giao tiếp điểm nối điểm (point-to-point) linh hoạt, dễ cài đặt.
  - Transit Gateway: Phân phối trung tâm dễ dàng khi mô hình mở rộng, tiện quản lý.
