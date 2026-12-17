
---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Tìm hiểu các thành phần cơ bản của cơ sở hạ tầng mạng trên AWS.
* Nắm được quy trình khởi tạo, cấu hình và kết nối máy chủ Amazon EC2.
* Tìm hiểu cách cấp quyền truy cập tài nguyên thông qua IAM Role.
* Làm quen với môi trường phát triển và quản lý tài nguyên AWS thông qua AWS CLI.
* Tìm hiểu các chiến lược di chuyển hệ thống từ môi trường truyền thống lên AWS.
* Nghiên cứu quy trình di chuyển máy chủ ảo bằng AWS VM Import/Export.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Cơ sở hạ tầng mạng trên AWS** <br> - Tìm hiểu Amazon VPC và các thành phần cơ bản. <br> - Phân biệt Public Subnet và Private Subnet. <br> - Tìm hiểu chức năng của Route Table và Internet Gateway. <br> - Nghiên cứu cơ chế kiểm soát lưu lượng mạng bằng Security Group và Network ACL. | 05/10/2026 | 05/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 3 | **Dịch vụ điện toán Amazon EC2** <br> - Tìm hiểu Amazon EC2, AMI và Instance Type. <br> - Nghiên cứu quy trình khởi tạo và cấu hình EC2 Instance. <br> - Tìm hiểu Key Pair, Security Group và phương thức kết nối máy chủ. <br> - Tìm hiểu cách quản lý vòng đời EC2 Instance. | 06/10/2026 | 06/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/) |
| 4 | **Quản lý quyền truy cập và môi trường phát triển** <br> - Tìm hiểu cách cấp quyền cho ứng dụng và EC2 thông qua IAM Role. <br> - Phân biệt IAM User và IAM Role. <br> - Tìm hiểu môi trường phát triển AWS Cloud9. <br> - Làm quen với AWS CLI và các lệnh quản lý tài nguyên cơ bản. | 07/10/2026 | 07/10/2026 | [IAM Role](https://000048.awsfcaj.com/) <br> [AWS Cloud9](https://000049.awsfcaj.com/) <br> [AWS CLI](https://000011.awsfcaj.com/) |
| 5 | **Tổng quan về Cloud Migration** <br> - Tìm hiểu mục đích và lợi ích của việc di chuyển hệ thống lên AWS. <br> - Nghiên cứu các chiến lược di chuyển ứng dụng và máy chủ. <br> - Tìm hiểu phương pháp đánh giá hệ thống hiện tại và lập kế hoạch di chuyển. <br> - Xác định các yêu cầu về bảo mật, chi phí và thời gian gián đoạn. | 08/10/2026 | 08/10/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 6 | **Di chuyển máy chủ ảo bằng AWS VM Import/Export** <br> - Tìm hiểu chức năng và các định dạng máy ảo được hỗ trợ. <br> - Nghiên cứu vai trò của Amazon S3, IAM Role và Amazon EC2 trong quá trình di chuyển. <br> - Tìm hiểu quy trình nhập máy ảo và tạo Amazon Machine Image (AMI). <br> - Nghiên cứu cách khởi tạo EC2 Instance từ AMI và kiểm tra sau di chuyển. <br> - Tổng hợp kiến thức và tìm hiểu cách dọn dẹp tài nguyên. | 09/10/2026 | 09/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 2:

* **Cơ sở hạ tầng mạng:**
  * Hiểu chức năng của Amazon VPC và các thành phần mạng cơ bản.
  * Phân biệt được Public Subnet và Private Subnet.
  * Hiểu vai trò của Route Table, Internet Gateway, Security Group và Network ACL.

* **Dịch vụ điện toán:**
  * Nắm được quy trình khởi tạo và cấu hình EC2 Instance.
  * Hiểu cách lựa chọn AMI và Instance Type phù hợp.
  * Nắm được các phương thức kết nối và quản lý máy chủ trên AWS.

* **Quản lý quyền truy cập và tài nguyên:**
  * Hiểu chức năng của IAM Role trong việc cấp quyền truy cập cho các dịch vụ AWS.
  * Phân biệt được IAM User và IAM Role.
  * Có kiến thức tổng quan về môi trường phát triển AWS Cloud9.
  * Làm quen với phương thức quản lý tài nguyên thông qua AWS CLI.

* **Kiến thức về Cloud Migration:**
  * Hiểu mục đích và lợi ích của việc di chuyển hệ thống lên nền tảng AWS.
  * Nắm được các giai đoạn đánh giá, lập kế hoạch và kiểm tra sau di chuyển.
  * Nhận thức được các yếu tố ảnh hưởng đến quá trình di chuyển như bảo mật, chi phí và thời gian gián đoạn.

* **Di chuyển máy chủ ảo:**
  * Hiểu chức năng và nguyên lý hoạt động của AWS VM Import/Export.
  * Nắm được vai trò của Amazon S3 và IAM Role trong quá trình di chuyển máy chủ ảo.
  * Hiểu quy trình nhập máy ảo, tạo AMI và khởi tạo EC2 Instance.
  * Nhận thức được tầm quan trọng của việc kiểm tra hệ thống sau di chuyển và dọn dẹp tài nguyên nhằm hạn chế chi phí phát sinh.

### Tài liệu tham khảo

* [First Cloud Journey - Explore AWS Services](https://cloudjourney.awsfcaj.com/)
* [Amazon Virtual Private Cloud](https://000003.awsfcaj.com/)
* [Amazon Elastic Compute Cloud](https://000004.awsfcaj.com/)
* [AWS IAM Role](https://000048.awsfcaj.com/)
* [AWS Cloud9](https://000049.awsfcaj.com/)
* [AWS Command Line Interface](https://000011.awsfcaj.com/)
* [Migrate Virtual Servers with AWS VM Import/Export](https://000014.awsfcaj.com/)
