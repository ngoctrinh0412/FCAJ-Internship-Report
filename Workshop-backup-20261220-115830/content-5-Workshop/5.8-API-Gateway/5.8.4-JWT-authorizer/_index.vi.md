---
title: "Cấu hình JWT Authorizer"
weight: 4
chapter: false
pre: "<b>5.7.4. </b>"
---

<!-- MEM 1 -->

JWT Authorizer của HTTP API kiểm tra token từ Cognito trước khi chuyển yêu cầu đến Lambda đối với Route cần bảo vệ.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** JWT Authorizer chưa được xác nhận gắn đầy đủ. Cần tên, Identity source, Issuer URL, Audience, danh sách route cần bảo vệ và kết quả có/không token; không chèn token thật.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập HTTP API.
2. Chọn Authorization.
3. Chọn Create authorizer. **🟨 Cần đối chiếu thực tế.**
4. Lựa chọn JWT Authorizer. **🟨 Cần đối chiếu thực tế.**
5. Nhập Authorizer name. **🟨 Cần đối chiếu thực tế.**
6. Cấu hình Identity source. **🟨 Cần đối chiếu thực tế.**
7. Cấu hình Issuer URL từ Cognito. **🟨 Cần đối chiếu thực tế.**
8. Cấu hình Audience từ App Client. **🟨 Cần đối chiếu thực tế.**
9. Tạo Authorizer. **🟨 Cần đối chiếu thực tế.**
10. Gắn Authorizer vào các HTTP Routes cần bảo vệ. **🟨 Cần đối chiếu thực tế.**
11. Kiểm thử API có Token hợp lệ. **🟨 Cần đối chiếu thực tế.**
12. Kiểm thử API không có Token. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Bản hướng dẫn trước nêu Identity source `$request.header.Authorization` và Audience là App Client ID như cấu hình dự kiến. Issuer, tên Authorizer, Route được gắn và kết quả kiểm thử thực tế cần đối chiếu. Không chép token vào Workshop.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Authorizer name | **🟨 CẦN XÁC MINH** |
| Identity source / Issuer URL | **🟨 CẦN XÁC MINH** |
| Audience / Protected routes | **🟨 CẦN XÁC MINH** |
| Test có / không token | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: JWT Authorizer**

<!-- ![JWT Authorizer](/images/5-workshop/5.7.4/evidence-01.png) -->

> **Chèn hình: Authorization trên HTTP Routes**

<!-- ![Authorization trên HTTP Routes](/images/5-workshop/5.7.4/evidence-02.png) -->
