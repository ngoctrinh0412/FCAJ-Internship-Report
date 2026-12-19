---
title: "Tạo WebSocket"
weight: 2
chapter: false
pre: "<b>5.8.2. </b>"
---

WebSocket là mục mới được bổ sung theo mục lục để hỗ trợ trao đổi thông báo giữa hệ thống và người dùng. Chưa có cấu hình triển khai thực tế.

1. Mở **API Gateway → Create API**, chọn **WebSocket API**.
2. Nhập tên API và Route selection expression đúng theo mã nguồn WebSocket của nhóm.
3. Kiểm tra các route kết nối, ngắt kết nối và xử lý thông điệp thực tế; cấu hình integration tương ứng theo mục 5.8.3.
4. Tạo Stage, deploy API và ghi lại địa chỉ WebSocket.
5. Đối chiếu cơ chế xác thực, quản lý kết nối và quyền gửi thông báo với Lambda thực tế.
6. Chỉ tích hợp frontend và thử gửi thông báo khi có API, route và mapping đã xác nhận.

| Cấu hình cần đối chiếu | Nơi lấy |
| --- | --- |
| Tên API, Stage, endpoint | WebSocket API Console |
| Route selection expression, routes | API Gateway và mã nguồn |
| Integration, xác thực, quản lý kết nối | Lambda và API Gateway |

Không áp dụng JWT Authorizer của HTTP API một cách mặc định cho WebSocket. Chưa ghi nhận dịch vụ SNS/SES hay cơ chế thông báo khác.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Create WebSocket API**

<!-- ![Create WebSocket API](/images/5-workshop/5.8.2/evidence-01.png) -->

> **Chèn hình: WebSocket routes và Stage**

<!-- ![WebSocket routes và Stage](/images/5-workshop/5.8.2/evidence-02.png) -->
