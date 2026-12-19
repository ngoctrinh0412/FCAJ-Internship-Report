---
title: "Kiểm thử Lambda Functions"
weight: 4
chapter: false
pre: "<b>5.6.4. </b>"
---

1. Mở Function và chọn **Test**.
2. Tạo Test Event phù hợp với Handler.
3. Chạy Test Event và kiểm tra Execution result.
4. Kiểm tra nhật ký thực thi và kết quả đọc/ghi tài nguyên.
5. Lặp lại với API, Processing, Search hoặc Function WebSocket đã được tạo.

Kết quả lịch sử: `lostlink-api` đã chạy Test Event, có Execution Logs và truy cập S3 thông qua IAM Execution Role. Chưa có nội dung JSON Event, mã trạng thái và kết quả cho các Function khác.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Lambda Test Event**

<!-- ![Lambda Test Event](/images/5-workshop/5.6.4/evidence-01.png) -->

> **Chèn hình: Execution result và Logs**

<!-- ![Execution result và Logs](/images/5-workshop/5.6.4/evidence-02.png) -->
