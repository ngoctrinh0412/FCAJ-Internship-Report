---
title: "Tạo Amazon S3 Bucket"
weight: 1
chapter: false
pre: "<b>5.2.1. </b>"
---

<!-- MEM 1 -->

Amazon S3 lưu hình ảnh đồ vật do người dùng tải lên. Trong LostLink, dữ liệu cần được bảo vệ khỏi truy cập công khai và chỉ cấp quyền cho thành phần cần thiết.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Block Public Access và Sydney đã được ghi nhận. Thiếu tên/ARN Bucket thật, Object Ownership, Versioning, Encryption và danh sách Bucket. Không tự lấy tên ví dụ lostlink-images làm tên triển khai.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Amazon S3.
2. Chọn Create bucket.
3. Nhập Bucket name. **🟨 Cần đối chiếu thực tế.**
4. Lựa chọn AWS Region.
5. Cấu hình Object Ownership. **🟨 Cần đối chiếu thực tế.**
6. Cấu hình Block Public Access.
7. Kiểm tra Bucket Versioning và Encryption. **🟨 Cần đối chiếu thực tế.**
8. Tạo Bucket.
9. Kiểm tra thông tin Bucket vừa tạo.

### Thông tin và ghi nhận từ quá trình triển khai

Bản cũ từng đề xuất tên có tiền tố lostlink-images; không sử dụng tên đó như tên tài nguyên đã được xác nhận.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Region | `ap-southeast-2` |
| Block Public Access | Enabled (đã ghi nhận) |
| Bucket name và ARN | **🟨 CẦN XÁC MINH** |
| Object Ownership, Versioning, Encryption | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Create bucket**

<!-- ![Create bucket](/images/5-workshop/5.2.1/evidence-01.png) -->

> **Chèn hình: Block Public Access**

<!-- ![Block Public Access](/images/5-workshop/5.2.1/evidence-02.png) -->
