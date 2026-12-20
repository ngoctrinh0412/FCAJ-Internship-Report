---
title: "Tích hợp DynamoDB Streams với Processing Lambda"
weight: 6
chapter: false
pre: "<b>5.6.6. </b>"
---

<!-- MEM 3 -->

Event Source Mapping liên kết Stream với Processing Lambda để tự động chạy pipeline theo sự kiện. Cần kiểm tra điều kiện filter và idempotency để tránh lặp.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Chưa có tên Processing Function, Event Source Mapping, Starting position, Batch size, filter JSON, quyền đọc Stream và kết quả trigger. Cần dùng cấu hình thật từ MEM 3.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Processing Lambda.
2. Chọn Add trigger.
3. Chọn DynamoDB.
4. Lựa chọn DynamoDB Table và Stream.
5. Cấu hình Starting position.
6. Cấu hình Batch size.
7. Cấu hình Event filtering.
8. Kiểm tra quyền IAM Execution Role.
9. Tạo Event Source Mapping.
10. Kiểm thử bằng cách tạo hoặc cập nhật báo cáo.
11. Kiểm tra CloudWatch Logs và kết quả xử lý.

### Thông tin và ghi nhận từ quá trình triển khai

Thiết kế đã trao đổi yêu cầu idempotency và filter Streams; chưa có cấu hình mapping thực tế hoặc kết quả kiểm thử.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Processing Lambda name | **🟨 CẦN XÁC MINH** |
| Event source ARN | **🟨 CẦN XÁC MINH** |
| Starting position, Batch size | **🟨 CẦN XÁC MINH** |
| Filter criteria JSON / quyền Role | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: DynamoDB Trigger**

<!-- ![DynamoDB Trigger](/images/5-workshop/5.6.6/evidence-01.png) -->

> **Chèn hình: Event filtering và Event Source Mapping**

<!-- ![Event filtering và Event Source Mapping](/images/5-workshop/5.6.6/evidence-02.png) -->
