---
title: "Hoàn thiện cấu hình tích hợp"
weight: 6
chapter: false
pre: "<b>5.8.6. </b>"
---

<!-- MEM 4 -->

Sau khi có URL Hosting, hoàn thiện các thiết lập giữa Cognito, API Gateway và Frontend rồi triển khai lại.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 4:** Cần xác nhận callback/logout, CORS, hai endpoint, JWT, trạng thái mock, build/redeploy và kết quả End-to-End. Chỉ tắt mock khi Backend thật hoạt động.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Cập nhật Callback URL trong Cognito.
2. Cập nhật Logout URL.
3. Cập nhật CORS trong API Gateway.
4. Kiểm tra HTTP API Endpoint.
5. Kiểm tra WebSocket Endpoint nếu đã triển khai.
6. Kiểm tra JWT Authentication.
7. Hoàn thiện cấu hình kết nối Frontend.
8. Build lại ứng dụng.
9. Redeploy trên AWS Amplify.
10. Kiểm thử lại toàn bộ kết nối.

### Thông tin và ghi nhận từ quá trình triển khai

Không ghi nhận tích hợp hoàn chỉnh nếu mới kiểm thử website demo.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Frontend kết nối API và xác thực**

<!-- ![Frontend kết nối API và xác thực](/images/5-workshop/5.8.6/evidence-01.png) -->

> **Chèn hình: Thông báo WebSocket nếu đã tích hợp**

<!-- ![Thông báo WebSocket nếu đã tích hợp](/images/5-workshop/5.8.6/evidence-02.png) -->
