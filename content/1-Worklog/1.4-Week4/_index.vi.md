---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

**Modernize – Hiện đại hóa ứng dụng và kiến trúc Serverless**

* Phân tích cách tách ứng dụng nguyên khối thành các dịch vụ theo chức năng nghiệp vụ.
* Phân biệt luồng xử lý yêu cầu trực tiếp với luồng xử lý theo sự kiện.
* Tìm hiểu cách kết nối giao diện, xác thực người dùng và lưu dữ liệu trong ứng dụng Serverless.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Hiện đại hóa ứng dụng và kiến trúc Microservices** <br> - Tìm hiểu đặc điểm và những hạn chế của kiến trúc Monolithic. <br> - Nghiên cứu quy trình di chuyển ứng dụng Java Spring Boot lên AWS. <br> - Tìm hiểu phương pháp phân tách ứng dụng thành các Microservices độc lập theo chức năng nghiệp vụ. <br> - Nghiên cứu cách tái cấu trúc dữ liệu và quy trình xử lý giữa các dịch vụ. | 26/10/2026 | 26/10/2026 | [Application Migrate Monolith](https://000050.awsfcaj.com/) <br> [Create a Microservice](https://000052.awsfcaj.com/) <br> [Data and Workflow Restructuring](https://000053.awsfcaj.com/) |
| 3 | **Kiến trúc hướng sự kiện và điều phối quy trình nghiệp vụ** <br> - Phân biệt giao tiếp đồng bộ và bất đồng bộ giữa các Microservices. <br> - Tìm hiểu kiến trúc Event-driven Architecture. <br> - Nghiên cứu cơ chế hàng đợi thông điệp của Amazon SQS và mô hình Publish/Subscribe của Amazon SNS. <br> - Tìm hiểu AWS Step Functions và State Machine trong việc điều phối các tác vụ nghiệp vụ. | 27/10/2026 | 27/10/2026 | [Microservices Messaging and Eventing](https://000054.awsfcaj.com/) <br> [Order Processing with SQS and SNS](https://000083.awsfcaj.com/) <br> [AWS Step Functions](https://000047.awsfcaj.com/) |
| 4 | **Xây dựng Backend Serverless và tích hợp API** <br> - Tìm hiểu nguyên lý hoạt động của kiến trúc Serverless. <br> - Nghiên cứu cách sử dụng AWS Lambda để tương tác với Amazon S3 và Amazon DynamoDB. <br> - Tìm hiểu cách xây dựng Backend API bằng Amazon API Gateway. <br> - Phân biệt REST API và GraphQL API. <br> - Tìm hiểu chức năng của AWS AppSync trong việc xây dựng API GraphQL. | 28/10/2026 | 28/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/) <br> [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) <br> [Frontend and API Gateway](https://000079.awsfcaj.com/) <br> [AWS AppSync](https://000086.awsfcaj.com/) |
| 5 | **Xây dựng giao diện và xác thực người dùng** <br> - Tìm hiểu kiến trúc Single Page Application (SPA). <br> - Nghiên cứu phương pháp kết nối Frontend với Backend thông qua API Gateway. <br> - Tìm hiểu Amazon Cognito, User Pool và App Client. <br> - Nghiên cứu cơ chế đăng ký, đăng nhập và xác thực người dùng. <br> - Tìm hiểu cách tích hợp xác thực và kiểm soát quyền truy cập API. | 29/10/2026 | 29/10/2026 | [Single Page Application](https://000055.awsfcaj.com/) <br> [Frontend and API Gateway](https://000079.awsfcaj.com/) <br> [Amazon Cognito](https://000081.awsfcaj.com/) |
| 6 | **Triển khai và tổng hợp kiến trúc ứng dụng Serverless** <br> - Tìm hiểu AWS Serverless Application Model (SAM). <br> - Nghiên cứu cấu trúc SAM Template và phương pháp khai báo tài nguyên. <br> - Tìm hiểu quy trình đóng gói, triển khai và cập nhật ứng dụng Serverless. <br> - Tổng hợp mối liên hệ giữa Lambda, API Gateway, Cognito, S3 và DynamoDB. <br> - Nghiên cứu các nguyên tắc lựa chọn kiến trúc phù hợp và dọn dẹp tài nguyên không sử dụng. | 30/10/2026 | 30/10/2026 | [AWS SAM](https://000080.awsfcaj.com/) <br> [AWS CloudFormation](https://000037.awsfcaj.com/) <br> [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả đạt được tuần 4:

* **Kiến trúc:** Phân biệt được ứng dụng nguyên khối và microservices, giao tiếp đồng bộ và bất đồng bộ, hàng đợi SQS và mô hình phát hành, đăng ký của SNS.
* **Backend:** Hiểu cách API Gateway chuyển yêu cầu đến Lambda và cách Lambda truy cập S3, DynamoDB. Trong thiết kế LostLink, ảnh và thông tin báo cáo được lưu riêng.
* **Xác thực và triển khai:** Hiểu vai trò của Cognito User Pool, App Client và quyền truy cập API. Nắm được cấu trúc cơ bản của SAM Template và quy trình đóng gói ứng dụng.

### Tài liệu tham khảo

* [Application Migrate Monolith](https://000050.awsfcaj.com/)
* [Create a Microservice](https://000052.awsfcaj.com/)
* [Data and Workflow Restructuring](https://000053.awsfcaj.com/)
* [Microservices Messaging and Eventing](https://000054.awsfcaj.com/)
* [Order Processing with SQS and SNS](https://000083.awsfcaj.com/)
* [AWS Step Functions](https://000047.awsfcaj.com/)
* [AWS Lambda](https://000022.awsfcaj.com/)
* [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/)
* [Frontend and API Gateway](https://000079.awsfcaj.com/)
* [AWS AppSync](https://000086.awsfcaj.com/)
* [Single Page Application](https://000055.awsfcaj.com/)
* [Amazon Cognito](https://000081.awsfcaj.com/)
* [AWS SAM](https://000080.awsfcaj.com/)
* [AWS CloudFormation](https://000037.awsfcaj.com/)
* [First Cloud Journey](https://cloudjourney.awsfcaj.com/)
* [Cấu hình Lambda Functions](../../5-workshop/5.5-lambda/)
* [AWS WAF](https://000026.awsfcaj.com/)
* [SSL for Serverless Application](https://000082.awsfcaj.com/)
* [IAM Execution Roles](../../5-workshop/5.3-iam/)
