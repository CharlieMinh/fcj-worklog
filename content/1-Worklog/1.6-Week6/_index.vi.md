---
title: "Worklog Tuần 6"
date: 2026-02-09
weight: 6 
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu Tuần 6 của tôi

Sau khi kết thúc việc chuẩn bị kiến trúc, Tuần 6 được dành riêng để nghiên cứu sâu về Cơ sở dữ liệu quan hệ, cụ thể là ứng dụng qua hệ quản trị dữ liệu SQL Server. Trọng tâm của tôi là hiểu cấu trúc bảng biểu, làm chủ việc truy vấn và bước đầu xử lý tốc độ load dữ liệu.

- **Nền tảng SQL Server**:
  - Am hiểu cốt lõi các tầng Database, Tables, Rows, Columns.
  - Phân tích rạch ròi khái niệm Khoá chính (Primary Key) & Khoá phụ (Foreign Key).
  - Khám phá mô hình thiết kế Schema tối ưu.

- **Thao tác thiết lập dữ liệu**:
  - Viết lệnh tạo Database cùng cấu trúc định hình Table.
  - Xét các trường dữ liệu bằng việc thiết lập Constraints (Ràng buộc rủi ro).

- **Tự tay viết lệnh CRUD (Thao tác cơ bản)**:
  - Khởi tạo Data (INSERT).
  - Lấy tài nguyên (SELECT).
  - Chỉnh sửa linh hoạt (UPDATE).
  - Xóa Data đúng nguyên tắc (DELETE).

- **Tiếp cận công cụ quản trị (Tools)**:
  - Làm quen với các công cụ phổ biến như SSMS và Azure Data Studio.
  - Linh hoạt môi trường từ Local Host đến đám mây AWS RDS.

- **Tối ưu hoá & Đánh giá (Performance)**:
  - Xem xét khoảng trễ (Query time) sau khi Request.
  - Đọc Execution plan căn bản để theo dõi xem DB vận hành tốn tài nguyên ra sao.

---

### Tổng quan các nhiệm vụ đã thực hiện

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|:----:|---------|:------------:|:---------------:|-------------------|
|  2   | **Tâm pháp SQL Server**:<br>- Cấu trúc Schema, bảng<br>- Các ràng buộc Keys | 09/02/2026 | 09/02/2026 | Microsoft Docs |
|  3   | **Setup Hạ tầng DB**:<br>- Tạo Database cá nhân<br>- Cài đặt ràng buộc chặt chẽ | 10/02/2026 | 10/02/2026 | Microsoft Docs |
|  4   | **Xử lý luồng Data**:<br>- Thực hành lệnh CRUD tay (INSERT, SELECT...) | 11/02/2026 | 11/02/2026 | Microsoft Docs |
|  5   | **Giám sát hiệu suất**:<br>- Khám phá đồ thị SSMS<br>- Phân tích bảng Execution Plan | 12/02/2026 | 12/02/2026 | Microsoft Docs |

---

### Kết quả đạt được của bản thân

#### Những thành quả trong tuần

- Khởi chạy và tinh chỉnh từ số không thành công một **hệ thống Database SQL Server**.
- Thiết kế tương đối chỉn chu cho cấu trúc **Schema, định tuyến tốt Primary & Foreign Key**.
- Tự tay tạo lập các câu truy vấn phức tạp và đầy đủ cho nhóm **CRUD Operations**.
- Kết nối thành công và thành thạo giao diện làm việc của **SSMS cùng với Azure Data Studio**.
- Chủ động chuyển đổi qua lại giữa môi trường offline và nền tảng hạ tầng **AWS RDS (SQL Server)**.
- Biết cách tìm nguyên nhân chậm của câu truy vấn nhờ việc quan sát **thời gian chạy và Execution Plans**.

#### Tóm tắt các công cụ và cấu trúc

- **Loại Database**: Máy chủ Microsoft SQL (Mô hình CSDL Quan hệ).
- **Mô hình định tuyến**:
  - Sơ đồ quan hệ nối bảng thực tế.
  - Phân luồng khoá chính và ngoại.
- **Tiện ích can thiệp**:
  - Bộ SSMS & giao diện Azure Data Studio.
- **Giám sát hiệu suất**:
  - Dò độ trễ dữ liệu căn bản.
  - Soi chiếu qua biểu đồ thao tác (Execution Plan).