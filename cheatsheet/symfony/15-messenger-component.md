# 15. Messenger Component

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#305** (`Mid-level`) — Mục đích chính của component Messenger trong Symfony là gì?
- **#306** (`Mid-level`) — Làm thế nào để định nghĩa một tin nhắn trong Symfony Messenger?
- **#307** (`Mid-level`) — Làm thế nào để tạo một handler để xử lý tin nhắn trong Symfony Messenger?
- **#308** (`Mid-level`) — Cần inject interface nào để dispatch một message trong Symfony Messenger?
- **#309** (`Mid-level`) — Envelope là gì trong ngữ cảnh của Symfony Messenger?
- **#310** (`Mid-level`) — Những loại transport nào có sẵn mặc định trong Symfony Messenger?
- **#311** (`Mid-level`) — Làm thế nào để cấu hình một message được xử lý bất đồng bộ?
- **#312** (`Mid-level`) — Lệnh nào được dùng để tiêu thụ message từ một transport?
- **#313** (`Mid-level`) — Vai trò của một middleware trong Symfony Messenger là gì?
- **#314** (`Mid-level`) — Làm thế nào để cấu hình chiến lược retry cho các message bị lỗi?
- **#315** (`Mid-level`) — Failure transport là gì và làm thế nào để cấu hình nó?
- **#316** (`Mid-level`) — Làm thế nào để xử lý các message thất bại được lưu trong failure transport?
- **#317** (`Mid-level`) — Làm thế nào để thêm một custom stamp vào message khi dispatch?
- **#318** (`Mid-level`) — Nên dùng stamp nào để trì hoãn việc xử lý message đến một thời điểm sau?
- **#319** (`Mid-level`) — Làm thế nào để cấu hình nhiều message bus trong Symfony Messenger?
- **#320** (`Mid-level`) — Làm thế nào để lấy kết quả của handler sau khi dispatch một message đồng bộ?
- **#321** (`Mid-level`) — Middleware nào chịu trách nhiệm quản lý transaction Doctrine trong Messenger?
- **#322** (`Mid-level`) — Làm thế nào để cho phép một message được xử lý bởi nhiều handler?
- **#323** (`Mid-level`) — Làm thế nào để serialize message cho một transport bên ngoài như RabbitMQ?
- **#324** (`Mid-level`) — Làm thế nào để tạo một middleware tùy chỉnh cho Symfony Messenger?
- **#325** (`Mid-level`) — Làm thế nào để sử dụng DispatchAfterCurrentBusStamp nhằm đảm bảo thứ tự xử lý?
- **#326** (`Mid-level`) — Làm thế nào để giám sát và theo dõi các worker Messenger trong môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #305. Mục đích chính của component Messenger trong Symfony là gì?
**Mức độ:** `Mid-level`

Component Messenger cho phép dispatch tin nhắn đến các handler, theo cách đồng bộ hoặc bất đồng bộ thông qua các transport như RabbitMQ, Redis hoặc Doctrine. Nó giúp xây dựng các kiến trúc tách rời bằng cách tách việc phát tin nhắn khỏi việc xử lý, cải thiện khả năng mở rộng và bảo trì của ứng dụng.

### #306. Làm thế nào để định nghĩa một tin nhắn trong Symfony Messenger?
**Mức độ:** `Mid-level`

Một tin nhắn trong Symfony Messenger đơn giản chỉ là một lớp PHP thuần (POPO) chứa dữ liệu cần thiết cho việc xử lý. Không cần interface hay lớp cha nào. Quy ước là đặt tên tin nhắn với hậu tố mô tả như Notification hoặc Command, và làm cho chúng immutable bằng các thuộc tính readonly để đảm bảo tính toàn vẹn của dữ liệu.

### #307. Làm thế nào để tạo một handler để xử lý tin nhắn trong Symfony Messenger?
**Mức độ:** `Mid-level`

Một handler là một lớp với phương thức __invoke() nhận tin nhắn làm tham số. Attribute #[AsMessageHandler] tự động đăng ký handler. Symfony phát hiện loại tin nhắn cần xử lý thông qua type-hint của tham số. Cách tiếp cận này sử dụng autowiring và tránh mọi cấu hình thủ công trong services.yaml.

### #308. Cần inject interface nào để dispatch một message trong Symfony Messenger?
**Mức độ:** `Mid-level`

Interface MessageBusInterface là điểm vào để dispatch các message. Nó cung cấp phương thức dispatch() nhận một message và trả về một Envelope. Symfony cung cấp một implementation mặc định định tuyến message đến các handler phù hợp thông qua chuỗi middleware đã được cấu hình.

### #309. Envelope là gì trong ngữ cảnh của Symfony Messenger?
**Mức độ:** `Mid-level`

Envelope là một wrapper bao quanh message, mang theo metadata gọi là stamps. Các stamps này chứa thông tin như transport được sử dụng, số lần retry, độ trễ retry hoặc dữ liệu tùy chỉnh. Envelope tách biệt message nghiệp vụ khỏi các mối quan tâm kỹ thuật về định tuyến và xử lý.

### #310. Những loại transport nào có sẵn mặc định trong Symfony Messenger?
**Mức độ:** `Mid-level`

Symfony Messenger hỗ trợ nhiều transport: sync:// cho xử lý đồng bộ (không có queue), doctrine:// để sử dụng một bảng cơ sở dữ liệu, amqp:// cho RabbitMQ, redis:// cho Redis Streams, và in-memory:// cho việc kiểm thử. Mỗi transport có những ưu điểm riêng về hiệu năng, tính bền vững và sự dễ dàng trong cấu hình.

### #311. Làm thế nào để cấu hình một message được xử lý bất đồng bộ?
**Mức độ:** `Mid-level`

Để làm cho một message trở nên bất đồng bộ, hãy cấu hình routing trong messenger.yaml bằng cách liên kết lớp message với một transport cụ thể. Theo mặc định, các message được xử lý đồng bộ. Routing có thể dùng FQCN của message hoặc một pattern wildcard để định tuyến nhiều message đến cùng một transport.

### #312. Lệnh nào được dùng để tiêu thụ message từ một transport?
**Mức độ:** `Mid-level`

Lệnh messenger:consume khởi động một worker lắng nghe một hoặc nhiều transport và xử lý các message đang chờ. Nó nhận các tùy chọn như --limit để giới hạn số message được xử lý, --time-limit để dừng sau một khoảng thời gian và --memory-limit để tránh rò rỉ bộ nhớ bằng cách khởi động lại worker.

### #313. Vai trò của một middleware trong Symfony Messenger là gì?
**Mức độ:** `Mid-level`

Các middleware tạo thành một chuỗi trách nhiệm chặn mỗi message trước và sau khi được handler xử lý. Chúng cho phép thêm các hành vi xuyên suốt như logging, validation, giao dịch cơ sở dữ liệu hoặc xử lý lỗi. Thứ tự middleware trong cấu hình quyết định thứ tự thực thi.

### #314. Làm thế nào để cấu hình chiến lược retry cho các message bị lỗi?
**Mức độ:** `Mid-level`

Chiến lược retry được cấu hình trong messenger.yaml ở cấp transport với các tùy chọn retry_strategy. Bạn có thể đặt max_retries cho số lần thử tối đa, delay cho độ trễ ban đầu giữa các lần retry và multiplier để tăng độ trễ đó theo cấp số nhân. service_id cho phép sử dụng một chiến lược tùy chỉnh.

### #315. Failure transport là gì và làm thế nào để cấu hình nó?
**Mức độ:** `Mid-level`

Failure transport là một transport đặc biệt nơi các message đã cạn kiệt mọi lần thử retry được gửi đến. Nó giữ lại các message này để phân tích về sau thay vì mất chúng vĩnh viễn. Việc cấu hình được thực hiện bằng tùy chọn failure_transport ở cấp toàn cục hoặc cho từng transport trong messenger.yaml.

### #316. Làm thế nào để xử lý các message thất bại được lưu trong failure transport?
**Mức độ:** `Mid-level`

Lệnh messenger:failed:show liệt kê các message thất bại cùng với chi tiết của chúng. Lệnh messenger:failed:retry cho phép thử lại một hoặc nhiều message. Lệnh messenger:failed:remove xóa vĩnh viễn một message. Các lệnh này chấp nhận ID của message hoặc tùy chọn --all để xử lý tất cả message cùng một lúc.

### #317. Làm thế nào để thêm một custom stamp vào message khi dispatch?
**Mức độ:** `Mid-level`

Stamp được thêm vào bằng cách truyền một mảng stamp làm đối số thứ hai cho dispatch(), hoặc bằng cách tạo Envelope thủ công với Envelope::wrap(). Một custom stamp phải triển khai StampInterface. Stamp cho phép truyền metadata như correlation ID, timestamp hoặc thông tin về độ ưu tiên.

### #318. Nên dùng stamp nào để trì hoãn việc xử lý message đến một thời điểm sau?
**Mức độ:** `Mid-level`

DelayStamp trì hoãn việc xử lý message một số mili giây. Đối với một ngày cụ thể, cần tính độ trễ tính bằng mili giây cho đến ngày đó. Transport phải hỗ trợ message bị trì hoãn thì stamp này mới có hiệu lực. Các transport doctrine và amqp hỗ trợ tính năng này.

### #319. Làm thế nào để cấu hình nhiều message bus trong Symfony Messenger?
**Mức độ:** `Mid-level`

Có thể định nghĩa nhiều bus trong messenger.yaml dưới key buses. Mỗi bus có tập middleware riêng. Theo quy ước, command.bus được dùng cho các command CQRS, query.bus cho query và event.bus cho event. Việc inject được thực hiện qua tên service hoặc attribute #[Target].

### #320. Làm thế nào để lấy kết quả của handler sau khi dispatch một message đồng bộ?
**Mức độ:** `Mid-level`

Envelope được trả về bởi dispatch() chứa một HandledStamp cho mỗi handler đã xử lý message. Phương thức last() trên collection stamps trả về HandledStamp cuối cùng, và getResult() trả về giá trị mà handler trả về. Cách tiếp cận này hữu ích cho mẫu Query trong CQRS.

### #321. Middleware nào chịu trách nhiệm quản lý transaction Doctrine trong Messenger?
**Mức độ:** `Mid-level`

DoctrineTransactionMiddleware bao bọc việc xử lý handler trong một transaction Doctrine. Nếu handler thành công, transaction được commit. Nếu một exception được ném ra, transaction sẽ được rollback. Middleware này đảm bảo tính nhất quán dữ liệu khi xử lý các message làm thay đổi cơ sở dữ liệu.

### #322. Làm thế nào để cho phép một message được xử lý bởi nhiều handler?
**Mức độ:** `Mid-level`

Theo mặc định, Symfony Messenger cho phép nhiều handler xử lý cùng một message. Mỗi handler có type-hint message sẽ được tự động gọi. Tùy chọn handles trên attribute #[AsMessageHandler] chỉ định message nếu type-hint không đủ. Các handler được thực thi theo thứ tự ưu tiên đã định nghĩa.

### #323. Làm thế nào để serialize message cho một transport bên ngoài như RabbitMQ?
**Mức độ:** `Mid-level`

Mặc định Symfony dùng PhpSerializer sử dụng serialize()/unserialize() của PHP. Đối với các transport bên ngoài giao tiếp với các hệ thống khác, Symfony Serializer có thể được cấu hình với định dạng JSON hoặc XML. Tùy chọn serializer trên transport chỉ định service serialize sẽ sử dụng.

### #324. Làm thế nào để tạo một middleware tùy chỉnh cho Symfony Messenger?
**Mức độ:** `Mid-level`

Một middleware phải triển khai MiddlewareInterface với phương thức handle() nhận Envelope và một MiddlewareHandlerInterface để chuyển sang middleware tiếp theo. Middleware có thể sửa đổi Envelope, thêm stamp, ghi log hoặc ngắt chuỗi. Việc đăng ký được thực hiện thông qua tag messenger.middleware.

### #325. Làm thế nào để sử dụng DispatchAfterCurrentBusStamp nhằm đảm bảo thứ tự xử lý?
**Mức độ:** `Mid-level`

DispatchAfterCurrentBusStamp trì hoãn việc dispatch một message cho đến khi handler hiện tại hoàn thành thành công. Nếu handler chính thất bại, các message bị trì hoãn sẽ không được dispatch. Điều này đảm bảo tính nhất quán giao dịch và tránh gửi thông báo trước khi thao tác chính được xác nhận.

### #326. Làm thế nào để giám sát và theo dõi các worker Messenger trong môi trường production?
**Mức độ:** `Mid-level`

Trong môi trường production, hãy dùng Supervisor hoặc systemd để giữ cho các worker luôn chạy và khởi động lại khi gặp sự cố. Lệnh messenger:consume chấp nhận --time-limit, --memory-limit và --limit để kiểm soát vòng đời của worker. Thành phần Lock giúp ngăn việc xử lý trùng lặp trên nhiều worker.
