---
title: "Kiểm thử chức năng hệ thống"
weight: 3
chapter: false
pre: "<b>5.10.3. </b>"
---

Thực hiện các kịch bản theo thứ tự sau bằng dữ liệu thật của nhóm; ghi kết quả Pass/Fail và ảnh minh chứng sau mỗi bước.

| Kịch bản | Kết quả lịch sử hoặc trạng thái |
| --- | --- |
| Đăng nhập/đăng xuất Cognito | Chưa xác minh |
| Truy cập S3 công khai | AccessDenied |
| Lambda truy cập S3 qua Role | Đã kiểm thử |
| Lambda Test Event | Đã thực thi |
| Đăng báo cáo LOST/FOUND | Chưa xác minh |
| Text-to-Image / Image-to-Image | Chưa xác minh |
| Automatic Matching hai chiều | Chưa xác minh |
| Thông báo qua WebSocket nếu tích hợp | Chưa xác minh |
| Amplify Hosting | Đã triển khai mẫu DEMO MODE |

Với WebSocket, kiểm tra kết nối, ngắt kết nối và chỉ nhận thông báo của người dùng có quyền. Đối với luồng End-to-End, xác thực → đăng tin → xử lý AI → đối sánh → thông báo → xem kết quả. Chỉ đánh dấu Pass sau khi chạy thật.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Kiểm thử đăng nhập và đăng báo cáo**

<!-- ![Kiểm thử đăng nhập và đăng báo cáo](/images/5-workshop/5.10.3/evidence-01.png) -->

> **Chèn hình: Kết quả tìm kiếm/đối sánh/thông báo**

<!-- ![Kết quả tìm kiếm/đối sánh/thông báo](/images/5-workshop/5.10.3/evidence-02.png) -->
