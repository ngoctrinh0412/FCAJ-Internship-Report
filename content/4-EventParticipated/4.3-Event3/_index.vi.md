---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# CLOUD MASTERY x FCAJ – CLOUDOPS

## Thông tin sự kiện

- **Tên sự kiện:** Cloud Mastery x FCAJ – CloudOps.
- **Thời gian:** 09:00 – 12:00 ngày 12/12/2026.
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh.
- **Đơn vị tổ chức:** Đại học FPT phối hợp cùng First Cloud AI Journey (FCAJ).
- **Vai trò tham gia:** Người tham dự (Attendee).

## 1. Mục đích của sự kiện

Cloud Mastery x FCAJ là chuỗi hoạt động chia sẻ kiến thức công nghệ được tổ chức với sự phối hợp giữa Đại học FPT và First Cloud AI Journey. Buổi workshop ngày 12/12 tập trung vào chủ đề CloudOps, mang đến góc nhìn thực tế về quá trình xây dựng, quản lý và vận hành hệ thống điện toán đám mây trong doanh nghiệp.

Sự kiện hướng đến các mục tiêu chính:

- Tiếp cận quy trình vận hành hệ thống Cloud trong môi trường doanh nghiệp.
- Tìm hiểu cách tích hợp bảo mật vào vòng đời phát triển và triển khai phần mềm.
- Khám phá các phương pháp tự động hóa hạ tầng và giảm sự phụ thuộc vào thao tác thủ công.
- Nghiên cứu Chaos Engineering và các phương pháp kiểm thử khả năng chịu lỗi.
- Hiểu cách thiết kế kiến trúc mạng AWS trong môi trường Multi-Account và Hybrid Cloud.
- Nâng cao tư duy thiết kế hệ thống có tính sẵn sàng cao và khả năng phục hồi sau sự cố.
- Kết nối với các chuyên gia, mentor và cộng đồng AWS.

## 2. Danh sách diễn giả

| Diễn giả | Đơn vị | Chủ đề chia sẻ |
| --- | --- | --- |
| Duy Khánh | NAB | From Secure Code to Safe Release |
| Phuc Khang | FCAJ Member | Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS |
| Lê Lực | LPC Co., Ltd | VPC Peering & Transit Gateway: Connecting the Sky |
| Duy Khiêm | Styl Solutions | VPC Peering & Transit Gateway: Connecting the Sky |
| Đỗ Hoàng Hiếu | LPC Co., Ltd | Collapse or Survive: Khi một Availability Zone (AZ) sập |

Chương trình được điều phối bởi MC Xuân An, kết hợp các phiên chia sẻ kỹ thuật với hoạt động tương tác nhằm giúp người tham dự tiếp cận kiến thức một cách trực quan.

## 3. Nội dung và hoạt động nổi bật

### 3.1. From Secure Code to Safe Release

Phiên chia sẻ của diễn giả Duy Khánh tập trung vào quy trình phát triển và triển khai phần mềm an toàn trong môi trường doanh nghiệp.

Một trong những nội dung quan trọng là Shift-Left Security, phương pháp đưa các hoạt động kiểm tra bảo mật vào giai đoạn đầu của quá trình phát triển phần mềm. Thay vì chờ đến khi ứng dụng hoàn thiện, các vấn đề bảo mật có thể được phát hiện sớm thông qua việc tích hợp công cụ như Snyk vào quy trình phát triển.

Bên cạnh đó, diễn giả giới thiệu các chiến lược triển khai ứng dụng nhằm hạn chế gián đoạn dịch vụ:

- **Rolling Deployment:** Cập nhật lần lượt các phiên bản ứng dụng.
- **Blue/Green Deployment:** Duy trì hai môi trường để chuyển đổi giữa phiên bản hiện tại và phiên bản mới.
- **Canary Deployment:** Phân phối phiên bản mới đến một nhóm nhỏ người dùng trước khi mở rộng triển khai.
- **Feature Flag:** Kiểm soát việc kích hoạt hoặc vô hiệu hóa tính năng mà không nhất thiết phải triển khai lại toàn bộ ứng dụng.

Nội dung giúp làm rõ mối liên hệ giữa bảo mật, CI/CD, chất lượng phần mềm và khả năng duy trì hoạt động liên tục của hệ thống.

### 3.2. Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS

Phiên chia sẻ của Phuc Khang đề cập đến những hạn chế của mô hình CloudOps truyền thống, khi đội ngũ vận hành phải xử lý nhiều yêu cầu thủ công từ các nhóm phát triển.

Khi số lượng dự án tăng lên, việc cấp phát tài nguyên và môi trường kiểm thử theo từng yêu cầu có thể trở thành điểm nghẽn, ảnh hưởng đến tiến độ phát triển sản phẩm.

Giải pháp được trình bày hướng đến tự động hóa toàn bộ vòng đời vận hành thông qua ba hoạt động chính: Build, Break và Heal.

#### Build – Tự động hóa quá trình xây dựng hạ tầng

Self-Service Infrastructure cho phép Developer chủ động khởi tạo môi trường làm việc thông qua các mẫu cấu hình đã được chuẩn hóa.

Các thành phần được giới thiệu bao gồm:

- **Backstage:** Cổng dịch vụ nội bộ cung cấp template và hỗ trợ Developer tự phục vụ.
- **Terraform:** Quản lý và cấp phát hạ tầng bằng Infrastructure as Code (IaC).
- **AWS IAM:** Kiểm soát quyền truy cập và thiết lập giới hạn an toàn cho quá trình tự động hóa.
- **CI/CD Pipeline:** Tự động triển khai và kiểm thử khi mã nguồn thay đổi.

Một tình huống thực tế được đề cập là xây dựng Preview Environment cho từng Pull Request. Khi Developer tạo Pull Request, hệ thống tự động khởi tạo môi trường kiểm thử riêng, giúp Reviewer đánh giá phiên bản ứng dụng trước khi hợp nhất mã nguồn.

Sau khi Pull Request được đóng, tài nguyên có thể được thu hồi tự động bằng Terraform Destroy, kết hợp cơ chế Time to Live (TTL) để hạn chế tài nguyên tồn tại ngoài dự kiến và phát sinh chi phí.

#### Break – Kiểm thử khả năng chịu lỗi với Chaos Engineering

Chaos Engineering là phương pháp chủ động tạo ra các tình huống lỗi có kiểm soát nhằm đánh giá khả năng chống chịu của hệ thống.

Quy trình được trình bày gồm bốn bước:

1. **Define Steady State:** Xác định trạng thái hoạt động bình thường thông qua các chỉ số có thể đo lường.
2. **Form a Hypothesis:** Đặt giả thuyết về phản ứng của hệ thống khi xảy ra sự cố.
3. **Inject Failure:** Tạo lỗi trong phạm vi kiểm soát.
4. **Observe and Validate:** Theo dõi kết quả và đánh giá khả năng chịu lỗi.

AWS Fault Injection Service (FIS) được giới thiệu như một công cụ hỗ trợ thực hiện các thí nghiệm gây lỗi trên hạ tầng AWS.

Thông qua Experiment Template, người vận hành có thể xác định tài nguyên chịu tác động, hành động gây lỗi và điều kiện dừng thí nghiệm. Amazon CloudWatch được sử dụng để theo dõi các chỉ số và kích hoạt cảnh báo khi hệ thống vượt quá ngưỡng an toàn.

#### Heal – Hướng đến hệ thống tự phục hồi

Bên cạnh việc tự động triển khai và kiểm thử, hệ thống CloudOps hiện đại còn hướng đến khả năng tự phát hiện, phân tích và xử lý sự cố.

Autonomous Operations mở rộng khả năng của Automated Operations thông qua việc phân tích log, dữ liệu giám sát và những dấu hiệu bất thường để xác định nguyên nhân sự cố.

Hệ thống có thể đề xuất hoặc thực hiện hành động phục hồi trong phạm vi quyền hạn được thiết lập. Những tình huống có mức độ ảnh hưởng lớn vẫn cần sự đánh giá và quyết định của con người.

Đây cũng là nền tảng để tiếp cận xu hướng Agentic Ops trong vận hành hệ thống Cloud.

### 3.3. VPC Peering & Transit Gateway: Connecting the Sky

Hai diễn giả Lê Lực và Duy Khiêm trình bày bài toán kết nối mạng trong kiến trúc AWS Multi-Account thông qua tình huống thực tế của hệ thống ngân hàng.

Một giao dịch chuyển tiền có thể liên quan đến nhiều thành phần như ứng dụng, dịch vụ thanh toán, cơ sở dữ liệu và hệ thống nội bộ. Những thành phần này có thể được triển khai trên các AWS Account và VPC khác nhau nhằm đáp ứng yêu cầu quản lý và bảo mật.

#### Multi-Account Architecture

AWS Organizations hỗ trợ quản lý nhiều tài khoản AWS, cho phép doanh nghiệp phân tách tài nguyên theo chức năng, nhóm nghiệp vụ và trách nhiệm vận hành.

Việc phân tách tài khoản giúp:

- Kiểm soát quyền truy cập và ngân sách.
- Giới hạn phạm vi ảnh hưởng khi xảy ra sự cố.
- Phân định trách nhiệm giữa các nhóm.
- Tăng khả năng quản trị hệ thống khi mở rộng quy mô.

#### VPC Peering và AWS Transit Gateway

VPC Peering cho phép hai VPC giao tiếp trực tiếp thông qua địa chỉ IP riêng. Tuy nhiên, khi triển khai mô hình Full Mesh, số lượng kết nối tăng nhanh theo công thức n(n-1)/2.

| Số lượng VPC | Số kết nối Full Mesh |
| --- | --- |
| 4 | 6 |
| 10 | 45 |
| 20 | 190 |

AWS Transit Gateway giải quyết bài toán mở rộng bằng kiến trúc Hub-and-Spoke, trong đó các VPC kết nối đến một đầu mối định tuyến tập trung thay vì duy trì kết nối trực tiếp với mọi VPC khác.

| Tiêu chí | VPC Peering | AWS Transit Gateway |
| --- | --- | --- |
| Kiến trúc | Point-to-Point | Hub-and-Spoke |
| Phạm vi phù hợp | Số lượng VPC nhỏ | Nhiều VPC và AWS Account |
| Transitive Routing | Không hỗ trợ | Hỗ trợ thông qua định tuyến tập trung |
| Quản lý mạng | Phân tán | Tập trung |
| Chi phí | Phụ thuộc lưu lượng và kiến trúc | Có thêm chi phí attachment và xử lý dữ liệu |

#### Centralized Network Inspection và Hybrid Cloud

Phiên chia sẻ cũng giới thiệu Inspection VPC, mô hình tập trung các thành phần kiểm tra lưu lượng và thực thi chính sách bảo mật mạng.

Bên cạnh đó, AWS Site-to-Site VPN và AWS Direct Connect được đề cập trong bài toán kết nối hạ tầng AWS với hệ thống On-Premises.

Qua tình huống này, có thể thấy việc lựa chọn kiến trúc mạng cần cân nhắc đồng thời yêu cầu bảo mật, khả năng mở rộng, chi phí dịch vụ và công sức vận hành.

### 3.4. Collapse or Survive: Khi một Availability Zone (AZ) sập

Phiên chia sẻ của diễn giả Đỗ Hoàng Hiếu tập trung vào khả năng duy trì hoạt động của hệ thống khi xảy ra sự cố tại một Availability Zone.

Thông qua các sơ đồ kiến trúc và câu hỏi tương tác, diễn giả chỉ ra rằng việc sử dụng Multi-AZ, Elastic Load Balancing và Auto Scaling chưa đủ để đảm bảo hệ thống luôn có tính sẵn sàng cao.

#### Multi-AZ Architecture và Static Stability

Kiến trúc Multi-AZ phân phối tài nguyên trên nhiều Availability Zone nhằm giảm sự phụ thuộc vào một khu vực hạ tầng duy nhất.

Tuy nhiên, khi một AZ gặp sự cố, những AZ còn lại phải có đủ năng lực xử lý lưu lượng. Nếu hệ thống phụ thuộc hoàn toàn vào việc khởi tạo tài nguyên mới trong thời điểm xảy ra sự cố, dịch vụ vẫn có thể bị gián đoạn.

Nguyên tắc Static Stability hướng đến việc chuẩn bị sẵn năng lực dự phòng để hệ thống có thể tiếp tục hoạt động mà không phụ thuộc quá nhiều vào các thao tác của Control Plane trong thời điểm xảy ra lỗi.

#### Các chỉ số đánh giá khả năng phục hồi

| Chỉ số | Ý nghĩa |
| --- | --- |
| Availability | Tỷ lệ thời gian hệ thống có khả năng cung cấp dịch vụ |
| RTO | Thời gian mục tiêu để khôi phục dịch vụ sau sự cố |
| RPO | Mức mất dữ liệu tối đa có thể chấp nhận được, tính theo thời gian |
| SLO | Mục tiêu chất lượng dịch vụ có thể đo lường |

Những chỉ số này là cơ sở để xác định yêu cầu dự phòng, chiến lược phục hồi và mức đầu tư phù hợp cho hệ thống.

#### Gray Failure và Health Check

Gray Failure là tình trạng một thành phần gặp lỗi nhưng cơ chế giám sát vẫn có thể ghi nhận trạng thái hoạt động bình thường.

Một ví dụ được đưa ra là Application Load Balancer có Health Check Matcher chấp nhận mã HTTP từ 200 đến 499. Khi đó, những phản hồi như 401, 403 hoặc 404 vẫn có thể được đánh giá là thành công, mặc dù người dùng không thể sử dụng chức năng mong muốn.

Tình huống này cho thấy việc giám sát cần dựa trên nhiều chỉ số, bao gồm tỷ lệ yêu cầu thành công, độ trễ và trải nghiệm thực tế của người dùng.

#### Kiểm thử và ứng phó với sự cố Availability Zone

AWS FIS được giới thiệu thông qua kịch bản AZ Availability: Power Interruption nhằm đánh giá khả năng chống chịu của kiến trúc Multi-AZ.

Bên cạnh đó, Amazon Application Recovery Controller (ARC) Zonal Shift được đề cập như một cơ chế hỗ trợ chuyển lưu lượng ra khỏi Availability Zone gặp sự cố đối với các tài nguyên được hỗ trợ.

Những giải pháp này giúp làm rõ tầm quan trọng của việc chủ động kiểm thử, chuẩn bị năng lực dự phòng và xây dựng quy trình ứng phó trước khi sự cố thực tế xảy ra.

### 3.5. Hoạt động tương tác và kết nối cộng đồng

Bên cạnh các phiên chia sẻ chuyên môn, sự kiện còn tổ chức hoạt động tương tác thông qua trò chơi trả lời câu hỏi trên nền tảng do đội ngũ FCAJ phát triển.

Theo bài tổng kết của ban tổ chức, gần 200 sinh viên đã cùng tham gia thử thách trả lời câu hỏi để hoàn thành mục tiêu chung.

Hoạt động giúp củng cố kiến thức CloudOps, tạo không khí học tập tích cực và khuyến khích tinh thần phối hợp giữa những người tham dự.

## 4. Kiến thức và kinh nghiệm thu nhận

Sự kiện mang đến nhiều góc nhìn thực tế về quá trình vận hành hệ thống Cloud, từ xây dựng hạ tầng, kiểm thử đến quản lý sự cố.

Những kiến thức nổi bật bao gồm:

- Hiểu vai trò của Shift-Left Security trong việc phát hiện sớm các vấn đề bảo mật.
- Phân biệt các chiến lược Rolling, Blue/Green và Canary Deployment.
- Hiểu cách kết hợp Backstage, Terraform, IAM và CI/CD để xây dựng Self-Service Infrastructure.
- Tiếp cận phương pháp tự động tạo và thu hồi môi trường kiểm thử theo từng Pull Request.
- Hiểu quy trình Chaos Engineering và cách AWS FIS hỗ trợ kiểm thử khả năng chịu lỗi.
- Phân biệt VPC Peering và Transit Gateway trong kiến trúc mạng Multi-Account.
- Hiểu vai trò của Static Stability, Gray Failure, RTO, RPO và SLO trong thiết kế hệ thống có khả năng phục hồi.
- Nhận thức được tiềm năng ứng dụng AI vào quá trình phân tích và xử lý sự cố Cloud.

Đối với chuyên ngành Kỹ thuật dữ liệu, những kiến thức này có thể được vận dụng vào quá trình xây dựng và vận hành Data Pipeline, Data Lakehouse và các nền tảng phân tích dữ liệu.

Đặc biệt, việc tự động hóa triển khai, giám sát tài nguyên, kiểm soát quyền truy cập và kiểm thử khả năng phục hồi là những yếu tố cần thiết để nâng cao độ tin cậy của hệ thống dữ liệu trong môi trường thực tế.

## 5. Học hỏi từ các diễn giả và chuyên gia

Thông qua các tình huống được trình bày tại workshop, em có thêm góc nhìn về sự khác biệt giữa việc tìm hiểu từng dịch vụ AWS riêng lẻ và việc kết hợp nhiều dịch vụ để giải quyết một bài toán thực tế.

Các ví dụ về tự động hóa môi trường kiểm thử, kết nối mạng ngân hàng và sự cố Availability Zone cho thấy mỗi quyết định thiết kế đều cần cân nhắc nhiều yếu tố, từ hiệu năng, bảo mật đến chi phí và khả năng phục hồi.

Một lời khuyên đáng chú ý từ các diễn giả là chủ động ghi lại những thuật ngữ và công nghệ chưa hiểu để tiếp tục nghiên cứu sau sự kiện. Thay vì chỉ ghi nhớ cách sử dụng dịch vụ, người học cần tìm hiểu lý do lựa chọn kiến trúc và cách hệ thống phản ứng khi xảy ra lỗi.

Đây là phương pháp học tập phù hợp để từng bước phát triển từ kiến thức AWS nền tảng đến khả năng thiết kế và vận hành hệ thống hoàn chỉnh.

## 6. Bài học rút ra

Những nội dung tại sự kiện giúp em rút ra các bài học sau:

- Bảo mật cần được tích hợp ngay từ giai đoạn thiết kế và phát triển phần mềm.
- Tự động hóa không chỉ giúp tiết kiệm thời gian mà còn tăng tính nhất quán và giảm sai sót trong quá trình vận hành.
- Developer cần được trao quyền chủ động trong phạm vi các Guardrails đã được thiết lập.
- Khả năng chịu lỗi của hệ thống cần được kiểm chứng bằng thực nghiệm thay vì chỉ dựa trên thiết kế lý thuyết.
- Việc triển khai Multi-AZ cần đi kèm với năng lực dự phòng, cơ chế giám sát và chiến lược phục hồi phù hợp.
- Kiến trúc mạng cần được lựa chọn dựa trên quy mô, yêu cầu bảo mật và tổng chi phí sở hữu.
- AI có thể hỗ trợ tự động hóa CloudOps nhưng vẫn cần cơ chế kiểm soát quyền hạn và sự giám sát của con người.
- Quá trình học Cloud cần kết hợp kiến thức nền tảng, thực hành workshop và nghiên cứu các tình huống doanh nghiệp.

Sự kiện giúp em mở rộng góc nhìn từ việc xây dựng hệ thống đến việc đảm bảo hệ thống có thể vận hành ổn định, an toàn và hiệu quả trong suốt vòng đời sử dụng.

## 7. Hình ảnh minh chứng

![Event 3](../../../images/4-EventParticipated/Event3/01.jpg)
*Hình 1. Sự kiện Cloud Mastery x FCAJ – CloudOps.*

![Event 3](../../../images/4-EventParticipated/Event3/02.jpg)
*Hình 2. Phiên chia sẻ From Secure Code to Safe Release.*

![Event 3](../../../images/4-EventParticipated/Event3/03.jpg)
*Hình 3. Tự động hóa vận hành hệ thống Cloud.*

![Event 3](../../../images/4-EventParticipated/Event3/04.jpg)
*Hình 4. Kiến trúc mạng VPC Peering và Transit Gateway.*

![Event 3](../../../images/4-EventParticipated/Event3/07.jpg)
*Hình 5. Hình ảnh tập thể tại sự kiện.*
![Event 3](../../../images/4-EventParticipated/Event3/05.png)