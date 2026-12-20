---
title: "Kiểm tra tài nguyên hiện có"
weight: 3
chapter: false
pre: "<b>5.2.3. </b>"
---

<!-- MEM 1 -->

Rà soát môi trường trước khi tạo mới để tránh tài nguyên trùng lặp hoặc ảnh hưởng tài nguyên có sẵn.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Inventory ban đầu chỉ có bảng precheck-reports; không coi đó là bảng LostLink. Cần chụp danh sách tài nguyên hiện hành, bao gồm WebSocket/Vector Index nếu có. CloudFormation chưa được xác nhận đã triển khai.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Kiểm tra Amazon S3 Buckets.
2. Kiểm tra DynamoDB Tables.
3. Kiểm tra Lambda Functions.
4. Kiểm tra Cognito User Pools.
5. Kiểm tra API Gateway APIs.
6. Kiểm tra Amplify Applications.
7. Kiểm tra CloudWatch Log Groups và Alarms.
8. Kiểm tra CloudFormation Stacks.
9. Xác định những tài nguyên cần tạo mới và tài nguyên đã tồn tại.

### Thông tin và ghi nhận từ quá trình triển khai

Lần kiểm tra ban đầu ghi nhận DynamoDB có bảng `precheck-reports`; S3, Lambda, Cognito, API Gateway, Amplify và CloudWatch chưa có tài nguyên liên quan. Đây là trạng thái lịch sử, không phải kiểm tra trực tiếp hiện tại. CloudFormation chưa được xác nhận đã dùng.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Danh sách tài nguyên hiện có**

<!-- ![Danh sách tài nguyên hiện có](/images/5-workshop/5.2.3/evidence-01.png) -->
