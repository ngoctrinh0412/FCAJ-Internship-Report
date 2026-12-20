---
title: "Xây dựng Image Captioning và Image Classification"
weight: 1
chapter: false
pre: "<b>5.6.1. </b>"
---

<!-- MEM 3 -->

Captioning tạo mô tả từ ảnh; Classification xác định nhóm đồ vật. Đầu ra phục vụ chuẩn hóa thông tin và tìm kiếm.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Luồng này là thiết kế. Thiếu ảnh thật, Model ID, Prompt, schema phản hồi caption/classification, mapping trường dữ liệu và kết quả PoC/Processing Lambda.
{{< /lostlink-warning >}}

### Amazon Bedrock {#bedrock}

Theo kiến trúc ở mục [5.1.2](../../5.1-workshop-overview/5.1.2-architecture/), hệ thống sử dụng Nova Lite qua endpoint Amazon Bedrock tại N. Virginia (`us-east-1`).

Lần kiểm tra tại Sydney (`ap-southeast-2`) ghi nhận Nova Pro, Nova Lite, Nova Micro và Nova 2 Lite. Tài khoản có quyền gọi Nova Lite và Nova 2 Lite.

Amazon Bedrock cung cấp các Model dùng cho xử lý AI. Model khả dụng và quyền gọi có thể khác nhau theo Region và tài khoản; cần đối chiếu trước khi chọn model cho pipeline.

1. Truy cập Amazon Bedrock.
2. Kiểm tra Region. **🟨 Cần đối chiếu thực tế.**
3. Truy cập Model catalog.
4. Kiểm tra các Foundation Models khả dụng. **🟨 Cần đối chiếu thực tế.**
5. Kiểm tra quyền truy cập các mô hình. **🟨 Cần đối chiếu thực tế.**
6. Xác định các Model IDs được sử dụng. **🟨 Cần đối chiếu thực tế.**
7. Kiểm thử khả năng gọi Model. **🟨 Cần đối chiếu thực tế.**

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
| Region chính | Sydney `ap-southeast-2` |
| Model caption/classification thực tế | **🟨 CẦN XÁC MINH** |
| Model ID/inference profile | **🟨 CẦN XÁC MINH** |
| Prompt, Input image | **🟨 CẦN XÁC MINH** |
| Output caption/classification, xử lý JSON | **🟨 CẦN XÁC MINH** |
| Nơi lưu kết quả, kết quả test | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Danh sách model Bedrock tại Sydney**

<!-- ![Danh sách model Bedrock tại Sydney](/images/5-workshop/5.6.1/bedrock-evidence-01.png) -->

> **Chèn hình: Kiểm thử Image Captioning và Classification**

<!-- ![Kiểm thử Image Captioning và Classification](/images/5-workshop/5.6.1/evidence-01.png) -->
