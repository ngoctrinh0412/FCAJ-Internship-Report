---
title: "Cấu hình CORS"
weight: 5
chapter: false
pre: "<b>5.7.5. </b>"
---

<!-- MEM 1 -->

CORS cho phép trình duyệt gọi HTTP API từ origin của giao diện. Đây không phải cơ chế xác thực, vì vậy cần duy trì JWT cho các Route cần bảo vệ.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Thiếu Allow origins, methods, headers, credentials và kết quả preflight/browser thực tế. Hosting URL cũ không đồng nghĩa CORS đã được cấu hình.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập HTTP API.
2. Chọn CORS.
3. Cấu hình Allow origins. **🟨 Cần đối chiếu thực tế.**
4. Cấu hình Allow methods. **🟨 Cần đối chiếu thực tế.**
5. Cấu hình Allow headers. **🟨 Cần đối chiếu thực tế.**
6. Kiểm tra cấu hình liên quan. **🟨 Cần đối chiếu thực tế.**
7. Lưu cấu hình. **🟨 Cần đối chiếu thực tế.**
8. Cập nhật Origin sau khi triển khai Amplify. **🟨 Cần đối chiếu thực tế.**
9. Kiểm thử kết nối từ Frontend. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Địa chỉ Hosting từng ghi nhận là https://lostlink-frontend.amplify.app/ ; cấu hình Allow origins/methods/headers thực tế chưa được xác nhận. CORS không thay thế xác thực API.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Allow origins, methods, headers | **🟨 CẦN XÁC MINH** |
| Allow credentials / Max age (nếu dùng) | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: CORS configuration**

<!-- ![CORS configuration](/images/5-workshop/5.7.5/evidence-01.png) -->
