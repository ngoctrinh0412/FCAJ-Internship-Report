---
title: "Luồng hoạt động của hệ thống"
weight: 3
chapter: false
pre: "<b>5.1.3. </b>"
---

### Luồng đăng báo cáo

1. Người dùng xác thực bằng Cognito.
2. Frontend gửi thông tin LOST hoặc FOUND qua API.
3. Hình ảnh được lưu trong S3; thông tin báo cáo được lưu trong DynamoDB.
4. Luồng xử lý AI nhận sự kiện từ Streams, phân tích ảnh và tạo biểu diễn phục vụ tìm kiếm.
5. Kết quả đối sánh được trả về hoặc lưu để người dùng xem.

### Luồng tìm kiếm và thông báo

1. Người dùng nhập mô tả hoặc cung cấp hình ảnh.
2. Backend tìm kiếm các báo cáo tương đồng và xếp hạng theo ngữ cảnh, vị trí, thời gian theo thiết kế.
3. Khi có kết quả phù hợp, hệ thống dự kiến thông báo tới người dùng liên quan; WebSocket được bổ sung trong mục 5.8.
4. Người dùng kiểm tra và xác nhận đồ vật; độ tương đồng không phải bằng chứng chắc chắn về quyền sở hữu.

Luồng này mô tả nghiệp vụ dự kiến; không khẳng định việc tự động gửi thông báo đã hoạt động.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Luồng đăng tin và tìm kiếm**

<!-- ![Luồng đăng tin và tìm kiếm](/images/5-workshop/5.1.3/evidence-01.png) -->

> **Chèn hình: Luồng đối sánh và thông báo**

<!-- ![Luồng đối sánh và thông báo](/images/5-workshop/5.1.3/evidence-02.png) -->
