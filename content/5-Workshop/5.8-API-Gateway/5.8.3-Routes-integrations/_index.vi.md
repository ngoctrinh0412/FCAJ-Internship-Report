---
title: "Cấu hình Lambda Integrations và API Routes"
weight: 3
chapter: false
pre: "<b>5.8.3. </b>"
---

### Quy trình chung

1. Mở API cần cấu hình.
2. Chọn Integrations và tạo liên kết đến Lambda thực tế.
3. Tại Routes, nhập HTTP Method và Resource Path đối với HTTP API, hoặc Route Key đối với WebSocket.
4. Gắn Integration tương ứng vào Route.
5. Cấu hình quyền xác thực theo loại API, triển khai thay đổi và kiểm thử.
6. Lặp lại cho mỗi Route có trong mã nguồn.

| API | Thông tin phải điền từ Console |
| --- | --- |
| HTTP API | Method, Path, Lambda, Authorization |
| WebSocket API | Route key, Lambda, Authorization phù hợp |

Bản hướng dẫn cũ có danh sách /reports, /upload, /search, /matches dưới dạng ví dụ. Không xem đây là danh sách route thực tế. Cần lấy danh sách chính xác từ API Gateway và mã Backend.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Danh sách Lambda Integrations**

<!-- ![Danh sách Lambda Integrations](/images/5-workshop/5.8.3/evidence-01.png) -->

> **Chèn hình: Danh sách API Routes**

<!-- ![Danh sách API Routes](/images/5-workshop/5.8.3/evidence-02.png) -->
