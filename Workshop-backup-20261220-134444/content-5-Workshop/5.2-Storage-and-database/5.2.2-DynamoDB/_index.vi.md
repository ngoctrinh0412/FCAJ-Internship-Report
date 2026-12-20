---
title: "Tạo các DynamoDB Tables"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

<!-- MEM 2 -->

DynamoDB giữ thông tin bài đăng và các dữ liệu nghiệp vụ theo thiết kế Backend. Xác định khóa và mô hình truy vấn trước khi tạo để các Lambda sử dụng đúng bảng.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Toàn bộ tên bảng LostLink, partition/sort key, kiểu dữ liệu key, GSI/LSI, capacity mode, ARN và chức năng bảng chưa được xác nhận. Lấy trực tiếp từ DynamoDB và repository Backend; không sử dụng precheck-reports.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Amazon DynamoDB.
2. Chọn Tables → Create table.
3. Nhập Table name. **🟨 Cần đối chiếu thực tế.**
4. Cấu hình Partition key. **🟨 Cần đối chiếu thực tế.**
5. Cấu hình Sort key nếu có. **🟨 Cần đối chiếu thực tế.**
6. Cấu hình Capacity mode. **🟨 Cần đối chiếu thực tế.**
7. Tạo Table. **🟨 Cần đối chiếu thực tế.**
8. Cấu hình Secondary Indexes nếu có. **🟨 Cần đối chiếu thực tế.**
9. Kiểm tra Table và Indexes vừa tạo. **🟨 Cần đối chiếu thực tế.**
10. Lặp lại đối với các bảng còn lại đã được xác nhận; ghi lại ARN của từng bảng. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Chưa có tên bảng LostLink và schema đã xác nhận. Bảng `precheck-reports` đã có sẵn từ trước; không coi là bảng LostLink.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Tên bảng, chức năng | **🟨 CẦN XÁC MINH** |
| Partition key / kiểu dữ liệu | **🟨 CẦN XÁC MINH** |
| Sort key / kiểu dữ liệu | **🟨 CẦN XÁC MINH** |
| Capacity mode, Secondary Indexes | **🟨 CẦN XÁC MINH** |
| Table ARN / Region | **🟨 CẦN XÁC MINH** |

Lặp lại bảng này cho mỗi DynamoDB Table thực tế thay vì tạo một tên bảng giả.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Danh sách DynamoDB Tables và Keys**

<!-- ![Danh sách DynamoDB Tables và Keys](/images/5-workshop/5.2.2/evidence-01.png) -->
