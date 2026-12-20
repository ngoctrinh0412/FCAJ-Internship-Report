---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

**Containers – Tìm hiểu và thực hành các dịch vụ Container**

* Phân biệt Dockerfile, image, container và registry trong quy trình đóng gói ứng dụng.
* Theo dõi các bước triển khai trong tài liệu thực hành Lightsail Containers, ECS và Fargate.
* So sánh cách quản lý ứng dụng trên ECS và Kubernetes trước khi tìm hiểu CI/CD.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Đóng gói ứng dụng với Docker** <br> - Đọc Dockerfile trong bài thực hành. Xác định image nền, các bước cài đặt và lệnh khởi động ứng dụng. <br> - Phân biệt thao tác xây dựng image, chạy container và lưu image trên registry. | 02/11/2026 | 02/11/2026 | [Docker](https://000015.awsfcaj.com/) |
| 3 | **Triển khai với Amazon Lightsail Containers** <br> - Theo dõi bài thực hành từ bước chọn image đến cấu hình dịch vụ container. <br> - Xác định cổng ứng dụng, điểm truy cập và cách kiểm tra trạng thái triển khai. | 03/11/2026 | 03/11/2026 | [Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/) |
| 4 | **Điều phối ứng dụng với Amazon ECS** <br> - Phân biệt Cluster, Task Definition, Task và Service. <br> - Đối chiếu cấu hình image, CPU, bộ nhớ và số lượng task trong bài thực hành ECS. | 04/11/2026 | 04/11/2026 | [Amazon ECS](https://000016.awsfcaj.com/) |
| 5 | **Chạy microservices trên AWS Fargate** <br> - Theo dõi bài chuyển đổi ứng dụng nguyên khối thành các dịch vụ đóng gói bằng Docker. <br> - Xác định phần cấu hình do ứng dụng quản lý và phần hạ tầng do Fargate đảm nhiệm. | 05/11/2026 | 05/11/2026 | [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/) <br> [Create a Microservice](https://000052.awsfcaj.com/) |
| 6 | **Quản lý ứng dụng với Amazon EKS** <br> - Tìm hiểu Control Plane, Worker Node và Pod. Đọc cấu hình Deployment và Service trong tệp YAML của bài thực hành. <br> - Xem cách dùng `kubectl` để kiểm tra trạng thái và điều chỉnh số lượng Pod. So sánh với cách ECS quản lý Task và Service. | 06/11/2026 | 06/11/2026 | [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/) <br> [Amazon ECS](https://000016.awsfcaj.com/) |

### Kết quả đạt được tuần 5:

* **Đóng gói:** Phân biệt được Dockerfile, image và container. Hiểu vai trò của registry trong việc lưu và phân phối image.
* **Điều phối:** Nắm được các thành phần chính của ECS, vai trò của Fargate và cách Kubernetes quản lý ứng dụng qua Deployment và Service.
* **Liên hệ với LostLink:** Có thể đối chiếu cách đóng gói ứng dụng bằng container với cách triển khai Lambda bằng gói ZIP trong Workshop.

### Tài liệu tham khảo

* [Docker](https://000015.awsfcaj.com/)
* [Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/)
* [Amazon ECS](https://000016.awsfcaj.com/)
* [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
* [Create a Microservice](https://000052.awsfcaj.com/)
* [Getting Started with Amazon EKS](https://000126.awsfcaj.com/vi/)
* [Cấu hình Lambda Functions](../../5-workshop/5.5-lambda/)
