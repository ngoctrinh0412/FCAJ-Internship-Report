---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

**AI & Machine Learning – Các dịch vụ AI/ML và Amazon Bedrock**

* Phân biệt các tác vụ mô tả ảnh, phân loại đồ vật và tìm kiếm theo độ tương đồng.
* Tìm hiểu vai trò của Amazon Bedrock và cách biểu diễn văn bản, hình ảnh dưới dạng vector.
* Phân tích cách tìm ứng viên và đánh giá kết quả đối sánh giữa báo cáo LOST và FOUND.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Từ dữ liệu đến bài toán AI/ML** <br> - Xác định đầu vào và đầu ra của ba tác vụ: mô tả ảnh, phân loại và tìm kiếm đồ vật tương tự. <br> - So sánh việc dự đoán nhóm đồ vật với việc xếp hạng các báo cáo theo mức độ tương đồng. | 16/11/2026 | 16/11/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) <br> Mô tả và phân loại ảnh |
| 3 | **Tìm hiểu mô hình trên Amazon Bedrock** <br> - Đọc tài liệu Bedrock về mô hình nền tảng. Xem xét Region, quyền gọi và loại dữ liệu đầu vào khi chọn mô hình. <br> - Đối chiếu vai trò của Nova Lite và Nova Multimodal Embeddings trong kiến trúc LostLink. | 17/11/2026 | 17/11/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) <br> Mô tả và phân loại ảnh <br> [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-đọc-và-embedding-hình-ảnh-bằng-model-amazon-nova-2-multimodal-embeddings-qua-cloudshell) |
| 4 | **Mô tả và phân loại ảnh** <br> - Lần theo luồng Lambda đọc ảnh từ S3, chuẩn bị yêu cầu phân tích và nhận mô tả, nhóm đồ vật. <br> - Xác định thông tin cần giữ để liên kết kết quả phân tích với báo cáo gốc. | 18/11/2026 | 18/11/2026 | Mô tả và phân loại ảnh <br> [Hai S3 Bucket của LostLink](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/) <br> [Cấu hình Lambda Functions](../../5-workshop/5.5-lambda/) |
| 5 | **Tạo embedding và lưu vector** <br> - Tìm hiểu cách biểu diễn văn bản và hình ảnh bằng vector. Xem xét sự tương thích giữa vector khi lập chỉ mục và khi truy vấn. <br> - Đọc cấu hình Vector Bucket, Vector Index và vai trò của metadata trong việc tra cứu báo cáo. | 19/11/2026 | 19/11/2026 | [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-đọc-và-embedding-hình-ảnh-bằng-model-amazon-nova-2-multimodal-embeddings-qua-cloudshell) <br> [Vector Bucket và Vector Index](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/) |
| 6 | **Tìm kiếm đa phương thức và đối sánh** <br> - So sánh truy vấn bằng văn bản với truy vấn bằng ảnh, từ bước tạo embedding đến lọc và xếp hạng kết quả. <br> - Theo dõi cách đối sánh LOST với FOUND theo hai chiều. Tìm hiểu vai trò của dữ liệu đối chứng, Hit@K và MRR khi đánh giá kết quả. | 20/11/2026 | 20/11/2026 | [Tìm kiếm đa phương thức](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/#luồng-tìm-kiếm-và-thông-báo) <br> Đối sánh tự động <br> [Giám sát và kiểm thử LostLink](../../5-workshop/5.9-monitoring-and-testing/) |

### Kết quả đạt được tuần 7:

* **Phân tích ảnh:** Trong thiết kế LostLink, mô tả ảnh cung cấp thông tin bằng văn bản, còn phân loại xác định nhóm đồ vật.
* **Tìm kiếm:** Hai cách truy vấn dùng đầu vào khác nhau và cùng dựa trên việc so sánh vector để tìm các báo cáo tương đồng.
* **Đánh giá:** Kết quả xếp hạng chỉ cung cấp các ứng viên cần kiểm tra. Việc đánh giá độ chính xác cần đối chiếu với các cặp báo cáo đã biết kết quả.

### Tài liệu tham khảo

* [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/)
* Mô tả và phân loại ảnh
* [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-đọc-và-embedding-hình-ảnh-bằng-model-amazon-nova-2-multimodal-embeddings-qua-cloudshell)
* [Hai S3 Bucket của LostLink](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/)
* [Cấu hình Lambda Functions](../../5-workshop/5.5-lambda/)
* [Vector Bucket và Vector Index](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/)
* [Tìm kiếm đa phương thức](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/#luồng-tìm-kiếm-và-thông-báo)
* Đối sánh tự động
* [Giám sát và kiểm thử LostLink](../../5-workshop/5.9-monitoring-and-testing/)
