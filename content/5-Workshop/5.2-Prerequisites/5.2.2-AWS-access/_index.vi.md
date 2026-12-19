---
title: "Kiểm tra quyền truy cập AWS"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

1. Mở IAM Dashboard và kiểm tra danh tính đang sử dụng.
2. Xác nhận quyền của thành viên đối với S3, DynamoDB, Lambda, Cognito, API Gateway, Bedrock, Amplify và CloudWatch.
3. Kiểm tra các tài nguyên và giới hạn SCP trước khi tạo.
4. Nếu bị AccessDenied, đọc thông báo lỗi và trao đổi với người quản trị tài khoản; chỉ cấp quyền cần thiết.

Lịch sử kiểm tra ghi nhận role có sẵn `AccountFullAccessRole`. Không mặc định role này là quyền của mọi thành viên hay Execution Role của Lambda. Tạo nhóm người dùng ở mục 5.4.3 nếu môi trường triển khai sử dụng IAM User Groups.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: IAM Dashboard và quyền truy cập thành viên**

<!-- ![IAM Dashboard và quyền truy cập thành viên](/images/5-workshop/5.2.2/evidence-01.png) -->
