
---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Tìm hiểu các phương pháp hiện đại hóa ứng dụng truyền thống trên nền tảng AWS.
* Nghiên cứu quá trình chuyển đổi từ kiến trúc Monolithic sang Microservices.
* Tìm hiểu phương pháp tái cấu trúc dữ liệu, quy trình nghiệp vụ và kiến trúc hướng sự kiện.
* Nắm được các nguyên tắc xây dựng ứng dụng Serverless bằng AWS Lambda và Amazon API Gateway.
* Tìm hiểu cách triển khai giao diện người dùng và tích hợp cơ chế xác thực bằng Amazon Cognito.
* Nghiên cứu cách điều phối quy trình nghiệp vụ bằng AWS Step Functions, Amazon SQS và Amazon SNS.
* Tìm hiểu phương pháp khai báo và triển khai ứng dụng Serverless bằng AWS SAM.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Hiện đại hóa ứng dụng và kiến trúc Microservices** <br> - Tìm hiểu đặc điểm và những hạn chế của kiến trúc Monolithic. <br> - Nghiên cứu quy trình di chuyển ứng dụng Java Spring Boot lên AWS. <br> - Tìm hiểu phương pháp phân tách ứng dụng thành các Microservices độc lập theo chức năng nghiệp vụ. <br> - Nghiên cứu cách tái cấu trúc dữ liệu và quy trình xử lý giữa các dịch vụ. | 09/11/2026 | 09/11/2026 | [Application Migrate Monolith](https://000050.awsfcaj.com/) <br> [Create a Microservice](https://000052.awsfcaj.com/) <br> [Data and Workflow Restructuring](https://000053.awsfcaj.com/) |
| 3 | **Kiến trúc hướng sự kiện và điều phối quy trình nghiệp vụ** <br> - Phân biệt giao tiếp đồng bộ và bất đồng bộ giữa các Microservices. <br> - Tìm hiểu kiến trúc Event-driven Architecture. <br> - Nghiên cứu cơ chế hàng đợi thông điệp của Amazon SQS và mô hình Publish/Subscribe của Amazon SNS. <br> - Tìm hiểu AWS Step Functions và State Machine trong việc điều phối các tác vụ nghiệp vụ. | 10/11/2026 | 10/11/2026 | [Microservices Messaging and Eventing](https://000054.awsfcaj.com/) <br> [Order Processing with SQS and SNS](https://000083.awsfcaj.com/) <br> [AWS Step Functions](https://000047.awsfcaj.com/) |
| 4 | **Xây dựng Backend Serverless và tích hợp API** <br> - Tìm hiểu nguyên lý hoạt động của kiến trúc Serverless. <br> - Nghiên cứu cách sử dụng AWS Lambda để tương tác với Amazon S3 và Amazon DynamoDB. <br> - Tìm hiểu cách xây dựng Backend API bằng Amazon API Gateway. <br> - Phân biệt REST API và GraphQL API. <br> - Tìm hiểu chức năng của AWS AppSync trong việc xây dựng API GraphQL. | 11/11/2026 | 11/11/2026 | [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) <br> [Frontend and API Gateway](https://000079.awsfcaj.com/) <br> [AWS AppSync](https://000086.awsfcaj.com/) |
| 5 | **Xây dựng giao diện và xác thực người dùng** <br> - Tìm hiểu kiến trúc Single Page Application (SPA). <br> - Nghiên cứu phương pháp kết nối Frontend với Backend thông qua API Gateway. <br> - Tìm hiểu Amazon Cognito, User Pool và App Client. <br> - Nghiên cứu cơ chế đăng ký, đăng nhập và xác thực người dùng. <br> - Tìm hiểu cách tích hợp xác thực và kiểm soát quyền truy cập API. | 12/11/2026 | 12/11/2026 | [Single Page Application](https://000055.awsfcaj.com/) <br> [Frontend and API Gateway](https://000079.awsfcaj.com/) <br> [Amazon Cognito](https://000081.awsfcaj.com/) |
| 6 | **Triển khai và tổng hợp kiến trúc ứng dụng Serverless** <br> - Tìm hiểu AWS Serverless Application Model (SAM). <br> - Nghiên cứu cấu trúc SAM Template và phương pháp khai báo tài nguyên. <br> - Tìm hiểu quy trình đóng gói, triển khai và cập nhật ứng dụng Serverless. <br> - Tổng hợp mối liên hệ giữa Lambda, API Gateway, Cognito, S3 và DynamoDB. <br> - Nghiên cứu các nguyên tắc lựa chọn kiến trúc phù hợp và dọn dẹp tài nguyên không sử dụng. | 13/11/2026 | 13/11/2026 | [AWS SAM](https://000080.awsfcaj.com/) <br> [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 7:

* **Hiện đại hóa ứng dụng và kiến trúc Microservices:**
  * Phân biệt được kiến trúc Monolithic và Microservices.
  * Hiểu những lợi ích và thách thức khi chuyển đổi ứng dụng truyền thống sang kiến trúc Cloud-native.
  * Nắm được các nguyên tắc phân tách dịch vụ theo chức năng nghiệp vụ.
  * Hiểu phương pháp tái cấu trúc dữ liệu và quy trình xử lý giữa các dịch vụ.

* **Kiến trúc hướng sự kiện và điều phối quy trình:**
  * Phân biệt được giao tiếp đồng bộ và bất đồng bộ.
  * Hiểu nguyên lý hoạt động của kiến trúc Event-driven Architecture.
  * Nắm được sự khác biệt giữa cơ chế hàng đợi của Amazon SQS và mô hình Publish/Subscribe của Amazon SNS.
  * Hiểu vai trò của AWS Step Functions trong việc điều phối các tác vụ và quy trình nghiệp vụ.

* **Xây dựng Backend Serverless:**
  * Hiểu nguyên lý hoạt động và lợi ích của kiến trúc Serverless.
  * Nắm được cách AWS Lambda tương tác với Amazon S3 và Amazon DynamoDB.
  * Hiểu cách kết hợp Amazon API Gateway và AWS Lambda để xây dựng Backend API.
  * Phân biệt được REST API và GraphQL API.
  * Hiểu chức năng cơ bản của AWS AppSync.

* **Giao diện ứng dụng và xác thực người dùng:**
  * Hiểu kiến trúc và nguyên lý hoạt động của Single Page Application.
  * Nắm được phương pháp kết nối Frontend với Backend thông qua API.
  * Hiểu vai trò của Amazon Cognito trong quản lý danh tính người dùng.
  * Nắm được các khái niệm cơ bản về User Pool, App Client và xác thực người dùng.
  * Hiểu tầm quan trọng của việc kiểm soát quyền truy cập API.

* **Triển khai ứng dụng Serverless:**
  * Hiểu chức năng và lợi ích của AWS SAM.
  * Nắm được cấu trúc cơ bản của SAM Template.
  * Hiểu quy trình khai báo, đóng gói và triển khai ứng dụng Serverless.
  * Có khả năng nhận diện các dịch vụ AWS phù hợp với từng thành phần của ứng dụng.
  * Hình thành tư duy thiết kế ứng dụng Cloud-native có khả năng mở rộng, bảo mật và dễ dàng bảo trì.

### Tài liệu tham khảo

* [First Cloud Journey - Modernize the Application](https://cloudjourney.awsfcaj.com/)
* [Application Migrate Monolith](https://000050.awsfcaj.com/)
* [Create a Microservice](https://000052.awsfcaj.com/)
* [Data and Workflow Restructuring](https://000053.awsfcaj.com/)
* [Microservices Messaging and Eventing](https://000054.awsfcaj.com/)
* [Single Page Application](https://000055.awsfcaj.com/)
* [AWS Step Functions](https://000047.awsfcaj.com/)
* [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/)
* [Frontend and API Gateway](https://000079.awsfcaj.com/)
* [AWS SAM](https://000080.awsfcaj.com/)
* [Amazon Cognito](https://000081.awsfcaj.com/)
* [Order Processing with SQS and SNS](https://000083.awsfcaj.com/)
* [AWS AppSync](https://000086.awsfcaj.com/)
