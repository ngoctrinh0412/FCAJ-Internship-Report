---
title: "Kiểm tra CloudWatch Logs"
weight: 1
chapter: false
pre: "<b>5.9.1. </b>"
---

<!-- MEM 1 -->

CloudWatch Logs ghi nhận nhật ký giúp theo dõi hoạt động Lambda và tìm nguyên nhân khi có lỗi.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đã có log thực thi lostlink-api. Cần tên đầy đủ Log Group/Stream, timestamp, nội dung log thật và kết quả log của các Lambda khác, tránh lộ token.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Amazon CloudWatch.
2. Chọn Logs → Log groups.
3. Lựa chọn Log Group của Lambda. **🟨 Cần đối chiếu thực tế.**
4. Truy cập Log Stream. **🟨 Cần đối chiếu thực tế.**
5. Kiểm tra nhật ký thực thi. **🟨 Cần đối chiếu thực tế.**
6. Kiểm tra thông báo lỗi. **🟨 Cần đối chiếu thực tế.**
7. Lặp lại đối với các Lambda Functions. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Lambda lostlink-api từng có Execution Logs. Tên nhóm log chính xác và log của các Function còn lại cần lấy từ Console. Không chèn JSON log minh họa như kết quả thực tế.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: CloudWatch Log Groups**

<!-- ![CloudWatch Log Groups](/images/5-workshop/5.9.1/evidence-01.png) -->

> **Chèn hình: Lambda Execution Logs**

<!-- ![Lambda Execution Logs](/images/5-workshop/5.9.1/evidence-02.png) -->
