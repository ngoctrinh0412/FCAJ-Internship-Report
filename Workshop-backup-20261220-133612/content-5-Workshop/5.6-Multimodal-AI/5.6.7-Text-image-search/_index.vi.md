---
title: "Xây dựng Text-to-Image Search"
weight: 7
chapter: false
pre: "<b>5.6.7. </b>"
---

<!-- MEM 3 -->

Text-to-Image Search hỗ trợ tìm ứng viên có hình ảnh/mô tả tương đồng với truy vấn văn bản.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Chưa xác nhận mã Search Lambda, API route, model truy vấn, vector index, Top-K, metric, threshold, điều kiện lọc, ranking và dữ liệu/result test thật.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Chuẩn bị truy vấn văn bản.
2. Tạo Embedding từ văn bản.
3. Truy vấn Vector Index.
4. Tìm kiếm các Vector tương đồng.
5. Áp dụng điều kiện lọc.
6. Truy xuất thông tin báo cáo tương ứng.
7. Sắp xếp kết quả tìm kiếm.
8. Trả kết quả về Backend.
9. Kiểm thử bằng dữ liệu thực tế.

### Thông tin và ghi nhận từ quá trình triển khai

Chưa có API path, dữ liệu thử nghiệm, Top-K, threshold hoặc kết quả thực tế.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Search Lambda / API Route | **🟨 CẦN XÁC MINH** |
| Model / Region / Vector index | **🟨 CẦN XÁC MINH** |
| Top-K, threshold, filter, ranking | **🟨 CẦN XÁC MINH** |
| Truy vấn / kết quả test | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Text-to-Image search kết quả thật**

<!-- ![Text-to-Image search kết quả thật](/images/5-workshop/5.6.7/evidence-01.png) -->
