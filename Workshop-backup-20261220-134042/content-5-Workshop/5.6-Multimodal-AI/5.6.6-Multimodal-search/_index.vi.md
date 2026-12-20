---
title: "Xây dựng tìm kiếm đa phương thức"
weight: 6
chapter: false
pre: "<b>5.6.6. </b>"
---

<!-- MEM 3 -->

Chọn cách tạo vector theo đầu vào. Cả hai phương thức sử dụng [Embedding Pipeline](../5.6.2-embedding/) tương thích với [Vector Index](../5.6.3-vector-storage/).

### Text-to-Image Search

Text-to-Image Search hỗ trợ tìm ứng viên có hình ảnh/mô tả tương đồng với truy vấn văn bản.

1. Chuẩn bị truy vấn văn bản.
2. Tạo Embedding từ văn bản.

### Image-to-Image Search

Image-to-Image Search sử dụng ảnh truy vấn để tìm những báo cáo có đặc trưng tương đồng.

1. Chuẩn bị hình ảnh truy vấn.
2. Xử lý hình ảnh đầu vào.
3. Tạo Image Embedding.

### Truy vấn và xếp hạng kết quả

1. Truy vấn Vector Index.
2. Tìm kiếm các Vector tương đồng.
3. Với truy vấn văn bản, áp dụng điều kiện lọc.
4. Truy xuất thông tin báo cáo tương ứng.
5. Sắp xếp kết quả tìm kiếm.
6. Trả kết quả về Backend.
7. Kiểm thử bằng dữ liệu thực tế.

### Bảng cấu hình thực tế cần đối chiếu

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Chưa xác nhận mã Search Lambda, API route, model truy vấn, vector index, Top-K, metric, threshold, điều kiện lọc, ranking và dữ liệu/result test thật.
{{< /lostlink-warning >}}

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Chưa xác nhận chiến lược xử lý ảnh, model embedding, index, request/response, Top-K và kết quả gần nhất bằng ảnh thật.
{{< /lostlink-warning >}}

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Search Lambda / API Route | **🟨 CẦN XÁC MINH** |
| Model / Region / Vector index | **🟨 CẦN XÁC MINH** |
| Top-K, threshold, filter, ranking | **🟨 CẦN XÁC MINH** |
| Truy vấn / kết quả test | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Text-to-Image search kết quả thật**

<!-- ![Text-to-Image search kết quả thật](/images/5-workshop/5.6.6/evidence-01.png) -->

> **Chèn hình: Image-to-Image search kết quả thật**

<!-- ![Image-to-Image search kết quả thật](/images/5-workshop/5.6.6/evidence-02.png) -->
