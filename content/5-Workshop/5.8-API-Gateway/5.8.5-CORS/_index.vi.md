---
title: "Cấu hình CORS"
weight: 5
chapter: false
pre: "<b>5.8.5. </b>"
---

1. Mở HTTP API → CORS.
2. Đối chiếu origin của Frontend, HTTP Methods và Headers mà ứng dụng thực sự gửi.
3. Cấu hình danh sách origin, method và header tương ứng; tránh mở rộng không cần thiết.
4. Lưu cấu hình và kiểm tra yêu cầu từ Frontend.
5. Sau khi triển khai Amplify ở mục 5.9, quay lại cập nhật đúng origin của website.

Địa chỉ Hosting từng ghi nhận là https://lostlink-frontend.amplify.app/ ; cấu hình Allow origins/methods/headers thực tế chưa được xác nhận. CORS không thay thế xác thực API.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: CORS configuration**

<!-- ![CORS configuration](/images/5-workshop/5.8.5/evidence-01.png) -->
