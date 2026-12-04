
---
title: "Worklog Tuần 4"
date: 2026-10-22
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tìm hiểu các phương pháp hiện đại hóa ứng dụng truyền thống trên nền tảng AWS.
* Nghiên cứu quy trình chuyển đổi ứng dụng Java Spring Boot từ kiến trúc Monolithic sang kiến trúc Microservices.
* Tìm hiểu cách tái cấu trúc dữ liệu, quy trình nghiệp vụ và xây dựng kiến trúc hướng sự kiện (Event-driven Architecture).
* Nắm được các nguyên tắc xây dựng ứng dụng Serverless bằng các dịch vụ được quản lý trên AWS.
* Tìm hiểu cách xây dựng giao diện người dùng, phát triển API và tích hợp cơ chế xác thực, phân quyền.
* Nghiên cứu cách điều phối quy trình xử lý nghiệp vụ và tích hợp các dịch vụ AI trên AWS.
* Tìm hiểu phương pháp tự động hóa triển khai, giám sát và bảo mật ứng dụng Serverless.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | **Hiện đại hóa ứng dụng Monolithic và Microservices** <br> - Tìm hiểu kiến trúc Monolithic và những hạn chế khi mở rộng ứng dụng. <br> - Nghiên cứu quy trình di chuyển ứng dụng Java Spring Boot lên AWS. <br> - Tìm hiểu cách tự động hóa quá trình phát hành ứng dụng. <br> - Nghiên cứu phương pháp phân tách ứng dụng Monolithic thành các Microservices độc lập theo chức năng nghiệp vụ. | 22/10/2026 | 22/10/2026 | [Application Migrate Monolith](https://000050.awsfcaj.com/) <br> [Auto-release Apps](https://000051.awsfcaj.com/) <br> [Create a Microservice](https://000052.awsfcaj.com/) |
| 6 | **Tái cấu trúc dữ liệu và kiến trúc hướng sự kiện** <br> - Tìm hiểu phương pháp tổ chức lại dữ liệu khi chuyển đổi sang Microservices. <br> - Nghiên cứu cách tái cấu trúc quy trình xử lý nghiệp vụ giữa các dịch vụ. <br> - Tìm hiểu cơ chế giao tiếp đồng bộ và bất đồng bộ giữa các Microservices. <br> - Nghiên cứu kiến trúc hướng sự kiện và cơ chế truyền thông điệp nhằm giảm sự phụ thuộc giữa các thành phần hệ thống. | 23/10/2026 | 23/10/2026 | [Data and Workflow Restructuring](https://000053.awsfcaj.com/) <br> [Microservices Messaging and Eventing](https://000054.awsfcaj.com/) |
| 7 | **Ứng dụng web, dịch vụ AI và điều phối quy trình** <br> - Tìm hiểu kiến trúc Single Page Application (SPA). <br> - Nghiên cứu phương pháp tích hợp cơ chế xác thực người dùng vào ứng dụng web. <br> - Tìm hiểu khả năng tích hợp các dịch vụ AI được quản lý trên AWS vào ứng dụng. <br> - Nghiên cứu AWS Step Functions, State Machine và cách điều phối các tác vụ trong quy trình nghiệp vụ. | 24/10/2026 | 24/10/2026 | [Single Page Application](https://000055.awsfcaj.com/) <br> [AI Services on AWS](https://000056.awsfcaj.com/) <br> [AWS Step Functions](https://000047.awsfcaj.com/) |
| CN | **Xây dựng ứng dụng Serverless và tích hợp API** <br> - Tìm hiểu nguyên lý hoạt động của kiến trúc Serverless. <br> - Nghiên cứu cách sử dụng AWS Lambda để tương tác với Amazon S3 và Amazon DynamoDB. <br> - Tìm hiểu cách cấp quyền cho Lambda truy cập các dịch vụ AWS. <br> - Nghiên cứu cách xây dựng API bằng Amazon API Gateway. <br> - Tìm hiểu phương pháp kết nối giao diện Frontend với Backend thông qua API Gateway. | 25/10/2026 | 25/10/2026 | [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) <br> [Frontend and API Gateway](https://000079.awsfcaj.com/) |
| 2 | **Triển khai và bảo mật ứng dụng Serverless** <br> - Tìm hiểu AWS Serverless Application Model (SAM). <br> - Nghiên cứu cách khai báo, đóng gói và triển khai ứng dụng Serverless bằng SAM. <br> - Tìm hiểu cơ chế đăng ký, đăng nhập và xác thực người dùng bằng Amazon Cognito. <br> - Nghiên cứu cách tích hợp xác thực vào API và ứng dụng web. <br> - Tìm hiểu cách cấu hình chứng chỉ SSL/TLS để bảo mật kết nối HTTPS cho ứng dụng Serverless. | 26/10/2026 | 26/10/2026 | [AWS SAM](https://000080.awsfcaj.com/) <br> [Amazon Cognito](https://000081.awsfcaj.com/) <br> [SSL for Serverless Application](https://000082.awsfcaj.com/) |
| 3 | **Xử lý nghiệp vụ bất đồng bộ và tự động hóa CI/CD** <br> - Tìm hiểu cơ chế hàng đợi thông điệp của Amazon SQS. <br> - Nghiên cứu mô hình Publish/Subscribe của Amazon SNS. <br> - Tìm hiểu cách kết hợp SQS và SNS trong quy trình xử lý đơn hàng. <br> - Nghiên cứu phương pháp giảm sự phụ thuộc giữa các thành phần xử lý nghiệp vụ. <br> - Tìm hiểu cách xây dựng quy trình CI/CD cho ứng dụng Serverless bằng AWS CodePipeline. | 27/10/2026 | 27/10/2026 | [Order Processing with SQS and SNS](https://000083.awsfcaj.com/) <br> [Serverless CI/CD with CodePipeline](https://000084.awsfcaj.com/) |
| 4 | **Giám sát và phát triển API nâng cao** <br> - Tìm hiểu cách theo dõi nhật ký và các chỉ số hoạt động của ứng dụng Serverless bằng Amazon CloudWatch. <br> - Nghiên cứu cách theo dõi luồng xử lý yêu cầu và xác định điểm nghẽn bằng AWS X-Ray. <br> - Tìm hiểu GraphQL và những điểm khác biệt cơ bản so với REST API. <br> - Nghiên cứu cách xây dựng API GraphQL bằng AWS AppSync. <br> - Tổng hợp kiến thức về Microservices, Serverless và hiện đại hóa ứng dụng trên AWS. | 28/10/2026 | 28/10/2026 | [CloudWatch and X-Ray](https://000085.awsfcaj.com/) <br> [AWS AppSync](https://000086.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 4:

* **Hiện đại hóa ứng dụng và kiến trúc Microservices:**
  * Hiểu được sự khác biệt giữa kiến trúc Monolithic và Microservices.
  * Nắm được những lợi ích và thách thức khi chuyển đổi ứng dụng truyền thống sang kiến trúc Cloud-native.
  * Hiểu quy trình di chuyển và hiện đại hóa ứng dụng Java Spring Boot trên AWS.
  * Nắm được nguyên tắc phân tách dịch vụ theo chức năng nghiệp vụ và phạm vi trách nhiệm.
  * Hiểu vai trò của việc tự động hóa quá trình phát hành ứng dụng.

* **Kiến trúc dữ liệu và hệ thống hướng sự kiện:**
  * Hiểu phương pháp tái cấu trúc dữ liệu và quy trình nghiệp vụ trong kiến trúc Microservices.
  * Phân biệt được giao tiếp đồng bộ và bất đồng bộ giữa các dịch vụ.
  * Nắm được nguyên lý hoạt động của kiến trúc Event-driven Architecture.
  * Hiểu vai trò của cơ chế truyền thông điệp trong việc giảm sự phụ thuộc giữa các thành phần hệ thống.

* **Ứng dụng web, AI và điều phối quy trình:**
  * Hiểu kiến trúc và nguyên lý hoạt động của Single Page Application.
  * Nắm được các phương pháp tích hợp xác thực người dùng vào ứng dụng web.
  * Nhận biết khả năng ứng dụng các dịch vụ AI trên AWS vào quá trình hiện đại hóa ứng dụng.
  * Hiểu chức năng của AWS Step Functions và State Machine trong việc điều phối các tác vụ và quy trình nghiệp vụ.

* **Xây dựng ứng dụng Serverless:**
  * Hiểu nguyên lý hoạt động và lợi ích của kiến trúc Serverless.
  * Nắm được cách AWS Lambda tương tác với Amazon S3 và Amazon DynamoDB.
  * Hiểu vai trò của IAM Role trong việc cấp quyền cho các hàm Lambda.
  * Nắm được cách kết hợp Amazon API Gateway và AWS Lambda để xây dựng Backend API.
  * Hiểu quy trình kết nối Frontend với các dịch vụ Backend thông qua API.

* **Triển khai và bảo mật ứng dụng:**
  * Hiểu chức năng của AWS SAM trong việc khai báo và triển khai ứng dụng Serverless.
  * Nắm được vai trò của Amazon Cognito trong quản lý danh tính và xác thực người dùng.
  * Hiểu tầm quan trọng của SSL/TLS và HTTPS trong bảo mật dữ liệu truyền tải.
  * Nắm được các nguyên tắc bảo mật quyền truy cập ứng dụng và API.

* **Xử lý nghiệp vụ và tự động hóa CI/CD:**
  * Phân biệt được cơ chế hàng đợi thông điệp của Amazon SQS và mô hình Publish/Subscribe của Amazon SNS.
  * Hiểu cách kết hợp SQS và SNS để xây dựng quy trình xử lý đơn hàng bất đồng bộ.
  * Nắm được vai trò của AWS CodePipeline trong việc tự động hóa quá trình triển khai ứng dụng Serverless.
  * Hiểu lợi ích của CI/CD đối với tính nhất quán và khả năng phát hành ứng dụng.

* **Giám sát và phát triển API nâng cao:**
  * Hiểu cách sử dụng Amazon CloudWatch để theo dõi nhật ký, chỉ số và tình trạng hoạt động của ứng dụng.
  * Nắm được vai trò của AWS X-Ray trong việc theo dõi luồng xử lý yêu cầu và phân tích hiệu năng.
  * Phân biệt được các đặc điểm cơ bản của REST API và GraphQL API.
  * Hiểu chức năng của AWS AppSync trong việc xây dựng và quản lý API GraphQL.
  * Hình thành tư duy thiết kế ứng dụng Cloud-native có khả năng mở rộng, bảo mật và dễ dàng bảo trì.

### Tài liệu tham khảo

* [First Cloud Journey - Modernize the Application](https://cloudjourney.awsfcaj.com/)
