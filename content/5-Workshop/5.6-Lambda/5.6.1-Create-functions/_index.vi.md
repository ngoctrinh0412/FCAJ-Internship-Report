---
title: "Tạo Lambda Functions"
weight: 1
chapter: false
pre: "<b>5.6.1. </b>"
---

1. Mở **AWS Lambda → Functions → Create function** tại Sydney.
2. Chọn phương thức tạo Function phù hợp với mã nguồn.
3. Nhập Function name, chọn Runtime và Architecture theo mã triển khai.
4. Trong Permissions, chọn Execution Role đã chuẩn bị ở mục 5.4.
5. Tạo Function và lặp lại cho các Function còn lại.

| Function | Execution Role | Trạng thái |
| --- | --- | --- |
| lostlink-api | lostlink-api-lambda-role | Đã tạo |
| Processing Lambda | Cần xác minh | Thiết kế |
| Search Lambda | Cần xác minh | Thiết kế |
| Thành phần WebSocket | Cần xác minh | Mục bổ sung |

Không tự đặt tên/runtime/timeout/memory cho các Lambda chưa được xác nhận.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Create Lambda Function**

<!-- ![Create Lambda Function](/images/5-workshop/5.6.1/evidence-01.png) -->

> **Chèn hình: Lambda Functions đã tạo**

<!-- ![Lambda Functions đã tạo](/images/5-workshop/5.6.1/evidence-02.png) -->
