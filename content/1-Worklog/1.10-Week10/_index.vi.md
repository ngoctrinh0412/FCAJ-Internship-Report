---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

**Đánh giá và hoàn thiện giải pháp**

* Rà soát kiến trúc LostLink theo góp ý của các thành viên trong nhóm em và điều chỉnh phương án triển khai hạ tầng.
* Làm rõ cách triển khai Frontend từ GitHub và phối hợp cấu hình xác thực, phân quyền giữa các dịch vụ AWS.

### Các công việc cần thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Sau khi tiếp nhận góp ý về đề tài LostLink, nhóm em rà soát sơ đồ kiến trúc.<br>- Xác định các điểm cần điều chỉnh về triển khai ứng dụng, xác thực và kết nối giữa các dịch vụ. | 07/12/2026 | 07/12/2026 | [Kiến trúc LostLink](../../5-workshop/5.1-workshop-overview/5.1.2-architecture/) |
| Thứ 3 | - Nghiên cứu GitHub Actions như một phương án thay thế AWS CodeCommit và AWS CodeBuild.<br>- Tìm hiểu cách kích hoạt workflow khi có thay đổi mã nguồn và cơ chế xác thực với AWS qua OIDC. | 08/12/2026 | 08/12/2026 | [GitHub Actions](https://docs.github.com/en/actions), [GitHub Actions và AWS OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| Thứ 4 | - Tìm hiểu cách kết nối kho mã nguồn GitHub với AWS Amplify.<br>- Nghiên cứu và cấu hình xác thực người dùng trên Amazon Cognito với User Pool, App Client và Domain. | 09/12/2026 | 09/12/2026 | [AWS Amplify Gen 3](../../5-workshop/5.8-frontend/5.8.4-amplify/), [Amazon Cognito](../../5-workshop/5.4-cognito/) |
| Thứ 5 | - Thiết lập phương án triển khai Frontend trên AWS Amplify Gen 3, kết nối trực tiếp với GitHub và bật **Deploy on push** cho nhánh `main`.<br>- Phối hợp với các thành viên phụ trách Frontend và Backend để cấu hình thông tin Cognito, địa chỉ HTTP API và WebSocket API. | 10/12/2026 | 10/12/2026 | [AWS Amplify Gen 3](../../5-workshop/5.8-frontend/5.8.4-amplify/), [Kết nối Frontend và Backend](../../5-workshop/5.8-frontend/5.8.2-connect-services/) |
| Thứ 6 | - Rà soát IAM Roles, các Policy gắn với Lambda và cấu hình chuyển hướng sau đăng nhập, đăng xuất của Cognito.<br>- Phối hợp kiểm tra cách Frontend gửi JWT đến các HTTP API cần xác thực qua API Gateway và hoàn thiện phương án triển khai hạ tầng. | 11/12/2026 | 11/12/2026 | [IAM Execution Roles](../../5-workshop/5.3-iam/), [Callback URL và Logout URL](../../5-workshop/5.4-cognito/5.4.4-callback-logout/), [Xác thực và CORS](../../5-workshop/5.7-api-gateway/5.7.2-authentication-cors/) |

### Kết quả đạt được

* Em đã đánh giá GitHub Actions ở bước nghiên cứu. Phương án triển khai thực tế của LostLink dùng AWS Amplify Gen 3 để tự động build và triển khai khi có thay đổi trên nhánh `main` của GitHub.
* Em đã rà soát quyền truy cập của các dịch vụ. Chúng em cùng xác định các thông số cần đồng bộ giữa Cognito, API Gateway và Frontend.
