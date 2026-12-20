---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

**AI & Machine Learning – Các dịch vụ AI/ML và Amazon Bedrock**

* Tìm hiểu cách chọn mô hình trên Amazon Bedrock theo dữ liệu đầu vào và đầu ra mong muốn.
* Phân biệt mô tả ảnh, phân loại đồ vật và tìm kiếm đa phương thức bằng embedding.
* Tìm hiểu cách đánh giá kết quả Vector Search bằng dữ liệu đối chứng, Hit@K và MRR.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Tổng quan về AI đa phương thức (Multimodal AI)** <br> - Tìm hiểu cách kết hợp văn bản và hình ảnh trong một yêu cầu. <br> - So sánh đầu ra của hai bài toán. Phân loại trả về nhãn của đồ vật, còn tìm kiếm trả về danh sách đồ vật tương tự theo thứ tự xếp hạng. | 16/11/2026 | 16/11/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) |
| 3 | **Lựa chọn mô hình trên Amazon Bedrock** <br> - Đọc tài liệu về mô hình nền tảng, Region hỗ trợ và quyền gọi mô hình. <br> - So sánh cách dùng Nova Lite để tạo mô tả bằng văn bản với cách dùng Nova Multimodal Embeddings để tạo vector. | 17/11/2026 | 17/11/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) <br> [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-đọc-và-embedding-hình-ảnh-bằng-model-amazon-nova-2-multimodal-embeddings-qua-cloudshell) |
| 4 | **Mô tả và phân loại ảnh** <br> - Lần theo luồng Lambda đọc ảnh từ S3, chuẩn bị yêu cầu phân tích và nhận mô tả, nhóm đồ vật. <br> - Xác định thông tin cần giữ để liên kết kết quả phân tích với báo cáo gốc. | 18/11/2026 | 18/11/2026 | [Amazon S3](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/) <br> [Cấu hình Lambda Functions](../../5-workshop/5.5-lambda/) |
| 5 | **Embedding và tìm kiếm vector (Vector Search)** <br> - Tìm hiểu cách biểu diễn văn bản và hình ảnh trong cùng một không gian vector để so sánh độ tương đồng. <br> - Xem xét vai trò của Vector Bucket, Vector Index và metadata trong việc lưu trữ, lập chỉ mục và lọc kết quả. | 19/11/2026 | 19/11/2026 | [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-đọc-và-embedding-hình-ảnh-bằng-model-amazon-nova-2-multimodal-embeddings-qua-cloudshell) <br> [Vector Bucket và Vector Index](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/) |
| 6 | **Đánh giá kết quả tìm kiếm** <br> - Tìm hiểu cách dùng dữ liệu đối chứng để đánh giá truy vấn bằng văn bản và bằng ảnh. <br> - So sánh Hit@K và MRR để biết kết quả phù hợp có nằm trong K vị trí đầu và xuất hiện lần đầu ở thứ hạng nào. | 20/11/2026 | 20/11/2026 | [Tìm kiếm đa phương thức](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/#luồng-tìm-kiếm-và-thông-báo) <br> [Giám sát và kiểm thử hệ thống](../../5-workshop/5.9-monitoring-and-testing/) |

### Kết quả đạt được tuần 7:

* Em phân biệt được mô tả ảnh bằng ngôn ngữ tự nhiên với việc gán nhãn phân loại cho đồ vật.
* Em hiểu vì sao embedding của truy vấn và dữ liệu đã lập chỉ mục cần nằm trong cùng một không gian vector.
* Em hiểu cách dùng Hit@K để đo tỷ lệ truy vấn có kết quả phù hợp trong K vị trí đầu và MRR để đánh giá thứ hạng của kết quả phù hợp đầu tiên.

### Tài liệu tham khảo

* [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/)
* [Embedding Pipeline](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/#4-đọc-và-embedding-hình-ảnh-bằng-model-amazon-nova-2-multimodal-embeddings-qua-cloudshell)
* [Amazon S3](../../5-workshop/5.2-storage-and-database/5.2.1-s3-bucket/)
* [Cấu hình Lambda Functions](../../5-workshop/5.5-lambda/)
* [Vector Bucket và Vector Index](../../5-workshop/5.6-multimodal-ai/5.6.1-vector-storage/)
* [Tìm kiếm đa phương thức](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/#luồng-tìm-kiếm-và-thông-báo)
* [Giám sát và kiểm thử hệ thống](../../5-workshop/5.9-monitoring-and-testing/)
