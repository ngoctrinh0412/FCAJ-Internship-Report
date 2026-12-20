---
title: "Theo dõi chi phí và kiểm tra bảo mật"
weight: 4
chapter: false
pre: "<b>5.9.4. </b>"
---

<!-- MEM 1 -->

Đối chiếu chi phí và cấu hình bảo mật trước khi bàn giao. Chỉ ghi kết quả thực tế từ tài khoản triển khai.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Chi phí và Credits hiện tại, Budget, IAM/JWT/CORS, WebSocket security và kết quả rà soát chưa xác nhận. Không dùng số dư lịch sử làm số dư hiện tại.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập AWS Billing.
2. Kiểm tra chi phí theo dịch vụ.
3. Kiểm tra AWS Credits.
4. Kiểm tra AWS Budgets.
5. Kiểm tra IAM Permissions.
6. Kiểm tra [S3 Block Public Access](#s3-security).
7. Kiểm tra Cognito Authentication.
8. Kiểm tra API Gateway Authorization.
9. Kiểm tra bảo mật kết nối WebSocket nếu đã triển khai.
10. Kiểm tra thông tin nhạy cảm trong mã nguồn.

### Thông tin và ghi nhận từ quá trình triển khai

Credits lịch sử 196,83 USD không phải số dư hiện tại. AWS Budgets và kết quả kiểm tra toàn bộ bảo mật còn cần xác minh.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Billing và Budgets**

<!-- ![Billing và Budgets](/images/5-workshop/5.9.4/evidence-01.png) -->

> **Chèn hình: Kiểm tra bảo mật**

<!-- ![Kiểm tra bảo mật](/images/5-workshop/5.9.4/evidence-02.png) -->

### Kiểm tra chi phí và thiết lập AWS Budgets

<!-- MEM 1 -->

AWS Budgets giúp theo dõi mức chi phí so với ngân sách và gửi cảnh báo. Thiết lập ngân sách trước khi chạy các tác vụ có thể phát sinh chi phí.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Cần xác nhận AWS Budget đã tạo chưa, tên, chu kỳ, số tiền, ngưỡng và người nhận. Mức 10 USD và các ngưỡng trong bản nháp cũ chỉ là đề xuất; 196,83 USD là Credits từng ghi nhận, không phải số dư hiện tại.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Billing and Cost Management.
2. Kiểm tra AWS Credits và chi phí sử dụng. **🟨 Cần đối chiếu thực tế.**
3. Truy cập AWS Budgets.
4. Chọn Create budget. **🟨 Cần đối chiếu thực tế.**
5. Cấu hình Budget name, Period và Budgeted amount. **🟨 Cần đối chiếu thực tế.**
6. Thiết lập ngưỡng cảnh báo. **🟨 Cần đối chiếu thực tế.**
7. Cấu hình người nhận thông báo. **🟨 Cần đối chiếu thực tế.**
8. Kiểm tra và tạo Budget. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Bản Workshop trước có đề xuất monthly budget 10 USD, cảnh báo Actual 50%, 80%, 100% và Forecasted 100%. Đây là **cấu hình đề xuất**, không phải ngân sách đã tạo. Credits từng ghi nhận 196,83 USD; kiểm tra lại giá trị hiện hành. AWS Budgets chưa được xác nhận đã hoàn thành.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Budget name, period, amount | **🟨 CẦN XÁC MINH** |
| Alert thresholds, recipient | **🟨 CẦN XÁC MINH** |
| Credits lịch sử | 196,83 USD (không phải hiện tại) |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Billing và Credits**

<!-- ![Billing và Credits](/images/5-workshop/5.9.4/evidence-01.png) -->

> **Chèn hình: Cấu hình AWS Budgets**

<!-- ![Cấu hình AWS Budgets](/images/5-workshop/5.9.4/evidence-02.png) -->

### Kiểm thử bảo mật S3 Bucket {#s3-security}

Kiểm thử bảo mật Amazon S3 nhằm đảm bảo dữ liệu hình ảnh không thể bị truy cập công khai. Các đối tượng chỉ được truy cập thông qua những quyền IAM phù hợp hoặc Presigned URL hợp lệ do hệ thống cấp.

#### Các bước thực hiện

1. Truy cập S3 Bucket đã tạo ở mục [5.2.1](../../5.2-storage-and-database/5.2.1-s3-bucket/).
2. Tải lên hình ảnh kiểm thử. **🟨 Cần đối chiếu thực tế.**
3. Kiểm tra thông tin Object.
4. Sao chép Object URL.
5. Truy cập Object URL bằng trình duyệt không có quyền truy cập.
6. Kiểm tra phản hồi `AccessDenied`.
7. Sau khi tạo Lambda ở mục [5.5.1](../../5.5-lambda/5.5.1-create-functions/), kiểm thử truy cập S3 thông qua IAM Execution Role. **🟨 Cần đối chiếu thực tế.**

#### Thông tin và ghi nhận từ quá trình triển khai

**Kết quả lịch sử:** truy cập công khai bị từ chối với `AccessDenied`; Lambda đã được kiểm tra truy cập qua IAM Execution Role. Không tắt Block Public Access để khắc phục lỗi truy cập công khai.

#### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Đối tượng S3 đã upload**

<!-- ![Đối tượng S3 đã upload](/images/5-workshop/5.9.4/s3-evidence-01.png) -->

> **Chèn hình: AccessDenied khi truy cập công khai**

<!-- ![AccessDenied khi truy cập công khai](/images/5-workshop/5.9.4/s3-evidence-02.png) -->
