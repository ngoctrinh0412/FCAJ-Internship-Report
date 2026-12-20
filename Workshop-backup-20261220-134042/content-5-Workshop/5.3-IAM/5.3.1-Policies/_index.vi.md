---
title: "Tạo IAM Policies"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

<!-- MEM 1 -->

IAM Policy xác định những hành động và tài nguyên được phép truy cập. Dùng ARN từ các tài nguyên đã tạo, tránh cấp quyền ngoài phạm vi nhiệm vụ.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Thiếu nội dung JSON Policy thật, Action, Resource ARN và tên Policy được tạo. Tên lostlink-api-access-policy trong bản trước chỉ là đề xuất. Không đưa secret, ARN giả hoặc quyền rộng không cần thiết vào bài.
{{< /lostlink-warning >}}

### Các bước thực hiện

1. Truy cập IAM → Policies.
2. Chọn Create policy.
3. Chọn JSON Policy Editor.
4. Nhập nội dung JSON Policy. **🟨 Cần đối chiếu thực tế.**
5. Kiểm tra Actions và Resource ARN. **🟨 Cần đối chiếu thực tế.**
6. Nhập Policy name và Description. **🟨 Cần đối chiếu thực tế.**
7. Tạo Policy. **🟨 Cần đối chiếu thực tế.**
8. Lặp lại đối với các Policies còn lại. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Bản trước có tên đề xuất `lostlink-api-access-policy` và JSON chứa các placeholder ACCOUNT_ID, TABLE_NAME, BUCKET_NAME. Không chép JSON đó vào tài khoản khi chưa thay các giá trị và kiểm tra quyền. Danh sách Policy thực tế cần lấy từ IAM Console.

### Bảng cấu hình thực tế cần đối chiếu

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Policy name | **🟨 CẦN XÁC MINH** |
| JSON Policy — Actions, Resource ARN | **🟨 CẦN XÁC MINH** |
| Role được gắn | **🟨 CẦN XÁC MINH** |

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: IAM Policy JSON và danh sách Policies**

<!-- ![IAM Policy JSON và danh sách Policies](/images/5-workshop/5.3.1/evidence-01.png) -->
