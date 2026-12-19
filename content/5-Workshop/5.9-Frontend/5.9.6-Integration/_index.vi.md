---
title: "Hoàn thiện cấu hình tích hợp"
weight: 6
chapter: false
pre: "<b>5.9.6. </b>"
---

1. Lấy Hosting URL của bản Amplify vừa deploy.
2. Quay lại Cognito ở mục 5.5.4, kiểm tra callback/logout URL.
3. Quay lại HTTP API ở mục 5.8.5, cập nhật đúng CORS origin.
4. Kiểm tra JWT, API endpoint và cấu hình Frontend. Với WebSocket, kiểm tra endpoint và luồng nhận thông báo nếu có triển khai.
5. Kiểm thử Backend thật, chỉ tắt mock khi các kết nối đã hoạt động.
6. Build và deploy lại theo mục 5.9.3–5.9.4.
7. Thực hiện các kịch bản End-to-End ở mục 5.10.3.

Không ghi nhận tích hợp hoàn chỉnh nếu mới kiểm thử website demo.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Frontend kết nối API và xác thực**

<!-- ![Frontend kết nối API và xác thực](/images/5-workshop/5.9.6/evidence-01.png) -->

> **Chèn hình: Thông báo WebSocket nếu đã tích hợp**

<!-- ![Thông báo WebSocket nếu đã tích hợp](/images/5-workshop/5.9.6/evidence-02.png) -->
