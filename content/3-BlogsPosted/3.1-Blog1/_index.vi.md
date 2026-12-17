---
title: "Blog 1"
date: 2026-12-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# CÙNG MỘT CÂU SQL, TẠI SAO CHI PHÍ TRUY VẤN ATHENA LẠI KHÁC NHAU? TỐI ƯU DATA LAKE VỚI PARQUET VÀ PARTITIONING

### Thông tin bài viết

- **Tác giả:** Nguyễn Thị Ngọc Trinh
- **Chủ đề:** Data Engineering & Cost Optimization
- **Ngày đăng:** 2026-12-14
- **Nền tảng:** AWS Study Group
- **Bài viết gốc:** [Xem bài viết trên Facebook](https://www.facebook.com/share/p/154hCsocF3L/)

## Giới thiệu

Amazon Athena cho phép truy vấn dữ liệu trực tiếp trên Amazon S3 bằng SQL mà không cần quản lý máy chủ. Tuy nhiên, một điểm khác biệt đáng chú ý là với hình thức tính phí theo truy vấn, Athena tính tiền dựa trên lượng dữ liệu được quét (Data Scanned).

Điều này có nghĩa là cùng một tập dữ liệu và cùng một yêu cầu phân tích, cách tổ chức dữ liệu trên S3 có thể tạo ra sự chênh lệch lớn về hiệu năng và chi phí.

![Kiến trúc xử lý và phân tích dữ liệu trên AWS](../../../images/3-BlogsPosted/Blog1/architecture.jpg)

*Hình 1. Kiến trúc minh họa quy trình xử lý và phân tích dữ liệu với Amazon S3, AWS Glue và Amazon Athena.*

## 1. Tại sao Parquet lại phù hợp hơn CSV trong phân tích dữ liệu?

CSV lưu trữ dữ liệu theo từng dòng (Row-based Storage), trong khi Apache Parquet tổ chức dữ liệu theo cột (Columnar Storage).

Giả sử một bảng giao dịch có 20 cột nhưng truy vấn chỉ cần lấy thông tin ngày giao dịch và doanh thu. Với CSV, Athena vẫn phải đọc dữ liệu chứa các cột còn lại. Trong khi đó, Parquet cho phép chỉ đọc những cột cần thiết.

Bên cạnh đó, các giá trị trong cùng một cột thường có đặc điểm tương đồng, giúp Parquet nén dữ liệu hiệu quả hơn và giảm dung lượng cần lưu trữ trên S3.

## 2. Partitioning – Không cần quét toàn bộ dữ liệu để tìm kiếm

Ngoài định dạng lưu trữ, cách phân chia dữ liệu trên S3 cũng ảnh hưởng trực tiếp đến hiệu năng truy vấn.

Ví dụ, dữ liệu giao dịch được tổ chức theo năm và tháng:

- `transactions/year=2026/month=01/`
- `transactions/year=2026/month=02/`
- `transactions/year=2026/month=03/`

Khi truy vấn có điều kiện `WHERE year = '2026' AND month = '03'`, Athena có thể bỏ qua những Partition không liên quan.

Cơ chế này được gọi là **Partition Pruning**, giúp giảm lượng dữ liệu cần đọc ngay từ đầu thay vì quét toàn bộ tập dữ liệu rồi mới lọc kết quả.

## 3. So sánh hiệu năng từ thực nghiệm của AWS

Trong tài liệu hướng dẫn ETL của Amazon Athena, AWS công bố kết quả so sánh giữa dữ liệu CSV ban đầu và dữ liệu được chuyển sang Parquet, nén bằng Snappy và phân vùng theo năm.

Với truy vấn phân tích dữ liệu thời tiết năm 2018, kết quả được ghi nhận như sau:

| Tiêu chí | CSV ban đầu | Parquet + Snappy + Partitioning |
| --- | --- | --- |
| Thời gian truy vấn | 18,65 giây | 1,92 giây |
| Dữ liệu được quét | 11,35 GB | 68 MB |

Như vậy, thời gian thực thi giảm gần 90%, trong khi lượng dữ liệu cần quét giảm khoảng 99,4%.

Điểm đáng chú ý là yêu cầu phân tích không thay đổi. Sự cải thiện đến từ việc tối ưu định dạng, nén và tổ chức dữ liệu.

**Nguồn số liệu:** [AWS – Use CTAS and INSERT INTO for ETL and data analysis](https://docs.aws.amazon.com/athena/latest/ug/ctas-insert-into-etl.html).

## 4. Hiệu năng được cải thiện thì chi phí giảm bao nhiêu?

Giả sử áp dụng mức giá tham chiếu 5 USD/TB dữ liệu được quét, chi phí ước tính cho 1.000 lần thực hiện truy vấn trên là:

| Định dạng dữ liệu | Chi phí ước tính |
| --- | --- |
| CSV | 56,75 USD |
| Parquet kết hợp Partitioning | 0,34 USD |
| Chênh lệch | 56,41 USD |

Mức tiết kiệm tương đương khoảng 99,4% chi phí truy vấn trong kịch bản này.

Với những hệ thống Dashboard hoặc báo cáo được cập nhật thường xuyên, việc tối ưu dữ liệu ngay từ tầng lưu trữ có thể mang lại lợi ích đáng kể về lâu dài.

Các giá trị trên là chi phí ước tính dựa trên lượng dữ liệu được quét và mức giá tham chiếu, chưa bao gồm chi phí ETL, lưu trữ và các dịch vụ liên quan.

## 5. Những lưu ý khi tối ưu Data Lake

Không phải cứ chuyển toàn bộ dữ liệu sang Parquet và tạo thật nhiều Partition là hiệu năng sẽ tốt hơn.

- **Over-partitioning:** Phân vùng quá chi tiết có thể làm tăng chi phí xử lý Metadata.
- **Small Files Problem:** Quá nhiều file nhỏ làm tăng số lượng thao tác đọc trên S3.
- **Partition Key:** Nên lựa chọn dựa trên những điều kiện lọc thường xuyên xuất hiện trong truy vấn.
- **Chi phí chuyển đổi:** Cần tính thêm chi phí ETL, lưu trữ và các dịch vụ liên quan.

## 6. Kiến thức và bài học cá nhân

Trong quá trình tìm hiểu Amazon Athena và kiến trúc Data Lake trên AWS, em nhận thấy hiệu quả của một hệ thống phân tích dữ liệu không chỉ phụ thuộc vào cách viết câu truy vấn SQL mà còn chịu ảnh hưởng đáng kể từ cách lưu trữ và tổ chức dữ liệu.

Việc phân tích kết quả thực nghiệm do AWS công bố giúp em hiểu rõ hơn mối liên hệ giữa định dạng dữ liệu, lượng dữ liệu được quét, thời gian truy vấn và chi phí vận hành.

Đối với chuyên ngành Kỹ thuật dữ liệu, đây là một bài học quan trọng khi thiết kế Data Pipeline. Thay vì chỉ tập trung vào việc thu thập và xử lý dữ liệu, người phát triển hệ thống cần cân nhắc cách lựa chọn định dạng lưu trữ, chiến lược phân vùng và nhu cầu truy vấn của người sử dụng.

Qua bài viết, em cũng nhận thức được tầm quan trọng của việc cân bằng giữa hiệu năng, chi phí và khả năng mở rộng khi xây dựng nền tảng dữ liệu trên AWS.

## 7. Kết luận

Tối ưu Data Lake không chỉ nằm ở việc viết câu SQL hiệu quả mà còn bắt đầu từ cách dữ liệu được lưu trữ và tổ chức.

Trong kiến trúc phân tích dữ liệu trên AWS, việc kết hợp Amazon S3, Apache Parquet, Compression và Partitioning là một hướng tiếp cận đáng cân nhắc để cân bằng giữa hiệu năng và chi phí vận hành.

## 8. Tài liệu tham khảo

- [AWS – Use CTAS and INSERT INTO for ETL and data analysis](https://docs.aws.amazon.com/athena/latest/ug/ctas-insert-into-etl.html)
- [AWS – Top 10 Performance Tuning Tips for Amazon Athena](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena/)
- [AWS – Optimize data](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)
- [Amazon Athena Pricing](https://aws.amazon.com/athena/pricing/)

## 9. Minh chứng bài viết

Bài viết được chia sẻ trên cộng đồng AWS Study Group.

![Minh chứng bài đăng trên AWS Study Group](../../../images/3-BlogsPosted/Blog1/facebook-post.png)

*Hình 2. Bài viết cá nhân trên cộng đồng AWS Study Group.*

**Đường dẫn bài viết:** [Xem bài viết trên Facebook](https://www.facebook.com/share/p/154hCsocF3L/)
