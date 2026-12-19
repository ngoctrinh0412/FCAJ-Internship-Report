---
title: "Kiểm tra tài nguyên hiện có"
weight: 3
chapter: false
pre: "<b>5.2.3. </b>"
---

1. Chọn Region Sydney.
2. Mở lần lượt S3 Buckets, DynamoDB Tables, Lambda Functions, Cognito User Pools, API Gateway APIs, Amplify Applications, CloudWatch Log Groups/Alarms và CloudFormation Stacks.
3. Ghi lại tên, Region, mục đích và quyền sở hữu của các tài nguyên đã tồn tại.
4. Chỉ tạo tài nguyên còn thiếu; không sửa hoặc xóa tài nguyên của dự án khác.

Lần kiểm tra ban đầu ghi nhận DynamoDB có bảng `precheck-reports`; S3, Lambda, Cognito, API Gateway, Amplify và CloudWatch chưa có tài nguyên liên quan. Đây là trạng thái lịch sử, không phải kiểm tra trực tiếp hiện tại. CloudFormation chưa được xác nhận đã dùng.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Danh sách tài nguyên hiện có**

<!-- ![Danh sách tài nguyên hiện có](/images/5-workshop/5.2.3/evidence-01.png) -->
