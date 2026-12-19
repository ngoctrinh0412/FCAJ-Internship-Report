---
title: "Cấu hình Callback URL và Logout URL"
weight: 4
chapter: false
pre: "<b>5.5.4. </b>"
---

1. Mở User Pool → App Client đã tạo.
2. Tìm phần cấu hình đăng nhập/managed login.
3. Đối chiếu callback route và logout route với mã Frontend.
4. Thêm các URL hợp lệ của môi trường triển khai, lưu cấu hình.
5. Sau khi có địa chỉ Amplify thật ở mục 5.9, quay lại kiểm tra và cập nhật URL chính xác; thử đăng nhập/đăng xuất.

URL Hosting đã từng ghi nhận: https://lostlink-frontend.amplify.app/ . Đây là địa chỉ website, không mặc định là callback path. Cấu hình callback/logout đầy đủ chưa được xác nhận.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Allowed callback URLs và sign-out URLs**

<!-- ![Allowed callback URLs và sign-out URLs](/images/5-workshop/5.5.4/evidence-01.png) -->
