
---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Tìm hiểu các phương pháp tự động hóa quá trình vận hành và quản trị tài nguyên trên AWS.
* Nghiên cứu cách sử dụng AWS Lambda để tự động hóa các tác vụ quản lý hệ thống.
* Nâng cao kiến thức về giám sát, trực quan hóa chỉ số và theo dõi hoạt động của ứng dụng.
* Tìm hiểu phương pháp tổ chức và quản lý tài nguyên bằng Tag và AWS Resource Groups.
* Nghiên cứu cách quản trị máy chủ thông qua AWS Systems Manager và Session Manager.
* Tìm hiểu khái niệm Infrastructure as Code (IaC) và phương pháp triển khai cơ sở hạ tầng bằng AWS CloudFormation.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Tự động hóa vận hành với AWS Lambda** <br> - Tìm hiểu nguyên lý hoạt động của AWS Lambda. <br> - Nghiên cứu cách tự động hóa các tác vụ quản trị tài nguyên mà không cần quản lý máy chủ. <br> - Tìm hiểu quy trình tự động tắt EC2 Instance và gửi thông báo đến Slack. <br> - Nghiên cứu vai trò của IAM Role trong việc cấp quyền thực thi cho Lambda. | 26/10/2026 | 26/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/) |
| 3 | **Giám sát và phân tích hoạt động hệ thống** <br> - Tìm hiểu cách kết hợp Amazon CloudWatch và Grafana để trực quan hóa các chỉ số hệ thống. <br> - Nghiên cứu cách xây dựng Dashboard phục vụ giám sát tài nguyên. <br> - Tìm hiểu cách theo dõi nhật ký và chỉ số hoạt động của ứng dụng Serverless. <br> - Nghiên cứu vai trò của AWS X-Ray trong việc theo dõi luồng xử lý yêu cầu và xác định điểm nghẽn. | 27/10/2026 | 27/10/2026 | [CloudWatch và Grafana](https://000029.awsfcaj.com/) <br> [CloudWatch và X-Ray](https://000085.awsfcaj.com/) |
| 4 | **Tổ chức và quản lý tài nguyên AWS** <br> - Tìm hiểu chức năng và cấu trúc của Tag trên AWS. <br> - Nghiên cứu cách phân loại tài nguyên theo dự án, môi trường và mục đích sử dụng. <br> - Tìm hiểu cách sử dụng AWS Resource Groups để quản lý tập trung các nhóm tài nguyên. <br> - Nghiên cứu vai trò của Tag trong việc theo dõi chi phí và quản trị hệ thống. | 28/10/2026 | 28/10/2026 | [Tag và AWS Resource Groups](https://000027.awsfcaj.com/) |
| 5 | **Quản trị hệ thống với AWS Systems Manager** <br> - Tìm hiểu chức năng và các thành phần cơ bản của AWS Systems Manager. <br> - Nghiên cứu phương pháp quản lý và tự động hóa các tác vụ vận hành máy chủ. <br> - Tìm hiểu cách sử dụng Session Manager để kết nối và quản trị EC2 Instance. <br> - Nghiên cứu lợi ích của Session Manager đối với bảo mật và quản lý quyền truy cập máy chủ. | 29/10/2026 | 29/10/2026 | [AWS Systems Manager](https://000031.awsfcaj.com/) <br> [Session Manager](https://000058.awsfcaj.com/) |
| 6 | **Infrastructure as Code với AWS CloudFormation** <br> - Tìm hiểu khái niệm Infrastructure as Code (IaC). <br> - Nghiên cứu cấu trúc CloudFormation Template và Stack. <br> - Tìm hiểu quy trình khai báo, triển khai, cập nhật và xóa tài nguyên bằng CloudFormation. <br> - Nghiên cứu lợi ích của IaC đối với tính nhất quán và khả năng tái sử dụng cơ sở hạ tầng. <br> - Tổng hợp kiến thức về tự động hóa vận hành và quản trị tài nguyên AWS. | 30/10/2026 | 30/10/2026 | [AWS CloudFormation](https://000037.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 5:

* **Tự động hóa vận hành hệ thống:**
  * Hiểu nguyên lý hoạt động và các trường hợp sử dụng AWS Lambda.
  * Nắm được phương pháp tự động hóa các tác vụ quản trị tài nguyên AWS.
  * Hiểu vai trò của IAM Role trong việc cấp quyền cho Lambda.
  * Nhận thức được lợi ích của tự động hóa đối với hiệu quả vận hành và kiểm soát chi phí.

* **Giám sát và phân tích hoạt động hệ thống:**
  * Hiểu cách kết hợp Amazon CloudWatch và Grafana để trực quan hóa các chỉ số hoạt động.
  * Nắm được các nguyên tắc xây dựng Dashboard phục vụ giám sát hệ thống.
  * Hiểu vai trò của AWS X-Ray trong việc theo dõi luồng xử lý yêu cầu.
  * Nhận thức được tầm quan trọng của việc kết hợp Metrics, Logs và Traces trong quá trình phát hiện và phân tích sự cố.

* **Tổ chức và quản lý tài nguyên:**
  * Hiểu chức năng của Tag và AWS Resource Groups.
  * Nắm được phương pháp phân loại và tổ chức tài nguyên theo từng nhóm.
  * Hiểu vai trò của Tag trong quản trị tài nguyên và theo dõi chi phí.

* **Quản trị cơ sở hạ tầng:**
  * Hiểu chức năng và các trường hợp sử dụng AWS Systems Manager.
  * Nắm được phương pháp quản lý và tự động hóa các tác vụ vận hành máy chủ.
  * Hiểu cách sử dụng Session Manager để kết nối máy chủ mà không cần mở cổng SSH hoặc RDP inbound cho phiên kết nối.
  * Nhận thức được lợi ích của việc quản lý tập trung và bảo mật quyền truy cập hệ thống.

* **Infrastructure as Code:**
  * Hiểu khái niệm và lợi ích của Infrastructure as Code.
  * Nắm được cấu trúc cơ bản của CloudFormation Template và Stack.
  * Hiểu quy trình khai báo, triển khai và quản lý vòng đời tài nguyên bằng AWS CloudFormation.
  * Hình thành tư duy xây dựng cơ sở hạ tầng có tính nhất quán, khả năng tái sử dụng và dễ dàng tự động hóa.

### Tài liệu tham khảo

* [First Cloud Journey - Optimizing the System](https://cloudjourney.awsfcaj.com/)
* [AWS Lambda](https://000022.awsfcaj.com/)
* [Amazon CloudWatch and Grafana](https://000029.awsfcaj.com/)
* [CloudWatch and X-Ray](https://000085.awsfcaj.com/)
* [Tag and AWS Resource Groups](https://000027.awsfcaj.com/)
* [AWS Systems Manager](https://000031.awsfcaj.com/)
* [AWS Session Manager](https://000058.awsfcaj.com/)
* [AWS CloudFormation](https://000037.awsfcaj.com/)
