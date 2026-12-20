---
title: "Build mã nguồn Frontend"
weight: 3
chapter: false
pre: "<b>5.8.3. </b>"
---

<!-- MEM 4 -->

Build ứng dụng để sinh các tệp tĩnh có thể triển khai trên Hosting. Dùng đúng cấu hình môi trường cho môi trường triển khai thật.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 4:** Lệnh npm run build và thư mục dist/ đã được ghi nhận. Cần xác nhận dependencies, Node version, commit, env, log build và gói ZIP thật của revision hiện tại.
{{< /lostlink-warning >}}

Trước mỗi lần build, đối chiếu cấu hình Cognito, endpoint của từng API và chế độ mock với [mục 5.8.2](../5.8.2-connect-services/). Nếu chưa có Hosting URL, dùng gói ZIP ban đầu để tạo ứng dụng. Sau khi cập nhật các biến phụ thuộc URL ở [mục 5.8.4](../5.8.4-amplify/#hosting), chạy lại quy trình dưới đây và đóng gói bản mới.

### Các bước thực hiện

1. Mở Terminal tại thư mục Frontend.
2. Kiểm tra Environment Variables. **🟨 Cần đối chiếu thực tế.**
3. Cài đặt Dependencies. **🟨 Cần đối chiếu thực tế.**
4. Thực hiện build ứng dụng.

   ```bash
   npm run build
   ```

5. Kiểm tra thư mục `dist/`. **🟨 Cần đối chiếu thực tế.**
6. Đóng gói nội dung build thành file ZIP. **🟨 Cần đối chiếu thực tế.**

### Thông tin và ghi nhận từ quá trình triển khai

Kiểm tra log build và phiên bản Node theo mã nguồn thực tế. Không khẳng định trạng thái build hiện tại nếu chưa chạy.

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: Build output dist**

<!-- ![Build output dist](/images/5-workshop/5.8.3/evidence-01.png) -->
