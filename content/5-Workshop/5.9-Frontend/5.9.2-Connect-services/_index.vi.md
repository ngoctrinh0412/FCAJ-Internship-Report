---
title: "Cấu hình kết nối Cognito và Backend"
weight: 2
chapter: false
pre: "<b>5.9.2. </b>"
---

1. Mở file cấu hình của Frontend và đối chiếu danh sách biến trong mã nguồn.
2. Sử dụng Region, User Pool ID, App Client ID, Cognito Domain từ mục 5.5.
3. Điền HTTP API endpoint từ mục 5.8.
4. Nếu mã nguồn tích hợp WebSocket, điền endpoint thực tế theo đúng cấu hình.
5. Kiểm tra chế độ DEMO/MOCK; chỉ chuyển sang Backend thật khi API hoạt động và xác thực đã hoàn thành.

Lịch sử trao đổi ghi nhận .env.example có `VITE_USE_MOCK=true`; cần kiểm tra lại file hiện tại. Không tự đặt tên biến cho endpoint và không đưa secret/token vào frontend.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Cấu hình kết nối Frontend đã che dữ liệu nhạy cảm**

<!-- ![Cấu hình kết nối Frontend đã che dữ liệu nhạy cảm](/images/5-workshop/5.9.2/evidence-01.png) -->
