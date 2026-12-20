---
title: "Tạo Lambda Functions"
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

<!-- MEM 2 -->

AWS Lambda xử lý các tác vụ nghiệp vụ và AI. Thực hiện một quy trình tạo chung cho từng Function và thay đổi cấu hình theo bảng thực tế.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Chỉ xác nhận tên lostlink-api và Role tương ứng. Cần xác minh danh sách Lambda còn lại, runtime, architecture, memory, timeout và Execution Role của từng Function từ MEM 2/MEM 3.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập AWS Lambda.
2. Chọn Functions → Create function.
3. Chọn phương thức tạo Function.
4. Nhập Function name. **🟨 Cần đối chiếu thực tế.**
5. Lựa chọn Runtime. **🟨 Cần đối chiếu thực tế.**
6. Lựa chọn Architecture. **🟨 Cần đối chiếu thực tế.**
7. Gắn IAM Execution Role. **🟨 Cần đối chiếu thực tế.**
8. Tạo Function.
9. Cấu hình Memory và Timeout theo yêu cầu. **🟨 Cần đối chiếu thực tế.**
10. Lặp lại đối với các Lambda Functions còn lại. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Không tự đặt tên/runtime/timeout/memory cho các Lambda chưa được xác nhận.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Backend function | `lostlink-api` |
| Execution Role | `lostlink-api-lambda-role` |
| Runtime, Architecture, Handler | **🟨 CẦN XÁC MINH** |
| Memory, Timeout | **🟨 CẦN XÁC MINH** |
| Processing/Search/WebSocket Functions | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Create Lambda Function**

<!-- ![Create Lambda Function](/images/5-workshop/5.5.1/evidence-01.png) -->

> **Chèn hình: Lambda Functions đã tạo**

<!-- ![Lambda Functions đã tạo](/images/5-workshop/5.5.1/evidence-02.png) -->
