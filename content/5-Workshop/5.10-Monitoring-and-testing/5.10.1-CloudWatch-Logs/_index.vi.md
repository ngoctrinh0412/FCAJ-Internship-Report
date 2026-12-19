---
title: "Kiểm tra CloudWatch Logs"
weight: 1
chapter: false
pre: "<b>5.10.1. </b>"
---

1. Mở Amazon CloudWatch tại Sydney → Logs → Log groups.
2. Tìm Log Group ứng với Lambda đã test.
3. Mở Log stream gần nhất, xem log thực thi và lỗi.
4. Nếu không có log, kiểm tra Function đã chạy và IAM Role có quyền ghi log.
5. Lặp lại với API, Processing, Search và WebSocket Function nếu đã tạo.

Lambda lostlink-api từng có Execution Logs. Tên nhóm log chính xác và log của các Function còn lại cần lấy từ Console. Không chèn JSON log minh họa như kết quả thực tế.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: CloudWatch Log Groups**

<!-- ![CloudWatch Log Groups](/images/5-workshop/5.10.1/evidence-01.png) -->

> **Chèn hình: Lambda Execution Logs**

<!-- ![Lambda Execution Logs](/images/5-workshop/5.10.1/evidence-02.png) -->
