---
title: "Kiểm thử chức năng hệ thống"
weight: 3
chapter: false
pre: "<b>5.9.3. </b>"
---

<!-- MEM 4 -->

Kiểm thử tích hợp theo luồng người dùng và các chức năng AI. Ghi lại từng kịch bản và kết quả thực tế.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 4:** Chưa có kết quả thực tế cho toàn bộ luồng xác thực, đăng tin, AI, tìm kiếm, matching, WebSocket và End-to-End. Chỉ ghi Pass/Fail sau khi có minh chứng; S3/Api Lambda/Amplify mẫu đã có kiểm thử riêng.
{{< /lostlink-warning >}}

### Kiểm tra website {#website}

Kiểm tra website sau khi Hosting hoàn tất. Phân biệt website mở được ở DEMO MODE với toàn bộ hệ thống đã kết nối Backend và AI.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 4:** Website từng hiển thị DEMO MODE; có lần curl báo Connection was reset. Chưa xác nhận trạng thái website hiện tại, đăng nhập, API, WebSocket hoặc tích hợp AI.
{{< /lostlink-warning >}}

1. Truy cập Hosting URL.
2. Kiểm tra giao diện trang chủ.
3. Kiểm tra điều hướng giữa các trang.
4. Kiểm tra khả năng đăng nhập và đăng xuất.
5. Kiểm tra kết nối API.
6. Kiểm tra chức năng nhận thông báo nếu đã tích hợp.
7. Kiểm tra lỗi trên trình duyệt.
8. Ghi nhận kết quả.

Lịch sử ghi nhận website https://lostlink-frontend.amplify.app/ từng hiển thị **DEMO MODE**; từng có lần kiểm tra curl báo Connection was reset. Không kết luận website hiện tại luôn hoạt động hoặc Backend/AI đã tích hợp chỉ dựa vào Hosting.

> **Chèn hình: Website thực tế và chế độ DEMO**

<!-- ![Website thực tế và chế độ DEMO](/images/5-workshop/5.9.3/website-evidence-01.png) -->

### Kiểm thử luồng nghiệp vụ và AI

1. Kiểm thử đăng ký tài khoản.
2. Kiểm thử đăng nhập.
3. Kiểm thử đăng xuất.
4. Kiểm thử tải hình ảnh.
5. Kiểm thử đăng tin LOST.
6. Kiểm thử đăng tin FOUND.
7. Kiểm thử Image Captioning và Classification.
8. Kiểm thử Embedding Pipeline.
9. Kiểm thử tìm kiếm bằng văn bản.
10. Kiểm thử tìm kiếm bằng hình ảnh.
11. Kiểm thử Automatic Matching.
12. Kiểm thử kết nối WebSocket nếu đã triển khai.
13. Kiểm thử gửi và nhận thông báo.
14. Kiểm thử xử lý lỗi.
15. Kiểm thử End-to-End.

### Thông tin và ghi nhận từ quá trình triển khai

Thực hiện các kịch bản theo thứ tự sau bằng dữ liệu thật của nhóm; ghi kết quả Pass/Fail và ảnh minh chứng sau mỗi bước.

| Kịch bản | Kết quả lịch sử hoặc trạng thái |
| --- | --- |
| Đăng nhập/đăng xuất Cognito | **🟨 CẦN XÁC MINH** |
| Truy cập S3 công khai | AccessDenied |
| Lambda truy cập S3 qua Role | Đã kiểm thử |
| Lambda Test Event | Đã thực thi |
| Đăng báo cáo LOST/FOUND | **🟨 CẦN XÁC MINH** |
| Text-to-Image / Image-to-Image | **🟨 CẦN XÁC MINH** |
| Automatic Matching hai chiều | **🟨 CẦN XÁC MINH** |
| Thông báo qua WebSocket nếu tích hợp | **🟨 CẦN XÁC MINH** |
| Amplify Hosting | Đã triển khai mẫu DEMO MODE |

Với WebSocket, kiểm tra kết nối, ngắt kết nối và chỉ nhận thông báo của người dùng có quyền. Đối với luồng End-to-End, xác thực → đăng tin → xử lý AI → đối sánh → thông báo → xem kết quả. Chỉ đánh dấu Pass sau khi chạy thật.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Kiểm thử đăng nhập và đăng báo cáo**

<!-- ![Kiểm thử đăng nhập và đăng báo cáo](/images/5-workshop/5.9.3/evidence-01.png) -->

> **Chèn hình: Kết quả tìm kiếm/đối sánh/thông báo**

<!-- ![Kết quả tìm kiếm/đối sánh/thông báo](/images/5-workshop/5.9.3/evidence-02.png) -->
