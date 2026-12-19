---
title: "Thiết lập Vector Bucket và Vector Index"
weight: 4
chapter: false
pre: "<b>5.7.4. </b>"
---

S3 Vectors là hướng thiết kế ban đầu. Trước khi tạo, kiểm tra quyền và khả năng sử dụng dịch vụ tại Sydney.

1. Kiểm tra danh sách Vector Buckets/Indexes của môi trường triển khai.
2. Chỉ khi dịch vụ khả dụng và nhóm thực sự sử dụng, tạo Vector Bucket và Vector Index.
3. Cấu hình tên, số chiều, khoảng cách tương đồng theo model embedding thực tế.
4. Kiểm tra quyền ghi và truy vấn vector; thử bằng vector thực từ mục 5.7.3.
5. Ghi nhận ARN/tên index để cấu hình Processing và Search.

Lần kiểm tra trước gặp hạn chế SCP tại Virginia/Singapore và chưa xác nhận triển khai thành công S3 Vectors tại Sydney. Nếu nhóm sử dụng giải pháp lưu vector khác, cập nhật mục theo công nghệ thật; không tự thêm giải pháp.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Vector Bucket và Vector Index nếu đã tạo**

<!-- ![Vector Bucket và Vector Index nếu đã tạo](/images/5-workshop/5.7.4/evidence-01.png) -->
