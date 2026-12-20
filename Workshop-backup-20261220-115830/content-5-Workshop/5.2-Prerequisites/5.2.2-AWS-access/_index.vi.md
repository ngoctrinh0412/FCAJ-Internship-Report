---
title: "Kiểm tra quyền truy cập AWS"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

### Các bước thực hiện

1. Truy cập AWS IAM.
2. Kiểm tra danh tính và quyền của tài khoản hiện tại.
3. Kiểm tra quyền sử dụng các dịch vụ AWS.
4. Kiểm tra các giới hạn SCP.
5. Xác định quyền cần thiết cho từng thành viên.

### Cấu hình quyền truy cập

Tài khoản AWS triển khai LostLink sử dụng IAM Role `AccountFullAccessRole` để tạo, cấu hình và quản lý các tài nguyên của hệ thống.

| **Thông số** | **Giá trị** |
| ------------ | ----------- |
| IAM Role | `AccountFullAccessRole` |
| Managed Policy | `AdministratorAccess` |
| Inline Policies | Không có |
| Phương thức truy cập | Assume Role |
| Max Session Duration | 12 giờ |
#
![IAM Role Permissions](/images/5-workshop/5.2.2/evidence-02.png)
