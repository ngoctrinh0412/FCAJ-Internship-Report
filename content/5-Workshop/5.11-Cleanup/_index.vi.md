---
title: "Dọn dẹp tài nguyên"
weight: 11
chapter: false
pre: "<b>5.11. </b>"
---

Chỉ dọn dẹp tài nguyên sau khi hoàn thành Lab, sao lưu dữ liệu và thu thập đủ ảnh minh chứng. Xác nhận tài nguyên thuộc LostLink; không xóa bảng có sẵn `precheck-reports` hoặc tài nguyên của nhóm khác.

1. Dừng sử dụng website và xóa Amplify Application nếu không còn cần thiết.
2. Vô hiệu hóa DynamoDB Streams Event Source Mapping và các Trigger Lambda trước khi xóa Function.
3. Xóa HTTP API và WebSocket API (nếu đã tạo).
4. Xóa các Lambda Functions của dự án.
5. Xóa Vector Index/Vector Bucket nếu thực tế sử dụng và đã lưu lại kết quả.
6. Xóa DynamoDB Tables và dữ liệu S3 của dự án; kiểm tra phiên bản đối tượng nếu có trước khi xóa Bucket.
7. Xóa Cognito Domain, App Client và User Pool khi không còn người dùng phụ thuộc.
8. Xóa CloudWatch Log Groups/Alarms, IAM Policies và Roles/Groups không còn sử dụng.
9. Kiểm tra AWS Billing, Budgets và tài nguyên còn tồn tại.

### Kết quả cần kiểm tra

Ghi lại danh sách tài nguyên đã xóa, tài nguyên giữ lại và chi phí sau dọn dẹp. Các thao tác này là hướng dẫn kết thúc Lab, chưa phải kết quả cleanup của nhóm.
