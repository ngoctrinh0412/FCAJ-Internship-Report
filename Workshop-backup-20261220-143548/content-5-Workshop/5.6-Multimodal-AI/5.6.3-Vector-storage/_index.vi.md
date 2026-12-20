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
4. Chọn tạo Vector Index và nhập Index name.
5. Đối chiếu số chiều với đầu ra của [Embedding Pipeline](../5.6.2-embedding/). Thiết kế ở [5.1.4](../../5.1-workshop-overview/5.1.4-aws-services/) nêu 1024 chiều. Xác minh giá trị thực tế trước khi tạo Index.
6. Cấu hình Vector dimension và Distance metric.
7. Tạo Vector Index.
8. Cấu hình quyền truy cập Vector Index.
9. Thử nghiệm ghi và truy vấn Vector.
10. Kiểm tra kết quả.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Vector storage thực tế / Region | **🟨 CẦN XÁC MINH** |
| Vector Bucket name | **🟨 CẦN XÁC MINH** |
| Vector Index name/ARN | **🟨 CẦN XÁC MINH** |
| Dimension và Distance metric | **🟨 CẦN XÁC MINH** |
| Metadata, quyền truy cập | **🟨 CẦN XÁC MINH** |

**Minh chứng LostLink** — Vector Bucket và Vector Index nếu đã tạo.
