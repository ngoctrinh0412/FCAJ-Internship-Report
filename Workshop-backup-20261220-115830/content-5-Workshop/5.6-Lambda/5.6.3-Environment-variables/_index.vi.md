---
title: "Cấu hình Environment Variables"
weight: 3
chapter: false
pre: "<b>5.5.3. </b>"
---

<!-- MEM 2 -->

Environment Variables giúp Lambda nhận thông tin kết nối với các tài nguyên mà không hard-code cấu hình trong code.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Chưa có danh sách Environment Variables chính xác của các Lambda. Lấy key từ source code, value từ tài nguyên AWS; ẩn secret/token/credential trong tài liệu.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Lambda Function.
2. Chọn Configuration.
3. Chọn Environment variables.
4. Chọn Edit.
5. Thêm Key và Value theo mã nguồn. **🟨 Cần đối chiếu thực tế.**
6. Lưu cấu hình. **🟨 Cần đối chiếu thực tế.**
7. Kiểm tra Environment Variables. **🟨 Cần đối chiếu thực tế.**
8. Lặp lại đối với các Lambda Functions. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Không tự đặt tên biến hoặc ghi secret/token vào ảnh minh chứng. Chưa có danh sách biến môi trường chính xác từ chat gốc.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Function name | **🟨 CẦN XÁC MINH** |
| Environment variable keys | **🟨 CẦN XÁC MINH** |
| Value / nguồn lấy giá trị | **🟨 CẦN XÁC MINH** — che secret |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Environment variables đã che dữ liệu nhạy cảm**

<!-- ![Environment variables đã che dữ liệu nhạy cảm](/images/5-workshop/5.5.3/evidence-01.png) -->
