---
title: "Kiểm thử bảo mật S3 Bucket"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

<!-- MEM 1 -->

Kiểm thử hai trường hợp: truy cập công khai và truy cập có quyền từ Lambda. Kết quả mong đợi là đối tượng riêng tư không truy cập được công khai.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đã có bằng chứng AccessDenied và Lambda truy cập S3 qua Role trong thử nghiệm trước. Cần bổ sung ảnh thật, tên đối tượng thử nghiệm và lần kiểm tra mới nếu triển khai lại.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập S3 Bucket vừa tạo.
2. Tải lên hình ảnh kiểm thử. **🟨 Cần đối chiếu thực tế.**
3. Kiểm tra thông tin Object.
4. Sao chép Object URL.
5. Truy cập Object URL bằng trình duyệt không có quyền truy cập.
6. Kiểm tra phản hồi `AccessDenied`.
7. Sau khi tạo Lambda ở mục 5.5, kiểm thử truy cập S3 thông qua IAM Execution Role. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

**Kết quả lịch sử:** truy cập công khai bị từ chối với `AccessDenied`; Lambda đã được kiểm tra truy cập qua IAM Execution Role. Không tắt Block Public Access để khắc phục lỗi truy cập công khai.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Đối tượng S3 đã upload**

<!-- ![Đối tượng S3 đã upload](/images/5-workshop/5.2.2/evidence-01.png) -->

> **Chèn hình: AccessDenied khi truy cập công khai**

<!-- ![AccessDenied khi truy cập công khai](/images/5-workshop/5.2.2/evidence-02.png) -->
