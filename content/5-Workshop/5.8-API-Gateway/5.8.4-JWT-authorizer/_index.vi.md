---
title: "Cấu hình JWT Authorizer"
weight: 4
chapter: false
pre: "<b>5.8.4. </b>"
---

1. Mở HTTP API → Authorization.
2. Tạo Authorizer loại JWT.
3. Cấu hình Identity source, Issuer và Audience dựa trên User Pool/App Client thật ở mục 5.5.
4. Kiểm tra và lưu Authorizer.
5. Gắn Authorizer vào từng HTTP Route cần bảo vệ.
6. Kiểm thử yêu cầu có token hợp lệ và không có token; kiểm tra phản hồi và Logs.

Bản hướng dẫn trước nêu Identity source `$request.header.Authorization` và Audience là App Client ID như cấu hình dự kiến. Issuer, tên Authorizer, Route được gắn và kết quả kiểm thử thực tế cần đối chiếu. Không chép token vào Workshop.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: JWT Authorizer**

<!-- ![JWT Authorizer](/images/5-workshop/5.8.4/evidence-01.png) -->

> **Chèn hình: Authorization trên HTTP Routes**

<!-- ![Authorization trên HTTP Routes](/images/5-workshop/5.8.4/evidence-02.png) -->
