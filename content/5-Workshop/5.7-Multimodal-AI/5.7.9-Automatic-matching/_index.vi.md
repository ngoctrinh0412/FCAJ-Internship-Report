---
title: "Xây dựng Automatic Matching"
weight: 9
chapter: false
pre: "<b>5.7.9. </b>"
---

1. Đối chiếu mã nhận báo cáo LOST hoặc FOUND mới.
2. Kiểm tra truy vấn nhóm báo cáo đối diện (LOST ↔ FOUND).
3. Đối chiếu điều kiện lọc, điểm tương đồng, xếp hạng theo vị trí, thời gian và ngữ cảnh với mã thực tế.
4. Kiểm thử hai chiều bằng cặp báo cáo Ground Truth.
5. Kiểm tra kết quả lưu/hiển thị và luồng thông báo dự kiến với WebSocket ở mục 5.8.
6. Ghi nhận kết quả và tình huống không tìm thấy cặp phù hợp.

Các điều kiện lọc, trọng số, ngưỡng similarity, công thức ranking và trạng thái lưu trữ chưa được xác minh; không ghi thông số tự đặt.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Kết quả Automatic Matching**

<!-- ![Kết quả Automatic Matching](/images/5-workshop/5.7.9/evidence-01.png) -->

> **Chèn hình: Thông báo đối sánh nếu đã tích hợp**

<!-- ![Thông báo đối sánh nếu đã tích hợp](/images/5-workshop/5.7.9/evidence-02.png) -->
