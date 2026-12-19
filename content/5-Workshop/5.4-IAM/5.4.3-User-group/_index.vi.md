---
title: "Tạo Group User"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

1. Truy cập **IAM → User groups → Create group**.
2. Nhập tên Group theo phân công của nhóm.
3. Chọn IAM Users cần đưa vào Group (nếu đã được tạo).
4. Gắn Policies theo phạm vi công việc của thành viên.
5. Review rồi tạo Group; kiểm tra quyền sau khi thành viên đăng nhập.
6. Không dùng Group này làm Lambda Execution Role và không cung cấp access key không cần thiết.

Các chat ghi nhận việc trao đổi về quyền truy cập thành viên, chưa xác nhận tên Group, danh sách User hay policy được gắn. Các cấu hình này phải lấy từ tài khoản triển khai.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: IAM User groups và Members**

<!-- ![IAM User groups và Members](/images/5-workshop/5.4.3/evidence-01.png) -->
