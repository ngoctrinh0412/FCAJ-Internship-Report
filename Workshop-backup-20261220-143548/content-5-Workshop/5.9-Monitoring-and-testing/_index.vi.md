---
title: "Giám sát và kiểm thử hệ thống"
weight: 9
chapter: false
pre: "<b>5.9. </b>"
---

- [Kiểm thử chức năng hệ thống](#functional)
- [Kiểm tra bảo mật](#security)
- [Giám sát với Amazon CloudWatch](#cloudwatch)
- [Theo dõi chi phí với AWS Budgets](#budgets)
- [Đánh giá kết quả triển khai](#evaluation)

### Kiểm thử chức năng hệ thống {#functional}

Thực hiện các kịch bản theo thứ tự sau bằng dữ liệu thật của nhóm; ghi kết quả Pass/Fail và ảnh minh chứng sau mỗi bước.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 4:** Chưa có kết quả thực tế cho toàn bộ luồng xác thực, đăng tin, AI, tìm kiếm, matching, WebSocket và End-to-End. Chỉ ghi Pass/Fail sau khi có minh chứng; S3/Api Lambda/Amplify mẫu đã có kiểm thử riêng.
{{< /lostlink-warning >}}

#### Kiểm tra website {#website}

1. Truy cập Hosting URL.
2. Kiểm tra giao diện trang chủ.
3. Kiểm tra điều hướng giữa các trang.

Lịch sử ghi nhận website https://lostlink-frontend.amplify.app/ từng hiển thị **DEMO MODE**; từng có lần kiểm tra curl báo Connection was reset. Không kết luận website hiện tại luôn hoạt động hoặc Backend/AI đã tích hợp chỉ dựa vào Hosting.

Kiểm tra kết nối API và lỗi trên trình duyệt khi chạy từng kịch bản. Ghi lại trạng thái hiện tại của website, kể cả khi chỉ có DEMO MODE.

#### Kiểm thử luồng nghiệp vụ và AI

| Kịch bản | Thao tác cần kiểm tra |
| --- | --- |
| Cognito | Đăng ký, đăng nhập và kiểm tra chuyển hướng. Đăng xuất khi kết thúc phiên. |
| LOST và FOUND | Tải ảnh lên và tạo báo cáo cho từng loại tin. Kiểm tra phản hồi API và dữ liệu lưu. |
| AI | Kiểm tra mô tả ảnh, phân loại và vector embedding của báo cáo. |
| Tìm kiếm | Chạy truy vấn bằng văn bản và bằng ảnh. Đối chiếu kết quả với đồ vật cần tìm. |
| Automatic Matching | Kiểm tra đối sánh theo cả hai chiều LOST → FOUND và FOUND → LOST. |
| WebSocket | Nếu đã triển khai, kết nối, gửi và nhận thông báo, kiểm tra đúng người nhận có quyền rồi ngắt kết nối. |
| Xử lý lỗi | Đối chiếu lỗi trên trình duyệt, phản hồi API và nhật ký Lambda. |
| End-to-End | Xác thực → đăng tin → xử lý AI → đối sánh → thông báo nếu có → xem kết quả. |

#### Kết quả đã ghi nhận

| Kịch bản | Kết quả lịch sử hoặc trạng thái |
| --- | --- |
| Lambda Test Event | Đã thực thi |
| Amplify Hosting | Đã triển khai mẫu DEMO MODE |

**Minh chứng LostLink** — trang web, chế độ hoạt động, phiên đăng nhập, báo cáo và kết quả tìm kiếm, đối sánh hoặc thông báo của cùng lần chạy.

### Kiểm tra bảo mật {#security}

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Chi phí và Credits hiện tại, Budget, IAM/JWT/CORS, WebSocket security và kết quả rà soát chưa xác nhận. Không dùng số dư lịch sử làm số dư hiện tại.
{{< /lostlink-warning >}}

| Phạm vi | Nội dung rà soát |
| --- | --- |
| IAM | Đối chiếu quyền của từng Execution Role với tài nguyên mà Lambda sử dụng. |
| Cognito | Kiểm tra xác thực, callback và chuyển hướng khi đăng xuất. |
| HTTP API | Đối chiếu kết quả [kiểm thử JWT](../5.7-api-gateway/5.7.2-authentication-cors/#jwt) có và không có token. Kiểm tra [CORS và preflight](../5.7-api-gateway/5.7.2-authentication-cors/#cors) từ origin của Amplify. |
| WebSocket | Nếu đã triển khai, đối chiếu [CUSTOM tại $connect](../5.7-api-gateway/5.7.2-authentication-cors/#connect) và quyền nhận thông báo. |
| Mã nguồn | Rà soát thông tin nhạy cảm trong mã, log và ảnh minh chứng. |

#### Kiểm thử bảo mật S3 Bucket {#s3-security}

Kiểm thử bảo mật Amazon S3 nhằm đảm bảo dữ liệu hình ảnh không thể bị truy cập công khai. Các đối tượng chỉ được truy cập thông qua những quyền IAM phù hợp hoặc Presigned URL hợp lệ do hệ thống cấp.

Kiểm tra **Block all public access** trước khi thử hai cách truy cập. Ghi lại tên đối tượng thử nghiệm.

1. Truy cập S3 Bucket đã tạo ở mục [5.2.1](../5.2-storage-and-database/5.2.1-s3-bucket/).
2. Tải lên hình ảnh kiểm thử. **🟨 Cần đối chiếu thực tế.**
3. Kiểm tra thông tin Object.
4. Sao chép Object URL.
5. Truy cập Object URL bằng trình duyệt không có quyền truy cập.
6. Kiểm tra phản hồi `AccessDenied`.
7. Sau khi tạo Lambda ở mục [5.5.1](../5.5-lambda/5.5.1-create-functions/), kiểm thử truy cập S3 thông qua IAM Execution Role. **🟨 Cần đối chiếu thực tế.**

**Kết quả lịch sử:** truy cập công khai bị từ chối với `AccessDenied`; Lambda đã được kiểm tra truy cập qua IAM Execution Role. Không tắt Block Public Access để khắc phục lỗi truy cập công khai.

**Minh chứng LostLink** — đối tượng S3 đã tải lên, phản hồi `AccessDenied` và kết quả truy cập qua Execution Role.

### Giám sát với Amazon CloudWatch {#cloudwatch}

Mở Amazon CloudWatch tại Region của Lambda. Với từng Function, dùng cùng khoảng thời gian của lần kiểm thử để đối chiếu Logs và Metrics.

#### CloudWatch Logs

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đã có log thực thi lostlink-api. Cần tên đầy đủ Log Group/Stream, timestamp, nội dung log thật và kết quả log của các Lambda khác, tránh lộ token.
{{< /lostlink-warning >}}

Trong **Logs → Log groups**, chọn nhóm log của Function và mở Log Stream tương ứng. Đối chiếu thời điểm thực thi, kết quả và lỗi với yêu cầu đã gửi.

#### CloudWatch Metrics

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Metrics Lambda từng khả dụng; chưa có giá trị đo thực tế để ghi. Cần ảnh Invocations/Errors/Duration theo mốc kiểm thử; Alarm chưa xác nhận đã tạo.
{{< /lostlink-warning >}}

Chọn **Metrics → Lambda** và đánh giá hoạt động của từng Function theo các chỉ số đo được.

| Chỉ số Lambda | Đối chiếu trong khoảng thời gian kiểm thử |
| --- | --- |
| Invocations | Số lần gọi Function. |
| Errors | Số lần lỗi và nhật ký tương ứng. |
| Duration | Thời gian thực thi của Function. |

**Minh chứng LostLink** — Log Stream và biểu đồ của `lostlink-api` theo thời điểm kiểm thử, đã che token.

### Theo dõi chi phí với AWS Budgets {#budgets}

AWS Budgets giúp theo dõi mức chi phí so với ngân sách và gửi cảnh báo. Thiết lập ngân sách trước khi chạy các tác vụ có thể phát sinh chi phí.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Cần xác nhận AWS Budget đã tạo chưa, tên, chu kỳ, số tiền, ngưỡng và người nhận. Mức 10 USD và các ngưỡng trong bản nháp cũ chỉ là đề xuất; 196,83 USD là Credits từng ghi nhận, không phải số dư hiện tại.
{{< /lostlink-warning >}}

1. Truy cập Billing and Cost Management.
2. Kiểm tra AWS Credits và chi phí theo từng dịch vụ. **🟨 Cần đối chiếu thực tế.**
3. Truy cập AWS Budgets.
4. Chọn Create budget. **🟨 Cần đối chiếu thực tế.**
5. Cấu hình Budget name, Period và Budgeted amount. **🟨 Cần đối chiếu thực tế.**
6. Thiết lập ngưỡng cảnh báo. **🟨 Cần đối chiếu thực tế.**
7. Cấu hình người nhận thông báo. **🟨 Cần đối chiếu thực tế.**
8. Kiểm tra và tạo Budget. **🟨 Cần đối chiếu thực tế.**

Đề xuất trước đây cho ngân sách tháng **10 USD** gồm các ngưỡng Actual **50%, 80%, 100%** và Forecasted **100%**. Chưa xác nhận ngân sách đã được tạo.

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Budget name, period, amount | **🟨 CẦN XÁC MINH** |
| Alert thresholds, recipient | **🟨 CẦN XÁC MINH** |
| Credits lịch sử | 196,83 USD (không phải hiện tại) |

**Minh chứng LostLink** — chi phí theo dịch vụ, Credits và cấu hình cảnh báo của ngân sách nếu đã tạo.

### Đánh giá kết quả triển khai {#evaluation}

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 3:** Chưa có tập Ground Truth, số liệu Hit@K/MRR, accuracy, latency, cost, tải hệ thống hoặc kết quả bảo mật đo thực tế. Không tự sinh số liệu.
{{< /lostlink-warning >}}

Lập bảng kết quả từ lần chạy thực tế, ghi rõ dữ liệu kiểm thử và phạm vi đo. Hiện chỉ có bằng chứng thử nghiệm S3, Lambda, CloudWatch và Amplify mẫu; không tự sinh điểm đánh giá, thời gian xử lý hay chi phí.

- Khả năng tìm kiếm đúng đồ vật: Hit@K và MRR trên tập Ground Truth.
- Độ trễ xử lý và truy vấn; chi phí AI sử dụng thực tế.
- Độ tin cậy của xử lý Stream, Retry, Idempotency và thông báo trùng.
- Khả năng vận hành: xác thực, bảo mật dữ liệu, Logs/Metrics và luồng End-to-End.
- Đánh giá độ chính xác đối sánh, khả năng mở rộng theo tải và tổng chi phí AWS. Ghi hạn chế và hướng phát triển.

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| Ground Truth / số mẫu | **🟨 CẦN XÁC MINH** |
| Hit@K / MRR | **🟨 CẦN XÁC MINH** |
| Latency / chi phí | **🟨 CẦN XÁC MINH** |
| Kết quả End-to-End | **🟨 CẦN XÁC MINH** |
