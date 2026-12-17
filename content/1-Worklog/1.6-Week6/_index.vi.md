
---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Nâng cao kiến thức về bảo mật và quản lý danh tính trên nền tảng AWS.
* Tìm hiểu phương pháp quản lý quyền truy cập tập trung bằng AWS IAM Identity Center.
* Nghiên cứu các cơ chế kiểm soát và giới hạn quyền truy cập tài nguyên bằng AWS IAM.
* Tìm hiểu phương pháp đánh giá tình trạng bảo mật hệ thống bằng AWS Security Hub.
* Nghiên cứu các giải pháp bảo vệ ứng dụng web và API bằng AWS WAF.
* Tìm hiểu cơ chế quản lý khóa mã hóa, bảo mật dữ liệu và kết nối HTTPS trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Quản lý danh tính và quyền truy cập tập trung** <br> - Tìm hiểu cơ chế Single Sign-On (SSO). <br> - Nghiên cứu chức năng và các thành phần của AWS IAM Identity Center. <br> - Tìm hiểu cách quản lý người dùng, nhóm người dùng và Permission Set. <br> - Nghiên cứu phương pháp quản lý quyền truy cập tập trung trên nhiều tài khoản AWS. | 02/11/2026 | 02/11/2026 | [AWS IAM Identity Center](https://000012.awsfcaj.com/) |
| 3 | **Kiểm soát quyền truy cập nâng cao với AWS IAM** <br> - Tìm hiểu phương pháp kiểm soát quyền truy cập tài nguyên dựa trên Tag. <br> - Nghiên cứu cơ chế giới hạn quyền bằng IAM Permissions Boundary. <br> - Tìm hiểu cách sử dụng các điều kiện trong chính sách IAM để kiểm soát việc đảm nhận vai trò. <br> - Củng cố kiến thức về nguyên tắc phân quyền tối thiểu. | 03/11/2026 | 03/11/2026 | [IAM Tag-based Access](https://000028.awsfcaj.com/) <br> [IAM Permissions Boundary](https://000030.awsfcaj.com/) <br> [IAM Role Conditions](https://000044.awsfcaj.com/) |
| 4 | **Đánh giá và giám sát bảo mật với AWS Security Hub** <br> - Tìm hiểu chức năng và các trường hợp sử dụng AWS Security Hub. <br> - Nghiên cứu cách tổng hợp và theo dõi các phát hiện bảo mật (Security Findings). <br> - Tìm hiểu các tiêu chuẩn và phương pháp đánh giá cấu hình bảo mật tài nguyên AWS. <br> - Nghiên cứu cách xác định và ưu tiên xử lý các vấn đề bảo mật. | 04/11/2026 | 04/11/2026 | [AWS Security Hub](https://000018.awsfcaj.com/) |
| 5 | **Bảo vệ ứng dụng web và API với AWS WAF** <br> - Tìm hiểu nguyên lý hoạt động của Web Application Firewall. <br> - Nghiên cứu các thành phần Web ACL, Rule và Managed Rule Group. <br> - Tìm hiểu phương pháp kiểm soát và lọc các yêu cầu HTTP/HTTPS. <br> - Nghiên cứu cách bảo vệ ứng dụng trước các mối đe dọa phổ biến như SQL Injection và Cross-Site Scripting (XSS). | 05/11/2026 | 05/11/2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| 6 | **Mã hóa dữ liệu và bảo mật kết nối** <br> - Tìm hiểu chức năng và nguyên lý quản lý khóa mã hóa bằng AWS KMS. <br> - Phân biệt mã hóa dữ liệu khi lưu trữ và khi truyền tải. <br> - Nghiên cứu cách quản lý quyền sử dụng khóa mã hóa. <br> - Tìm hiểu vai trò của chứng chỉ SSL/TLS và HTTPS trong bảo mật ứng dụng. <br> - Tổng hợp kiến thức về quản lý danh tính, phân quyền và bảo mật hệ thống AWS. | 06/11/2026 | 06/11/2026 | [AWS KMS](https://000033.awsfcaj.com/) <br> [SSL for Serverless Application](https://000082.awsfcaj.com/) |

### Kết quả dự kiến đạt được tuần 6:

* **Quản lý danh tính và quyền truy cập tập trung:**
  * Hiểu nguyên lý hoạt động của Single Sign-On.
  * Nắm được chức năng và các thành phần cơ bản của AWS IAM Identity Center.
  * Hiểu phương pháp quản lý người dùng, nhóm người dùng và Permission Set.
  * Nhận thức được lợi ích của việc quản lý quyền truy cập tập trung trên nhiều tài khoản AWS.

* **Kiểm soát quyền truy cập nâng cao:**
  * Hiểu phương pháp kiểm soát quyền truy cập tài nguyên dựa trên Tag.
  * Phân biệt được IAM Policy và IAM Permissions Boundary.
  * Nắm được vai trò của các điều kiện trong chính sách IAM khi kiểm soát việc đảm nhận vai trò.
  * Hiểu tầm quan trọng của nguyên tắc phân quyền tối thiểu trong bảo mật hệ thống.

* **Đánh giá và giám sát bảo mật:**
  * Hiểu chức năng của AWS Security Hub trong việc tổng hợp và đánh giá tình trạng bảo mật.
  * Nắm được phương pháp theo dõi và phân loại các phát hiện bảo mật.
  * Nhận thức được tầm quan trọng của việc kiểm tra cấu hình và phát hiện rủi ro bảo mật.

* **Bảo vệ ứng dụng web và API:**
  * Hiểu nguyên lý hoạt động và các trường hợp sử dụng AWS WAF.
  * Phân biệt được Web ACL, Rule và Managed Rule Group.
  * Nắm được phương pháp kiểm soát lưu lượng truy cập đến ứng dụng web.
  * Nhận biết được các mối đe dọa bảo mật phổ biến đối với ứng dụng web và API.

* **Mã hóa và bảo mật dữ liệu:**
  * Hiểu chức năng của AWS KMS trong việc quản lý khóa mã hóa.
  * Phân biệt được Encryption at Rest và Encryption in Transit.
  * Nắm được các nguyên tắc quản lý quyền sử dụng khóa mã hóa.
  * Hiểu vai trò của SSL/TLS và HTTPS trong bảo mật dữ liệu truyền tải.
  * Hình thành tư duy tích hợp bảo mật vào quá trình thiết kế, triển khai và vận hành hệ thống AWS.

### Tài liệu tham khảo

* [First Cloud Journey - Optimizing the System](https://cloudjourney.awsfcaj.com/)
* [AWS IAM Identity Center](https://000012.awsfcaj.com/)
* [IAM Tag-based Access](https://000028.awsfcaj.com/)
* [IAM Permissions Boundary](https://000030.awsfcaj.com/)
* [IAM Role Conditions](https://000044.awsfcaj.com/)
* [AWS Security Hub](https://000018.awsfcaj.com/)
* [AWS WAF](https://000026.awsfcaj.com/)
* [AWS KMS](https://000033.awsfcaj.com/)
* [SSL for Serverless Application](https://000082.awsfcaj.com/)
