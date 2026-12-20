---
title: "Cấu hình Callback URL và Logout URL"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

<!-- MEM 1 -->

Callback URL và Logout URL quy định địa chỉ chuyển hướng sau tùy chọn đăng nhập/đăng xuất. Cần quay lại bước này sau khi có Hosting URL thật.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Chưa xác nhận callback URL, sign-out URL, OAuth flows/scopes và kết quả đăng nhập/đăng xuất. Hosting URL đã từng ghi nhận không mặc định là callback URL; đối chiếu route React.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Cognito App Client.
2. Mở cấu hình Managed login.
3. Cấu hình Allowed callback URLs. **🟨 Cần đối chiếu thực tế.**
4. Cấu hình Allowed sign-out URLs. **🟨 Cần đối chiếu thực tế.**
5. Kiểm tra OAuth flows và Scopes theo mã nguồn thực tế. **🟨 Cần đối chiếu thực tế.**
6. Lưu cấu hình. **🟨 Cần đối chiếu thực tế.**
7. Sau khi triển khai Amplify, cập nhật lại URL chính xác. **🟨 Cần đối chiếu thực tế.**
8. Kiểm thử đăng nhập và đăng xuất. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

URL Hosting đã từng ghi nhận: https://lostlink-frontend.amplify.app/ . Đây là địa chỉ website, không mặc định là callback path. Cấu hình callback/logout đầy đủ chưa được xác nhận.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Hosting URL từng ghi nhận | https://lostlink-frontend.amplify.app/ |
| Allowed callback URLs | **🟨 CẦN XÁC MINH** |
| Allowed sign-out URLs | **🟨 CẦN XÁC MINH** |
| OAuth flows, Scopes | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Allowed callback URLs và sign-out URLs**

<!-- ![Allowed callback URLs và sign-out URLs](/images/5-workshop/5.4.4/evidence-01.png) -->
