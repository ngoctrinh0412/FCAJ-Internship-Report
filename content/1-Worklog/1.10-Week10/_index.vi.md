
---
title: "Worklog Tuần 10"
date: 2026-12-03
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Củng cố kiến thức về hiện đại hóa ứng dụng trên AWS.
* Tổng hợp các phương pháp chuyển đổi từ Monolithic sang Microservices.
* Nâng cao kiến thức về Docker và các dịch vụ Container trên AWS.
* So sánh Amazon ECS, Amazon EKS và AWS Fargate.
* Ôn tập kiến trúc Serverless và Event-driven Architecture.
* Nghiên cứu quy trình tự động hóa triển khai ứng dụng bằng CI/CD.
* Tìm hiểu phương pháp giám sát, bảo mật và tối ưu ứng dụng Cloud-native.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | **Hiện đại hóa kiến trúc ứng dụng** <br> - So sánh kiến trúc Monolithic và Microservices. <br> - Ôn tập phương pháp phân chia ứng dụng thành các dịch vụ độc lập. <br> - Nghiên cứu cách tổ chức dữ liệu và luồng giao tiếp giữa các Microservices. <br> - Phân tích ưu điểm và hạn chế của từng mô hình kiến trúc. | 03/12/2026 | 03/12/2026 | [Application Migrate Monolith](https://000050.awsfcaj.com/) <br> [Create a Microservice](https://000052.awsfcaj.com/) <br> [Data and Workflow Restructuring](https://000053.awsfcaj.com/) |
| 6 | **Docker và Containerization** <br> - Ôn tập Docker Image, Container, Dockerfile và Docker Compose. <br> - Nghiên cứu phương pháp đóng gói ứng dụng và quản lý thư viện phụ thuộc. <br> - Tìm hiểu cách tối ưu kích thước Container Image. <br> - Ôn tập vai trò của Amazon ECR trong lưu trữ Container Image. | 04/12/2026 | 04/12/2026 | [Getting Started with Docker](https://000015.awsfcaj.com/) |
| 7 | **Container Orchestration trên AWS** <br> - Tổng hợp kiến thức về Amazon ECS, Amazon EKS và AWS Fargate. <br> - So sánh phương thức quản lý và triển khai Container. <br> - Nghiên cứu các khái niệm Cluster, Task, Service, Pod và Deployment. <br> - Đánh giá khả năng mở rộng, độ phức tạp và chi phí của từng dịch vụ. | 05/12/2026 | 05/12/2026 | [Amazon ECS](https://000016.awsfcaj.com/) <br> [Amazon EKS](https://000126.awsfcaj.com/vi/) <br> [Docker and AWS Fargate](https://000067.awsfcaj.com/vi/) |
| CN | **Kiến trúc Serverless** <br> - Ôn tập AWS Lambda, Amazon API Gateway và Amazon DynamoDB. <br> - Nghiên cứu cách kết hợp Lambda với Amazon S3. <br> - Tổng hợp quy trình xây dựng Backend Serverless. <br> - So sánh kiến trúc Serverless với kiến trúc sử dụng Container. | 06/12/2026 | 06/12/2026 | [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) <br> [API Gateway Frontend](https://000079.awsfcaj.com/) |
| 2 | **Event-driven Architecture và điều phối luồng công việc** <br> - Ôn tập Amazon SQS và Amazon SNS. <br> - Nghiên cứu cơ chế giao tiếp bất đồng bộ giữa các dịch vụ. <br> - Tổng hợp kiến thức về AWS Step Functions. <br> - Đề xuất phương án điều phối quy trình xử lý dữ liệu và sự kiện. | 07/12/2026 | 07/12/2026 | [Microservices Messaging and Eventing](https://000054.awsfcaj.com/) <br> [AWS Step Functions](https://000047.awsfcaj.com/) <br> [SQS and SNS](https://000083.awsfcaj.com/) |
| 3 | **CI/CD và Infrastructure as Code** <br> - Ôn tập AWS CodePipeline và quy trình tích hợp, triển khai liên tục. <br> - Nghiên cứu quy trình triển khai ứng dụng từ GitHub lên AWS. <br> - Tổng hợp kiến thức về AWS CloudFormation và AWS SAM. <br> - Tìm hiểu phương pháp tự động hóa triển khai ứng dụng Container và Serverless. | 08/12/2026 | 08/12/2026 | [AWS CodePipeline](https://000017.awsfcaj.com/) <br> [CI/CD on EKS](https://000062.awsfcaj.com/vi/) <br> [AWS CloudFormation](https://000037.awsfcaj.com/) <br> [AWS SAM](https://000080.awsfcaj.com/) |
| 4 | **Bảo mật, giám sát và tổng hợp kiến trúc ứng dụng** <br> - Ôn tập xác thực người dùng với Amazon Cognito. <br> - Nghiên cứu giám sát ứng dụng bằng Amazon CloudWatch và AWS X-Ray. <br> - Đề xuất kiến trúc ứng dụng Cloud-native kết hợp các dịch vụ đã học. <br> - Đánh giá khả năng bảo mật, mở rộng, vận hành và chi phí. <br> - Tổng hợp kiến thức và xây dựng tài liệu kỹ thuật. | 09/12/2026 | 09/12/2026 | [Amazon Cognito](https://000081.awsfcaj.com/) <br> [CloudWatch and X-Ray](https://000085.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 10:

* **Hiện đại hóa ứng dụng:**
  * Hiểu sự khác biệt giữa kiến trúc Monolithic và Microservices.
  * Nắm được các nguyên tắc phân chia ứng dụng thành những dịch vụ độc lập.
  * Hiểu phương pháp tổ chức dữ liệu và giao tiếp giữa các Microservices.

* **Container và Container Orchestration:**
  * Củng cố kiến thức về Docker và Container Image.
  * Phân biệt được Amazon ECS, Amazon EKS và AWS Fargate.
  * Hiểu các yếu tố cần xem xét khi lựa chọn nền tảng triển khai Container.

* **Serverless và Event-driven Architecture:**
  * Nắm được cách kết hợp AWS Lambda, API Gateway, S3 và DynamoDB.
  * Hiểu vai trò của Amazon SQS và SNS trong giao tiếp bất đồng bộ.
  * Nắm được chức năng điều phối luồng công việc của AWS Step Functions.

* **DevOps và tự động hóa:**
  * Hiểu quy trình CI/CD và vai trò của AWS CodePipeline.
  * Củng cố kiến thức về Infrastructure as Code với CloudFormation và AWS SAM.
  * Nắm được phương pháp tự động hóa triển khai ứng dụng.

* **Bảo mật và giám sát ứng dụng:**
  * Hiểu vai trò của Amazon Cognito trong xác thực người dùng.
  * Nắm được phương pháp giám sát ứng dụng với CloudWatch và X-Ray.
  * Có khả năng đề xuất kiến trúc Cloud-native phù hợp với yêu cầu hệ thống.
