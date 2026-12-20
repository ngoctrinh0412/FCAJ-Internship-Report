---
title: "Tạo IAM Execution Roles"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

<!-- MEM 1 -->

Lambda đảm nhận Execution Role để truy cập S3, DynamoDB, Bedrock và ghi log theo quyền đã cấp; không lưu AWS credential trực tiếp vào code.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Role lostlink-api-lambda-role đã được ghi nhận. Cần xác minh danh sách Policy đã gắn, trust policy và tên các Role Processing/Search/WebSocket. Hai tên role AI trong bản cũ chỉ là đề xuất.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập IAM → Roles.
2. Chọn Create role.
3. Chọn Trusted entity type là AWS service.
4. Chọn Use case là Lambda.
5. Gắn Permissions Policies. **🟨 Cần đối chiếu thực tế.**
6. Nhập Role name. **🟨 Cần đối chiếu thực tế.**
7. Tạo Role.
8. Kiểm tra Trust relationships. **🟨 Cần đối chiếu thực tế.**
9. Kiểm tra Permissions Policies. **🟨 Cần đối chiếu thực tế.**
10. Lặp lại đối với các Execution Roles còn lại. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Policy `AWSLambdaBasicExecutionRole` được nêu trong bản hướng dẫn trước để ghi log; cần đối chiếu policy thực sự được gắn.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| API Lambda Role | `lostlink-api-lambda-role` (đã ghi nhận) |
| Policies / Trust relationships | **🟨 CẦN XÁC MINH** |
| Role Processing, Search, WebSocket | **🟨 CẦN XÁC MINH** |

**Minh chứng LostLink** — Trusted entity Lambda, API Lambda Execution Role và Permissions.
