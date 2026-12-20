---
title: "Dọn dẹp tài nguyên"
weight: 10
chapter: false
pre: "<b>5.10. </b>"
---

<!-- MEM 1 -->

Sau khi hoàn thành thực hành, dọn dẹp các tài nguyên thuộc LostLink nếu không còn cần thiết. Kiểm tra phụ thuộc, sao lưu và thống nhất với nhóm trước khi xóa.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đây là hướng dẫn cleanup, không phải tác vụ đã thực hiện. Chỉ xóa tài nguyên thuộc LostLink đã xác nhận, sau khi demo/báo cáo, backup và đồng ý của nhóm. Không xóa precheck-reports hay tài nguyên dùng chung.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Sao lưu dữ liệu, kết quả kiểm thử và ảnh minh chứng.
2. Xóa Amplify Application.
3. Vô hiệu hóa DynamoDB Streams Event Source Mapping.
4. Xóa HTTP API và WebSocket API của dự án.
5. Xóa các Lambda Functions.
6. Xóa Vector Indexes.
7. Xóa Vector Buckets.
8. Xóa DynamoDB Tables thuộc dự án đã xác nhận.
9. Xóa Objects và S3 Buckets thuộc dự án đã xác nhận.
10. Xóa Cognito Domain, App Client và User Pool.
11. Xóa CloudWatch Log Groups và Alarms liên quan.
12. Xóa IAM Roles và Policies của dự án không còn sử dụng.
13. Xóa IAM User Groups được tạo riêng cho Lab nếu không còn cần thiết.
14. Kiểm tra các tài nguyên còn tồn tại.
15. Kiểm tra chi phí sau khi dọn dẹp.

### Kết quả cần kiểm tra

Ghi lại danh sách tài nguyên đã xóa, tài nguyên giữ lại và chi phí sau dọn dẹp. Các thao tác này là hướng dẫn kết thúc Lab, chưa phải kết quả cleanup của nhóm.
