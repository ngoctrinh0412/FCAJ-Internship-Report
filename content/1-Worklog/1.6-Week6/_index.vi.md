
---
title: "Worklog Tuần 6"
date: 2026-11-05
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Tìm hiểu kiến trúc nền tảng dữ liệu hiện đại và các dịch vụ phân tích dữ liệu trên AWS.
* Nghiên cứu nguyên lý hoạt động và quy trình xây dựng Data Lake trên nền tảng AWS.
* Tìm hiểu cách thu thập, lưu trữ, tổ chức và xử lý dữ liệu từ nhiều nguồn khác nhau.
* Nắm được các khái niệm về ETL, ELT, Batch Processing và Stream Processing.
* Nghiên cứu cách sử dụng các dịch vụ AWS để xử lý, truy vấn và phân tích dữ liệu.
* Tìm hiểu phương pháp xây dựng báo cáo và Dashboard trực quan bằng Amazon QuickSight.
* Nâng cao kiến thức về quản trị dữ liệu, chất lượng dữ liệu, bảo mật và tối ưu chi phí.
* Liên hệ kiến thức đã học với các bài toán thực tế trong lĩnh vực Kỹ thuật dữ liệu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | **Tổng quan kiến trúc Data Lake trên AWS** <br> - Tìm hiểu khái niệm, đặc điểm và vai trò của Data Lake trong hệ thống dữ liệu hiện đại. <br> - Phân biệt Data Lake, Data Warehouse và Data Lakehouse. <br> - Nghiên cứu khả năng lưu trữ dữ liệu có cấu trúc, bán cấu trúc và phi cấu trúc. <br> - Tìm hiểu vai trò của Amazon S3 trong kiến trúc Data Lake. <br> - Nghiên cứu các giai đoạn trong vòng đời dữ liệu, từ thu thập đến phân tích và trực quan hóa. | 05/11/2026 | 05/11/2026 | [Building Data Lake on AWS](https://000035.awsfcaj.com/) |
| 6 | **Xây dựng Data Lake trên AWS** <br> - Tìm hiểu quy trình thiết kế và xây dựng Data Lake sử dụng Amazon S3. <br> - Nghiên cứu phương pháp tổ chức dữ liệu theo các vùng lưu trữ Raw, Processed và Curated. <br> - Tìm hiểu các định dạng dữ liệu phổ biến như CSV, JSON và Parquet. <br> - Nghiên cứu vai trò của AWS Glue Crawler và AWS Glue Data Catalog trong việc quản lý metadata. <br> - Tìm hiểu cách sử dụng Amazon Athena để truy vấn dữ liệu được lưu trữ trên Amazon S3. | 06/11/2026 | 06/11/2026 | [Building Data Lake on AWS](https://000035.awsfcaj.com/) |
| 7 | **Xây dựng Data Lake với dữ liệu riêng** <br> - Tìm hiểu phương pháp lựa chọn và đánh giá nguồn dữ liệu đầu vào. <br> - Nghiên cứu cách thu thập và đưa dữ liệu từ nhiều nguồn vào Data Lake. <br> - Tìm hiểu phương pháp tổ chức thư mục, đặt tên và phân vùng dữ liệu (Partitioning). <br> - Nghiên cứu cách quản lý schema và metadata của tập dữ liệu. <br> - Tìm hiểu các phương pháp kiểm tra tính đầy đủ, nhất quán và hợp lệ của dữ liệu đầu vào. | 07/11/2026 | 07/11/2026 | [Build Data Lake with Your Data](https://000070.awsfcaj.com/) |
| CN | **Xử lý dữ liệu và xây dựng quy trình ETL/ELT** <br> - Tìm hiểu sự khác biệt giữa ETL và ELT. <br> - Nghiên cứu các bước trích xuất, làm sạch, chuẩn hóa và chuyển đổi dữ liệu. <br> - Tìm hiểu cách sử dụng AWS Glue để xây dựng quy trình xử lý dữ liệu. <br> - Nghiên cứu sự khác biệt giữa Batch Processing và Stream Processing. <br> - Tìm hiểu lợi ích của định dạng Parquet và kỹ thuật phân vùng dữ liệu đối với hiệu năng truy vấn. <br> - Nghiên cứu cách kiểm tra chất lượng dữ liệu sau quá trình xử lý. | 08/11/2026 | 08/11/2026 | [Build Data Lake with Your Data](https://000070.awsfcaj.com/) <br> [Data Analytics Services on AWS](https://000072.awsfcaj.com/) |
| 2 | **Các dịch vụ phân tích dữ liệu trên AWS** <br> - Tìm hiểu hệ sinh thái các dịch vụ phân tích dữ liệu trên AWS. <br> - Nghiên cứu Amazon Athena và khả năng truy vấn dữ liệu bằng SQL mà không cần quản lý máy chủ. <br> - Tìm hiểu AWS Glue trong việc tích hợp, xử lý và quản lý metadata. <br> - Nghiên cứu Amazon Redshift trong kiến trúc Data Warehouse. <br> - Tìm hiểu Amazon EMR và khả năng xử lý dữ liệu phân tán với Apache Spark. <br> - Nghiên cứu các giải pháp thu thập và xử lý dữ liệu theo thời gian thực với Amazon Kinesis. <br> - So sánh chức năng và các trường hợp sử dụng của từng dịch vụ. | 09/11/2026 | 09/11/2026 | [Data Analytics Services on AWS](https://000072.awsfcaj.com/) |
| 3 | **Phân tích và trực quan hóa dữ liệu bằng Amazon QuickSight** <br> - Tìm hiểu chức năng và kiến trúc tổng quan của Amazon QuickSight. <br> - Nghiên cứu cách kết nối QuickSight với các nguồn dữ liệu trên AWS. <br> - Tìm hiểu sự khác biệt giữa Direct Query và SPICE. <br> - Nghiên cứu cách tạo Dataset, Analysis và Dashboard. <br> - Tìm hiểu phương pháp xây dựng biểu đồ, bộ lọc và các chỉ số KPI. <br> - Nghiên cứu cách chia sẻ Dashboard và quản lý quyền truy cập dữ liệu. | 10/11/2026 | 10/11/2026 | [Getting Started with Amazon QuickSight](https://000073.awsfcaj.com/) |
| 4 | **Tổng hợp kiến thức, quản trị dữ liệu và tối ưu chi phí** <br> - Tổng hợp kiến trúc nền tảng dữ liệu từ thu thập, lưu trữ, xử lý đến phân tích và trực quan hóa. <br> - Tìm hiểu các nguyên tắc quản trị dữ liệu (Data Governance) và quản lý chất lượng dữ liệu. <br> - Nghiên cứu các phương pháp bảo mật dữ liệu bằng IAM, mã hóa và chính sách truy cập Amazon S3. <br> - Tìm hiểu phương pháp tối ưu chi phí lưu trữ, xử lý và truy vấn dữ liệu. <br> - Liên hệ kiến thức về Data Lake trên AWS với các kiến trúc Data Lakehouse trong thực tế. <br> - Tổng hợp kiến thức và tìm hiểu cách dọn dẹp tài nguyên không còn sử dụng. | 11/11/2026 | 11/11/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) <br> [Data Analytics Services on AWS](https://000072.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 6:

* **Kiến thức về kiến trúc nền tảng dữ liệu:**
  * Hiểu khái niệm, đặc điểm và vai trò của Data Lake trong hệ thống dữ liệu hiện đại.
  * Phân biệt được Data Lake, Data Warehouse và Data Lakehouse.
  * Nắm được các giai đoạn thu thập, lưu trữ, xử lý, phân tích và trực quan hóa dữ liệu.
  * Hiểu vai trò của Amazon S3 trong việc xây dựng nền tảng lưu trữ dữ liệu có khả năng mở rộng.

* **Xây dựng và tổ chức Data Lake trên AWS:**
  * Hiểu quy trình thiết kế và xây dựng Data Lake sử dụng Amazon S3.
  * Nắm được phương pháp tổ chức dữ liệu theo các vùng lưu trữ khác nhau.
  * Phân biệt được các định dạng dữ liệu CSV, JSON và Parquet.
  * Hiểu lợi ích của kỹ thuật phân vùng dữ liệu trong việc cải thiện hiệu năng truy vấn.
  * Nắm được vai trò của AWS Glue Crawler và AWS Glue Data Catalog trong việc quản lý schema và metadata.
  * Hiểu cách sử dụng Amazon Athena để truy vấn dữ liệu trực tiếp từ Amazon S3.

* **Xử lý dữ liệu và xây dựng Data Pipeline:**
  * Phân biệt được quy trình ETL và ELT.
  * Hiểu các bước thu thập, làm sạch, chuẩn hóa và chuyển đổi dữ liệu.
  * Nắm được vai trò của AWS Glue trong quá trình tích hợp và xử lý dữ liệu.
  * Phân biệt được Batch Processing và Stream Processing.
  * Hiểu tầm quan trọng của việc kiểm tra chất lượng dữ liệu trước và sau quá trình xử lý.
  * Nắm được các nguyên tắc cơ bản để xây dựng Data Pipeline có khả năng mở rộng.

* **Các dịch vụ phân tích dữ liệu trên AWS:**
  * Hiểu chức năng của Amazon Athena trong việc truy vấn dữ liệu bằng SQL.
  * Nắm được vai trò của Amazon Redshift trong hệ thống Data Warehouse.
  * Hiểu khả năng xử lý dữ liệu phân tán của Amazon EMR và Apache Spark.
  * Nhận biết được các trường hợp sử dụng Amazon Kinesis trong hệ thống xử lý dữ liệu theo thời gian thực.
  * Nắm được cách lựa chọn dịch vụ phân tích dữ liệu phù hợp với yêu cầu của từng bài toán.

* **Phân tích và trực quan hóa dữ liệu:**
  * Hiểu vai trò của Business Intelligence trong việc hỗ trợ phân tích và ra quyết định.
  * Nắm được chức năng và các thành phần cơ bản của Amazon QuickSight.
  * Phân biệt được Direct Query và SPICE.
  * Hiểu quy trình kết nối nguồn dữ liệu, tạo Dataset, Analysis và Dashboard.
  * Nắm được phương pháp lựa chọn biểu đồ, xây dựng bộ lọc và các chỉ số KPI phù hợp với dữ liệu.
  * Hiểu các nguyên tắc chia sẻ báo cáo và quản lý quyền truy cập Dashboard.

* **Quản trị, bảo mật và tối ưu nền tảng dữ liệu:**
  * Hiểu tầm quan trọng của Data Governance và Data Quality trong hệ thống dữ liệu.
  * Nắm được các nguyên tắc quản lý quyền truy cập, mã hóa và bảo mật dữ liệu trên AWS.
  * Hiểu cách tối ưu chi phí thông qua lựa chọn định dạng lưu trữ, phân vùng dữ liệu và tối ưu truy vấn.
  * Nhận thức được tầm quan trọng của việc quản lý vòng đời dữ liệu và dọn dẹp tài nguyên không sử dụng.
  * Có khả năng liên hệ kiến thức về Data Lake trên AWS với các kiến trúc Data Lakehouse và bài toán Kỹ thuật dữ liệu trong thực tế.

### Tài liệu tham khảo

* [First Cloud Journey - Data & Analytics](https://cloudjourney.awsfcaj.com/)
* [Building Data Lake on AWS](https://000035.awsfcaj.com/)
* [Build Data Lake with Your Data](https://000070.awsfcaj.com/)
* [Data Analytics Services on AWS](https://000072.awsfcaj.com/)
* [Getting Started with Amazon QuickSight](https://000073.awsfcaj.com/)
