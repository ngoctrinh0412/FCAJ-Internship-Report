---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

**Migrate – Các giải pháp di chuyển hệ thống lên AWS**

* Đánh giá hệ thống nguồn và chọn phương án di chuyển cho máy chủ, tệp và cơ sở dữ liệu.
* Phân biệt chuyển đổi cấu trúc cơ sở dữ liệu với sao chép dữ liệu.
* Xác định các bước kiểm tra sau di chuyển và cách hạn chế thời gian gián đoạn.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Tổng quan về Cloud Migration** <br> - Tìm hiểu mục đích và lợi ích của việc di chuyển hệ thống lên AWS. <br> - Nghiên cứu các chiến lược di chuyển ứng dụng và máy chủ. <br> - Tìm hiểu phương pháp đánh giá hệ thống hiện tại và lập kế hoạch di chuyển. <br> - Xác định các yêu cầu về bảo mật, chi phí và thời gian gián đoạn. | 12/10/2026 | 12/10/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) <br> [AWS Pricing Calculator](https://calculator.aws/) |
| 3 | **Di chuyển máy chủ ảo bằng AWS VM Import/Export** <br> - Tìm hiểu chức năng và các định dạng máy ảo được hỗ trợ. <br> - Nghiên cứu vai trò của Amazon S3, IAM Role và Amazon EC2 trong quá trình di chuyển. <br> - Tìm hiểu quy trình nhập máy ảo và tạo Amazon Machine Image (AMI). <br> - Nghiên cứu cách khởi tạo EC2 Instance từ AMI và kiểm tra sau di chuyển. <br> - Tổng hợp kiến thức và tìm hiểu cách dọn dẹp tài nguyên. | 13/10/2026 | 13/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) <br> [Amazon S3](https://000057.awsfcaj.com/) <br> [IAM Role](https://000048.awsfcaj.com/) |
| 4 | **Chọn nơi lưu tệp và cơ sở dữ liệu đích** <br> - So sánh S3, File Gateway và Amazon FSx for Windows File Server theo cách ứng dụng truy cập tệp. <br> - Tìm hiểu cách chọn hệ quản trị, cấu hình DB Instance và kiểm tra kết nối đến Amazon RDS. | 14/10/2026 | 14/10/2026 | [File Storage Gateway](https://000024.awsfcaj.com/) <br> [Amazon FSx](https://000025.awsfcaj.com/) <br> [Amazon RDS](https://000005.awsfcaj.com/) |
| 5 | **Chuyển đổi cấu trúc cơ sở dữ liệu bằng AWS SCT** <br> - Phân biệt di chuyển cơ sở dữ liệu đồng nhất và không đồng nhất. <br> - Tìm hiểu cách kết nối cơ sở dữ liệu nguồn và đích. <br> - Nghiên cứu phương pháp đánh giá khả năng tương thích giữa các hệ quản trị cơ sở dữ liệu. <br> - Tìm hiểu quy trình chuyển đổi schema và các đối tượng cơ sở dữ liệu. | 15/10/2026 | 15/10/2026 | [AWS DMS và SCT](https://000043.awsfcaj.com/) |
| 6 | **Di chuyển dữ liệu bằng AWS DMS** <br> - Tìm hiểu Replication Instance, Source Endpoint và Target Endpoint. <br> - Nghiên cứu cách cấu hình Database Migration Task. <br> - Phân biệt cơ chế Full Load và Change Data Capture (CDC). <br> - Tìm hiểu cách theo dõi tiến độ và kiểm tra tính toàn vẹn của dữ liệu sau di chuyển. | 16/10/2026 | 16/10/2026 | [AWS DMS và SCT](https://000043.awsfcaj.com/) |

### Kết quả đạt được tuần 2:

* **Máy chủ:** Hiểu quy trình nhập máy ảo, tạo AMI và khởi tạo EC2 Instance. Nắm được vai trò của S3 và IAM Role trong quy trình này.
* **Dữ liệu:** Phân biệt được lưu trữ tệp với lưu trữ đối tượng và vai trò của AWS SCT trong đánh giá, chuyển đổi schema.
* **Kiểm tra sau di chuyển:** Phân biệt được Full Load và Change Data Capture (CDC), hiểu cách theo dõi tiến độ và kiểm tra tính toàn vẹn dữ liệu.

### Tài liệu tham khảo

* [First Cloud Journey](https://cloudjourney.awsfcaj.com/)
* [AWS Pricing Calculator](https://calculator.aws/)
* [AWS VM Import/Export](https://000014.awsfcaj.com/)
* [Amazon S3](https://000057.awsfcaj.com/)
* [IAM Role](https://000048.awsfcaj.com/)
* [File Storage Gateway](https://000024.awsfcaj.com/)
* [Amazon FSx](https://000025.awsfcaj.com/)
* [Amazon RDS](https://000005.awsfcaj.com/)
* [AWS DMS và SCT](https://000043.awsfcaj.com/)
