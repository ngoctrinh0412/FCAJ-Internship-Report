---
title: "Kiểm thử bảo mật S3 Bucket"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

1. Mở Bucket vừa tạo và chọn **Upload**.
2. Tải lên một đối tượng kiểm thử.
3. Mở đối tượng và sao chép Object URL.
4. Truy cập Object URL bằng trình duyệt không có quyền.
5. Kiểm tra phản hồi và chụp minh chứng.
6. Sau khi gắn IAM Execution Role ở mục 5.4 và Lambda ở mục 5.6, kiểm thử truy cập S3 bằng Lambda có quyền.

**Kết quả lịch sử:** truy cập công khai bị từ chối với `AccessDenied`; Lambda đã được kiểm tra truy cập qua IAM Execution Role. Không tắt Block Public Access để khắc phục lỗi truy cập công khai.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Đối tượng S3 đã upload**

<!-- ![Đối tượng S3 đã upload](/images/5-workshop/5.3.2/evidence-01.png) -->

> **Chèn hình: AccessDenied khi truy cập công khai**

<!-- ![AccessDenied khi truy cập công khai](/images/5-workshop/5.3.2/evidence-02.png) -->
