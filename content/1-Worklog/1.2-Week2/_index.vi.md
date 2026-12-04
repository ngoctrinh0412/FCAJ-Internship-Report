
---
title: "Worklog Tuần 2"
date: 2026-10-08
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Tìm hiểu các phương pháp và chiến lược di chuyển hệ thống từ môi trường truyền thống lên nền tảng AWS.
* Nắm được quy trình đánh giá hệ thống hiện tại và lập kế hoạch di chuyển lên đám mây.
* Tìm hiểu cách sử dụng AWS VM Import/Export để di chuyển máy chủ ảo lên Amazon EC2.
* Nghiên cứu cách chuyển đổi cấu trúc cơ sở dữ liệu bằng AWS Schema Conversion Tool (SCT).
* Tìm hiểu quy trình di chuyển cơ sở dữ liệu bằng AWS Database Migration Service (DMS).
* Nâng cao nhận thức về tính toàn vẹn dữ liệu, thời gian gián đoạn, bảo mật và quản lý rủi ro trong quá trình di chuyển hệ thống.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | **Tổng quan về Cloud Migration** <br> - Tìm hiểu khái niệm di chuyển hệ thống lên đám mây. <br> - Nghiên cứu các chiến lược di chuyển máy chủ, ứng dụng và cơ sở dữ liệu. <br> - Tìm hiểu phương pháp đánh giá hệ thống hiện tại và lập kế hoạch di chuyển. <br> - Xác định các yêu cầu về bảo mật, chi phí và thời gian gián đoạn hệ thống. | 08/10/2026 | 08/10/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 6 | **Tìm hiểu AWS VM Import/Export** <br> - Tìm hiểu chức năng và các trường hợp sử dụng AWS VM Import/Export. <br> - Nghiên cứu các định dạng máy ảo được hỗ trợ. <br> - Tìm hiểu vai trò của Amazon S3, IAM Role và Amazon EC2 trong quá trình di chuyển máy chủ ảo. <br> - Xác định các điều kiện cần thiết trước khi thực hiện di chuyển. | 09/10/2026 | 09/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) |
| 7 | **Di chuyển máy chủ ảo lên AWS** <br> - Nghiên cứu quy trình chuẩn bị tệp ảnh máy ảo. <br> - Tìm hiểu cách tải tệp ảnh máy ảo lên Amazon S3. <br> - Nghiên cứu cách nhập máy ảo và tạo Amazon Machine Image (AMI). <br> - Tìm hiểu quy trình khởi tạo EC2 Instance từ AMI đã nhập. <br> - Nghiên cứu cách kiểm tra máy chủ sau khi di chuyển. | 10/10/2026 | 10/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) |
| CN | **Tổng quan về di chuyển cơ sở dữ liệu** <br> - Tìm hiểu AWS Database Migration Service (DMS). <br> - Tìm hiểu AWS Schema Conversion Tool (SCT). <br> - Phân biệt di chuyển cơ sở dữ liệu đồng nhất và không đồng nhất. <br> - Nghiên cứu vai trò của DMS và SCT trong quá trình di chuyển dữ liệu. | 11/10/2026 | 11/10/2026 | [AWS DMS và SCT](https://000043.awsfcaj.com/) |
| 2 | **Chuyển đổi cấu trúc cơ sở dữ liệu bằng AWS SCT** <br> - Tìm hiểu quy trình kết nối cơ sở dữ liệu nguồn và đích. <br> - Nghiên cứu cách đánh giá khả năng tương thích giữa các hệ quản trị cơ sở dữ liệu. <br> - Tìm hiểu cách chuyển đổi schema, bảng và các đối tượng cơ sở dữ liệu. <br> - Xác định những thành phần cần điều chỉnh thủ công sau khi chuyển đổi. | 12/10/2026 | 12/10/2026 | [AWS DMS và SCT](https://000043.awsfcaj.com/) |
| 3 | **Di chuyển dữ liệu bằng AWS DMS** <br> - Tìm hiểu Replication Instance, Source Endpoint và Target Endpoint. <br> - Nghiên cứu cách cấu hình Database Migration Task. <br> - Tìm hiểu cơ chế Full Load và Change Data Capture (CDC). <br> - Nghiên cứu cách theo dõi tiến độ và kiểm tra lỗi trong quá trình di chuyển dữ liệu. | 13/10/2026 | 13/10/2026 | [AWS DMS và SCT](https://000043.awsfcaj.com/) |
| 4 | **Kiểm tra và đánh giá sau di chuyển** <br> - Tìm hiểu cách kiểm tra tính toàn vẹn và nhất quán của dữ liệu. <br> - Nghiên cứu phương pháp đánh giá hiệu năng hệ thống sau khi di chuyển. <br> - Tìm hiểu phương án giảm thiểu rủi ro và khôi phục hệ thống khi xảy ra sự cố. <br> - Tổng hợp kiến thức về AWS VM Import/Export, DMS và SCT. <br> - Tìm hiểu cách dọn dẹp tài nguyên để tránh phát sinh chi phí. | 14/10/2026 | 14/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) <br> [AWS DMS và SCT](https://000043.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 2:

* **Kiến thức về Cloud Migration:**
  * Hiểu được mục đích và lợi ích của việc di chuyển hệ thống lên nền tảng AWS.
  * Nắm được các giai đoạn đánh giá, lập kế hoạch, triển khai và kiểm tra sau di chuyển.
  * Nhận thức được các yếu tố ảnh hưởng đến quá trình di chuyển như chi phí, bảo mật, hiệu năng và thời gian gián đoạn.

* **Di chuyển máy chủ ảo với AWS VM Import/Export:**
  * Hiểu chức năng và nguyên lý hoạt động của AWS VM Import/Export.
  * Nắm được vai trò của Amazon S3 trong việc lưu trữ tệp ảnh máy ảo.
  * Hiểu quy trình chuyển đổi máy ảo thành Amazon Machine Image (AMI).
  * Nắm được cách sử dụng AMI để khởi tạo máy chủ trên Amazon EC2.
  * Hiểu các yêu cầu về quyền truy cập và cấu hình IAM Role trong quá trình di chuyển.

* **Chuyển đổi cấu trúc cơ sở dữ liệu với AWS SCT:**
  * Hiểu vai trò của AWS SCT trong quá trình chuyển đổi giữa các hệ quản trị cơ sở dữ liệu.
  * Nắm được cách đánh giá khả năng tương thích của cấu trúc cơ sở dữ liệu nguồn và đích.
  * Hiểu quy trình chuyển đổi schema và xác định các đối tượng cần điều chỉnh thủ công.

* **Di chuyển cơ sở dữ liệu với AWS DMS:**
  * Hiểu kiến trúc và các thành phần cơ bản của AWS DMS.
  * Phân biệt được Replication Instance, Source Endpoint, Target Endpoint và Migration Task.
  * Hiểu sự khác biệt giữa Full Load và Change Data Capture (CDC).
  * Nắm được cách theo dõi tiến độ, kiểm tra lỗi và xác thực dữ liệu sau di chuyển.

* **Quản lý rủi ro và tối ưu hệ thống:**
  * Hiểu tầm quan trọng của việc đảm bảo tính toàn vẹn và nhất quán của dữ liệu.
  * Nắm được các phương pháp hạn chế thời gian gián đoạn trong quá trình di chuyển.
  * Nhận thức được vai trò của kế hoạch khôi phục (Rollback Plan) khi xảy ra sự cố.
  * Biết cách xác định và dọn dẹp các tài nguyên AWS không còn sử dụng nhằm hạn chế chi phí phát sinh.

### Tài liệu tham khảo

* [First Cloud Journey - Migrate to AWS](https://cloudjourney.awsfcaj.com/)
* [Migrate virtual servers with AWS VM Import/Export](https://000014.awsfcaj.com/)
* [Database Migration with AWS DMS and SCT](https://000043.awsfcaj.com/)
