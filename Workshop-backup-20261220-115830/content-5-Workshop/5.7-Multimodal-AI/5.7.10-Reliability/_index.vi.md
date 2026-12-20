---
title: "Xử lý Retry, Idempotency và Duplicate Events"
weight: 10
chapter: false
pre: "<b>5.6.10. </b>"
---

<!-- MEM 3 -->

Pipeline bất đồng bộ cần xử lý lỗi tạm thời và sự kiện phát lại mà không tạo bản ghi, vector hay thông báo trùng.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** PENDING/PROCESSING/READY/FAILED là vòng đời đã trao đổi, chưa xác nhận được mã thực tế. Cần kiểm tra retry, giới hạn retry, idempotency key, filter, dedup, update/delete vector và lỗi/thông báo trùng.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Kiểm tra trạng thái xử lý của báo cáo.
2. Cấu hình cơ chế Retry theo mã nguồn.
3. Xây dựng cơ chế Idempotency.
4. Xử lý sự kiện trùng lặp từ DynamoDB Streams.
5. Ngăn việc kích hoạt Lambda lặp lại.
6. Xử lý lỗi trong quá trình gọi AI.
7. Xử lý cập nhật hoặc xóa Vector.
8. Kiểm tra thông báo trùng lặp.
9. Kiểm thử các trường hợp lỗi và Retry.

### Thông tin và ghi nhận từ quá trình triển khai

Đây là các yêu cầu độ tin cậy đã được trao đổi, không phải bằng chứng nhóm đã triển khai tất cả.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Processing states | PENDING / PROCESSING / READY / FAILED (thiết kế trao đổi, chưa xác nhận code) |
| Retry / dedup / idempotency key | **🟨 CẦN XÁC MINH** |
| Vector versioning, cleanup, notification dedup | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Processing states và kiểm thử duplicate events**

<!-- ![Processing states và kiểm thử duplicate events](/images/5-workshop/5.6.10/evidence-01.png) -->
