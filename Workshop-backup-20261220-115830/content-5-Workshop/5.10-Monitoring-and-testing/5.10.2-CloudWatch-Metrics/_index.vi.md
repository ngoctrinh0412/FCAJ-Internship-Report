---
title: "Kiểm tra CloudWatch Metrics"
weight: 2
chapter: false
pre: "<b>5.9.2. </b>"
---

<!-- MEM 1 -->

CloudWatch Metrics cung cấp các chỉ số theo dõi số lần gọi, lỗi và thời gian thực thi. Chọn khoảng thời gian tương ứng với lần test.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Metrics Lambda từng khả dụng; chưa có giá trị đo thực tế để ghi. Cần ảnh Invocations/Errors/Duration theo mốc kiểm thử; Alarm chưa xác nhận đã tạo.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập CloudWatch Metrics.
2. Lựa chọn Lambda Metrics.
3. Kiểm tra Invocations. **🟨 Cần đối chiếu thực tế.**
4. Kiểm tra Errors. **🟨 Cần đối chiếu thực tế.**
5. Kiểm tra Duration. **🟨 Cần đối chiếu thực tế.**
6. Kiểm tra các chỉ số liên quan. **🟨 Cần đối chiếu thực tế.**
7. Đánh giá hoạt động của các Lambda Functions dựa trên dữ liệu đo thực tế. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Lambda Metrics đã được ghi nhận khả dụng trước đây. Không tự điền số Invocation, Error, Duration hoặc tạo Alarm như đã hoàn thành khi chưa có minh chứng.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: CloudWatch Metrics**

<!-- ![CloudWatch Metrics](/images/5-workshop/5.9.2/evidence-01.png) -->
