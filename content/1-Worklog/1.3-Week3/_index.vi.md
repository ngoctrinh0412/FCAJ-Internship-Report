
---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm hiểu các dịch vụ lưu trữ và cơ sở dữ liệu trên nền tảng AWS.
* Nắm được cách tổ chức, quản lý và bảo mật dữ liệu trên Amazon S3.
* Tìm hiểu cách triển khai và quản lý cơ sở dữ liệu quan hệ bằng Amazon RDS.
* Nghiên cứu phương pháp chuyển đổi cấu trúc cơ sở dữ liệu bằng AWS Schema Conversion Tool (SCT).
* Tìm hiểu quy trình di chuyển cơ sở dữ liệu bằng AWS Database Migration Service (DMS).
* Tiếp cận các giải pháp lưu trữ kết hợp và lưu trữ tệp trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Lưu trữ dữ liệu với Amazon S3** <br> - Tìm hiểu Amazon S3, Bucket và Object. <br> - Nghiên cứu cách tổ chức và quản lý dữ liệu trên S3. <br> - Tìm hiểu các lớp lưu trữ và cơ chế kiểm soát quyền truy cập. <br> - Nghiên cứu cách triển khai website tĩnh trên Amazon S3. | 12/10/2026 | 12/10/2026 | [Amazon S3](https://000057.awsfcaj.com/) |
| 3 | **Cơ sở dữ liệu quan hệ với Amazon RDS** <br> - Tìm hiểu chức năng và các hệ quản trị cơ sở dữ liệu được Amazon RDS hỗ trợ. <br> - Nghiên cứu quy trình khởi tạo và cấu hình DB Instance. <br> - Tìm hiểu cách kết nối, bảo mật và quản lý cơ sở dữ liệu. <br> - Tìm hiểu cơ chế sao lưu và phục hồi dữ liệu trên Amazon RDS. | 13/10/2026 | 13/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/) |
| 4 | **Chuyển đổi cấu trúc cơ sở dữ liệu bằng AWS SCT** <br> - Phân biệt di chuyển cơ sở dữ liệu đồng nhất và không đồng nhất. <br> - Tìm hiểu cách kết nối cơ sở dữ liệu nguồn và đích. <br> - Nghiên cứu phương pháp đánh giá khả năng tương thích giữa các hệ quản trị cơ sở dữ liệu. <br> - Tìm hiểu quy trình chuyển đổi schema và các đối tượng cơ sở dữ liệu. | 14/10/2026 | 14/10/2026 | [AWS DMS và SCT](https://000043.awsfcaj.com/) |
| 5 | **Di chuyển dữ liệu bằng AWS DMS** <br> - Tìm hiểu Replication Instance, Source Endpoint và Target Endpoint. <br> - Nghiên cứu cách cấu hình Database Migration Task. <br> - Phân biệt cơ chế Full Load và Change Data Capture (CDC). <br> - Tìm hiểu cách theo dõi tiến độ và kiểm tra tính toàn vẹn của dữ liệu sau di chuyển. | 15/10/2026 | 15/10/2026 | [AWS DMS và SCT](https://000043.awsfcaj.com/) |
| 6 | **Các giải pháp lưu trữ nâng cao trên AWS** <br> - Tìm hiểu giải pháp lưu trữ kết hợp giữa hệ thống nội bộ và AWS bằng File Gateway. <br> - Nghiên cứu Amazon FSx for Windows File Server và các trường hợp sử dụng. <br> - So sánh các mô hình lưu trữ đối tượng và lưu trữ tệp. <br> - Tổng hợp kiến thức về lưu trữ, cơ sở dữ liệu và di chuyển dữ liệu. <br> - Tìm hiểu cách dọn dẹp tài nguyên nhằm hạn chế chi phí phát sinh. | 16/10/2026 | 16/10/2026 | [File Storage Gateway](https://000024.awsfcaj.com/) <br> [Amazon FSx](https://000025.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 3:

* **Lưu trữ dữ liệu trên Amazon S3:**
  * Hiểu nguyên lý lưu trữ đối tượng và cách tổ chức dữ liệu thông qua Bucket và Object.
  * Phân biệt được các lớp lưu trữ phù hợp với nhu cầu sử dụng.
  * Hiểu các phương pháp kiểm soát quyền truy cập và bảo mật dữ liệu.
  * Nắm được quy trình triển khai website tĩnh trên Amazon S3.

* **Quản lý cơ sở dữ liệu với Amazon RDS:**
  * Hiểu chức năng và các trường hợp sử dụng Amazon RDS.
  * Nắm được quy trình khởi tạo, cấu hình và kết nối cơ sở dữ liệu.
  * Hiểu vai trò của cơ chế sao lưu, phục hồi và bảo mật cơ sở dữ liệu.

* **Chuyển đổi cấu trúc cơ sở dữ liệu:**
  * Phân biệt được di chuyển cơ sở dữ liệu đồng nhất và không đồng nhất.
  * Hiểu vai trò của AWS SCT trong quá trình chuyển đổi giữa các hệ quản trị cơ sở dữ liệu.
  * Nắm được phương pháp đánh giá khả năng tương thích và chuyển đổi schema.

* **Di chuyển dữ liệu với AWS DMS:**
  * Hiểu kiến trúc và các thành phần cơ bản của AWS DMS.
  * Phân biệt được Full Load và Change Data Capture (CDC).
  * Nắm được phương pháp theo dõi tiến độ và xác thực dữ liệu sau di chuyển.
  * Nhận thức được tầm quan trọng của tính toàn vẹn dữ liệu và việc hạn chế thời gian gián đoạn hệ thống.

* **Các giải pháp lưu trữ nâng cao:**
  * Hiểu vai trò của File Gateway trong mô hình lưu trữ kết hợp.
  * Nắm được chức năng và các trường hợp sử dụng Amazon FSx for Windows File Server.
  * Phân biệt được lưu trữ đối tượng và lưu trữ tệp.
  * Hình thành tư duy lựa chọn dịch vụ lưu trữ dựa trên yêu cầu hệ thống, bảo mật và chi phí.

### Tài liệu tham khảo

* [First Cloud Journey](https://cloudjourney.awsfcaj.com/)
* [Amazon Simple Storage Service](https://000057.awsfcaj.com/)
* [Amazon Relational Database Service](https://000005.awsfcaj.com/)
* [Database Migration with AWS DMS and SCT](https://000043.awsfcaj.com/)
* [File Storage Gateway](https://000024.awsfcaj.com/)
* [Amazon FSx for Windows File Server](https://000025.awsfcaj.com/)
