---
title: "Tạo Amazon S3 Bucket"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

1. Truy cập **Amazon S3 → Buckets → Create bucket**.
2. Chọn Region Asia Pacific (Sydney).
3. Nhập tên Bucket duy nhất theo cấu hình LostLink thực tế.
4. Giữ **Block all public access** được bật.
5. Kiểm tra cấu hình và chọn **Create bucket**.
6. Mở Bucket, ghi lại tên/ARN và Region để dùng trong IAM Policy và Lambda.

| Thuộc tính | Giá trị |
| --- | --- |
| Region | ap-southeast-2 |
| Block Public Access | Enabled |
| Tên Bucket | Cần lấy từ Console thực tế |

Bản cũ từng đề xuất tên có tiền tố lostlink-images; không sử dụng tên đó như tên tài nguyên đã được xác nhận.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Create bucket**

<!-- ![Create bucket](/images/5-workshop/5.3.1/evidence-01.png) -->

> **Chèn hình: Block Public Access**

<!-- ![Block Public Access](/images/5-workshop/5.3.1/evidence-02.png) -->
