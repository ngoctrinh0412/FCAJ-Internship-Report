---
title: "Thiết lập Vector Bucket và Vector Index"
weight: 3
chapter: false
pre: "<b>5.6.3. </b>"
---

<!-- MEM 3 -->

Vector storage giữ embedding và metadata. Chỉ thiết lập Vector Bucket và Vector Index theo công nghệ và model thật mà nhóm sử dụng.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** S3 Vectors mới là thiết kế đã trao đổi. Sydney từng list thành công nhưng chưa có bằng chứng Vector Bucket/Index đã tạo; Virginia/Singapore từng bị SCP deny. Cần xác nhận công nghệ thật, Region, bucket/index, dimension, metric, metadata và kết quả truy vấn.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Kiểm tra khả năng sử dụng S3 Vectors tại Region triển khai.
2. Truy cập Amazon S3 Vectors nếu dịch vụ khả dụng và nhóm xác nhận thực tế sử dụng.
3. Tạo Vector Bucket.
4. Tạo Vector Index.
5. Cấu hình Index name.
6. Cấu hình Vector dimension.
7. Cấu hình Distance metric.
8. Cấu hình quyền truy cập Vector Index.
9. Thử nghiệm ghi và truy vấn Vector.
10. Kiểm tra kết quả.

### Thông tin và ghi nhận từ quá trình triển khai

S3 Vectors là hướng thiết kế ban đầu. Trước khi tạo, kiểm tra quyền và khả năng sử dụng dịch vụ tại Sydney.

Lần kiểm tra trước gặp hạn chế SCP tại Virginia/Singapore và chưa xác nhận triển khai thành công S3 Vectors tại Sydney. Nếu nhóm sử dụng giải pháp lưu vector khác, cập nhật mục theo công nghệ thật; không tự thêm giải pháp.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Vector storage thực tế / Region | **🟨 CẦN XÁC MINH** |
| Vector Bucket name | **🟨 CẦN XÁC MINH** |
| Vector Index name/ARN | **🟨 CẦN XÁC MINH** |
| Dimension và Distance metric | **🟨 CẦN XÁC MINH** |
| Metadata, quyền truy cập | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Vector Bucket và Vector Index nếu đã tạo**

<!-- ![Vector Bucket và Vector Index nếu đã tạo](/images/5-workshop/5.6.3/evidence-01.png) -->
