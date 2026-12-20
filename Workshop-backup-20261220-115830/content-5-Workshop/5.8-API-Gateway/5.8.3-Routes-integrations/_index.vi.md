---
title: "Cấu hình Lambda Integrations và API Routes"
weight: 3
chapter: false
pre: "<b>5.7.3. </b>"
---

<!-- MEM 2 -->

Tạo Integration và Route theo từng loại API. Gom các thao tác giống nhau và trình bày cấu hình từng Route trong bảng.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Thiếu danh sách Route thật, HTTP Method/Path, WebSocket Route Key, tên Lambda và kiểu xác thực từng Route. Các route minh họa trước không phải inventory thực tế.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập API Gateway.
2. Lựa chọn HTTP API hoặc WebSocket API.
3. Truy cập Integrations.
4. Tạo Lambda Integration.
5. Lựa chọn Lambda Function.
6. Truy cập Routes.
7. Cấu hình HTTP Method và Resource Path hoặc WebSocket Route Key.
8. Gắn Integration cho Route.
9. Lặp lại đối với các Routes còn lại.
10. Deploy API.
11. Kiểm tra danh sách Routes và Integrations.

### Thông tin và ghi nhận từ quá trình triển khai

Bản hướng dẫn cũ có danh sách /reports, /upload, /search, /matches dưới dạng ví dụ. Không xem đây là danh sách route thực tế. Cần lấy danh sách chính xác từ API Gateway và mã Backend.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| HTTP API: Method, Path, Integration | **🟨 CẦN XÁC MINH** |
| WebSocket: Route key, Integration | **🟨 CẦN XÁC MINH** |
| Authorization của từng Route | **🟨 CẦN XÁC MINH** |

### Danh sách route thực tế cần bổ sung

| Loại API | Method/Route key | Resource Path | Lambda Integration | Authorization |
| --- | --- | --- | --- | --- |
| HTTP API | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** |
| WebSocket API | **🟨 CẦN XÁC MINH** | — | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Danh sách Lambda Integrations**

<!-- ![Danh sách Lambda Integrations](/images/5-workshop/5.7.3/evidence-01.png) -->

> **Chèn hình: Danh sách API Routes**

<!-- ![Danh sách API Routes](/images/5-workshop/5.7.3/evidence-02.png) -->
