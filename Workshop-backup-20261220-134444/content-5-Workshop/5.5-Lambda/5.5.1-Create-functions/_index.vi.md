---
title: "Tạo và cấu hình Lambda Functions"
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

<!-- MEM 2 -->

AWS Lambda xử lý các tác vụ nghiệp vụ và AI. Thực hiện một quy trình tạo chung cho từng Function và thay đổi cấu hình theo bảng thực tế.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Chỉ xác nhận tên lostlink-api và Role tương ứng. Cần xác minh danh sách Lambda còn lại, runtime, architecture, memory, timeout và Execution Role của từng Function từ MEM 2/MEM 3.
{{< /lostlink-warning >}}

### Thông số theo từng Lambda

| Lambda | Tên Function | IAM Execution Role |
| --- | --- | --- |
| Backend | `lostlink-api` | `lostlink-api-lambda-role` |
| Processing | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** |
| Search | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** |
| WebSocket | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** |

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Runtime, Architecture, Handler | **🟨 CẦN XÁC MINH** |
| Memory, Timeout | **🟨 CẦN XÁC MINH** |
| Source path, Handler, dependencies | **🟨 CẦN XÁC MINH** |
| Commit/tag hoặc deployment ZIP | **🟨 CẦN XÁC MINH** |
| Environment variable keys | **🟨 CẦN XÁC MINH** |
| Value / nguồn lấy giá trị | **🟨 CẦN XÁC MINH** — che secret |

Không tự đặt tên/runtime/timeout/memory cho các Lambda chưa được xác nhận.

### 1. Tạo Lambda Functions

1. Truy cập AWS Lambda.
2. Chọn Functions → Create function.
3. Chọn phương thức tạo Function.
4. Nhập Function name. **🟨 Cần đối chiếu thực tế.**
5. Lựa chọn Runtime. **🟨 Cần đối chiếu thực tế.**
6. Lựa chọn Architecture. **🟨 Cần đối chiếu thực tế.**
7. Gắn IAM Execution Role. **🟨 Cần đối chiếu thực tế.**
8. Tạo Function.
9. Cấu hình Memory và Timeout theo yêu cầu. **🟨 Cần đối chiếu thực tế.**

### 2. Cập nhật mã nguồn Lambda

Triển khai mã Backend và AI từ repository thực tế của nhóm. Đảm bảo Handler và Runtime phù hợp với code trước khi test.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Cần code/gói triển khai thật, handler, dependencies, cách đóng gói và phiên bản commit của từng Function. Không sinh code giả thay code của nhóm.
{{< /lostlink-warning >}}

1. Mở tab Code.
2. Chuẩn bị mã nguồn và dependencies. **🟨 Cần đối chiếu thực tế.**
3. Cập nhật mã nguồn hoặc Upload deployment package. **🟨 Cần đối chiếu thực tế.**
4. Cấu hình Handler. **🟨 Cần đối chiếu thực tế.**
5. Deploy mã nguồn. **🟨 Cần đối chiếu thực tế.**
6. Kiểm tra kết quả Deployment. **🟨 Cần đối chiếu thực tế.**

Không tự sinh mã Backend/AI thay cho code của nhóm. Cần bổ sung đường dẫn file Handler và phiên bản mã triển khai từ repository thực tế.

### 3. Cấu hình Environment Variables

Environment Variables giúp Lambda nhận thông tin kết nối với các tài nguyên mà không hard-code cấu hình trong code.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Chưa có danh sách Environment Variables chính xác của các Lambda. Lấy key từ source code, value từ tài nguyên AWS; ẩn secret/token/credential trong tài liệu.
{{< /lostlink-warning >}}

1. Chọn Configuration.
2. Chọn Environment variables.
3. Chọn Edit.
4. Thêm Key và Value theo mã nguồn. **🟨 Cần đối chiếu thực tế.**
5. Lưu cấu hình. **🟨 Cần đối chiếu thực tế.**
6. Kiểm tra Environment Variables. **🟨 Cần đối chiếu thực tế.**

Không tự đặt tên biến hoặc ghi secret/token vào ảnh minh chứng. Chưa có danh sách biến môi trường chính xác từ chat gốc.

Sau khi lưu cấu hình, [kiểm thử từng Lambda Function](../5.5.2-test-functions/).

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Create Lambda Function**

<!-- ![Create Lambda Function](/images/5-workshop/5.5.1/evidence-01.png) -->

> **Chèn hình: Lambda Functions đã tạo**

<!-- ![Lambda Functions đã tạo](/images/5-workshop/5.5.1/evidence-02.png) -->

> **Chèn hình: Tab Code và Handler**

<!-- ![Tab Code và Handler](/images/5-workshop/5.5.1/evidence-03.png) -->

> **Chèn hình: Environment variables đã che dữ liệu nhạy cảm**

<!-- ![Environment variables đã che dữ liệu nhạy cảm](/images/5-workshop/5.5.1/evidence-04.png) -->
