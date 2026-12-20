---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

**Lựa chọn đề tài và thiết kế giải pháp**

* Cùng các thành viên trong nhóm đánh giá các đề tài dựa trên yêu cầu hạ tầng, chi phí và thời gian triển khai.
* Tham gia thiết kế kiến trúc LostLink và xác định phạm vi công việc em phụ trách trong vai trò Cloud & Infrastructure.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Đánh giá đề tài** <br> - Nhóm em chọn các đề tài tiềm năng và phác thảo ý tưởng cho từng phương án. <br> - Xác định dịch vụ AWS cần dùng và đánh giá tính khả thi về tài nguyên, chi phí và thời gian. | 23/11/2026 | 23/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 3 | **Lựa chọn LostLink** <br> - Nhóm em thống nhất chọn đề tài LostLink và xác định các tình huống đăng tin mất đồ, đăng tin nhặt được đồ và tìm kiếm bằng văn bản hoặc hình ảnh. <br> - Tìm hiểu các dịch vụ AWS phù hợp để xác thực người dùng, lưu ảnh và lưu thông tin báo cáo. | 24/11/2026 | 24/11/2026 | [Luồng nghiệp vụ LostLink](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/) <br> [Dịch vụ và quyền truy cập](../../5-workshop/5.1-workshop-overview/5.1.4-aws-services/) |
| 4 | **Thiết kế kiến trúc và ước tính chi phí** <br> - Tham gia phác thảo sơ đồ kiến trúc. Xác định vai trò của Cognito, API Gateway, Lambda, S3 và DynamoDB trong luồng đăng tin. <br> - Ước tính chi phí triển khai bằng AWS Pricing Calculator. | 25/11/2026 | 25/11/2026 | [Kiến trúc LostLink](../../5-workshop/5.1-workshop-overview/5.1.2-architecture/) <br> [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | **Phân chia nhiệm vụ** <br> - Nhóm em phân chia công việc. Em phụ trách Cloud & Infrastructure, tập trung vào môi trường AWS, quyền truy cập và quy trình triển khai. <br> - Lập kế hoạch nghiên cứu các dịch vụ và xác định thông tin cần trao đổi với các thành viên phụ trách Backend, AI và Frontend. | 26/11/2026 | 26/11/2026 | [AWS IAM](https://docs.aws.amazon.com/iam/) <br> [Kiến trúc LostLink](../../5-workshop/5.1-workshop-overview/5.1.2-architecture/) |
| 6 | **Chuẩn bị môi trường AWS** <br> - Kiểm tra tài khoản, quyền truy cập và Region triển khai chính tại Sydney (`ap-southeast-2`). <br> - Rà soát tài nguyên hiện có, hạn mức dịch vụ và các giới hạn từ chính sách kiểm soát dịch vụ (SCP). | 27/11/2026 | 27/11/2026 | [Dịch vụ và quyền truy cập](../../5-workshop/5.1-workshop-overview/5.1.4-aws-services/) <br> [AWS Documentation](https://docs.aws.amazon.com/) |

### Kết quả đạt được tuần 8:

* Chúng em đã thống nhất chọn đề tài LostLink và phác thảo kiến trúc ban đầu cho các luồng đăng tin và tìm kiếm đồ thất lạc.
* Em xác định được các dịch vụ cần đưa vào dự toán và lập kế hoạch cho phần hạ tầng, phân quyền và triển khai ứng dụng.

### Tài liệu tham khảo

* [AWS Architecture Center](https://aws.amazon.com/architecture/)
* [Luồng nghiệp vụ LostLink](../../5-workshop/5.1-workshop-overview/5.1.3-workflow/)
* [Dịch vụ và quyền truy cập](../../5-workshop/5.1-workshop-overview/5.1.4-aws-services/)
* [Kiến trúc LostLink](../../5-workshop/5.1-workshop-overview/5.1.2-architecture/)
* [AWS Pricing Calculator](https://calculator.aws/)
* [AWS IAM](https://docs.aws.amazon.com/iam/)
* [AWS Documentation](https://docs.aws.amazon.com/)
