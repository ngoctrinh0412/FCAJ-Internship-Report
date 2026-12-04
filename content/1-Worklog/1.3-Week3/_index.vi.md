
---
title: "Worklog Tuần 3"
date: 2026-10-15
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm hiểu các phương pháp tối ưu hóa hệ thống và cơ sở hạ tầng trên nền tảng AWS.
* Nghiên cứu cách tự động hóa quá trình vận hành, giám sát và quản lý tài nguyên AWS.
* Nâng cao kiến thức về bảo mật, quản lý danh tính, phân quyền và mã hóa dữ liệu.
* Tìm hiểu các giải pháp sao lưu, khôi phục dữ liệu và kết nối hạ tầng mạng nhằm nâng cao độ tin cậy của hệ thống.
* Nghiên cứu công nghệ container, triển khai ứng dụng và tự động hóa quy trình CI/CD.
* Tìm hiểu các giải pháp lưu trữ, xây dựng Data Lake và tối ưu hóa kiến trúc cơ sở dữ liệu trên AWS.
* Nắm được các phương pháp lựa chọn tài nguyên phù hợp, phân tích và tối ưu chi phí sử dụng dịch vụ AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | **Vận hành và giám sát hệ thống (Operate)** <br> - Tìm hiểu cách tự động tắt máy chủ và gửi thông báo đến Slack bằng AWS Lambda. <br> - Nghiên cứu giải pháp giám sát hệ thống bằng Amazon CloudWatch và Grafana. <br> - Tìm hiểu cách phân loại và quản lý tài nguyên bằng Tag và AWS Resource Groups. <br> - Nghiên cứu phương pháp kiểm soát quyền truy cập EC2 dựa trên Tag thông qua AWS IAM. | 15/10/2026 | 15/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/) <br> [CloudWatch và Grafana](https://000029.awsfcaj.com/) <br> [Tag và Resource Groups](https://000027.awsfcaj.com/) <br> [IAM Tag-based Access](https://000028.awsfcaj.com/) |
| 6 | **Tự động hóa quản trị cơ sở hạ tầng** <br> - Tìm hiểu cách quản lý dịch vụ và tự động hóa tác vụ bằng AWS Systems Manager. <br> - Nghiên cứu phương thức kết nối và quản trị máy chủ thông qua Session Manager. <br> - Tìm hiểu khái niệm Infrastructure as Code (IaC). <br> - Nghiên cứu cách khai báo và triển khai cơ sở hạ tầng bằng AWS CloudFormation. | 16/10/2026 | 16/10/2026 | [AWS Systems Manager](https://000031.awsfcaj.com/) <br> [Session Manager](https://000058.awsfcaj.com/) <br> [AWS CloudFormation](https://000037.awsfcaj.com/) |
| 7 | **Bảo mật hệ thống (Security)** <br> - Tìm hiểu cơ chế Single Sign-On thông qua AWS IAM Identity Center (AWS SSO). <br> - Nghiên cứu cách giới hạn quyền người dùng bằng IAM Permissions Boundary. <br> - Tìm hiểu cách kiểm soát việc chuyển đổi vai trò IAM bằng các điều kiện trong chính sách. <br> - Nghiên cứu cách đánh giá tiêu chuẩn bảo mật bằng AWS Security Hub. <br> - Tìm hiểu phương pháp bảo vệ ứng dụng web và API bằng AWS WAF. <br> - Nghiên cứu cơ chế quản lý khóa mã hóa bằng AWS KMS. | 17/10/2026 | 17/10/2026 | [AWS SSO](https://000012.awsfcaj.com/) <br> [IAM Permissions Boundary](https://000030.awsfcaj.com/) <br> [IAM Role Conditions](https://000044.awsfcaj.com/) <br> [AWS Security Hub](https://000018.awsfcaj.com/) <br> [AWS WAF](https://000026.awsfcaj.com/) <br> [AWS KMS](https://000033.awsfcaj.com/) |
| CN | **Nâng cao độ tin cậy của hệ thống (Reliability)** <br> - Tìm hiểu cách xây dựng kế hoạch sao lưu dữ liệu bằng AWS Backup. <br> - Nghiên cứu cơ chế kết nối giữa các VPC bằng VPC Peering. <br> - Tìm hiểu cách quản lý tập trung các kết nối mạng bằng AWS Transit Gateway. <br> - So sánh các mô hình kết nối mạng và đánh giá khả năng mở rộng của hệ thống. | 18/10/2026 | 18/10/2026 | [AWS Backup](https://000013.awsfcaj.com/) <br> [VPC Peering](https://000019.awsfcaj.com/) <br> [AWS Transit Gateway](https://000020.awsfcaj.com/) |
| 2 | **Triển khai ứng dụng và tối ưu hiệu năng (Performance)** <br> - Tìm hiểu công nghệ Docker và quy trình đóng gói ứng dụng bằng container. <br> - Nghiên cứu cách triển khai và quản lý container trên Amazon ECS. <br> - Tìm hiểu quy trình tích hợp và triển khai liên tục (CI/CD). <br> - Nghiên cứu cách xây dựng và tự động hóa quy trình triển khai ứng dụng bằng AWS CodePipeline. | 19/10/2026 | 19/10/2026 | [Docker](https://000015.awsfcaj.com/) <br> [Amazon ECS](https://000016.awsfcaj.com/) <br> [AWS CodePipeline](https://000017.awsfcaj.com/) <br> [Automating Application Deployment](https://000023.awsfcaj.com/) |
| 3 | **Tối ưu lưu trữ và kiến trúc dữ liệu** <br> - Tìm hiểu giải pháp lưu trữ kết hợp giữa hệ thống nội bộ và AWS bằng File Storage Gateway. <br> - Nghiên cứu dịch vụ lưu trữ tệp Amazon FSx for Windows File Server. <br> - Tìm hiểu kiến trúc và quy trình xây dựng Data Lake trên AWS. <br> - Nghiên cứu các mô hình kiến trúc nâng cao với Amazon DynamoDB. | 20/10/2026 | 20/10/2026 | [File Storage Gateway](https://000024.awsfcaj.com/) <br> [Amazon FSx](https://000025.awsfcaj.com/) <br> [Data Lake on AWS](https://000035.awsfcaj.com/) <br> [Amazon DynamoDB](https://000039.awsfcaj.com/) |
| 4 | **Tối ưu hóa chi phí (Cost Optimization)** <br> - Tìm hiểu các mô hình tiết kiệm chi phí như Savings Plans, Reserved Instances và Reserved DB Instances. <br> - Nghiên cứu phương pháp lựa chọn cấu hình EC2 phù hợp với nhu cầu sử dụng (Right-sizing). <br> - Tìm hiểu cách trực quan hóa và theo dõi chi phí sử dụng AWS. <br> - Nghiên cứu phương pháp phân tích dữ liệu chi phí bằng AWS Glue và Amazon Athena. <br> - Tổng hợp kiến thức về tối ưu hóa hệ thống và quản lý chi phí. | 21/10/2026 | 21/10/2026 | [Savings Plans và Reserved Instances](https://000042.awsfcaj.com/) <br> [EC2 Resource Optimization](https://000032.awsfcaj.com/) <br> [Cost Visualization](https://000034.awsfcaj.com/) <br> [AWS Glue và Amazon Athena](https://000040.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 3:

* **Vận hành và tự động hóa hệ thống:**
  * Hiểu cách sử dụng AWS Lambda để tự động hóa các tác vụ quản trị tài nguyên.
  * Nắm được phương pháp giám sát hệ thống bằng Amazon CloudWatch và Grafana.
  * Hiểu vai trò của Tag và AWS Resource Groups trong việc tổ chức, phân loại và quản lý tài nguyên.
  * Nắm được cách kiểm soát quyền truy cập tài nguyên dựa trên Tag.
  * Hiểu chức năng của AWS Systems Manager và Session Manager trong quản trị hệ thống.
  * Nắm được khái niệm Infrastructure as Code và phương pháp triển khai cơ sở hạ tầng bằng AWS CloudFormation.

* **Bảo mật và quản lý quyền truy cập:**
  * Hiểu cơ chế xác thực tập trung thông qua AWS IAM Identity Center.
  * Phân biệt được chính sách cấp quyền IAM và IAM Permissions Boundary.
  * Hiểu cách sử dụng các điều kiện trong chính sách IAM để kiểm soát việc đảm nhận vai trò.
  * Nắm được vai trò của AWS Security Hub trong việc đánh giá tình trạng bảo mật.
  * Hiểu chức năng của AWS WAF trong bảo vệ ứng dụng web và API.
  * Nắm được nguyên lý quản lý khóa và mã hóa dữ liệu bằng AWS KMS.

* **Độ tin cậy và khả năng khôi phục hệ thống:**
  * Hiểu tầm quan trọng của việc xây dựng kế hoạch sao lưu và khôi phục dữ liệu.
  * Nắm được các thành phần cơ bản của AWS Backup.
  * Phân biệt được VPC Peering và AWS Transit Gateway.
  * Hiểu cách lựa chọn mô hình kết nối mạng phù hợp với quy mô và yêu cầu của hệ thống.

* **Hiệu năng và triển khai ứng dụng:**
  * Hiểu nguyên lý hoạt động của Docker và công nghệ container.
  * Nắm được kiến trúc cơ bản của Amazon ECS.
  * Hiểu quy trình triển khai ứng dụng thông qua CI/CD.
  * Nắm được vai trò của AWS CodePipeline trong việc tự động hóa quy trình phát hành ứng dụng.

* **Lưu trữ và kiến trúc dữ liệu:**
  * Hiểu vai trò của File Storage Gateway trong mô hình lưu trữ kết hợp.
  * Nắm được chức năng và các trường hợp sử dụng Amazon FSx for Windows File Server.
  * Hiểu kiến trúc tổng quan của Data Lake trên AWS và cách tổ chức dữ liệu phục vụ phân tích.
  * Nắm được các nguyên tắc thiết kế và tối ưu hóa kiến trúc với Amazon DynamoDB.
  * Hiểu vai trò của các dịch vụ AWS trong việc xây dựng hệ thống lưu trữ và xử lý dữ liệu có khả năng mở rộng.

* **Quản lý và tối ưu hóa chi phí:**
  * Phân biệt được Savings Plans, Reserved Instances và Reserved DB Instances.
  * Hiểu phương pháp Right-sizing để lựa chọn tài nguyên EC2 phù hợp với khối lượng công việc.
  * Nắm được các phương pháp theo dõi và trực quan hóa chi phí sử dụng AWS.
  * Hiểu cách kết hợp AWS Glue và Amazon Athena để xử lý, truy vấn và phân tích dữ liệu chi phí.
  * Hình thành tư duy cân bằng giữa hiệu năng, bảo mật, độ tin cậy và chi phí khi thiết kế hệ thống trên AWS.

### Tài liệu tham khảo

* [First Cloud Journey - Optimizing the System](https://cloudjourney.awsfcaj.com/)
