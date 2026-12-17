
---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tìm hiểu công nghệ Container, Docker và quy trình đóng gói ứng dụng.
* Nghiên cứu các dịch vụ triển khai và điều phối Container trên nền tảng AWS.
* Tìm hiểu cách triển khai ứng dụng bằng Amazon Lightsail Containers, Amazon ECS và AWS Fargate.
* Nắm được kiến trúc Kubernetes và phương pháp quản lý ứng dụng trên Amazon EKS.
* Nghiên cứu quy trình tích hợp và triển khai liên tục (CI/CD) bằng AWS CodePipeline.
* Tìm hiểu cách tích hợp GitHub, AWS CodeBuild và Amazon ECR trong quá trình tự động hóa triển khai ứng dụng.
* Nâng cao kiến thức về bảo mật, giám sát và quản lý tài nguyên Container.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Công nghệ Docker và Amazon Lightsail Containers** <br> - Tìm hiểu nguyên lý hoạt động của Docker, Docker Image và Container. <br> - Nghiên cứu quy trình xây dựng Image bằng Dockerfile. <br> - Tìm hiểu vai trò của Container Registry trong việc lưu trữ và quản lý Image. <br> - Nghiên cứu quy trình đóng gói và triển khai ứng dụng bằng Amazon Lightsail Containers. | 16/11/2026 | 16/11/2026 | [Docker](https://000015.awsfcaj.com/) <br> [Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/) |
| 3 | **Điều phối Container với Amazon ECS và AWS Fargate** <br> - Tìm hiểu kiến trúc và các thành phần Cluster, Task Definition, Task và Service của Amazon ECS. <br> - Nghiên cứu cách triển khai và quản lý ứng dụng Container trên Amazon ECS. <br> - Tìm hiểu vai trò của AWS Fargate trong việc chạy Container mà không cần trực tiếp quản lý máy chủ. <br> - Nghiên cứu phương pháp chuyển đổi ứng dụng Monolithic sang Microservices bằng Docker và AWS Fargate. | 17/11/2026 | 17/11/2026 | [Amazon ECS](https://000016.awsfcaj.com/) <br> [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/) |
| 4 | **Kubernetes và Amazon EKS** <br> - Tìm hiểu kiến trúc Kubernetes và các thành phần Control Plane, Worker Node, Pod, Deployment và Service. <br> - Nghiên cứu quy trình khởi tạo EKS Cluster và Node Group. <br> - Tìm hiểu cách sử dụng kubectl và tệp YAML để quản lý tài nguyên Kubernetes. <br> - Nghiên cứu phương pháp triển khai, kiểm tra trạng thái và mở rộng ứng dụng trên Amazon EKS. | 18/11/2026 | 18/11/2026 | [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/) |
| 5 | **Tự động hóa quy trình phát hành ứng dụng với CI/CD** <br> - Tìm hiểu các khái niệm Continuous Integration, Continuous Delivery và Continuous Deployment. <br> - Nghiên cứu kiến trúc và các giai đoạn của AWS CodePipeline. <br> - Tìm hiểu vai trò của AWS CodeBuild trong quá trình xây dựng và kiểm thử ứng dụng. <br> - Nghiên cứu phương pháp tự động hóa quá trình phát hành ứng dụng truyền thống và ứng dụng Serverless. <br> - Tìm hiểu cách theo dõi trạng thái Pipeline và xử lý lỗi triển khai. | 19/11/2026 | 19/11/2026 | [AWS CodePipeline](https://000017.awsfcaj.com/) <br> [Automating Application Deployment](https://000023.awsfcaj.com/) <br> [Auto-release Apps](https://000051.awsfcaj.com/) <br> [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/) <br> [Serverless CI/CD](https://000084.awsfcaj.com/) |
| 6 | **Tích hợp CI/CD trên Amazon EKS và tổng hợp kiến thức** <br> - Tìm hiểu cách tích hợp GitHub làm nguồn mã nguồn cho quy trình CI/CD. <br> - Nghiên cứu cách xây dựng Docker Image và lưu trữ Image trên Amazon ECR. <br> - Tìm hiểu phương pháp tự động cập nhật ứng dụng trên Amazon EKS khi mã nguồn thay đổi. <br> - Nghiên cứu các nguyên tắc quản lý phiên bản, quét lỗ hổng Image và khôi phục ứng dụng. <br> - Tìm hiểu khái niệm Service Mesh trong quản lý giao tiếp giữa các dịch vụ. <br> - So sánh Lightsail Containers, ECS và EKS, đồng thời tìm hiểu cách dọn dẹp tài nguyên nhằm hạn chế chi phí. | 20/11/2026 | 20/11/2026 | [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/) <br> [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 8:

* **Kiến thức nền tảng về Container:**
  * Hiểu nguyên lý hoạt động của Docker và công nghệ Container.
  * Phân biệt được Docker Image, Container, Dockerfile và Container Registry.
  * Nắm được quy trình đóng gói và triển khai ứng dụng Container.
  * Hiểu chức năng và các trường hợp sử dụng Amazon Lightsail Containers.

* **Điều phối Container với Amazon ECS và AWS Fargate:**
  * Hiểu kiến trúc và các thành phần cơ bản của Amazon ECS.
  * Nắm được phương pháp triển khai và quản lý ứng dụng Container.
  * Hiểu vai trò của AWS Fargate trong việc đơn giản hóa quá trình quản lý cơ sở hạ tầng.
  * Nắm được nguyên tắc chuyển đổi ứng dụng Monolithic sang Microservices bằng Docker và AWS Fargate.

* **Kubernetes và Amazon EKS:**
  * Hiểu kiến trúc tổng quan và nguyên lý hoạt động của Kubernetes.
  * Phân biệt được Control Plane, Worker Node, Pod, Deployment và Service.
  * Nắm được vai trò của Amazon EKS trong việc quản lý cụm Kubernetes.
  * Hiểu cách sử dụng kubectl và tệp YAML để quản lý tài nguyên Kubernetes.
  * Nắm được phương pháp kiểm tra trạng thái và mở rộng ứng dụng.

* **Tự động hóa quy trình CI/CD:**
  * Hiểu các nguyên tắc tích hợp và triển khai liên tục trong phát triển phần mềm.
  * Nắm được vai trò của AWS CodePipeline và AWS CodeBuild.
  * Hiểu quy trình tự động hóa các giai đoạn lấy mã nguồn, xây dựng, kiểm thử và triển khai ứng dụng.
  * Nắm được phương pháp tích hợp GitHub với quy trình CI/CD trên AWS.
  * Hiểu chức năng của Amazon ECR trong việc lưu trữ và quản lý Container Image.
  * Nắm được quy trình tự động cập nhật ứng dụng trên Amazon EKS.

* **Bảo mật và quản lý hệ thống Container:**
  * Phân biệt được Amazon Lightsail Containers, Amazon ECS và Amazon EKS.
  * Hiểu các tiêu chí lựa chọn nền tảng Container phù hợp với yêu cầu ứng dụng.
  * Nắm được các nguyên tắc quản lý phiên bản và quét lỗ hổng Container Image.
  * Hiểu vai trò của Service Mesh trong quản lý lưu lượng và giao tiếp giữa các Microservices.
  * Nhận thức được tầm quan trọng của việc giám sát, quản lý tài nguyên và kiểm soát chi phí.
  * Hình thành tư duy thiết kế hệ thống Container có khả năng mở rộng, bảo mật và dễ dàng triển khai tự động.

### Tài liệu tham khảo

* [First Cloud Journey - Container Services](https://cloudjourney.awsfcaj.com/)
* [Docker](https://000015.awsfcaj.com/)
* [Getting Started with Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/)
* [Amazon ECS](https://000016.awsfcaj.com/)
* [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
* [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/)
* [AWS CodePipeline](https://000017.awsfcaj.com/)
* [Automating Application Deployment](https://000023.awsfcaj.com/)
* [Auto-release Apps](https://000051.awsfcaj.com/)
* [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/)
* [Serverless CI/CD with CodePipeline](https://000084.awsfcaj.com/)
* [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/)
