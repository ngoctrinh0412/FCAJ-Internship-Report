---
title: "Xử lý Retry, Idempotency và Duplicate Events"
weight: 10
chapter: false
pre: "<b>5.7.10. </b>"
---

1. Kiểm tra luồng trạng thái xử lý đã được thảo luận: PENDING → PROCESSING → READY hoặc FAILED.
2. Đối chiếu mã để đảm bảo sự kiện Stream trùng lặp không lập chỉ mục hoặc tạo kết quả nhiều lần.
3. Kiểm tra filter tránh xử lý lại khi chính Lambda cập nhật trạng thái.
4. Kiểm thử lỗi tạm thời, Retry và tình huống báo cáo được cập nhật/xóa.
5. Kiểm tra cập nhật hoặc dọn dẹp vector theo phiên bản báo cáo; nếu có thông báo, kiểm tra không gửi trùng.
6. Ghi lại kết quả thực tế; chưa có giới hạn Retry, thời gian chờ hoặc khóa deduplication đã xác nhận.

Đây là các yêu cầu độ tin cậy đã được trao đổi, không phải bằng chứng nhóm đã triển khai tất cả.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Processing states và kiểm thử duplicate events**

<!-- ![Processing states và kiểm thử duplicate events](/images/5-workshop/5.7.10/evidence-01.png) -->
