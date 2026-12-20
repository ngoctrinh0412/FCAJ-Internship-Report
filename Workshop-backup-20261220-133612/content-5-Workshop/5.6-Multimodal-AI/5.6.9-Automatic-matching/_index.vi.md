---
title: "Xây dựng Automatic Matching"
weight: 9
chapter: false
pre: "<b>5.6.9. </b>"
---

<!-- MEM 3 -->

Automatic Matching đối chiếu báo cáo mới với nhóm đối diện LOST/FOUND, áp dụng điều kiện lọc và xếp hạng; luồng thông báo được kích hoạt khi đáp ứng quy tắc phù hợp.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Chưa xác nhận ngưỡng similarity, công thức/trọng số ranking, filter vị trí/thời gian, bảng lưu match, điều kiện LOST↔FOUND, Lambda gửi thông báo và kết quả kiểm thử hai chiều.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Tiếp nhận báo cáo LOST hoặc FOUND mới.
2. Kiểm tra trạng thái xử lý AI.
3. Tìm kiếm các báo cáo thuộc loại đối diện.
4. Tính toán mức độ tương đồng.
5. Lọc kết quả theo điều kiện đối sánh.
6. Xếp hạng kết quả theo vị trí, thời gian và ngữ cảnh.
7. Lưu kết quả Matching.
8. Kích hoạt luồng thông báo khi có kết quả phù hợp.
9. Kiểm thử đối sánh LOST → FOUND.
10. Kiểm thử đối sánh FOUND → LOST.

### Thông tin và ghi nhận từ quá trình triển khai

Các điều kiện lọc, trọng số, ngưỡng similarity, công thức ranking và trạng thái lưu trữ chưa được xác minh; không ghi thông số tự đặt.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Similarity threshold | **🟨 CẦN XÁC MINH** |
| Filter / ranking / context weights | **🟨 CẦN XÁC MINH** |
| Lưu kết quả đối sánh | **🟨 CẦN XÁC MINH** |
| Cơ chế gửi thông báo / loại API | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Kết quả Automatic Matching**

<!-- ![Kết quả Automatic Matching](/images/5-workshop/5.6.9/evidence-01.png) -->

> **Chèn hình: Thông báo đối sánh nếu đã tích hợp**

<!-- ![Thông báo đối sánh nếu đã tích hợp](/images/5-workshop/5.6.9/evidence-02.png) -->
