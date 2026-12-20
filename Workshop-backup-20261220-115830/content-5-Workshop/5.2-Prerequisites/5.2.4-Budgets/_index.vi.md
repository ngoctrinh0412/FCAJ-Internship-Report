---
title: "Kiểm tra chi phí và thiết lập AWS Budgets"
weight: 4
chapter: false
pre: "<b>5.2.4. </b>"
---

<!-- MEM 1 -->

AWS Budgets giúp theo dõi mức chi phí so với ngân sách và gửi cảnh báo. Thiết lập ngân sách trước khi chạy các tác vụ có thể phát sinh chi phí.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Cần xác nhận AWS Budget đã tạo chưa, tên, chu kỳ, số tiền, ngưỡng và người nhận. Mức 10 USD và các ngưỡng trong bản nháp cũ chỉ là đề xuất; 196,83 USD là Credits từng ghi nhận, không phải số dư hiện tại.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập Billing and Cost Management.
2. Kiểm tra AWS Credits và chi phí sử dụng. **🟨 Cần đối chiếu thực tế.**
3. Truy cập AWS Budgets.
4. Chọn Create budget. **🟨 Cần đối chiếu thực tế.**
5. Cấu hình Budget name, Period và Budgeted amount. **🟨 Cần đối chiếu thực tế.**
6. Thiết lập ngưỡng cảnh báo. **🟨 Cần đối chiếu thực tế.**
7. Cấu hình người nhận thông báo. **🟨 Cần đối chiếu thực tế.**
8. Kiểm tra và tạo Budget. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Bản Workshop trước có đề xuất monthly budget 10 USD, cảnh báo Actual 50%, 80%, 100% và Forecasted 100%. Đây là **cấu hình đề xuất**, không phải ngân sách đã tạo. Credits từng ghi nhận 196,83 USD; kiểm tra lại giá trị hiện hành. AWS Budgets chưa được xác nhận đã hoàn thành.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Budget name, period, amount | **🟨 CẦN XÁC MINH** |
| Alert thresholds, recipient | **🟨 CẦN XÁC MINH** |
| Credits lịch sử | 196,83 USD (không phải hiện tại) |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Billing và Credits**

<!-- ![Billing và Credits](/images/5-workshop/5.2.4/evidence-01.png) -->

> **Chèn hình: Cấu hình AWS Budgets**

<!-- ![Cấu hình AWS Budgets](/images/5-workshop/5.2.4/evidence-02.png) -->
