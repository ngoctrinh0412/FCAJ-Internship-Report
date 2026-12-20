---
title: "Triển khai Frontend trên AWS Amplify"
weight: 4
chapter: false
pre: "<b>5.8.4. </b>"
---

<!-- MEM 1 -->

Amplify Hosting triển khai giao diện. Lịch sử dự án ghi nhận triển khai mẫu theo hình thức ZIP upload.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đã ghi nhận Amplify lostlink-frontend deploy mẫu bằng ZIP, Hosting URL cũ. Cần kiểm tra app/branch, deployment status và revision thật; không khẳng định GitHub CI/CD tự động hay tích hợp Backend đã hoàn thành.
{{< /lostlink-warning >}}

### 1. Tạo Amplify Application

1. Truy cập AWS Amplify.
2. Tạo Amplify Application.
3. Lựa chọn phương thức triển khai thủ công.
4. Nhập Application name. **🟨 Cần đối chiếu thực tế.**
5. Upload file ZIP đã build.
6. Thực hiện Deployment.
7. Kiểm tra Deployment status. **🟨 Cần đối chiếu thực tế.**
8. Lưu Hosting URL. **🟨 Cần đối chiếu thực tế.**

Đã ghi nhận triển khai ứng dụng mẫu thành công. Không mô tả là GitHub CI/CD tự động khi chưa xác nhận.

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Application name | `lostlink-frontend` |
| Deployment đã ghi nhận | ZIP upload |
| Hosting URL lịch sử | https://lostlink-frontend.amplify.app/ |
| Branch / revision / current deploy status | **🟨 CẦN XÁC MINH** |

### 2. Cập nhật cấu hình theo Hosting URL {#hosting}

<!-- MEM 4 -->

Sau khi có URL Hosting, hoàn thiện các thiết lập giữa Cognito, API Gateway và Frontend rồi triển khai lại.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 4:** Cần xác nhận callback/logout, CORS, hai endpoint, JWT, trạng thái mock, build/redeploy và kết quả End-to-End. Chỉ tắt mock khi Backend thật hoạt động.
{{< /lostlink-warning >}}

1. Từ Hosting URL của bản triển khai và đường dẫn trong mã nguồn, xác định Callback URL và Logout URL đầy đủ. Cập nhật **Allowed callback URLs** và **Allowed sign-out URLs** của [Cognito App Client](../../5.4-cognito/5.4.4-callback-logout/).
2. Cập nhật **Allow origins** trong [CORS của HTTP API](../../5.7-api-gateway/5.7.2-authentication-cors/#cors). Dùng origin của website gồm giao thức, tên miền và cổng nếu có. Bỏ đường dẫn callback và logout.
3. Cập nhật các biến môi trường dùng URL chuyển hướng trong Frontend theo mã nguồn. Kiểm tra lại HTTP API Endpoint, JWT, WebSocket Endpoint và xác thực tại `$connect` nếu đã triển khai.
4. [Build lại và tạo ZIP mới](../5.8.3-build/), tải gói mới lên đúng ứng dụng và nhánh Amplify. Kiểm tra trạng thái triển khai và Hosting URL.
5. Kiểm thử lại toàn bộ kết nối theo [mục 5.9.3](../../5.9-monitoring-and-testing/5.9.3-functional-testing/#website).

Không ghi nhận tích hợp hoàn chỉnh nếu mới kiểm thử website demo.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Amplify Application**

<!-- ![Amplify Application](/images/5-workshop/5.8.4/evidence-01.png) -->

> **Chèn hình: Amplify Deployment**

<!-- ![Amplify Deployment](/images/5-workshop/5.8.4/evidence-02.png) -->

> **Chèn hình: Frontend kết nối API và xác thực**

<!-- ![Frontend kết nối API và xác thực](/images/5-workshop/5.8.4/integration-evidence-01.png) -->

> **Chèn hình: Thông báo WebSocket nếu đã tích hợp**

<!-- ![Thông báo WebSocket nếu đã tích hợp](/images/5-workshop/5.8.4/integration-evidence-02.png) -->
