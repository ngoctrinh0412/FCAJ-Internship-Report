
---
title: "Worklog Tuần 9"
date: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Củng cố kiến thức về cơ sở hạ tầng điện toán đám mây trên AWS.
* Hệ thống hóa kiến thức về Amazon VPC, EC2, S3 và RDS.
* Nghiên cứu chuyên sâu về quản lý danh tính, phân quyền và bảo mật tài nguyên.
* Ôn tập các phương pháp di chuyển hệ thống và cơ sở dữ liệu lên AWS.
* Tìm hiểu cách kết hợp các dịch vụ AWS để thiết kế hệ thống có tính sẵn sàng cao.
* Củng cố kỹ năng giám sát, sao lưu và tối ưu chi phí vận hành.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | **Ôn tập kiến trúc mạng AWS** <br> - Tổng hợp kiến thức về VPC, Public Subnet, Private Subnet và Route Table. <br> - Phân biệt Internet Gateway và NAT Gateway. <br> - Ôn tập Security Group và Network ACL. <br> - Nghiên cứu cách phân chia mạng cho hệ thống nhiều tầng. | 26/11/2026 | 26/11/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 6 | **Tổng hợp kiến thức về Compute, Storage và Database** <br> - Ôn tập Amazon EC2, Amazon S3 và Amazon RDS. <br> - So sánh các phương án lưu trữ dữ liệu. <br> - Nghiên cứu cách kết hợp EC2, S3 và RDS trong kiến trúc ứng dụng. <br> - Đánh giá các yếu tố ảnh hưởng đến chi phí tài nguyên. | 27/11/2026 | 27/11/2026 | [Amazon EC2](https://000004.awsfcaj.com/) <br> [Amazon S3](https://000057.awsfcaj.com/) <br> [Amazon RDS](https://000005.awsfcaj.com/) |
| 7 | **Quản lý danh tính và bảo mật hệ thống** <br> - Ôn tập IAM User, Group, Role và Policy. <br> - Nghiên cứu nguyên tắc Least Privilege. <br> - Tổng hợp kiến thức về IAM Permission Boundary và điều kiện chuyển giao Role. <br> - Tìm hiểu cách kết hợp AWS KMS, AWS WAF và Security Hub để tăng cường bảo mật. | 28/11/2026 | 28/11/2026 | [AWS IAM](https://000002.awsfcaj.com/) <br> [IAM Permission Boundary](https://000030.awsfcaj.com/) <br> [AWS KMS](https://000033.awsfcaj.com/) <br> [AWS WAF](https://000026.awsfcaj.com/) |
| CN | **Kết nối mạng và tính sẵn sàng cao** <br> - So sánh VPC Peering và AWS Transit Gateway. <br> - Ôn tập Amazon EC2 Auto Scaling. <br> - Nghiên cứu kiến trúc triển khai trên nhiều Availability Zone. <br> - Phân tích khả năng mở rộng và khả năng chịu lỗi của hệ thống. | 29/11/2026 | 29/11/2026 | [VPC Peering](https://000019.awsfcaj.com/) <br> [Transit Gateway](https://000020.awsfcaj.com/) <br> [Highly Available Web Application](https://000021.awsfcaj.com/) |
| 2 | **Di chuyển hệ thống và cơ sở dữ liệu** <br> - Ôn tập AWS VM Import/Export. <br> - Tổng hợp quy trình di chuyển cơ sở dữ liệu bằng AWS DMS và AWS SCT. <br> - Nghiên cứu phương pháp kiểm tra dữ liệu trước và sau khi di chuyển. <br> - Xây dựng phương án giảm thiểu gián đoạn và khôi phục khi xảy ra lỗi. | 30/11/2026 | 30/11/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) <br> [AWS DMS and SCT](https://000043.awsfcaj.com/) |
| 3 | **Giám sát, sao lưu và tự động hóa vận hành** <br> - Ôn tập Amazon CloudWatch và Grafana. <br> - Nghiên cứu AWS Backup và AWS Systems Manager. <br> - Tổng hợp phương pháp giám sát tài nguyên, quản lý nhật ký và cảnh báo. <br> - Tìm hiểu khả năng tự động hóa quản trị hệ thống. | 01/12/2026 | 01/12/2026 | [CloudWatch and Grafana](https://000029.awsfcaj.com/) <br> [AWS Backup](https://000013.awsfcaj.com/) <br> [AWS Systems Manager](https://000031.awsfcaj.com/) |
| 4 | **Tổng hợp kiến trúc và tối ưu chi phí** <br> - Đề xuất kiến trúc AWS kết hợp mạng, máy chủ, lưu trữ và cơ sở dữ liệu. <br> - Đánh giá kiến trúc dựa trên các nguyên tắc AWS Well-Architected Framework. <br> - Ôn tập AWS Budgets và các phương pháp tối ưu tài nguyên EC2. <br> - Tổng hợp kiến thức và xây dựng tài liệu ôn tập. | 02/12/2026 | 02/12/2026 | [AWS Budgets](https://000007.awsfcaj.com/) <br> [EC2 Resource Optimization](https://000032.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 9:

* **Cơ sở hạ tầng AWS:**
  * Hệ thống hóa kiến thức về Amazon VPC, EC2, S3 và RDS.
  * Hiểu cách tổ chức mạng và phân chia tài nguyên trong hệ thống nhiều tầng.
  * Nắm được các nguyên tắc thiết kế hệ thống có khả năng mở rộng và tính sẵn sàng cao.

* **Bảo mật và quản lý truy cập:**
  * Củng cố kiến thức về IAM Role, Policy và Permission Boundary.
  * Hiểu nguyên tắc cấp quyền tối thiểu.
  * Nắm được vai trò của AWS KMS, AWS WAF và Security Hub.

* **Di chuyển hệ thống:**
  * Hiểu quy trình di chuyển máy chủ và cơ sở dữ liệu lên AWS.
  * Phân biệt vai trò của AWS VM Import/Export, DMS và SCT.
  * Nắm được phương pháp kiểm tra dữ liệu và xây dựng kế hoạch khôi phục.

* **Vận hành và tối ưu hệ thống:**
  * Hiểu phương pháp giám sát, sao lưu và tự động hóa quản trị tài nguyên.
  * Có khả năng đề xuất kiến trúc AWS dựa trên yêu cầu hệ thống.
  * Nâng cao nhận thức về quản lý ngân sách và tối ưu chi phí.
