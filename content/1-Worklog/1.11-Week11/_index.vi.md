
---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Nâng cao kiến thức về kết nối mạng và quản lý cơ sở hạ tầng trên AWS.
* Tìm hiểu kiến trúc kết nối nhiều VPC bằng VPC Peering và AWS Transit Gateway.
* Nghiên cứu các phương pháp quản lý ngân sách và tối ưu chi phí sử dụng dịch vụ AWS.
* Tìm hiểu các mô hình định giá On-demand, Savings Plans và Reserved Instances.
* Nghiên cứu phương pháp đánh giá mức độ sử dụng và tối ưu tài nguyên Amazon EC2.
* Tìm hiểu cách phân tích và trực quan hóa chi phí vận hành hệ thống.
* Nghiên cứu các kỹ thuật tối ưu hiệu năng và chi phí xử lý dữ liệu bằng AWS Glue và Amazon Athena.
* Củng cố tư duy thiết kế hệ thống cân bằng giữa hiệu năng, khả năng mở rộng và chi phí.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Kết nối mạng nâng cao với VPC Peering và AWS Transit Gateway** <br> - Ôn tập kiến trúc Amazon VPC, Subnet và Route Table. <br> - Tìm hiểu nguyên lý hoạt động và quy trình thiết lập VPC Peering. <br> - Nghiên cứu kiến trúc kết nối tập trung bằng AWS Transit Gateway. <br> - So sánh mô hình kết nối Full Mesh và Hub-and-Spoke. <br> - Đánh giá khả năng mở rộng, độ phức tạp quản trị và chi phí của từng phương án kết nối. | 07/12/2026 | 07/12/2026 | [VPC Peering](https://000019.awsfcaj.com/) <br> [AWS Transit Gateway](https://000020.awsfcaj.com/) |
| 3 | **Quản lý ngân sách và các mô hình định giá AWS** <br> - Tìm hiểu các yếu tố ảnh hưởng đến chi phí sử dụng dịch vụ AWS. <br> - Phân biệt On-demand, Savings Plans và Reserved Instances. <br> - Nghiên cứu các trường hợp sử dụng phù hợp với từng mô hình định giá. <br> - Ôn tập AWS Budgets và phương pháp thiết lập cảnh báo ngân sách. <br> - Tìm hiểu cách sử dụng AWS Free Tier và AWS Credits khi đủ điều kiện. | 08/12/2026 | 08/12/2026 | [Savings Plans and Reserved Instances](https://000042.awsfcaj.com/) <br> [AWS Budgets](https://000007.awsfcaj.com/) |
| 4 | **Tối ưu tài nguyên Amazon EC2 và hệ thống Container** <br> - Tìm hiểu phương pháp đánh giá mức độ sử dụng CPU, bộ nhớ và tài nguyên hệ thống. <br> - Nghiên cứu kỹ thuật Rightsizing để lựa chọn cấu hình EC2 phù hợp. <br> - Tìm hiểu vai trò của AWS Compute Optimizer trong việc đề xuất cấu hình tài nguyên. <br> - Nghiên cứu phương pháp tối ưu tài nguyên cho các ứng dụng Container. <br> - Tìm hiểu cách phát hiện và dọn dẹp tài nguyên không còn sử dụng. | 09/12/2026 | 09/12/2026 | [EC2 Resource Optimization](https://000032.awsfcaj.com/) <br> [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 5 | **Phân tích và trực quan hóa chi phí trên AWS** <br> - Tìm hiểu chức năng của AWS Cost Explorer và các công cụ quản lý chi phí. <br> - Nghiên cứu phương pháp phân tích chi phí theo dịch vụ, tài khoản và khoảng thời gian. <br> - Tìm hiểu vai trò của Cost Allocation Tags trong việc phân loại chi phí. <br> - Nghiên cứu phương pháp xây dựng báo cáo và trực quan hóa chi phí sử dụng tài nguyên. <br> - Tìm hiểu cách nhận diện các khoản chi phí bất thường và đề xuất phương án tối ưu. | 10/12/2026 | 10/12/2026 | [AWS Cost Visualization](https://000034.awsfcaj.com/) |
| 6 | **Tối ưu hiệu năng và chi phí phân tích dữ liệu** <br> - Ôn tập kiến trúc xử lý dữ liệu kết hợp Amazon S3, AWS Glue và Amazon Athena. <br> - Nghiên cứu sự khác biệt giữa định dạng CSV và Parquet. <br> - Tìm hiểu cơ chế nén dữ liệu bằng Snappy và kỹ thuật Partitioning. <br> - Nghiên cứu phương pháp so sánh thời gian truy vấn, dung lượng dữ liệu quét và chi phí trước và sau khi tối ưu. <br> - Tổng hợp các kỹ thuật tối ưu Data Pipeline và liên hệ với nội dung Technical Blog. <br> - Tổng hợp kiến thức về tối ưu hiệu năng, quản lý tài nguyên và kiểm soát chi phí trên AWS. | 11/12/2026 | 11/12/2026 | [Cost Optimization with AWS Glue and Amazon Athena](https://000040.awsfcaj.com/) <br> [Data Analytics Services on AWS](https://000072.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 11:

* **Kết nối mạng nâng cao:**
  * Hiểu nguyên lý hoạt động của VPC Peering và AWS Transit Gateway.
  * Phân biệt được mô hình kết nối Full Mesh và Hub-and-Spoke.
  * Nắm được các nguyên tắc định tuyến và kết nối giữa nhiều VPC.
  * Hiểu các yếu tố cần xem xét khi lựa chọn giải pháp kết nối mạng.
  * Nhận thức được tầm quan trọng của khả năng mở rộng và quản lý chi phí mạng.

* **Quản lý ngân sách và mô hình định giá:**
  * Hiểu các yếu tố ảnh hưởng đến chi phí sử dụng dịch vụ AWS.
  * Phân biệt được On-demand, Savings Plans và Reserved Instances.
  * Nắm được các trường hợp sử dụng phù hợp với từng mô hình định giá.
  * Củng cố kiến thức về AWS Budgets và cảnh báo ngân sách.
  * Hiểu các nguyên tắc sử dụng AWS Free Tier và AWS Credits khi đủ điều kiện.

* **Tối ưu tài nguyên điện toán và Container:**
  * Hiểu phương pháp đánh giá mức độ sử dụng tài nguyên hệ thống.
  * Nắm được các nguyên tắc Rightsizing đối với Amazon EC2.
  * Hiểu vai trò của AWS Compute Optimizer trong việc đề xuất cấu hình tài nguyên.
  * Nắm được các nguyên tắc lựa chọn tài nguyên phù hợp với ứng dụng Container.
  * Nhận thức được tầm quan trọng của việc kiểm tra và dọn dẹp tài nguyên không sử dụng.

* **Phân tích và trực quan hóa chi phí:**
  * Hiểu chức năng của AWS Cost Explorer và các công cụ quản lý chi phí.
  * Nắm được phương pháp phân tích chi phí theo dịch vụ, tài khoản và thời gian.
  * Hiểu vai trò của Cost Allocation Tags trong quản lý chi phí.
  * Nắm được phương pháp xây dựng báo cáo và trực quan hóa chi phí.
  * Có khả năng nhận diện các yếu tố gây phát sinh chi phí không cần thiết.

* **Tối ưu nền tảng dữ liệu trên AWS:**
  * Hiểu các yếu tố ảnh hưởng đến hiệu năng và chi phí truy vấn Amazon Athena.
  * Phân biệt được đặc điểm của định dạng CSV và Parquet.
  * Hiểu lợi ích của kỹ thuật nén Snappy và phân vùng dữ liệu.
  * Nắm được phương pháp đánh giá hiệu quả tối ưu dựa trên thời gian truy vấn, dung lượng dữ liệu quét và chi phí.
  * Hiểu cách kết hợp Amazon S3, AWS Glue và Amazon Athena để xây dựng nền tảng phân tích dữ liệu hiệu quả.
  * Có khả năng liên hệ kiến thức tối ưu dữ liệu với các bài toán Kỹ thuật dữ liệu trong thực tế.

* **Tư duy tối ưu hệ thống:**
  * Hiểu mối liên hệ giữa hiệu năng, khả năng mở rộng và chi phí vận hành.
  * Nắm được các nguyên tắc lựa chọn dịch vụ và cấu hình tài nguyên phù hợp với yêu cầu hệ thống.
  * Hình thành tư duy thiết kế hệ thống AWS hiệu quả, dễ quản lý và có khả năng kiểm soát chi phí.

### Tài liệu tham khảo

* [First Cloud Journey - Optimizing the System](https://cloudjourney.awsfcaj.com/)
* [VPC Peering](https://000019.awsfcaj.com/)
* [AWS Transit Gateway](https://000020.awsfcaj.com/)
* [Savings Plans and Reserved Instances](https://000042.awsfcaj.com/)
* [Manage Usage Costs on AWS with AWS Budgets](https://000007.awsfcaj.com/)
* [EC2 Resource Optimization](https://000032.awsfcaj.com/)
* [AWS Cost Visualization](https://000034.awsfcaj.com/)
* [Cost Optimization with AWS Glue and Amazon Athena](https://000040.awsfcaj.com/)
* [Data Analytics Services on AWS](https://000072.awsfcaj.com/)
