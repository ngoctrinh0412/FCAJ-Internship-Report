
---
title: "Worklog Tuần 5"
date: 2026-10-29
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Củng cố kiến thức về công nghệ Container, Docker và quy trình đóng gói ứng dụng.
* Tìm hiểu các dịch vụ triển khai và điều phối Container trên nền tảng AWS.
* Nghiên cứu cách triển khai ứng dụng Container bằng Amazon Lightsail Containers.
* Tìm hiểu kiến trúc Kubernetes và cách quản lý ứng dụng trên Amazon Elastic Kubernetes Service (Amazon EKS).
* Nghiên cứu phương pháp chuyển đổi ứng dụng Monolithic sang Microservices bằng Docker và AWS Fargate.
* Tìm hiểu cách xây dựng quy trình CI/CD bằng AWS CodePipeline và tích hợp với GitHub.
* Nâng cao kiến thức về bảo mật, giám sát, khả năng mở rộng và tối ưu chi phí cho hệ thống Container.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | **Kiến thức Container và Amazon Lightsail Containers** <br> - Ôn tập kiến thức về Docker, Docker Image và Container. <br> - Tìm hiểu vai trò của Container Registry trong việc lưu trữ và quản lý Image. <br> - Nghiên cứu chức năng và các trường hợp sử dụng Amazon Lightsail Containers. <br> - Tìm hiểu quy trình đóng gói và triển khai ứng dụng Container trên Amazon Lightsail. <br> - Nghiên cứu cách cấu hình tài nguyên và truy cập ứng dụng sau khi triển khai. | 29/10/2026 | 29/10/2026 | [Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/) |
| 6 | **Tổng quan Kubernetes và Amazon EKS** <br> - Tìm hiểu kiến trúc và nguyên lý hoạt động của Kubernetes. <br> - Nghiên cứu các thành phần Control Plane, Worker Node, Pod, Deployment và Service. <br> - Tìm hiểu vai trò của Amazon EKS trong việc quản lý cụm Kubernetes trên AWS. <br> - Nghiên cứu các yêu cầu về mạng, quyền truy cập IAM và tài nguyên trước khi triển khai EKS Cluster. | 30/10/2026 | 30/10/2026 | [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/) |
| 7 | **Triển khai và quản lý ứng dụng trên Amazon EKS** <br> - Tìm hiểu quy trình khởi tạo EKS Cluster và Node Group. <br> - Nghiên cứu cách sử dụng kubectl để tương tác với Kubernetes Cluster. <br> - Tìm hiểu cách khai báo tài nguyên Kubernetes bằng tệp YAML. <br> - Nghiên cứu cách triển khai ứng dụng thông qua Deployment và Service. <br> - Tìm hiểu phương pháp kiểm tra trạng thái Pod, nhật ký ứng dụng và khả năng mở rộng hệ thống. | 31/10/2026 | 31/10/2026 | [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/) |
| CN | **Tự động hóa quy trình CI/CD với AWS CodePipeline** <br> - Ôn tập các khái niệm Continuous Integration và Continuous Delivery. <br> - Tìm hiểu kiến trúc và các giai đoạn của AWS CodePipeline. <br> - Nghiên cứu quy trình lấy mã nguồn, xây dựng, kiểm thử và triển khai ứng dụng tự động. <br> - Tìm hiểu vai trò của AWS CodeBuild trong quá trình xây dựng ứng dụng. <br> - Nghiên cứu phương pháp theo dõi trạng thái Pipeline và xử lý lỗi triển khai. | 01/11/2026 | 01/11/2026 | [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/) |
| 2 | **Chuyển đổi Monolithic sang Microservices bằng Docker và AWS Fargate** <br> - Ôn tập sự khác biệt giữa kiến trúc Monolithic và Microservices. <br> - Tìm hiểu phương pháp phân tách ứng dụng thành các dịch vụ độc lập. <br> - Nghiên cứu cách đóng gói từng Microservice bằng Docker. <br> - Tìm hiểu các thành phần Cluster, Task Definition, Task và Service của Amazon ECS. <br> - Nghiên cứu cách sử dụng AWS Fargate để chạy Container mà không cần trực tiếp quản lý máy chủ. <br> - Tìm hiểu cách tổ chức giao tiếp và mở rộng độc lập giữa các Microservices. | 02/11/2026 | 02/11/2026 | [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/) |
| 3 | **Tích hợp CI/CD trên Amazon EKS với CodePipeline và GitHub** <br> - Tìm hiểu cách tích hợp GitHub làm nguồn mã nguồn cho quy trình CI/CD. <br> - Nghiên cứu quy trình xây dựng Docker Image từ mã nguồn ứng dụng. <br> - Tìm hiểu cách lưu trữ Container Image trên Amazon Elastic Container Registry (Amazon ECR). <br> - Nghiên cứu phương pháp tự động cập nhật ứng dụng trên Amazon EKS khi mã nguồn thay đổi. <br> - Tìm hiểu cách quản lý phiên bản Image, kiểm tra trạng thái triển khai và khôi phục phiên bản ứng dụng khi cần thiết. | 03/11/2026 | 03/11/2026 | [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/) |
| 4 | **Tổng hợp, bảo mật và tối ưu hệ thống Container** <br> - So sánh Amazon Lightsail Containers, Amazon ECS và Amazon EKS. <br> - Tìm hiểu vai trò của AWS Fargate trong việc đơn giản hóa quản lý cơ sở hạ tầng Container. <br> - Nghiên cứu các nguyên tắc tối ưu kích thước Docker Image và quản lý phiên bản Image. <br> - Tìm hiểu các khái niệm bảo mật Container, quét lỗ hổng Image và quản lý quyền truy cập. <br> - Tìm hiểu vai trò của Service Mesh trong quản lý lưu lượng, bảo mật và giám sát giao tiếp giữa các dịch vụ. <br> - Nghiên cứu cách lựa chọn tài nguyên phù hợp và dọn dẹp tài nguyên không sử dụng nhằm hạn chế chi phí. <br> - Tổng hợp kiến thức về Container Orchestration và CI/CD trên AWS. | 04/11/2026 | 04/11/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 5:

* **Kiến thức nền tảng về Container:**
  * Hiểu nguyên lý hoạt động của Docker và công nghệ Container.
  * Phân biệt được Docker Image, Container và Container Registry.
  * Nắm được quy trình đóng gói, lưu trữ và triển khai ứng dụng Container.
  * Hiểu tầm quan trọng của việc tối ưu kích thước Image và quản lý phiên bản ứng dụng.

* **Triển khai ứng dụng với Amazon Lightsail Containers:**
  * Hiểu chức năng và các trường hợp sử dụng Amazon Lightsail Containers.
  * Nắm được quy trình triển khai ứng dụng Container trên Amazon Lightsail.
  * Hiểu cách cấu hình tài nguyên và truy cập ứng dụng sau khi triển khai.
  * Nhận biết được ưu điểm của Amazon Lightsail đối với các ứng dụng có quy mô nhỏ và yêu cầu triển khai đơn giản.

* **Điều phối Container với Kubernetes và Amazon EKS:**
  * Hiểu kiến trúc tổng quan và nguyên lý hoạt động của Kubernetes.
  * Phân biệt được các thành phần Control Plane, Worker Node, Pod, Deployment và Service.
  * Nắm được vai trò của Amazon EKS trong việc quản lý Kubernetes Cluster.
  * Hiểu cách sử dụng kubectl và tệp YAML để quản lý tài nguyên Kubernetes.
  * Nắm được phương pháp kiểm tra trạng thái, giám sát và mở rộng ứng dụng Container.

* **Kiến trúc Microservices và AWS Fargate:**
  * Hiểu phương pháp chuyển đổi ứng dụng Monolithic sang Microservices.
  * Nắm được cách đóng gói các dịch vụ độc lập bằng Docker.
  * Hiểu kiến trúc cơ bản của Amazon ECS và các thành phần quản lý Container.
  * Hiểu vai trò của AWS Fargate trong việc triển khai Container mà không cần trực tiếp quản lý máy chủ.
  * Nhận thức được lợi ích của Microservices đối với khả năng mở rộng và bảo trì ứng dụng.

* **Tự động hóa triển khai với CI/CD:**
  * Hiểu quy trình tích hợp và triển khai liên tục trong phát triển phần mềm.
  * Nắm được vai trò của AWS CodePipeline và AWS CodeBuild trong quá trình tự động hóa triển khai.
  * Hiểu cách tích hợp GitHub với quy trình CI/CD trên AWS.
  * Nắm được chức năng của Amazon ECR trong việc lưu trữ và quản lý Container Image.
  * Hiểu quy trình tự động xây dựng Image và cập nhật ứng dụng trên Amazon EKS.
  * Nhận thức được tầm quan trọng của việc quản lý phiên bản và khôi phục ứng dụng khi triển khai gặp lỗi.

* **Bảo mật, giám sát và tối ưu hệ thống Container:**
  * Phân biệt được Amazon Lightsail Containers, Amazon ECS và Amazon EKS.
  * Hiểu các nguyên tắc lựa chọn nền tảng Container phù hợp với yêu cầu của ứng dụng.
  * Nắm được các khái niệm cơ bản về bảo mật Container, quét lỗ hổng Image và quản lý quyền truy cập.
  * Hiểu vai trò của Service Mesh trong quản lý giao tiếp giữa các Microservices.
  * Nhận thức được tầm quan trọng của việc giám sát, lựa chọn tài nguyên và tối ưu chi phí vận hành hệ thống.
  * Hình thành tư duy thiết kế hệ thống Container có khả năng mở rộng, bảo mật và dễ dàng triển khai tự động.

### Tài liệu tham khảo

* [First Cloud Journey - Container Services](https://cloudjourney.awsfcaj.com/)
* [Getting Started with Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/)
* [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/)
* [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/)
* [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
* [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/)
