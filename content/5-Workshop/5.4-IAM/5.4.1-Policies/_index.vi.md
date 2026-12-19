---
title: "Tạo IAM Policies"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

1. Mở **IAM → Policies → Create policy**.
2. Chọn JSON editor.
3. Dùng nội dung Policy đã đối chiếu với mã nguồn và ARN S3/DynamoDB/Bedrock thực tế.
4. Kiểm tra Action và Resource theo nguyên tắc Least Privilege; không dùng ARN minh họa như tài nguyên thật.
5. Nhập tên Policy, review và tạo.
6. Lặp lại cho từng Policy của API, Processing và Search nếu đã được thiết kế.

Bản trước có tên đề xuất `lostlink-api-access-policy` và JSON chứa các placeholder ACCOUNT_ID, TABLE_NAME, BUCKET_NAME. Không chép JSON đó vào tài khoản khi chưa thay các giá trị và kiểm tra quyền. Danh sách Policy thực tế cần lấy từ IAM Console.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: IAM Policy JSON và danh sách Policies**

<!-- ![IAM Policy JSON và danh sách Policies](/images/5-workshop/5.4.1/evidence-01.png) -->
