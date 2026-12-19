---
title: "Tạo các DynamoDB Tables"
weight: 3
chapter: false
pre: "<b>5.3.3. </b>"
---

1. Mở **DynamoDB → Tables → Create table**.
2. Nhập tên bảng, Partition key và Sort key (nếu thiết kế yêu cầu).
3. Chọn cấu hình capacity và tạo bảng theo cấu hình Backend.
4. Nếu có Secondary Index, đối chiếu key và cấu hình với mã nguồn trước khi thêm Index.
5. Lặp lại một lần cho mỗi bảng trong danh sách tài nguyên thực tế.
6. Ghi lại Table ARN để cấp quyền.

| Cấu hình mỗi bảng | Nguồn đối chiếu |
| --- | --- |
| Table name, partition/sort key | DynamoDB Console và mã nguồn Backend |
| Indexes, capacity | DynamoDB Console |
| Streams | Mục 5.7.5 |

Chưa có tên bảng LostLink và schema đã xác nhận. Bảng `precheck-reports` đã có sẵn từ trước; không coi là bảng LostLink.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Danh sách DynamoDB Tables và Keys**

<!-- ![Danh sách DynamoDB Tables và Keys](/images/5-workshop/5.3.3/evidence-01.png) -->
