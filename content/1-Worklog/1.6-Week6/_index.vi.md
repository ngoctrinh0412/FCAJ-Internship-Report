---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

**Data & Analytics – Lưu trữ, xử lý và phân tích dữ liệu**

* Chọn cách lưu trữ theo loại dữ liệu và nhu cầu truy cập.
* Tìm hiểu cách tổ chức dữ liệu trên S3, chuẩn bị dữ liệu với AWS Glue và phân tích bằng Amazon Athena.
* Phân biệt dữ liệu phục vụ truy vấn phân tích với dữ liệu nghiệp vụ cần cập nhật theo sự kiện.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Tổ chức dữ liệu trên Amazon S3** <br> - Phân biệt Bucket, Object và lớp lưu trữ. Xem cách tổ chức tệp theo nhóm dữ liệu và kiểm soát quyền truy cập. <br> - Liên hệ cách LostLink tách ảnh tải lên và ảnh phục vụ xử lý AI. | 09/11/2026 | 09/11/2026 | [Amazon S3](https://000057.awsfcaj.com/) <br> [Hai S3 Bucket của LostLink](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/) |
| 3 | **Lựa chọn cơ sở dữ liệu** <br> - Ôn cách cấu hình, kết nối và sao lưu cơ sở dữ liệu quan hệ trên Amazon RDS. <br> - So sánh cách lưu thông tin báo cáo trên DynamoDB với việc lưu tệp ảnh trên S3. Xác định khóa và kiểu truy vấn cần hỗ trợ. | 10/11/2026 | 10/11/2026 | [Amazon RDS](https://000005.awsfcaj.com/) <br> [Bảng DynamoDB của LostLink](../../5-workshop/5.2-storage-and-database/5.2.2-dynamodb/) <br> [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) |
| 4 | **Chuẩn bị dữ liệu cho Data Lake** <br> - Theo dõi luồng dữ liệu từ S3 đến AWS Glue trong tài liệu Data Lake. Xác định nguồn dữ liệu, cấu trúc bảng và vai trò của Data Catalog. <br> - Xem xét quyền đọc dữ liệu và cách bảo vệ dữ liệu bằng khóa mã hóa. | 11/11/2026 | 11/11/2026 | [AWS Data Lake](https://000035.awsfcaj.com/) <br> [AWS KMS](https://000033.awsfcaj.com/) |
| 5 | **Phân tích dữ liệu với Amazon Athena** <br> - Tìm hiểu cách truy vấn dữ liệu trên S3 dựa trên thông tin bảng trong Data Catalog. <br> - Đọc tài liệu về Parquet và phân vùng dữ liệu. Xem cách chọn cột và lọc theo phân vùng ảnh hưởng đến lượng dữ liệu cần quét. | 12/11/2026 | 12/11/2026 | [AWS Data Lake](https://000035.awsfcaj.com/) <br> [Amazon Athena Data Optimization](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html) |
| 6 | **Xử lý thay đổi dữ liệu theo sự kiện** <br> - Theo dõi luồng tạo hoặc cập nhật báo cáo từ DynamoDB Streams đến Lambda. <br> - Phân biệt dữ liệu cần cho xử lý từng ảnh với dữ liệu tổng hợp dùng cho truy vấn phân tích. Xác định điểm cần kiểm tra khi sự kiện bị gửi lại. | 13/11/2026 | 13/11/2026 | [DynamoDB Streams](../../5-workshop/5.6-multimodal-ai/5.6.2-dynamodb-streams/) <br> [Processing Lambda](../../5-workshop/5.6-multimodal-ai/5.6.2-dynamodb-streams/#4-truy-cập-processing-lambda) <br> [AWS Lambda](https://000022.awsfcaj.com/) |

### Kết quả đạt được tuần 6:

* **Lưu trữ:** Phân biệt được lưu trữ đối tượng trên S3 và lưu trữ bản ghi trong cơ sở dữ liệu. Nắm được vai trò của khóa truy vấn khi tra cứu báo cáo.
* **Phân tích:** Nội dung nghiên cứu tập trung vào S3, AWS Glue và cách tổ chức dữ liệu theo phân vùng, định dạng Parquet để giới hạn lượng dữ liệu Athena cần đọc.
* **Liên hệ với LostLink:** Ảnh bài đăng nằm trên S3. Thông tin báo cáo trong DynamoDB giúp xác định ảnh cần xử lý khi có sự kiện thay đổi dữ liệu.

### Tài liệu tham khảo

* [Amazon S3](https://000057.awsfcaj.com/)
* [Hai S3 Bucket của LostLink](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/)
* [Amazon RDS](https://000005.awsfcaj.com/)
* [Bảng DynamoDB của LostLink](../../5-workshop/5.2-storage-and-database/5.2.2-dynamodb/)
* [Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/)
* [AWS Data Lake](https://000035.awsfcaj.com/)
* [AWS KMS](https://000033.awsfcaj.com/)
* [Amazon Athena Data Optimization](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)
* [DynamoDB Streams](../../5-workshop/5.6-multimodal-ai/5.6.2-dynamodb-streams/)
* [Processing Lambda](../../5-workshop/5.6-multimodal-ai/5.6.2-dynamodb-streams/#4-truy-cập-processing-lambda)
* [AWS Lambda](https://000022.awsfcaj.com/)
* [IAM Tag-based Access](https://000028.awsfcaj.com/)
* [IAM Permissions Boundary](https://000030.awsfcaj.com/)
* [IAM Role Conditions](https://000044.awsfcaj.com/)
