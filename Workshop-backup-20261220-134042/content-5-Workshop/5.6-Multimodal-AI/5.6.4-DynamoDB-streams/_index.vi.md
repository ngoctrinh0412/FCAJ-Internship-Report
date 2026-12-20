---
title: "Cấu hình DynamoDB Streams"
weight: 4
chapter: false
pre: "<b>5.6.4. </b>"
---

<!-- MEM 3 -->

DynamoDB Streams dự kiến cung cấp sự kiện thay đổi dữ liệu để xử lý báo cáo mới hoặc cập nhật.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Cần xác nhận bảng nào đã bật Stream, view type, Stream ARN, Region và trạng thái bật. Không bật Stream trên bảng dùng chung khi chưa kiểm tra ảnh hưởng.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Amazon DynamoDB.
2. Lựa chọn Table cần bật Streams.
3. Mở phần cấu hình Streams.
4. Bật DynamoDB Streams.
5. Chọn Stream view type phù hợp với mã xử lý.
6. Lưu cấu hình.
7. Kiểm tra Stream ARN.

### Thông tin và ghi nhận từ quá trình triển khai

Tên bảng, Stream view type và ARN chưa được truy xuất; phải đối chiếu trước khi bật trên bảng đang hoạt động.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| DynamoDB Table | **🟨 CẦN XÁC MINH** |
| Stream view type | **🟨 CẦN XÁC MINH** |
| Stream ARN / Status | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: DynamoDB Streams và Stream ARN**

<!-- ![DynamoDB Streams và Stream ARN](/images/5-workshop/5.6.4/evidence-01.png) -->
