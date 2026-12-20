---
title: "Cấu hình kết nối Cognito và Backend"
weight: 2
chapter: false
pre: "<b>5.8.2. </b>"
---

<!-- MEM 4 -->

Kết nối giao diện với Cognito và Backend theo các thông số đã chuẩn bị ở mục [5.4](../../5.4-cognito/) và [5.7](../../5.7-api-gateway/).

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 4:** Cần file env thực tế, tên key, Cognito Domain, HTTP API và WebSocket endpoint, mock flag và kết quả kết nối. VITE_USE_MOCK=true chỉ từng ghi nhận trong .env.example; không đưa secret/token vào browser.
{{< /lostlink-warning >}}

### 1. Environment Variables – Cognito

1. Chuẩn bị file cấu hình môi trường Frontend. **🟨 Cần đối chiếu thực tế.**
2. Cấu hình AWS Region.
3. Cấu hình Cognito User Pool ID.
4. Cấu hình Cognito App Client ID. **🟨 Cần đối chiếu thực tế.**
5. Cấu hình Cognito Domain. **🟨 Cần đối chiếu thực tế.**

### 2. HTTP API & WebSocket

Lấy Invoke URL và WebSocket Endpoint từ [Stage của từng API](../../5.7-api-gateway/5.7.1-api-gateway/#stage). Đối chiếu tên biến với mã nguồn trước khi cập nhật file môi trường.

1. Cấu hình HTTP API Endpoint. **🟨 Cần đối chiếu thực tế.**
2. Cấu hình WebSocket Endpoint nếu đã triển khai. **🟨 Cần đối chiếu thực tế.**
3. Kiểm tra chế độ Mock Data. **🟨 Cần đối chiếu thực tế.**
4. Kiểm tra kết nối với Backend. **🟨 Cần đối chiếu thực tế.**
5. Kiểm tra cách Frontend gửi JWT cho HTTP Routes cần bảo vệ và thông tin xác thực khi mở WebSocket theo [mục 5.7.2](../../5.7-api-gateway/5.7.2-authentication-cors/). Chỉ tắt mock sau khi xác nhận Backend thật hoạt động.

Xác định đường dẫn callback và logout trong mã nguồn. Hoàn thiện URL trên môi trường Hosting sau khi [tạo ứng dụng Amplify](../5.8.4-amplify/#hosting).

### Thông tin và ghi nhận từ quá trình triển khai

Lịch sử trao đổi ghi nhận .env.example có `VITE_USE_MOCK=true`; cần kiểm tra lại file hiện tại. Không tự đặt tên biến cho endpoint và không đưa secret/token vào frontend.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Region / User Pool ID / App Client ID | Lấy từ mục [5.4](../../5.4-cognito/); kiểm tra giá trị đang deploy |
| Cognito Domain / HTTP endpoint | **🟨 CẦN XÁC MINH** |
| WebSocket endpoint | **🟨 CẦN XÁC MINH** |
| Mock flag, env keys | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Cấu hình kết nối Frontend đã che dữ liệu nhạy cảm**

<!-- ![Cấu hình kết nối Frontend đã che dữ liệu nhạy cảm](/images/5-workshop/5.8.2/evidence-01.png) -->
