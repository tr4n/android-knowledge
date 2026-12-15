# 28. Real-time & WebSockets

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#565** (`Senior`) — Giao thức nào được Symfony khuyến nghị để triển khai các tính năng thời gian thực?
- **#566** (`Senior`) — Sự khác biệt chính giữa WebSockets và Server-Sent Events (SSE) là gì?
- **#567** (`Senior`) — Bundle Symfony nào cho phép tích hợp Mercure vào một ứng dụng?
- **#568** (`Senior`) — Làm thế nào để publish một tin nhắn đến một topic Mercure từ controller Symfony?
- **#569** (`Senior`) — Chức năng của JWT trong xác thực Mercure cho các topic riêng tư là gì?
- **#570** (`Senior`) — Một máy khách JavaScript đăng ký một topic Mercure như thế nào?
- **#571** (`Senior`) — Mercure mang lại lợi thế gì so với WebSockets khi triển khai trong môi trường production?
- **#572** (`Senior`) — Làm thế nào để cấu hình một topic riêng tư trong Mercure với Symfony?
- **#573** (`Senior`) — Cấu trúc của một tin nhắn Server-Sent Events (SSE) là gì?
- **#574** (`Senior`) — Làm thế nào để xử lý kết nối lại tự động với SSE khi mất kết nối?
- **#575** (`Senior`) — Làm thế nào để tích hợp Mercure với Symfony Messenger để publish update bất đồng bộ?
- **#576** (`Senior`) — Thư viện PHP nào cho phép triển khai một máy chủ WebSocket trong ứng dụng Symfony?
- **#577** (`Senior`) — Làm thế nào để bảo mật các topic Mercure để chỉ người dùng được ủy quyền mới có thể đăng ký?
- **#578** (`Senior`) — Lợi thế của việc sử dụng hub Mercure Caddy so với binary standalone là gì?
- **#579** (`Senior`) — Làm thế nào để kiểm thử các tính năng Mercure trong các bài kiểm thử chức năng của Symfony?
- **#580** (`Senior`) — Làm thế nào để triển khai thông báo push web với Symfony và Mercure?
- **#581** (`Senior`) — Làm thế nào để mở rộng theo chiều ngang một ứng dụng sử dụng Mercure với nhiều instance?
- **#582** (`Senior`) — Nên áp dụng chiến lược nào để xử lý các tin nhắn bị bỏ lỡ trong khi máy khách bị ngắt kết nối tạm thời?

---

## Câu hỏi & Câu trả lời nhanh

### #565. Giao thức nào được Symfony khuyến nghị để triển khai các tính năng thời gian thực?
**Mức độ:** `Senior`

Mercure là giao thức được Symfony chính thức khuyến nghị cho các tính năng thời gian thực. Được phát triển bởi Kévin Dunglas (người tạo ra API Platform), Mercure dựa trên Server-Sent Events (SSE) và cung cấp tích hợp native với Symfony thông qua bundle symfony/mercure. Nó cho phép giao tiếp một chiều từ máy chủ đến máy khách hiệu quả với khả năng tự động kết nối lại.

### #566. Sự khác biệt chính giữa WebSockets và Server-Sent Events (SSE) là gì?
**Mức độ:** `Senior`

WebSockets thiết lập kết nối hai chiều full-duplex cho phép cả máy khách và máy chủ gửi tin nhắn bất cứ lúc nào. SSE là một chiều: chỉ máy chủ mới có thể gửi dữ liệu đến máy khách. SSE sử dụng HTTP chuẩn (dễ triển khai phía sau proxy hơn), trong khi WebSockets sử dụng một giao thức riêng biệt sau lần handshake ban đầu.

### #567. Bundle Symfony nào cho phép tích hợp Mercure vào một ứng dụng?
**Mức độ:** `Senior`

Bundle symfony/mercure-bundle cung cấp tích hợp chính thức của Mercure với Symfony. Nó tự động cấu hình service HubInterface để publish update và tạo các URL đăng ký. Bundle được cài đặt qua Composer và yêu cầu một hub Mercure bên ngoài (Caddy với module Mercure hoặc binary Mercure standalone).

### #568. Làm thế nào để publish một tin nhắn đến một topic Mercure từ controller Symfony?
**Mức độ:** `Senior`

Để publish một tin nhắn Mercure, hãy inject service HubInterface và tạo một đối tượng Update với topic (URI) và dữ liệu (thường là JSON). Phương thức publish() của hub sau đó gửi tin nhắn đến tất cả các máy khách đã đăng ký topic đó. Topic là một URI xác định kênh giao tiếp.

### #569. Chức năng của JWT trong xác thực Mercure cho các topic riêng tư là gì?
**Mức độ:** `Senior`

Mercure sử dụng JSON Web Token (JWT) để cấp quyền truy cập vào các topic riêng tư. JWT chứa các claim mercure với danh sách các topic mà máy khách có thể đăng ký (subscribe) hoặc publish. Máy chủ Symfony tạo JWT được ký bằng khóa bí mật chia sẻ với hub Mercure để xác thực các quyền.

### #570. Một máy khách JavaScript đăng ký một topic Mercure như thế nào?
**Mức độ:** `Senior`

Máy khách sử dụng API EventSource native của trình duyệt với URL hub Mercure và topic làm tham số. EventSource tự động xử lý kết nối SSE, kết nối lại khi thất bại và phân tích sự kiện. Đối với các topic riêng tư, JWT được truyền qua cookie hoặc header Authorization.

### #571. Mercure mang lại lợi thế gì so với WebSockets khi triển khai trong môi trường production?
**Mức độ:** `Senior`

Mercure sử dụng HTTP chuẩn (qua SSE), khiến nó tương thích với các proxy HTTP, load balancer và CDN hiện có mà không cần cấu hình đặc biệt. WebSockets thường yêu cầu cấu hình proxy cụ thể để duy trì kết nối liên tục và có thể bị chặn bởi một số tường lửa doanh nghiệp.

### #572. Làm thế nào để cấu hình một topic riêng tư trong Mercure với Symfony?
**Mức độ:** `Senior`

Một topic riêng tư được định nghĩa bằng cách truyền true cho tham số private khi tạo Update. Symfony sau đó tự động tạo một JWT với các claim phù hợp. Máy khách phải xuất trình một JWT hợp lệ chứa topic trong các claim subscribe để nhận tin nhắn từ topic riêng tư.

### #573. Cấu trúc của một tin nhắn Server-Sent Events (SSE) là gì?
**Mức độ:** `Senior`

Một tin nhắn SSE sử dụng định dạng văn bản đơn giản với các trường có tiền tố: data: cho nội dung, event: cho loại sự kiện, id: cho định danh (dùng để tiếp tục), retry: cho độ trễ kết nối lại. Mỗi tin nhắn được phân tách bằng một dòng trống. Content-Type là text/event-stream.

### #574. Làm thế nào để xử lý kết nối lại tự động với SSE khi mất kết nối?
**Mức độ:** `Senior`

EventSource xử lý kết nối lại tự động một cách native. Máy chủ có thể gửi trường id: với mỗi tin nhắn để xác định cái cuối cùng đã nhận. Khi kết nối lại, trình duyệt gửi header Last-Event-ID cho phép máy chủ tiếp tục từ điểm chính xác. Độ trễ kết nối lại có thể cấu hình qua retry:.

### #575. Làm thế nào để tích hợp Mercure với Symfony Messenger để publish update bất đồng bộ?
**Mức độ:** `Senior`

Có thể tạo một tin nhắn Messenger chuyên dụng chứa dữ liệu Update Mercure. Một handler bất đồng bộ sau đó xử lý tin nhắn này và publish đến hub Mercure. Cách tiếp cận này tách biệt logic nghiệp vụ khỏi việc publish thời gian thực và cho phép xử lý lỗi publish thông qua các retry của Messenger.

### #576. Thư viện PHP nào cho phép triển khai một máy chủ WebSocket trong ứng dụng Symfony?
**Mức độ:** `Senior`

Ratchet là thư viện PHP phổ biến nhất để triển khai máy chủ WebSocket. Nó sử dụng ReactPHP cho vòng lặp sự kiện bất đồng bộ. Việc tích hợp với Symfony yêu cầu tạo một máy chủ riêng biệt với tiến trình PHP-FPM cổ điển, vì WebSocket yêu cầu các kết nối liên tục không tương thích với mô hình request/response.

### #577. Làm thế nào để bảo mật các topic Mercure để chỉ người dùng được ủy quyền mới có thể đăng ký?
**Mức độ:** `Senior`

Bảo mật được thực hiện thông qua các JWT chứa claim mercure.subscribe liệt kê các topic được ủy quyền. Symfony tạo JWT này ở phía máy chủ sau khi xác minh quyền của người dùng (qua Voter hoặc biểu thức bảo mật). JWT được truyền đến máy khách, máy khách xuất trình nó cho hub Mercure để chứng minh quyền của mình.

### #578. Lợi thế của việc sử dụng hub Mercure Caddy so với binary standalone là gì?
**Mức độ:** `Senior`

Caddy với module Mercure tích hợp cung cấp HTTPS tự động qua Let's Encrypt, reverse proxy tích hợp sẵn, nén và quản lý chứng chỉ mà không cần cấu hình. Binary standalone yêu cầu cấu hình thủ công TLS và một reverse proxy riêng. Caddy đơn giản hóa đáng kể việc triển khai production.

### #579. Làm thế nào để kiểm thử các tính năng Mercure trong các bài kiểm thử chức năng của Symfony?
**Mức độ:** `Senior`

Bundle Mercure cung cấp một HubInterface có thể mock. Trong kiểm thử, hub thực có thể được thay thế bằng một stub thu thập các Update đã publish mà không cần kết nối mạng. Điều này cho phép xác minh rằng các tin nhắn đúng được publish đến các topic đúng với dữ liệu đúng, mà không cần phụ thuộc bên ngoài.

### #580. Làm thế nào để triển khai thông báo push web với Symfony và Mercure?
**Mức độ:** `Senior`

Mercure cho phép gửi thông báo push native qua Service Worker. Máy chủ publish một Update với loại tin nhắn phù hợp. Service Worker phía máy khách đăng ký hub và hiển thị thông báo qua API Notifications của trình duyệt. Điều này hoạt động ngay cả khi tab đã đóng nếu Service Worker đang hoạt động.

### #581. Làm thế nào để mở rộng theo chiều ngang một ứng dụng sử dụng Mercure với nhiều instance?
**Mức độ:** `Senior`

Hub Mercure là điểm publish trung tâm. Tất cả các instance Symfony publish đến cùng một hub Mercure, hub này phân phối đến các máy khách. Để đảm bảo tính sẵn sàng cao của chính hub, Mercure hỗ trợ phân cụm qua Redis hoặc PostgreSQL làm backend để lưu trữ các đăng ký và tin nhắn.

### #582. Nên áp dụng chiến lược nào để xử lý các tin nhắn bị bỏ lỡ trong khi máy khách bị ngắt kết nối tạm thời?
**Mức độ:** `Senior`

Mercure hỗ trợ đối chiếu qua Last-Event-ID. Máy chủ có thể lưu trữ các tin nhắn gần đây và gửi lại cho máy khách khi kết nối lại. Về phía ứng dụng, kết hợp với một endpoint đồng bộ hóa cho phép máy khách lấy lại toàn bộ trạng thái nếu quá nhiều tin nhắn bị bỏ lỡ (vượt quá buffer lưu giữ).
