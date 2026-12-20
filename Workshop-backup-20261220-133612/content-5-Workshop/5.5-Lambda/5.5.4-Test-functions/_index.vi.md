---
title: "Kiểm thử Lambda Functions"
weight: 4
chapter: false
pre: "<b>5.5.4. </b>"
---

<!-- MEM 2 -->

Kiểm thử từng Lambda độc lập trước khi gắn Trigger hoặc API. Kiểm tra cả kết quả trả về và tác động lên dữ liệu.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** lostlink-api đã từng chạy Test Event và có log. Cần JSON Event thực, kết quả response/log, dữ liệu sau test và các Test Event của Processing/Search/WebSocket nếu đã tạo.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Lambda Function.
2. Chọn Test.
3. Tạo Test Event. **🟨 Cần đối chiếu thực tế.**
4. Nhập JSON Event tương ứng. **🟨 Cần đối chiếu thực tế.**
5. Thực hiện Test.
6. Kiểm tra Execution result.
7. Kiểm tra Execution Logs.
8. Kiểm tra dữ liệu được đọc hoặc ghi. **🟨 Cần đối chiếu thực tế.**
9. Lặp lại đối với các Lambda Functions. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Kết quả lịch sử: `lostlink-api` đã chạy Test Event, có Execution Logs và truy cập S3 thông qua IAM Execution Role. Chưa có nội dung JSON Event, mã trạng thái và kết quả cho các Function khác.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Function đã test | `lostlink-api` |
| Test Event JSON / Output | **🟨 CẦN XÁC MINH** |
| Test AI và WebSocket | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Lambda Test Event**

<!-- ![Lambda Test Event](/images/5-workshop/5.5.4/evidence-01.png) -->

> **Chèn hình: Execution result và Logs**

<!-- ![Execution result và Logs](/images/5-workshop/5.5.4/evidence-02.png) -->
