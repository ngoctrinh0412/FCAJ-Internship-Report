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

Đối chiếu OAuth flows và scopes với mã nguồn. Xác định đường dẫn chuyển hướng trong ứng dụng. Nếu chưa có Hosting URL, chờ đến [bước triển khai Amplify](../../5.8-frontend/5.8.4-amplify/#hosting) để hoàn tất các bước sau.

1. Cấu hình Allowed callback URLs. **🟨 Cần đối chiếu thực tế.**
2. Cấu hình Allowed sign-out URLs. **🟨 Cần đối chiếu thực tế.**
3. Lưu cấu hình. **🟨 Cần đối chiếu thực tế.**

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Hosting URL từng ghi nhận | https://lostlink-frontend.amplify.app/ |
| Allowed callback URLs | **🟨 CẦN XÁC MINH** |
| Allowed sign-out URLs | **🟨 CẦN XÁC MINH** |
| OAuth flows, Scopes | **🟨 CẦN XÁC MINH** |

**Minh chứng LostLink** — Allowed callback URLs và sign-out URLs.
