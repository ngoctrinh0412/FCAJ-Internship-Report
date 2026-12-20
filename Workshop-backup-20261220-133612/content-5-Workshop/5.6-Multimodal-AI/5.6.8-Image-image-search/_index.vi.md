---
title: "Xây dựng Image-to-Image Search"
weight: 8
chapter: false
pre: "<b>5.6.8. </b>"
---

<!-- MEM 3 -->

Image-to-Image Search sử dụng ảnh truy vấn để tìm những báo cáo có đặc trưng tương đồng.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Chưa xác nhận chiến lược xử lý ảnh, model embedding, index, request/response, Top-K và kết quả gần nhất bằng ảnh thật.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Chuẩn bị hình ảnh truy vấn.
2. Xử lý hình ảnh đầu vào.
3. Tạo Image Embedding.
4. Truy vấn Vector Index.
5. Tìm kiếm hình ảnh tương đồng.
6. Truy xuất thông tin báo cáo tương ứng.
7. Xếp hạng kết quả tìm kiếm.
8. Trả kết quả về Backend.
9. Kiểm thử bằng dữ liệu thực tế.

### Thông tin và ghi nhận từ quá trình triển khai

Chưa có dữ liệu test và thông số tìm kiếm thực tế được xác nhận.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Search Lambda / API Route | **🟨 CẦN XÁC MINH** |
| Model / Region / Vector index | **🟨 CẦN XÁC MINH** |
| Top-K, threshold, filter, ranking | **🟨 CẦN XÁC MINH** |
| Truy vấn / kết quả test | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Image-to-Image search kết quả thật**

<!-- ![Image-to-Image search kết quả thật](/images/5-workshop/5.6.8/evidence-01.png) -->
