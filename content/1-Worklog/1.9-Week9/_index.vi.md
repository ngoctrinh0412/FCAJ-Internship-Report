---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

**Nghiên cứu và thiết lập các dịch vụ AWS**

* Đánh giá phương án quản lý mã nguồn và tự động hóa quá trình build cho LostLink bằng AWS CodeCommit và AWS CodeBuild.
* Xác định các quyền truy cập và yêu cầu bảo mật cần chuẩn bị trong phạm vi Cloud & Infrastructure.

### Các công việc cần thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Nghiên cứu cách AWS CodeCommit quản lý kho mã nguồn Git, nhánh và lịch sử phiên bản.<br>- Xác định yêu cầu của nhóm em về quyền truy cập kho mã nguồn LostLink. | 30/11/2026 | 30/11/2026 | [AWS CodeCommit](https://docs.aws.amazon.com/codecommit/) |
| Thứ 3 | - Tìm hiểu Build Project, môi trường build và tệp buildspec trong AWS CodeBuild.<br>- Xem xét các bước cài đặt dependencies, chạy lệnh build và thu thập tệp đầu ra. | 01/12/2026 | 01/12/2026 | [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/) |
| Thứ 4 | - Tìm hiểu phương án dùng CodeCommit làm nguồn cho CodeBuild trong quy trình CI/CD.<br>- Xác định cách chọn phiên bản mã nguồn, kích hoạt tác vụ build và chuyển tệp đầu ra sang bước triển khai. | 02/12/2026 | 02/12/2026 | [AWS CI/CD](https://000017.awsfcaj.com/), [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/) |
| Thứ 5 | - Nghiên cứu IAM Roles và IAM Policies. Phân biệt quyền của người quản lý mã nguồn với quyền dịch vụ cần để chạy build.<br>- Rà soát phạm vi truy cập kho mã nguồn, quyền ghi nhật ký và cách bảo vệ thông tin nhạy cảm khi triển khai. | 03/12/2026 | 03/12/2026 | [AWS IAM](https://docs.aws.amazon.com/iam/), [IAM Execution Roles](../../5-workshop/5.3-iam/) |
| Thứ 6 | - Tổng hợp kết quả nghiên cứu CodeCommit và CodeBuild. Đánh giá mức độ phù hợp với LostLink dựa trên kho mã nguồn GitHub, yêu cầu build và chi phí.<br>- Chuẩn bị danh sách thông tin cần đối chiếu khi triển khai gồm nhánh mã nguồn, môi trường build, quyền dịch vụ và nhật ký. | 04/12/2026 | 04/12/2026 | [Mã nguồn LostLink](../../5-workshop/5.8-frontend/5.8.1-source-code/), [Triển khai trên Amplify](../../5-workshop/5.8-frontend/5.8.4-amplify/) |

### Kết quả đạt được

* Em xác định được vai trò của CodeCommit trong quản lý phiên bản và của CodeBuild trong quá trình build ứng dụng.
* Em tổng hợp các yêu cầu về phân quyền, bảo mật và theo dõi quá trình build. CodeCommit và CodeBuild mới ở mức phương án nghiên cứu.
