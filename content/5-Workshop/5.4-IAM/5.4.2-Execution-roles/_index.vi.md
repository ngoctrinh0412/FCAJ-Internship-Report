---
title: "Tạo IAM Execution Roles"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

1. Mở **IAM → Roles → Create role**.
2. Chọn Trusted entity type **AWS service**, Use case **Lambda**.
3. Chọn quyền ghi log và các Policy đã chuẩn bị ở mục 5.4.1 theo từng Function.
4. Đặt tên Role rồi tạo.
5. Kiểm tra **Trust relationships** và **Permissions**.
6. Lặp lại quy trình với Role khác nếu thực tế có sử dụng.

| Role name | Chức năng | Ghi nhận |
| --- | --- | --- |
| lostlink-api-lambda-role | API Lambda | Đã tạo |
| lostlink-processing-lambda-role | Processing Lambda | Đề xuất trước đây |
| lostlink-search-lambda-role | Search Lambda | Đề xuất trước đây |

Policy `AWSLambdaBasicExecutionRole` được nêu trong bản hướng dẫn trước để ghi log; cần đối chiếu policy thực sự được gắn.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Trusted entity Lambda**

<!-- ![Trusted entity Lambda](/images/5-workshop/5.4.2/evidence-01.png) -->

> **Chèn hình: API Lambda Execution Role và Permissions**

<!-- ![API Lambda Execution Role và Permissions](/images/5-workshop/5.4.2/evidence-02.png) -->
