
---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Tiếp nhận đánh giá và góp ý đối với kiến trúc dự án LostLink.
* Điều chỉnh giải pháp kỹ thuật dựa trên các yêu cầu cần hoàn thiện.
* Chuyển đổi phương án CI/CD từ AWS CodeCommit và AWS CodeBuild sang GitHub Actions.
* Nghiên cứu bảo mật, tối ưu chi phí và nâng cao hiệu quả triển khai hệ thống.

### Các công việc cần thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Tiếp nhận đánh giá và góp ý đối với đề xuất dự án LostLink.<br>- Xác định những vấn đề cần làm rõ về kiến trúc, Vector Search, trạng thái bài đăng và chức năng thông báo.<br>- Thảo luận phương án điều chỉnh giữa các thành viên. | 07/12/2026 | 07/12/2026 | [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) |
| Thứ 3 | - Đánh giá lại phương án sử dụng AWS CodeCommit và AWS CodeBuild.<br>- Nghiên cứu GitHub Actions để thay thế quy trình CI/CD ban đầu.<br>- Tìm hiểu Workflow, Job, Step, Trigger và Runner. | 08/12/2026 | 08/12/2026 | [GitHub Actions](https://docs.github.com/en/actions) |
| Thứ 4 | - Điều chỉnh phương án quản lý mã nguồn và tự động hóa triển khai sang GitHub Actions.<br>- Nghiên cứu cơ chế xác thực với AWS thông qua OpenID Connect (OIDC) và IAM Role.<br>- Xem xét nguyên tắc cấp quyền tối thiểu trong quy trình CI/CD. | 09/12/2026 | 09/12/2026 | [GitHub Actions OIDC with AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| Thứ 5 | - Rà soát các thành phần cơ sở hạ tầng, bảo mật và giám sát hệ thống.<br>- Phối hợp với các thành viên phụ trách API, Vector Search và Notification để thống nhất yêu cầu tích hợp.<br>- Đánh giá các vấn đề về quyền truy cập và chi phí triển khai. | 10/12/2026 | 10/12/2026 | [AWS IAM](https://docs.aws.amazon.com/iam/), [Amazon CloudWatch](https://docs.aws.amazon.com/cloudwatch/) |
| Thứ 6 | - Rà soát phương án kiến trúc và những thay đổi sau khi tiếp nhận góp ý.<br>- Tổng hợp tài liệu kỹ thuật phục vụ quá trình tích hợp hệ thống.<br>- Nghiên cứu tối ưu chi phí truy vấn Amazon Athena với Parquet và Partitioning để chuẩn bị bài blog kỹ thuật cá nhân. | 11/12/2026 | 11/12/2026 | [Amazon Athena Data Optimization](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html) |

### Phối hợp thực hiện dự án nhóm

Sau khi tiếp nhận góp ý, nhóm tiến hành điều chỉnh các thành phần của hệ thống theo nhiệm vụ của từng thành viên:

* **Trinh:** Chuyển đổi phương án CI/CD từ AWS CodeCommit và AWS CodeBuild sang GitHub Actions; rà soát cơ sở hạ tầng và các yêu cầu bảo mật.
* **Mẫn:** Bổ sung các trạng thái của bài đăng vào API.
* **HGiang:** Nghiên cứu và làm rõ bài toán Vector Search.
* **QDat:** Bổ sung chức năng thông báo (Notification) cho hệ thống.

### Kết quả đạt được

* Xác định được những vấn đề cần hoàn thiện trong kiến trúc và chức năng của LostLink.
* Điều chỉnh phương án CI/CD sang sử dụng GitHub Actions.
* Hiểu rõ hơn cơ chế xác thực giữa GitHub Actions và AWS thông qua OIDC.
* Thống nhất các yêu cầu phối hợp giữa cơ sở hạ tầng, Backend, AI và Frontend.
* Củng cố kiến thức về bảo mật, tối ưu chi phí và tự động hóa triển khai.
* Chuẩn bị nội dung nghiên cứu cho bài blog kỹ thuật cá nhân về Amazon Athena.
