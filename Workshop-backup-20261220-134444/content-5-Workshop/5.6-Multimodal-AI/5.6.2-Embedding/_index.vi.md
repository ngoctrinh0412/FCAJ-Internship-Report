---
title: "Xây dựng Embedding Pipeline"
weight: 2
chapter: false
pre: "<b>5.6.2. </b>"
---

<!-- MEM 3 -->

Embedding chuyển dữ liệu đầu vào thành vector số để phục vụ tìm kiếm tương đồng. Dùng một chiến lược tương thích giữa lúc index và query.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Chưa xác nhận Embedding Model, Region/inference profile, chiến lược text/image/combined, số chiều, chuẩn hóa Vector, metadata và kết quả chạy thật. Không tự gán model hoặc dimension.
{{< /lostlink-warning >}}

### Amazon Bedrock {#bedrock}

Theo kiến trúc ở mục [5.1.2](../../5.1-workshop-overview/5.1.2-architecture/), hệ thống sử dụng Nova Multimodal Embeddings qua endpoint Amazon Bedrock tại N. Virginia (`us-east-1`).

Ở lần kiểm tra trước, Nova Multimodal Embeddings không hợp lệ tại Sydney (`ap-southeast-2`). Tài khoản có quyền gọi model tại Virginia. Model ID, Region triển khai và cách gọi liên vùng vẫn cần xác minh. Áp dụng [các bước kiểm tra Bedrock](../5.6.1-image-analysis/#bedrock) cho model embedding.

### Các bước thực hiện

1. Chuẩn bị dữ liệu văn bản và hình ảnh.
2. Xác định Embedding Model thực tế.
3. Chuẩn bị dữ liệu đầu vào cho Model.
4. Gọi Embedding Model.
5. Trích xuất Vector Embedding.
6. Kiểm tra số chiều của Vector.
7. Chuẩn hóa dữ liệu phục vụ lập chỉ mục.
8. Kiểm thử Embedding Pipeline.

### Thông tin và ghi nhận từ quá trình triển khai

Chưa xác minh model embedding, số chiều hoặc chiến lược kết hợp image/text. Không ghi Nova Multimodal Embeddings là model đã dùng nếu chưa có kết quả kiểm chứng.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Model ID / Region / inference profile | **🟨 CẦN XÁC MINH** |
| Text/Image/Combined | **🟨 CẦN XÁC MINH** |
| Vector dimension | **🟨 CẦN XÁC MINH** |
| Input/output, normalization, metadata | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Kết quả tạo Vector Embedding**

<!-- ![Kết quả tạo Vector Embedding](/images/5-workshop/5.6.2/evidence-01.png) -->
