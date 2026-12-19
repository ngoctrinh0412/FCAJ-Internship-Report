---
title: "Kiến trúc giải pháp"
weight: 2
chapter: false
pre: "<b>5.1.2. </b>"
---

### Kiến trúc mục tiêu

| Thành phần | Vai trò |
| --- | --- |
| AWS Amplify | Hosting giao diện React |
| Amazon Cognito | Đăng ký, đăng nhập, cấp token |
| Amazon API Gateway | HTTP API; WebSocket phục vụ thông báo theo thiết kế bổ sung |
| AWS Lambda | Xử lý Backend, AI và tìm kiếm |
| Amazon S3 | Lưu ảnh |
| Amazon DynamoDB | Lưu báo cáo LOST/FOUND |
| DynamoDB Streams | Kích hoạt xử lý thay đổi dữ liệu |
| Amazon Bedrock | Phân tích hình ảnh và xử lý AI |
| Vector storage | Tìm kiếm tương đồng; S3 Vectors là lựa chọn thiết kế ban đầu |
| AWS IAM, CloudWatch, Budgets | Phân quyền, giám sát và chi phí |

Frontend gọi HTTP API, API chuyển yêu cầu đến Lambda, Lambda truy cập tài nguyên lưu trữ qua Execution Role. Khi dữ liệu được thay đổi, luồng xử lý AI dự kiến nhận sự kiện, phân tích và đối sánh. WebSocket là phần bổ sung cho luồng thông báo; cần xác minh cấu hình thật trước khi chốt sơ đồ.

Không xem sơ đồ mục tiêu là bằng chứng hệ thống đã chạy hoàn chỉnh.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Kiến trúc AWS tổng thể của LostLink**

<!-- ![Kiến trúc AWS tổng thể của LostLink](/images/5-workshop/5.1.2/evidence-01.png) -->
