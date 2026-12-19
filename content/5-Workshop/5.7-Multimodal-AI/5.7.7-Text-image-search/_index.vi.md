---
title: "Xây dựng Text-to-Image Search"
weight: 7
chapter: false
pre: "<b>5.7.7. </b>"
---

1. Chuẩn bị truy vấn văn bản và ảnh Ground Truth từ dữ liệu của nhóm.
2. Xác nhận Search Lambda tạo biểu diễn truy vấn tương thích với vector đã lập chỉ mục.
3. Gọi luồng tìm kiếm qua API thật hoặc Test Event theo Handler.
4. Kiểm tra các kết quả, điểm tương đồng và điều kiện lọc.
5. Ghi nhận vị trí đồ vật đúng trong danh sách kết quả.

Chưa có API path, dữ liệu thử nghiệm, Top-K, threshold hoặc kết quả thực tế.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Text-to-Image search kết quả thật**

<!-- ![Text-to-Image search kết quả thật](/images/5-workshop/5.7.7/evidence-01.png) -->
