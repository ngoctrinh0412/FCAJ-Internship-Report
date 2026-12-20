---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

**Tích hợp hệ thống và xây dựng Workshop**

* Phối hợp với các thành viên trong nhóm để tích hợp các thành phần của LostLink và kiểm tra bản demo.
* Cập nhật sơ đồ kiến trúc, Proposal và tài liệu Workshop theo cấu hình AWS thực tế trong phạm vi Cloud & Infrastructure.

### Các công việc cần thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Nhóm em tích hợp các phần việc và kiểm tra bản demo LostLink.<br>- Rà soát kết nối từ Frontend trên Amplify đến Cognito và API Gateway, cùng các tích hợp giữa API Gateway và Lambda. | 14/12/2026 | 14/12/2026 | [Kết nối Frontend và Backend](../../5-workshop/5.8-frontend/5.8.2-connect-services/), [Tích hợp API Gateway](../../5-workshop/5.7-api-gateway/5.7.1-api-gateway/) |
| Thứ 3 | - Cập nhật sơ đồ kiến trúc và chú thích vai trò của các dịch vụ. Ghi rõ Region chính tại Sydney (`ap-southeast-2`) và endpoint Amazon Bedrock tại Bắc Virginia (`us-east-1`).<br>- Phối hợp hoàn thiện Proposal và rà soát chi phí dự kiến theo từng dịch vụ. | 15/12/2026 | 15/12/2026 | [Kiến trúc LostLink](../../5-workshop/5.1-workshop-overview/5.1.2-architecture/), [AWS Pricing Calculator](https://calculator.aws/) |
| Thứ 4 | - Tổng hợp cấu hình AWS cho phần Cloud & Infrastructure của Workshop.<br>- Viết hướng dẫn tạo IAM Execution Roles, gắn Policy và cấu hình Amazon Cognito cho luồng đăng nhập, đăng xuất. | 16/12/2026 | 16/12/2026 | [IAM Execution Roles](../../5-workshop/5.3-iam/), [Amazon Cognito](../../5-workshop/5.4-cognito/) |
| Thứ 5 | - Hoàn thiện hướng dẫn cấu hình Lambda, liên kết các route của API Gateway với Lambda và thiết lập xác thực.<br>- Phối hợp đối chiếu tài nguyên triển khai, tổng hợp thông tin về CloudWatch Logs, Metrics và quyền truy cập. | 17/12/2026 | 17/12/2026 | [AWS Lambda](../../5-workshop/5.5-lambda/), [API Gateway](../../5-workshop/5.7-api-gateway/), [Giám sát và kiểm thử](../../5-workshop/5.9-monitoring-and-testing/) |
| Thứ 6 | - Tổng hợp tài liệu Workshop và đối chiếu cấu hình AWS với sơ đồ kiến trúc, dự toán chi phí.<br>- Chuẩn bị hình ảnh minh chứng, rà soát nội dung, liên kết và cấu trúc website Workshop.<br>- Tổng hợp thông tin tích hợp, giám sát và kiểm thử do các thành viên trong nhóm em cung cấp, ghi rõ những nội dung còn thiếu minh chứng. | 18/12/2026 | 18/12/2026 | [Workshop LostLink](../../5-workshop/), [Giám sát và kiểm thử](../../5-workshop/5.9-monitoring-and-testing/) |

### Phối hợp thực hiện dự án nhóm

* **Phần việc của em (Cloud & Infrastructure):** Rà soát cấu hình AWS, quyền truy cập và chi phí. Biên soạn hướng dẫn triển khai hạ tầng.
* **Phối hợp với nhóm:** Em đối chiếu các điểm kết nối với thành viên phụ trách Backend, AI và Frontend khi kiểm tra bản demo và tổng hợp tài liệu.

### Kết quả đạt được

* Em đã cập nhật thông tin hạ tầng trong sơ đồ kiến trúc và tổng hợp hướng dẫn cấu hình IAM, Cognito, Lambda và API Gateway.
* Em đã tổng hợp những ghi nhận của các thành viên để đối chiếu với tài liệu Workshop. Các chức năng còn thiếu minh chứng vẫn cần được kiểm thử và xác nhận.
