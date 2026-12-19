---
title: "Các dịch vụ AWS sử dụng"
weight: 4
chapter: false
pre: "<b>5.1.4. </b>"
---

| Dịch vụ | Vai trò | Ghi nhận từ quá trình triển khai |
| --- | --- | --- |
| IAM | Quyền truy cập | Đã tạo API Lambda Execution Role |
| S3 | Lưu hình ảnh | Đã kiểm tra Block Public Access |
| DynamoDB, Streams | Dữ liệu và sự kiện | Cần đối chiếu bảng LostLink và Streams |
| Cognito | Xác thực | Đã tạo User Pool, App Client, Domain |
| Lambda | Backend và xử lý | Đã kiểm thử lostlink-api |
| API Gateway | API | HTTP API đã tạo; Routes/JWT/CORS cần kiểm tra |
| Bedrock | AI | Đã kiểm tra các mô hình tại Sydney |
| S3 Vectors | Vector storage | Chưa xác nhận khả dụng/triển khai |
| WebSocket API | Thông báo theo thiết kế bổ sung | Chưa xác nhận |
| Amplify | Hosting | Đã triển khai mẫu bằng ZIP |
| CloudWatch | Logs, Metrics | Đã có log thực thi Lambda |
| Budgets | Kiểm soát chi phí | Chưa xác nhận đã tạo |
