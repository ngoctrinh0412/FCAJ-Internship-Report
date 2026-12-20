---
title: "Kiến trúc giải pháp"
weight: 2
chapter: false
pre: "<b>5.1.2. </b>"
---

<!-- MEM 1 -->

![Kiến trúc mục tiêu LostLink trên AWS](/images/5-workshop/5.1.2/LostLink_AWS_Architecture.png)

[Tải sơ đồ Draw.io](/images/5-workshop/5.1.2/LostLink_AWS_Architecture.drawio)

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
| Vector storage | Amazon S3 Vectors |
| AWS IAM, CloudWatch, Budgets | Phân quyền, giám sát và chi phí |

Frontend gửi yêu cầu đến Amazon API Gateway (HTTP API), sau đó API Gateway chuyển tiếp yêu cầu đến AWS Lambda để xử lý nghiệp vụ. Lambda truy cập các tài nguyên thông qua IAM Execution Role. Khi dữ liệu trong Amazon DynamoDB thay đổi, DynamoDB Streams kích hoạt các Lambda xử lý AI, kết hợp Amazon Bedrock và Amazon S3 Vectors để phân tích hình ảnh, tạo embedding, tìm kiếm tương đồng và tự động đối sánh các bài đăng LOST và FOUND. Kết quả đối sánh được lưu vào DynamoDB, đồng thời thông báo được gửi đến người dùng theo thời gian thực thông qua Amazon API Gateway (WebSocket API).

Kiến trúc LostLink được xây dựng theo mô hình Serverless trên AWS, sử dụng Asia Pacific (Sydney) làm Region triển khai chính. Hệ thống kết hợp Amazon DynamoDB và DynamoDB Streams với AWS Lambda để xử lý dữ liệu theo sự kiện. Amazon Bedrock cung cấp các mô hình AI đa phương thức, trong khi Amazon S3 Vectors lưu trữ vector embedding phục vụ tìm kiếm tương đồng và đối sánh tự động. Amazon API Gateway hỗ trợ cả HTTP API cho các chức năng nghiệp vụ và WebSocket API cho luồng thông báo theo thời gian thực.