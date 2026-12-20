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
6. Kiểm tra S3 Block Public Access.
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
