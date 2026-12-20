---
title: "Lựa chọn AWS Region"
weight: 1
chapter: false
pre: "<b>5.2.1. </b>"
---
Trước khi bắt đầu triển khai, lựa chọn AWS Region phù hợp để đảm bảo tính nhất quán của tài nguyên và thuận tiện trong quá trình quản lý.

Hệ thống LostLink sử dụng hai Region:

- **Asia Pacific (Sydney) – `ap-southeast-2`:** Triển khai các tài nguyên chính của hệ thống, bao gồm Amazon S3, Amazon DynamoDB, AWS Lambda, Amazon Cognito, Amazon API Gateway, Amazon S3 Vectors, AWS Amplify và Amazon CloudWatch.
- **US East (N. Virginia) – `us-east-1`:** Endpoint Amazon Bedrock phục vụ phân tích hình ảnh và tạo vector embedding bằng Nova Lite và Nova Multimodal Embeddings.

AWS IAM hoạt động ở phạm vi toàn cục (Global), trong khi AWS Budgets quản lý ngân sách ở cấp tài khoản (Account-level).

### Các bước thực hiện

1. Đăng nhập AWS Management Console.
2. Mở danh sách Region.
3. Chọn Asia Pacific (Sydney).
4. Xác nhận Region `ap-southeast-2`.

### Cấu hình triển khai

| Thuộc tính | Giá trị |
| --- | --- |
| Region | Asia Pacific (Sydney) |
| Region code | `ap-southeast-2` |

![Lựa chọn AWS Region Sydney](/images/5-workshop/5.2.1/evidence-01.png)
