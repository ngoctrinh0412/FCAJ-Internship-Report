---
title: "Cấu hình xác thực và CORS"
weight: 2
chapter: false
pre: "<b>5.7.2. </b>"
---

<!-- MEM 1 -->

### 1. HTTP API – JWT Authorizer {#jwt}

JWT Authorizer của HTTP API kiểm tra token từ Cognito trước khi chuyển yêu cầu đến Lambda đối với Route cần bảo vệ.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** JWT Authorizer chưa được xác nhận gắn đầy đủ. Cần tên, Identity source, Issuer URL, Audience, danh sách route cần bảo vệ và kết quả có/không token; không chèn token thật.
{{< /lostlink-warning >}}

1. Truy cập HTTP API.
2. Chọn Authorization.
3. Chọn Create authorizer. **🟨 Cần đối chiếu thực tế.**
4. Lựa chọn JWT Authorizer. **🟨 Cần đối chiếu thực tế.**
5. Nhập Authorizer name. **🟨 Cần đối chiếu thực tế.**
6. Cấu hình Identity source. **🟨 Cần đối chiếu thực tế.**
7. Cấu hình Issuer URL từ Cognito. **🟨 Cần đối chiếu thực tế.**
8. Cấu hình Audience từ App Client. **🟨 Cần đối chiếu thực tế.**
9. Tạo Authorizer. **🟨 Cần đối chiếu thực tế.**
10. Gắn Authorizer vào các HTTP Routes cần bảo vệ. **🟨 Cần đối chiếu thực tế.**

Áp dụng thay đổi cho [Stage](../5.7.1-api-gateway/#stage) trước khi kiểm thử.

1. Kiểm thử API có Token hợp lệ. **🟨 Cần đối chiếu thực tế.**
2. Kiểm thử API không có Token. **🟨 Cần đối chiếu thực tế.**

Bản hướng dẫn trước nêu Identity source `$request.header.Authorization` và Audience là App Client ID như cấu hình dự kiến. Issuer, tên Authorizer, Route được gắn và kết quả kiểm thử thực tế cần đối chiếu. Không chép token vào Workshop.

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Authorizer name | **🟨 CẦN XÁC MINH** |
| Identity source / Issuer URL | **🟨 CẦN XÁC MINH** |
| Audience / Protected routes | **🟨 CẦN XÁC MINH** |
| Test có / không token | **🟨 CẦN XÁC MINH** |

### 2. WebSocket API – `CUSTOM` / `$connect` {#connect}

Nếu triển khai WebSocket, dùng Lambda authorizer loại `REQUEST` để xác thực khi mở kết nối. Chỉ gắn authorizer này vào route `$connect`. JWT Authorizer của HTTP API không áp dụng cho WebSocket. Cấu hình thực tế của LostLink vẫn cần xác minh.

1. Trong WebSocket API, tạo hoặc chọn Lambda authorizer. Đối chiếu nguồn thông tin xác thực với mã Frontend và Lambda.
2. Mở **Routes → `$connect`**, đặt Authorization là `CUSTOM` và chọn authorizer vừa kiểm tra. Lambda Integration xử lý kết nối là một cấu hình riêng.
3. Triển khai thay đổi lên Stage và thử mở kết nối mới với thông tin xác thực hợp lệ, thiếu hoặc không hợp lệ. Ghi lại kết quả từng trường hợp.

### 3. HTTP API – CORS {#cors}

CORS cho phép trình duyệt gọi HTTP API từ origin của giao diện. Đây không phải cơ chế xác thực, vì vậy cần duy trì JWT cho các Route cần bảo vệ.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Thiếu Allow origins, methods, headers, credentials và kết quả preflight/browser thực tế. Hosting URL cũ không đồng nghĩa CORS đã được cấu hình.
{{< /lostlink-warning >}}

Đối chiếu methods, headers và credentials với yêu cầu của Frontend. Khi đã có Hosting URL ở [mục 5.8.4](../../5.8-frontend/5.8.4-amplify/#hosting), thực hiện các bước sau cho origin của Amplify.

1. Truy cập HTTP API.
2. Chọn CORS.
3. Cấu hình Allow origins. **🟨 Cần đối chiếu thực tế.**
4. Cấu hình Allow methods. **🟨 Cần đối chiếu thực tế.**
5. Cấu hình Allow headers. **🟨 Cần đối chiếu thực tế.**
6. Kiểm tra cấu hình liên quan. **🟨 Cần đối chiếu thực tế.**
7. Lưu cấu hình. **🟨 Cần đối chiếu thực tế.**
8. Áp dụng thay đổi cho Stage và kiểm tra preflight trên trình duyệt.
9. Kiểm thử kết nối từ Frontend. **🟨 Cần đối chiếu thực tế.**

Địa chỉ Hosting từng ghi nhận là https://lostlink-frontend.amplify.app/ ; cấu hình Allow origins/methods/headers thực tế chưa được xác nhận. CORS không thay thế xác thực API.

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Allow origins, methods, headers | **🟨 CẦN XÁC MINH** |
| Allow credentials / Max age (nếu dùng) | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: JWT Authorizer**

<!-- ![JWT Authorizer](/images/5-workshop/5.7.2/jwt-evidence-01.png) -->

> **Chèn hình: Authorization trên HTTP Routes**

<!-- ![Authorization trên HTTP Routes](/images/5-workshop/5.7.2/jwt-evidence-02.png) -->

> **Chèn hình: CORS configuration**

<!-- ![CORS configuration](/images/5-workshop/5.7.2/cors-evidence-01.png) -->
