---
title: "Tạo App Client"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

<!-- MEM 1 -->

App Client liên kết Frontend với User Pool. Cấu hình client phải tương thích với mã xác thực phía trình duyệt.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đã ghi nhận App Client ID 3k3bvablebclrr59ht207qe8kq. Chưa có tên Client, loại ứng dụng, auth flows, OAuth scopes và cấu hình token thực tế. Không để client secret trong Frontend.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập User Pool đã tạo.
2. Mở App clients.
3. Tạo App Client. **🟨 Cần đối chiếu thực tế.**
4. Cấu hình loại ứng dụng và Authentication flows. **🟨 Cần đối chiếu thực tế.**
5. Kiểm tra cấu hình Client. **🟨 Cần đối chiếu thực tế.**
6. Lưu App Client ID.

### Thông tin và ghi nhận từ quá trình triển khai

App Client ID từng ghi nhận: `3k3bvablebclrr59ht207qe8kq`. Dùng ID thật của môi trường thực hành. Cấu hình OAuth chưa được truy xuất đầy đủ.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| App Client ID (lịch sử) | `3k3bvablebclrr59ht207qe8kq` |
| Client name, app type | **🟨 CẦN XÁC MINH** |
| Authentication flows, OAuth scopes | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Cognito App Client**

<!-- ![Cognito App Client](/images/5-workshop/5.4.2/evidence-01.png) -->
