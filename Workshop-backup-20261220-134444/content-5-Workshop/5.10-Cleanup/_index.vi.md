---
title: "Dọn dẹp tài nguyên"
weight: 11
chapter: false
pre: "<b>5.10. </b>"
---

<!-- MEM 1 -->

Sau khi hoàn thành thực hành, dọn dẹp các tài nguyên thuộc LostLink nếu không còn cần thiết. Kiểm tra phụ thuộc, sao lưu và thống nhất với nhóm trước khi xóa.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đây là hướng dẫn cleanup, không phải tác vụ đã thực hiện. Chỉ xóa tài nguyên thuộc LostLink đã xác nhận, sau khi demo/báo cáo, backup và đồng ý của nhóm. Không xóa precheck-reports hay tài nguyên dùng chung.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Sao lưu dữ liệu và kết quả kiểm thử.
2. Xóa Amplify Application (nếu đã tạo và không còn sử dụng).
3. Vô hiệu hóa DynamoDB Streams Event Source Mapping (nếu đã tạo và không còn sử dụng).
4. Xóa HTTP API và WebSocket API của dự án (nếu đã tạo và không còn sử dụng).
5. Xóa các Lambda Functions (nếu đã tạo và không còn sử dụng).
6. Xóa Vector Indexes (nếu đã tạo và không còn sử dụng).
7. Xóa Vector Buckets (nếu đã tạo và không còn sử dụng).
8. Xóa DynamoDB Tables thuộc dự án đã xác nhận (nếu đã tạo và không còn sử dụng).
9. Xóa Objects và S3 Buckets thuộc dự án đã xác nhận (nếu đã tạo và không còn sử dụng).
10. Xóa Cognito Domain, App Client và User Pool (nếu đã tạo và không còn sử dụng).
11. Xóa CloudWatch Log Groups và Alarms liên quan (nếu đã tạo và không còn sử dụng).
12. Xóa IAM Roles và Policies của dự án không còn sử dụng (nếu đã tạo và không còn sử dụng).
13. Xóa IAM User Groups được tạo riêng cho Lab nếu không còn cần thiết (nếu đã tạo và không còn sử dụng).
14. Kiểm tra các tài nguyên còn tồn tại.
15. Kiểm tra chi phí sau khi dọn dẹp.

### Thông tin và ghi nhận từ quá trình triển khai

Chỉ dọn dẹp tài nguyên sau khi hoàn thành Lab, sao lưu dữ liệu và thu thập đủ ảnh minh chứng. Xác nhận tài nguyên thuộc LostLink; không xóa bảng có sẵn `precheck-reports` hoặc tài nguyên của nhóm khác.

### Kết quả cần kiểm tra

Ghi lại danh sách tài nguyên đã xóa, tài nguyên giữ lại và chi phí sau dọn dẹp. Các thao tác này là hướng dẫn kết thúc Lab, chưa phải kết quả cleanup của nhóm.
