---
title: "Tạo WebSocket"
weight: 2
chapter: false
pre: "<b>5.7.2. </b>"
---

<!-- MEM 2 -->

WebSocket được đưa vào thiết kế để hỗ trợ luồng thông báo kết quả đối sánh. Chỉ thực hiện các bước này nếu nhóm thực sự sử dụng WebSocket.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Toàn bộ WebSocket API chưa xác minh: API name/ID, Region, stage, endpoint, Route selection expression, Route keys, connection storage, Lambda integrations, cơ chế auth và quyền gửi thông báo. Không mặc định JWT HTTP API áp dụng cho WebSocket.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Amazon API Gateway.
2. Chọn Create API.
3. Lựa chọn WebSocket API.
4. Nhập API name.
5. Cấu hình Route selection expression.
6. Thiết lập các Routes theo mã nguồn triển khai.
7. Cấu hình cơ chế xác thực kết nối.
8. Cấu hình Stage.
9. Deploy WebSocket API.
10. Lưu WebSocket Endpoint.
11. Kiểm tra kết nối và ngắt kết nối.
12. Kiểm thử gửi và nhận thông báo.

### Thông tin và ghi nhận từ quá trình triển khai

WebSocket là mục mới được bổ sung theo mục lục để hỗ trợ trao đổi thông báo giữa hệ thống và người dùng. Chưa có cấu hình triển khai thực tế.


Không áp dụng JWT Authorizer của HTTP API một cách mặc định cho WebSocket. Chưa ghi nhận dịch vụ SNS/SES hay cơ chế thông báo khác.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| WebSocket API name, ID, Region | **🟨 CẦN XÁC MINH** |
| Route selection expression / Stage | **🟨 CẦN XÁC MINH** |
| WebSocket URL / Route keys | **🟨 CẦN XÁC MINH** |
| Connection storage, auth, Lambda, notification | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Create WebSocket API**

<!-- ![Create WebSocket API](/images/5-workshop/5.7.2/evidence-01.png) -->

> **Chèn hình: WebSocket routes và Stage**

<!-- ![WebSocket routes và Stage](/images/5-workshop/5.7.2/evidence-02.png) -->
