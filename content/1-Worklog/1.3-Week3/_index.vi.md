---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

**Optimize – Tối ưu hiệu suất, tài nguyên và chi phí**

* Xác định tài nguyên cần theo dõi và phân nhóm chúng theo ứng dụng hoặc môi trường.
* Đọc nhật ký và chỉ số để nhận biết vấn đề hiệu suất trước khi thay đổi cấu hình.
* Cân nhắc chi phí, khả năng mở rộng và yêu cầu khôi phục dữ liệu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Xác định tài nguyên và chi phí** <br> - So sánh Lightsail với EC2 về cấu hình, chi phí và cách quản lý. <br> - Tìm hiểu cách gắn thẻ, tạo Resource Groups và theo dõi ngân sách của từng nhóm tài nguyên. | 19/10/2026 | 19/10/2026 | [Amazon Lightsail](https://000045.awsfcaj.com/) <br> [Tag và AWS Resource Groups](https://000027.awsfcaj.com/) <br> [AWS Budgets](https://000007.awsfcaj.com/) |
| 3 | **Giám sát hệ thống với Amazon CloudWatch** <br> - Tìm hiểu các thành phần Metrics, Logs và Alarms. <br> - Nghiên cứu cách theo dõi các chỉ số hoạt động của EC2. <br> - Tìm hiểu cách thiết lập cảnh báo khi tài nguyên vượt ngưỡng cho phép. <br> - Nghiên cứu vai trò của giám sát trong việc phát hiện và xử lý sự cố. | 20/10/2026 | 20/10/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 4 | **Giám sát và phân tích hoạt động hệ thống** <br> - Tìm hiểu cách kết hợp Amazon CloudWatch và Grafana để trực quan hóa các chỉ số hệ thống. <br> - Nghiên cứu cách xây dựng Dashboard phục vụ giám sát tài nguyên. <br> - Tìm hiểu cách theo dõi nhật ký và chỉ số hoạt động của ứng dụng Serverless. <br> - Nghiên cứu vai trò của AWS X-Ray trong việc theo dõi luồng xử lý yêu cầu và xác định điểm nghẽn. | 21/10/2026 | 21/10/2026 | [CloudWatch và Grafana](https://000029.awsfcaj.com/) <br> [CloudWatch và X-Ray](https://000085.awsfcaj.com/) |
| 5 | **Điều chỉnh công suất theo tải** <br> - Nghiên cứu Launch Template, Auto Scaling Group và chính sách tăng, giảm số lượng EC2 Instance. <br> - Đối chiếu nhu cầu mở rộng với cách phân phối lưu lượng và kiểm tra tình trạng ứng dụng qua Route 53. | 22/10/2026 | 22/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) <br> [Amazon Route 53](https://000010.awsfcaj.com/) <br> [Highly Available Web Application](https://000021.awsfcaj.com/) |
| 6 | **Cân đối chi phí lưu trữ và khôi phục** <br> - So sánh lớp lưu trữ S3 theo tần suất truy cập. Xem cách xác định dữ liệu cần sao lưu và thời gian lưu bản sao trong AWS Backup. <br> - Tổng hợp các khoản cần theo dõi trong AWS Budgets và cách rà soát tài nguyên không còn sử dụng. | 23/10/2026 | 23/10/2026 | [Amazon S3](https://000057.awsfcaj.com/) <br> [AWS Backup](https://000013.awsfcaj.com/) <br> [AWS Budgets](https://000007.awsfcaj.com/) |

### Kết quả đạt được tuần 3:

* **Giám sát:** Phân biệt được Metrics, Logs và Alarms. Hiểu cách kết hợp CloudWatch, Grafana và X-Ray khi phân tích hoạt động của ứng dụng.
* **Tài nguyên:** Hiểu vai trò của Auto Scaling trong điều chỉnh công suất theo tải và cách dùng thẻ để quản lý tài nguyên.
* **Chi phí:** Nắm được các tiêu chí lựa chọn lớp lưu trữ, theo dõi ngân sách và sao lưu. Với LostLink, các chỉ số cần chú ý gồm số lần gọi Lambda, lỗi và thời gian thực thi.

### Tài liệu tham khảo

* [Amazon Lightsail](https://000045.awsfcaj.com/)
* [Tag và AWS Resource Groups](https://000027.awsfcaj.com/)
* [AWS Budgets](https://000007.awsfcaj.com/)
* [Amazon CloudWatch](https://000008.awsfcaj.com/)
* [CloudWatch và Grafana](https://000029.awsfcaj.com/)
* [CloudWatch và X-Ray](https://000085.awsfcaj.com/)
* [EC2 Auto Scaling](https://000006.awsfcaj.com/)
* [Amazon Route 53](https://000010.awsfcaj.com/)
* [Highly Available Web Application](https://000021.awsfcaj.com/)
* [Amazon S3](https://000057.awsfcaj.com/)
* [AWS Backup](https://000013.awsfcaj.com/)
* [Giám sát và kiểm thử LostLink](../../5-workshop/5.9-monitoring-and-testing/)
* [AWS Systems Manager](https://000031.awsfcaj.com/)
* [Session Manager](https://000058.awsfcaj.com/)
* [AWS Security Hub](https://000018.awsfcaj.com/)
