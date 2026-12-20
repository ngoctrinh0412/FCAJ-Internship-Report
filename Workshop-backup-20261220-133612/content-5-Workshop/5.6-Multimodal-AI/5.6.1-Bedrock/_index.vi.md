---
title: "Kiểm tra các mô hình Amazon Bedrock"
weight: 1
chapter: false
pre: "<b>5.6.1. </b>"
---

<!-- MEM 3 -->

Amazon Bedrock cung cấp các Model dùng cho xử lý AI. Model khả dụng và quyền gọi có thể khác nhau theo Region và tài khoản; cần đối chiếu trước khi chọn model cho pipeline.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Tại lần kiểm tra Sydney, Nova Lite/Nova 2 Lite khả dụng và được authorize; Nova Multimodal Embeddings không hợp lệ ở Sydney nhưng có quyền tại Virginia. Chưa xác nhận Model ID/Region cuối cùng hay cơ chế gọi cross-region.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Amazon Bedrock.
2. Kiểm tra Region. **🟨 Cần đối chiếu thực tế.**
3. Truy cập Model catalog.
4. Kiểm tra các Foundation Models khả dụng. **🟨 Cần đối chiếu thực tế.**
5. Kiểm tra quyền truy cập các mô hình. **🟨 Cần đối chiếu thực tế.**
6. Xác định các Model IDs được sử dụng. **🟨 Cần đối chiếu thực tế.**
7. Kiểm thử khả năng gọi Model. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Các model đã ghi nhận trong lần kiểm tra: Nova Pro, Nova Lite, Nova Micro và Nova 2 Lite. Nova Multimodal Embeddings chưa xác nhận khả dụng tại Sydney lúc kiểm tra; không khẳng định model nào được triển khai trong pipeline cuối.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Region chính | Sydney `ap-southeast-2` |
| Model caption/classification thực tế | **🟨 CẦN XÁC MINH** |
| Model Embedding thực tế / Region | **🟨 CẦN XÁC MINH** |
| Model ID/inference profile | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Danh sách model Bedrock tại Sydney**

<!-- ![Danh sách model Bedrock tại Sydney](/images/5-workshop/5.6.1/evidence-01.png) -->
