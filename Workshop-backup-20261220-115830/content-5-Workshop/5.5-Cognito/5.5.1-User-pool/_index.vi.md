---
title: "Tạo Cognito User Pool"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

<!-- MEM 1 -->

Amazon Cognito quản lý danh tính người dùng LostLink. User Pool cung cấp chức năng đăng ký, đăng nhập và token phục vụ các API được bảo vệ.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đã ghi nhận User Pool ID ap-southeast-2_QQNI6E8eK; tên Pool, phương thức đăng nhập, thuộc tính đăng ký, password policy, MFA và xác minh tài khoản cần kiểm tra lại. ID mới sẽ được AWS cấp khi tạo lại.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Amazon Cognito.
2. Chọn User pools.
3. Thực hiện tạo User Pool.
4. Cấu hình phương thức đăng nhập. **🟨 Cần đối chiếu thực tế.**
5. Cấu hình thông tin đăng ký người dùng. **🟨 Cần đối chiếu thực tế.**
6. Cấu hình Password Policy và xác minh tài khoản. **🟨 Cần đối chiếu thực tế.**
7. Nhập User Pool name. **🟨 Cần đối chiếu thực tế.**
8. Tạo User Pool.
9. Lưu User Pool ID.

### Thông tin và ghi nhận từ quá trình triển khai

Lịch sử trao đổi ghi nhận User Pool ID: `ap-southeast-2_QQNI6E8eK`. Khi thực hành lại, dùng ID được AWS cấp cho User Pool mới. Tên pool, phương thức đăng nhập và chính sách chưa được xác minh đầy đủ.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Region | `ap-southeast-2` |
| User Pool ID (lịch sử) | `ap-southeast-2_QQNI6E8eK` |
| Pool name | **🟨 CẦN XÁC MINH** |
| Sign-in options, attributes, Password Policy | **🟨 CẦN XÁC MINH** |
| Verification, MFA | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Cognito User Pool và User Pool ID**

<!-- ![Cognito User Pool và User Pool ID](/images/5-workshop/5.4.1/evidence-01.png) -->
