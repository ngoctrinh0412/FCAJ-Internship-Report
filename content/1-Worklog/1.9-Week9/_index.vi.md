
---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tìm hiểu kiến trúc nền tảng dữ liệu hiện đại và hệ sinh thái các dịch vụ phân tích dữ liệu trên AWS.
* Nghiên cứu nguyên lý hoạt động và quy trình xây dựng Data Lake bằng Amazon S3.
* Tìm hiểu phương pháp thu thập, tổ chức, lưu trữ và xử lý dữ liệu từ nhiều nguồn khác nhau.
* Nắm được các khái niệm ETL, ELT, Batch Processing và Stream Processing.
* Nghiên cứu cách sử dụng AWS Glue, Amazon Athena và các dịch vụ phân tích dữ liệu trên AWS.
* Tìm hiểu mô hình lưu trữ và truy xuất dữ liệu NoSQL bằng Amazon DynamoDB.
* Nghiên cứu phương pháp xây dựng báo cáo và Dashboard bằng Amazon QuickSight.
* Nâng cao kiến thức về quản trị, chất lượng, bảo mật dữ liệu và liên hệ với các bài toán thực tế trong lĩnh vực Kỹ thuật dữ liệu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Kiến trúc và xây dựng Data Lake trên AWS** <br> - Tìm hiểu khái niệm và vai trò của Data Lake trong hệ thống dữ liệu hiện đại. <br> - Phân biệt Data Lake, Data Warehouse và Data Lakehouse. <br> - Nghiên cứu quy trình xây dựng Data Lake sử dụng Amazon S3. <br> - Tìm hiểu phương pháp tổ chức dữ liệu theo các vùng Raw, Processed và Curated. <br> - Nghiên cứu vai trò của AWS Glue Crawler và AWS Glue Data Catalog trong quản lý metadata. | 23/11/2026 | 23/11/2026 | [Building Data Lake on AWS](https://000035.awsfcaj.com/) |
| 3 | **Tổ chức dữ liệu và xây dựng quy trình ETL/ELT** <br> - Tìm hiểu phương pháp thu thập và đánh giá nguồn dữ liệu đầu vào. <br> - Phân biệt quy trình ETL và ELT. <br> - Nghiên cứu cách sử dụng AWS Glue để làm sạch, chuẩn hóa và chuyển đổi dữ liệu. <br> - Tìm hiểu các định dạng CSV, JSON, Parquet và kỹ thuật phân vùng dữ liệu. <br> - Nghiên cứu phương pháp quản lý schema và kiểm tra chất lượng dữ liệu trước và sau khi xử lý. | 24/11/2026 | 24/11/2026 | [Build Data Lake with Your Data](https://000070.awsfcaj.com/) |
| 4 | **Các dịch vụ xử lý và phân tích dữ liệu trên AWS** <br> - Tìm hiểu Amazon Athena và khả năng truy vấn dữ liệu bằng SQL trực tiếp trên Amazon S3. <br> - Nghiên cứu Amazon Redshift trong kiến trúc Data Warehouse. <br> - Tìm hiểu Amazon EMR và khả năng xử lý dữ liệu phân tán với Apache Spark. <br> - Nghiên cứu Amazon Kinesis trong các hệ thống xử lý dữ liệu theo thời gian thực. <br> - Phân biệt Batch Processing và Stream Processing, đồng thời so sánh các trường hợp sử dụng của từng dịch vụ. | 25/11/2026 | 25/11/2026 | [Data Analytics Services on AWS](https://000072.awsfcaj.com/) |
| 5 | **Quản lý dữ liệu NoSQL với Amazon DynamoDB** <br> - Tìm hiểu đặc điểm và nguyên lý hoạt động của cơ sở dữ liệu NoSQL. <br> - Nghiên cứu các thành phần Table, Item, Attribute, Partition Key và Sort Key trong DynamoDB. <br> - Tìm hiểu sự khác biệt giữa thao tác Query và Scan. <br> - Nghiên cứu các chế độ dung lượng On-demand và Provisioned. <br> - So sánh Amazon DynamoDB và Amazon RDS dựa trên mô hình dữ liệu và yêu cầu truy xuất. | 26/11/2026 | 26/11/2026 | [Amazon DynamoDB](https://000039.awsfcaj.com/) |
| 6 | **Trực quan hóa, quản trị dữ liệu và tổng hợp kiến thức** <br> - Tìm hiểu chức năng và các thành phần cơ bản của Amazon QuickSight. <br> - Nghiên cứu cách kết nối nguồn dữ liệu, tạo Dataset, Analysis và Dashboard. <br> - Phân biệt Direct Query và SPICE. <br> - Tìm hiểu phương pháp xây dựng biểu đồ, bộ lọc và các chỉ số KPI. <br> - Nghiên cứu các nguyên tắc Data Governance, Data Quality và bảo mật dữ liệu. <br> - Tổng hợp kiến trúc Data Pipeline và liên hệ với các bài toán Kỹ thuật dữ liệu trong thực tế. | 27/11/2026 | 27/11/2026 | [Getting Started with Amazon QuickSight](https://000073.awsfcaj.com/) <br> [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 9:

* **Kiến trúc nền tảng dữ liệu:**
  * Hiểu khái niệm, đặc điểm và vai trò của Data Lake trong hệ thống dữ liệu hiện đại.
  * Phân biệt được Data Lake, Data Warehouse và Data Lakehouse.
  * Nắm được quy trình xây dựng và tổ chức Data Lake bằng Amazon S3.
  * Hiểu vai trò của AWS Glue Crawler và AWS Glue Data Catalog trong quản lý schema và metadata.

* **Xử lý dữ liệu và xây dựng Data Pipeline:**
  * Phân biệt được quy trình ETL và ELT.
  * Nắm được các bước thu thập, làm sạch, chuẩn hóa và chuyển đổi dữ liệu.
  * Hiểu vai trò của AWS Glue trong quá trình tích hợp và xử lý dữ liệu.
  * Phân biệt được các định dạng CSV, JSON và Parquet.
  * Hiểu lợi ích của kỹ thuật phân vùng dữ liệu đối với hiệu năng truy vấn.
  * Nhận thức được tầm quan trọng của việc kiểm tra chất lượng dữ liệu.

* **Các dịch vụ phân tích dữ liệu trên AWS:**
  * Hiểu chức năng của Amazon Athena trong việc truy vấn dữ liệu bằng SQL.
  * Nắm được vai trò của Amazon Redshift trong hệ thống Data Warehouse.
  * Hiểu khả năng xử lý dữ liệu phân tán của Amazon EMR và Apache Spark.
  * Nhận biết được các trường hợp sử dụng Amazon Kinesis.
  * Phân biệt được Batch Processing và Stream Processing.
  * Nắm được các tiêu chí lựa chọn dịch vụ phân tích dữ liệu phù hợp với từng bài toán.

* **Quản lý dữ liệu NoSQL:**
  * Hiểu nguyên lý hoạt động và mô hình dữ liệu của Amazon DynamoDB.
  * Nắm được vai trò của Partition Key và Sort Key trong tổ chức và truy xuất dữ liệu.
  * Phân biệt được thao tác Query và Scan.
  * Hiểu sự khác biệt giữa chế độ On-demand và Provisioned.
  * Nắm được các tiêu chí lựa chọn giữa cơ sở dữ liệu quan hệ và NoSQL.

* **Phân tích và trực quan hóa dữ liệu:**
  * Hiểu vai trò của Business Intelligence trong phân tích và hỗ trợ ra quyết định.
  * Nắm được chức năng và các thành phần cơ bản của Amazon QuickSight.
  * Phân biệt được Direct Query và SPICE.
  * Hiểu quy trình kết nối nguồn dữ liệu, tạo Dataset, Analysis và Dashboard.
  * Nắm được phương pháp lựa chọn biểu đồ và xây dựng các chỉ số KPI phù hợp.

* **Quản trị dữ liệu và ứng dụng thực tế:**
  * Hiểu tầm quan trọng của Data Governance và Data Quality.
  * Nắm được các nguyên tắc quản lý quyền truy cập và bảo mật dữ liệu trên AWS.
  * Hiểu mối liên hệ giữa các thành phần thu thập, lưu trữ, xử lý và phân tích dữ liệu.
  * Hình thành tư duy thiết kế Data Pipeline có khả năng mở rộng, dễ dàng quản lý và bảo trì.
  * Có khả năng liên hệ kiến thức về nền tảng dữ liệu AWS với các kiến trúc Data Lakehouse và bài toán Kỹ thuật dữ liệu trong thực tế.

### Tài liệu tham khảo

* [First Cloud Journey - Data & Analytics](https://cloudjourney.awsfcaj.com/)
* [Building Data Lake on AWS](https://000035.awsfcaj.com/)
* [Build Data Lake with Your Data](https://000070.awsfcaj.com/)
* [Data Analytics Services on AWS](https://000072.awsfcaj.com/)
* [Amazon DynamoDB](https://000039.awsfcaj.com/)
* [Getting Started with Amazon QuickSight](https://000073.awsfcaj.com/)
