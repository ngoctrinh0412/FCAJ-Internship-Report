---
title: "Xây dựng Image Captioning và Image Classification"
weight: 2
chapter: false
pre: "<b>5.6.2. </b>"
---

<!-- MEM 3 -->

Captioning tạo mô tả từ ảnh; Classification xác định nhóm đồ vật. Đầu ra phục vụ chuẩn hóa thông tin và tìm kiếm.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Luồng này là thiết kế. Thiếu ảnh thật, Model ID, Prompt, schema phản hồi caption/classification, mapping trường dữ liệu và kết quả PoC/Processing Lambda.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Chuẩn bị hình ảnh thử nghiệm.
2. Đọc hình ảnh từ Amazon S3.
3. Chuẩn bị Prompt phân tích hình ảnh.
4. Gọi mô hình Amazon Bedrock.
5. Trích xuất nội dung mô tả hình ảnh.
6. Trích xuất thông tin phân loại đồ vật.
7. Chuẩn hóa kết quả đầu ra.
8. Lưu kết quả xử lý theo cấu trúc dữ liệu của hệ thống.
9. Kiểm tra kết quả.

### Thông tin và ghi nhận từ quá trình triển khai

Chưa có prompt, tập ảnh hay kết quả caption/classification thực tế để chèn; không tự tạo minh chứng.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Model ID, Prompt, Input image | **🟨 CẦN XÁC MINH** |
| Output caption/classification, xử lý JSON | **🟨 CẦN XÁC MINH** |
| Nơi lưu kết quả, kết quả test | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Kiểm thử Image Captioning và Classification**

<!-- ![Kiểm thử Image Captioning và Classification](/images/5-workshop/5.6.2/evidence-01.png) -->
