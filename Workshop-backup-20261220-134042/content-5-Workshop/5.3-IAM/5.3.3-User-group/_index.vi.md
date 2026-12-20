---
title: "Tạo Group User"
weight: 3
chapter: false
pre: "<b>5.3.3. </b>"
---

<!-- MEM 1 -->

User Group là cách tập hợp IAM Users để quản lý quyền theo nhóm. Chỉ áp dụng nếu đây là hình thức nhóm đã sử dụng.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Chưa xác nhận có IAM User Group, tên Group, thành viên hoặc Policies thực tế. Nếu nhóm dùng phương thức quản lý truy cập khác, chỉnh nội dung theo thực tế.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập IAM → User groups.
2. Chọn Create group.
3. Nhập User group name.
4. Lựa chọn các IAM Users.
5. Gắn Permissions Policies cho Group.
6. Tạo User Group.
7. Kiểm tra danh sách thành viên.
8. Kiểm tra quyền truy cập của thành viên.

### Thông tin và ghi nhận từ quá trình triển khai

Các chat ghi nhận việc trao đổi về quyền truy cập thành viên, chưa xác nhận tên Group, danh sách User hay policy được gắn. Các cấu hình này phải lấy từ tài khoản triển khai.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| User Group name | **🟨 CẦN XÁC MINH** |
| IAM Users, Permissions Policies | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: IAM User groups và Members**

<!-- ![IAM User groups và Members](/images/5-workshop/5.3.3/evidence-01.png) -->
