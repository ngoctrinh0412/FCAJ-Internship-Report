---
title: "Bài blog đã đăng"
date: 2026-12-14
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong kỳ thực tập First Cloud AI Journey (FCAJ), em đã viết ba bài blog kỹ thuật về xử lý dữ liệu trên AWS. Các bài viết lần lượt tìm hiểu chi phí truy vấn, lịch sử thay đổi địa giới hành chính và cách xử lý sự kiện đến sai thứ tự.

### 3.1. Cùng một câu SQL, tại sao chi phí truy vấn Athena lại khác nhau? Tối ưu Data Lake với Parquet và Partitioning

Vì sao cùng một câu SQL lại có chi phí khác nhau trên Amazon Athena? Qua ví dụ truy vấn doanh thu theo tháng, bài viết giải thích cách lưu dữ liệu theo cột với Parquet, nén bằng Snappy và phân vùng trên Amazon S3 giúp giảm lượng dữ liệu Athena phải quét.

![Kiến trúc xử lý và phân tích dữ liệu trên AWS](/images/3-BlogsPosted/Blog1/architecture.jpg)

[Đọc bài viết]({{< relref "3.1-Blog1" >}})

### 3.2. Dữ liệu địa lý thay đổi theo thời gian: Thiết kế kiến trúc quản lý địa giới và vị trí trên AWS

Khi địa giới thay đổi, làm thế nào để biết một địa điểm thuộc đơn vị hành chính nào tại thời điểm giao dịch? Bài viết đề xuất kiến trúc trên AWS dùng SCD Type 2 để lưu thời gian hiệu lực của từng phiên bản địa giới và Spatial Join để đối chiếu tọa độ với ranh giới tương ứng.

![Bài viết về quản lý dữ liệu địa lý trên AWS](/images/3-BlogsPosted/blog%202.jpg)

[Đọc bài viết]({{< relref "3.2-Blog2" >}})

### 3.3. Xử lý các dữ liệu trong hệ thống streaming với Apache Flink trên AWS

Sự kiện có thể đến hệ thống theo thứ tự khác với lúc chúng phát sinh. Bài viết trình bày cách Apache Flink nhóm sự kiện theo thời điểm phát sinh, dùng watermark để theo dõi tiến độ và cập nhật kết quả khi dữ liệu đến muộn trong khoảng thời gian cho phép.

![Kiến trúc xử lý dữ liệu streaming trên AWS](/images/3-BlogsPosted/blog%203.jpg)

[Đọc bài viết]({{< relref "3.3-Blog3" >}})
