
---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tìm hiểu các giải pháp triển khai và vận hành ứng dụng trên nền tảng AWS.
* Nghiên cứu cơ chế tự động mở rộng tài nguyên nhằm đáp ứng nhu cầu sử dụng.
* Tìm hiểu phương pháp giám sát tài nguyên và phát hiện sự cố bằng Amazon CloudWatch.
* Nắm được các khái niệm cơ bản về quản lý DNS với Amazon Route 53.
* Tìm hiểu kiến trúc ứng dụng web có tính sẵn sàng cao.
* Nghiên cứu các giải pháp sao lưu và khôi phục dữ liệu nhằm nâng cao độ tin cậy của hệ thống.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Triển khai ứng dụng với Amazon Lightsail** <br> - Tìm hiểu chức năng và các trường hợp sử dụng Amazon Lightsail. <br> - Nghiên cứu quy trình khởi tạo và cấu hình máy chủ. <br> - So sánh Amazon Lightsail và Amazon EC2 về khả năng quản lý, cấu hình và chi phí. | 19/10/2026 | 19/10/2026 | [Amazon Lightsail](https://000045.awsfcaj.com/) |
| 3 | **Tự động mở rộng tài nguyên với EC2 Auto Scaling** <br> - Tìm hiểu nguyên lý hoạt động của Amazon EC2 Auto Scaling. <br> - Nghiên cứu Launch Template và Auto Scaling Group. <br> - Tìm hiểu các chính sách mở rộng và thu hẹp tài nguyên theo nhu cầu sử dụng. <br> - Nghiên cứu lợi ích của Auto Scaling đối với hiệu năng và chi phí hệ thống. | 20/10/2026 | 20/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 4 | **Giám sát hệ thống với Amazon CloudWatch** <br> - Tìm hiểu các thành phần Metrics, Logs và Alarms. <br> - Nghiên cứu cách theo dõi các chỉ số hoạt động của EC2. <br> - Tìm hiểu cách thiết lập cảnh báo khi tài nguyên vượt ngưỡng cho phép. <br> - Nghiên cứu vai trò của giám sát trong việc phát hiện và xử lý sự cố. | 21/10/2026 | 21/10/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 5 | **Quản lý DNS và kiến trúc có tính sẵn sàng cao** <br> - Tìm hiểu chức năng của Amazon Route 53 trong quản lý DNS. <br> - Nghiên cứu mô hình tích hợp DNS giữa môi trường nội bộ và Amazon VPC. <br> - Tìm hiểu kiến trúc ứng dụng web triển khai trên nhiều Availability Zone. <br> - Nghiên cứu cách kết hợp Load Balancer và Auto Scaling để nâng cao tính sẵn sàng của hệ thống. | 22/10/2026 | 22/10/2026 | [Amazon Route 53](https://000010.awsfcaj.com/) <br> [Highly Available Web Application](https://000021.awsfcaj.com/) |
| 6 | **Sao lưu và khôi phục dữ liệu với AWS Backup** <br> - Tìm hiểu chức năng và các thành phần cơ bản của AWS Backup. <br> - Nghiên cứu cách xây dựng kế hoạch sao lưu và chính sách lưu giữ dữ liệu. <br> - Tìm hiểu quy trình khôi phục tài nguyên từ bản sao lưu. <br> - Tổng hợp kiến thức về giám sát, khả năng mở rộng và độ tin cậy của hệ thống. | 23/10/2026 | 23/10/2026 | [AWS Backup](https://000013.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 4:

* **Triển khai và quản lý ứng dụng:**
  * Hiểu chức năng và các trường hợp sử dụng Amazon Lightsail.
  * Phân biệt được những đặc điểm cơ bản giữa Amazon Lightsail và Amazon EC2.
  * Nắm được các tiêu chí lựa chọn dịch vụ điện toán phù hợp với nhu cầu triển khai ứng dụng.

* **Khả năng mở rộng hệ thống:**
  * Hiểu nguyên lý hoạt động của Amazon EC2 Auto Scaling.
  * Nắm được vai trò của Launch Template và Auto Scaling Group.
  * Hiểu cách điều chỉnh tài nguyên theo nhu cầu sử dụng nhằm cân bằng hiệu năng và chi phí.

* **Giám sát và vận hành hệ thống:**
  * Hiểu chức năng của Metrics, Logs và Alarms trong Amazon CloudWatch.
  * Nắm được phương pháp theo dõi các chỉ số hoạt động của tài nguyên AWS.
  * Nhận thức được tầm quan trọng của việc giám sát và cảnh báo sớm khi xảy ra sự cố.

* **Quản lý DNS và tính sẵn sàng cao:**
  * Hiểu vai trò của Amazon Route 53 trong quản lý DNS.
  * Nắm được các nguyên tắc cơ bản khi triển khai ứng dụng trên nhiều Availability Zone.
  * Hiểu cách kết hợp Load Balancer và Auto Scaling để nâng cao khả năng phục vụ của hệ thống.

* **Sao lưu và khôi phục dữ liệu:**
  * Hiểu chức năng và các thành phần cơ bản của AWS Backup.
  * Nắm được phương pháp xây dựng kế hoạch sao lưu và khôi phục tài nguyên.
  * Hình thành tư duy thiết kế hệ thống có khả năng mở rộng, độ tin cậy cao và hạn chế rủi ro mất dữ liệu.

### Tài liệu tham khảo

* [First Cloud Journey - Explore AWS Services](https://cloudjourney.awsfcaj.com/)
* [First Cloud Journey - Optimizing the System](https://cloudjourney.awsfcaj.com/)
* [Amazon Lightsail](https://000045.awsfcaj.com/)
* [Amazon EC2 Auto Scaling](https://000006.awsfcaj.com/)
* [Amazon CloudWatch](https://000008.awsfcaj.com/)
* [Amazon Route 53](https://000010.awsfcaj.com/)
* [Highly Available Web Application](https://000021.awsfcaj.com/)
* [AWS Backup](https://000013.awsfcaj.com/)
