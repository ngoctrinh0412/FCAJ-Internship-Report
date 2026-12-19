---
title: "Tích hợp DynamoDB Streams với Processing Lambda"
weight: 6
chapter: false
pre: "<b>5.7.6. </b>"
---

1. Mở Processing Lambda thực tế và phần Add trigger.
2. Chọn DynamoDB, sau đó chọn bảng/Stream đã chuẩn bị.
3. Cấu hình batching, starting position và event filter theo mã xử lý.
4. Kiểm tra Execution Role có quyền đọc Stream và các tài nguyên cần thiết.
5. Tạo Event Source Mapping; thử ghi một báo cáo hợp lệ và đối chiếu Logs.
6. Kiểm tra filter không kích hoạt lặp khi Lambda cập nhật trạng thái.

Thiết kế đã trao đổi yêu cầu idempotency và filter Streams; chưa có cấu hình mapping thực tế hoặc kết quả kiểm thử.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: DynamoDB Trigger**

<!-- ![DynamoDB Trigger](/images/5-workshop/5.7.6/evidence-01.png) -->

> **Chèn hình: Event filtering và Event Source Mapping**

<!-- ![Event filtering và Event Source Mapping](/images/5-workshop/5.7.6/evidence-02.png) -->
