---
title: "Tạo và cấu hình API Gateway"
weight: 1
chapter: false
pre: "<b>5.7.1. </b>"
---

<!-- MEM 1 -->

Trong **Amazon API Gateway**, chọn **Create API** cho từng loại API cần triển khai.

### 1. HTTP API {#http-api}

HTTP API cung cấp điểm truy cập giữa Frontend và các Lambda xử lý nghiệp vụ. Ghi lại ID/Stage để các thành phần dùng đúng endpoint.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 1:** Đã ghi nhận HTTP API lostlink-http-api, API ID 7xkx679s4k, stage $default tại Sydney. Cần xác nhận Invoke URL hiện tại, Integration và Routes đang hoạt động.
{{< /lostlink-warning >}}

1. Lựa chọn HTTP API.
2. Nhập API name.
3. Cấu hình Integration ban đầu nếu cần. **🟨 Cần đối chiếu thực tế.**
4. Cấu hình Stage. **🟨 Cần đối chiếu thực tế.**
5. Tạo HTTP API.
6. Kiểm tra API ID. **🟨 Cần đối chiếu thực tế.**

API đã từng được tạo; chưa xác nhận toàn bộ Routes đã hoạt động. ID và URL của lab mới sẽ do AWS cấp.

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| API name | `lostlink-http-api` |
| API ID (lịch sử) | `7xkx679s4k` |
| Stage (lịch sử) | `$default` |
| Region | `ap-southeast-2` |
| Invoke URL / Routes / Integration | **🟨 CẦN XÁC MINH** |

### 2. WebSocket API {#websocket}

<!-- MEM 2 -->

WebSocket được đưa vào thiết kế để hỗ trợ luồng thông báo kết quả đối sánh. Chỉ thực hiện các bước này nếu nhóm thực sự sử dụng WebSocket.

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Toàn bộ WebSocket API chưa xác minh: API name/ID, Region, stage, endpoint, Route selection expression, Route keys, connection storage, Lambda integrations, cơ chế auth và quyền gửi thông báo. Không mặc định JWT HTTP API áp dụng cho WebSocket.
{{< /lostlink-warning >}}

1. Lựa chọn WebSocket API.
2. Nhập API name.
3. Cấu hình Route selection expression.
4. Thiết lập các Routes theo mã nguồn triển khai.
5. Chọn Stage, xem lại cấu hình và tạo WebSocket API.

Không áp dụng JWT Authorizer của HTTP API một cách mặc định cho WebSocket. Chưa ghi nhận dịch vụ SNS/SES hay cơ chế thông báo khác.

| Thông số | Giá trị đã ghi nhận / cần bổ sung |
| --- | --- |
| WebSocket API name, ID, Region | **🟨 CẦN XÁC MINH** |
| Route selection expression / Stage | **🟨 CẦN XÁC MINH** |
| WebSocket URL / Route keys | **🟨 CẦN XÁC MINH** |
| Connection storage, auth, Lambda, notification | **🟨 CẦN XÁC MINH** |

### 3. Lambda Integrations {#integrations}

{{< lostlink-warning >}}
🟨 **CẦN XÁC MINH – MEM 2:** Thiếu danh sách Route thật, HTTP Method/Path, WebSocket Route Key, tên Lambda và kiểu xác thực từng Route. Các route minh họa trước không phải inventory thực tế.
{{< /lostlink-warning >}}

1. Lựa chọn HTTP API hoặc WebSocket API.
2. Truy cập Integrations.
3. Kiểm tra Integration hiện có. Nếu chưa có, tạo Lambda Integration và chọn đúng Function theo mã Backend.

### 4. Routes {#routes}

Bản hướng dẫn cũ có danh sách /reports, /upload, /search, /matches dưới dạng ví dụ. Không xem đây là danh sách route thực tế. Cần lấy danh sách chính xác từ API Gateway và mã Backend.

1. Truy cập Routes.
2. Cấu hình HTTP Method và Resource Path hoặc WebSocket Route Key.
3. Gắn Integration cho Route.
4. Lặp lại đối với các Routes còn lại.
5. Kiểm tra danh sách Routes và Integrations.

#### Danh sách route thực tế cần bổ sung

| Loại API | Method/Route key | Resource Path | Lambda Integration | Authorization |
| --- | --- | --- | --- | --- |
| HTTP API | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** |
| WebSocket API | **🟨 CẦN XÁC MINH** | — | **🟨 CẦN XÁC MINH** | **🟨 CẦN XÁC MINH** |

### 5. Stage {#stage}

1. Kiểm tra Stage của từng API. Trước khi mở quyền truy cập, cấu hình [xác thực ở mục 5.7.2](../5.7.2-authentication-cors/) cho các HTTP Routes cần bảo vệ và cho `$connect` nếu dùng WebSocket.
2. Nếu Stage không tự động triển khai, chọn **Deploy API** sau khi cập nhật Routes, Integrations và xác thực. Kiểm tra bản triển khai trên đúng Stage.
3. Lưu Invoke URL. **🟨 Cần đối chiếu thực tế.**
4. Nếu đã triển khai WebSocket, lưu WebSocket Endpoint của Stage. Kiểm thử kết nối, ngắt kết nối, gửi và nhận thông báo theo [mục 5.9.3](../../5.9-monitoring-and-testing/5.9.3-functional-testing/).

### Hình ảnh minh chứng cần bổ sung

> **Chèn hình: HTTP API và Stage**

<!-- ![HTTP API và Stage](/images/5-workshop/5.7.1/evidence-01.png) -->

> **Chèn hình: Create WebSocket API**

<!-- ![Create WebSocket API](/images/5-workshop/5.7.1/websocket-evidence-01.png) -->

> **Chèn hình: WebSocket routes và Stage**

<!-- ![WebSocket routes và Stage](/images/5-workshop/5.7.1/websocket-evidence-02.png) -->

> **Chèn hình: Danh sách Lambda Integrations**

<!-- ![Danh sách Lambda Integrations](/images/5-workshop/5.7.1/routes-evidence-01.png) -->

> **Chèn hình: Danh sách API Routes**

<!-- ![Danh sách API Routes](/images/5-workshop/5.7.1/routes-evidence-02.png) -->
