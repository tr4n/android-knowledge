# 24. Microservices

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#488** (`Senior`) — Sự khác biệt chính giữa kiến trúc monolithic và kiến trúc microservices là gì?
- **#489** (`Senior`) — Vai trò chính của service discovery trong kiến trúc microservices là gì?
- **#490** (`Senior`) — Trong kiến trúc microservices, pattern nào quản lý tính nhất quán của dữ liệu phân tán mà không cần giao dịch ACID?
- **#491** (`Senior`) — Thư viện Go nào thường được dùng để triển khai service discovery với Consul?
- **#492** (`Senior`) — Sự khác biệt chính giữa giao tiếp đồng bộ (REST/gRPC) và bất đồng bộ (messaging) giữa các microservices là gì?
- **#493** (`Senior`) — Package Go chuẩn nào được khuyến nghị để triển khai một client gRPC có hỗ trợ context và timeout?
- **#494** (`Senior`) — Thư viện Go nào phổ biến để triển khai giao tiếp bất đồng bộ với RabbitMQ?
- **#495** (`Senior`) — Trong kiến trúc event-driven với Kafka, lợi ích chính của consumer group là gì?
- **#496** (`Senior`) — Vai trò chính của API Gateway trong kiến trúc microservices là gì?
- **#497** (`Senior`) — Pattern nào bảo vệ một microservice khỏi các lỗi dây chuyền khi một service phụ thuộc không khả dụng?
- **#498** (`Senior`) — Thư viện Go nào phổ biến để triển khai Circuit Breaker pattern?
- **#499** (`Senior`) — Lợi ích chính của Bulkhead pattern trong kiến trúc microservices là gì?
- **#500** (`Senior`) — Trong bối cảnh observability, sự khác biệt giữa logs, metrics và traces là gì?
- **#501** (`Senior`) — Thư viện Go nào được khuyến nghị để triển khai structured logging?
- **#502** (`Senior`) — Những trường nào là thiết yếu trong log có cấu trúc để dễ dàng gỡ lỗi trong production?
- **#503** (`Senior`) — Làm thế nào để truyền traceID qua nhiều microservices trong Go?
- **#504** (`Senior`) — Sự khác biệt giữa metric RED và USE để giám sát microservices là gì?
- **#505** (`Senior`) — Thư viện Go nào là chuẩn để expose metric ở định dạng Prometheus?
- **#506** (`Senior`) — Loại metric Prometheus nào phù hợp để đo độ trễ của request HTTP?
- **#507** (`Senior`) — Làm thế nào để triển khai rate limiting theo từng người dùng trong API Gateway bằng Go?
- **#508** (`Senior`) — Thư viện Go nào phổ biến để triển khai distributed tracing tương thích với OpenTelemetry?
- **#509** (`Senior`) — Làm thế nào để triển khai một health check endpoint trong một microservice Go?
- **#510** (`Senior`) — Chiến lược triển khai nào giảm thiểu rủi ro khi triển khai một microservice lên production?
- **#511** (`Senior`) — Trong Kubernetes, sự khác biệt giữa Deployment và StatefulSet cho microservices là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #488. Sự khác biệt chính giữa kiến trúc monolithic và kiến trúc microservices là gì?
**Mức độ:** `Senior`

Trong kiến trúc microservices, ứng dụng được phân tách thành các service độc lập có thể được phát triển, triển khai và mở rộng riêng biệt, khác với monolith nơi toàn bộ code nằm trong một tiến trình duy nhất. Mỗi microservice có database riêng và giao tiếp qua API. Điều này cho phép khả năng mở rộng, khả năng phục hồi và tính linh hoạt công nghệ tốt hơn, nhưng đưa vào độ phức tạp vận hành cao hơn.

### #489. Vai trò chính của service discovery trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

service discovery cho phép các service định vị lẫn nhau một cách động mà không cần cấu hình hardcoded. Các service đăng ký với một registry (Consul, etcd, Eureka) bằng địa chỉ IP và port của chúng. Client truy vấn registry để lấy các instance khả dụng. Điều này tạo điều kiện cho horizontal scaling, triển khai liên tục và khả năng phục hồi khi một instance gặp sự cố.

### #490. Trong kiến trúc microservices, pattern nào quản lý tính nhất quán của dữ liệu phân tán mà không cần giao dịch ACID?
**Mức độ:** `Senior`

Saga pattern quản lý tính nhất quán của dữ liệu phân tán thông qua một chuỗi các giao dịch cục bộ. Mỗi service thực thi giao dịch của mình và phát hành một event. Nếu một bước thất bại, các giao dịch bù trừ sẽ hoàn tác các thay đổi trước đó. Việc triển khai có thể được orchestrate (điều phối trung tâm) hoặc choreograph (event pub/sub). Điều này đảm bảo eventual consistency mà không cần distributed lock.

### #491. Thư viện Go nào thường được dùng để triển khai service discovery với Consul?
**Mức độ:** `Senior`

Thư viện github.com/hashicorp/consul/api là thư viện chính thức để tương tác với Consul trong Go. Nó cho phép đăng ký service, hủy đăng ký, thực hiện health check và khám phá các service khác. Nó cung cấp một API đơn giản để tạo client Consul và quản lý vòng đời service. Lựa chọn thay thế: go-micro cũng bao gồm một abstraction cho Consul.

### #492. Sự khác biệt chính giữa giao tiếp đồng bộ (REST/gRPC) và bất đồng bộ (messaging) giữa các microservices là gì?
**Mức độ:** `Senior`

Giao tiếp đồng bộ chặn client trong khi chờ phản hồi từ server, tạo ra sự ràng buộc thời gian mạnh. Giao tiếp bất đồng bộ qua message queue (RabbitMQ, Kafka) tách rời các service: bên gửi phát hành một message và tiếp tục mà không chờ. Bất đồng bộ cải thiện khả năng phục hồi (retry tự động, dead letter queue) và khả năng mở rộng, nhưng đưa vào độ phức tạp gỡ lỗi và eventual consistency.

### #493. Package Go chuẩn nào được khuyến nghị để triển khai một client gRPC có hỗ trợ context và timeout?
**Mức độ:** `Senior`

Package google.golang.org/grpc là thư viện chính thức cho gRPC trong Go. Để triển khai một client với timeout, dùng grpc.Dial() để tạo kết nối và truyền context.WithTimeout() vào các phương thức RPC. Package này hỗ trợ interceptor cho logging, retry và metrics. Luôn đóng kết nối bằng conn.Close() để tránh rò rỉ tài nguyên.

### #494. Thư viện Go nào phổ biến để triển khai giao tiếp bất đồng bộ với RabbitMQ?
**Mức độ:** `Senior`

Thư viện github.com/streadway/amqp (hiện là github.com/rabbitmq/amqp091-go) là thư viện chuẩn để tương tác với RabbitMQ trong Go. Nó triển khai giao thức AMQP 0.9.1 và cho phép publish/consume message, quản lý exchange, queue và binding. Nó hỗ trợ publisher confirm, ACK thủ công và dead letter queue để tăng khả năng phục hồi.

### #495. Trong kiến trúc event-driven với Kafka, lợi ích chính của consumer group là gì?
**Mức độ:** `Senior`

Consumer group cho phép song song hóa việc xử lý message bằng cách phân phối các partition giữa nhiều consumer. Kafka đảm bảo rằng một partition chỉ được tiêu thụ bởi một consumer duy nhất trong nhóm, cho phép horizontal scaling mà không nhân đôi message. Nếu một consumer gặp sự cố, Kafka tự động gán lại các partition của nó. Điều này cải thiện throughput và khả năng phục hồi mà không cần độ phức tạp ứng dụng.

### #496. Vai trò chính của API Gateway trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

API Gateway tập trung tất cả các điểm vào của client và định tuyến request đến các microservices phù hợp. Nó xử lý xác thực, phân quyền, rate limiting, biến đổi request/response và tổng hợp dữ liệu. Điều này đơn giản hóa client (một điểm vào duy nhất), cải thiện bảo mật và cho phép sửa đổi microservices mà không ảnh hưởng đến client. Ví dụ: Kong, Traefik, AWS API Gateway.

### #497. Pattern nào bảo vệ một microservice khỏi các lỗi dây chuyền khi một service phụ thuộc không khả dụng?
**Mức độ:** `Senior`

Circuit Breaker pattern giám sát các lệnh gọi đến một service phụ thuộc. Sau các lần thất bại liên tiếp, circuit mở và các lệnh gọi thất bại ngay lập tức mà không chờ timeout. Sau một khoảng thời gian, circuit chuyển sang half-open để kiểm tra xem service đã phục hồi chưa. Điều này ngăn cạn kiệt thread và lan truyền lỗi. Triển khai Go: github.com/sony/gobreaker.

### #498. Thư viện Go nào phổ biến để triển khai Circuit Breaker pattern?
**Mức độ:** `Senior`

Thư viện github.com/sony/gobreaker là một triển khai Circuit Breaker mạnh mẽ trong Go. Nó cho phép cấu hình ngưỡng thất bại, timeout, độ trễ phục hồi và cung cấp các metric (thành công, thất bại, trạng thái). Nó tuân theo pattern cổ điển với ba trạng thái: Closed, Open, Half-Open. Lựa chọn thay thế: github.com/afex/hystrix-go (lấy cảm hứng từ Netflix Hystrix).

### #499. Lợi ích chính của Bulkhead pattern trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

Bulkhead pattern cô lập tài nguyên (thread, kết nối, bộ nhớ) theo chức năng hoặc service phụ thuộc. Nếu một service chậm tiêu thụ hết tài nguyên được cấp, nó không ảnh hưởng đến các chức năng khác. Lấy cảm hứng từ các khoang kín nước của tàu, điều này giới hạn blast radius của một sự cố. Triển khai: các connection pool riêng biệt, goroutine giới hạn theo chức năng, semaphore.

### #500. Trong bối cảnh observability, sự khác biệt giữa logs, metrics và traces là gì?
**Mức độ:** `Senior`

Logs là các sự kiện văn bản có timestamp (lỗi, debug). Metrics là các phép đo số được tổng hợp theo thời gian (độ trễ p99, QPS, CPU). Distributed traces theo dõi một request qua nhiều service với ngữ cảnh (traceID, spanID). Cùng nhau, chúng tạo thành ba trụ cột của observability. Logs: hiểu điều gì đã xảy ra. Metrics: hiểu hiệu năng. Traces: hiểu thời gian được tiêu tốn ở đâu.

### #501. Thư viện Go nào được khuyến nghị để triển khai structured logging?
**Mức độ:** `Senior`

Các thư viện github.com/uber-go/zap và github.com/rs/zerolog là hiệu năng nhất cho structured logging. Chúng cho phép ghi log các trường có cấu trúc (JSON) với kiểu mạnh, giúp dễ dàng lập chỉ mục và tìm kiếm trong các hệ thống như Elasticsearch. Zap cực kỳ nhanh với zero-allocation. Zerolog có một API mượt mà. Lựa chọn thay thế chuẩn: log/slog từ Go 1.21.

### #502. Những trường nào là thiết yếu trong log có cấu trúc để dễ dàng gỡ lỗi trong production?
**Mức độ:** `Senior`

Các trường thiết yếu là: timestamp (thời gian chính xác), level (ERROR, WARN, INFO), service (tên microservice), traceID (để tương quan các log của một request phân tán), message (mô tả rõ ràng), error (stack trace nếu lỗi), userID hoặc requestID (ngữ cảnh nghiệp vụ). Thêm hostname, phiên bản service và environment (prod/staging) giúp lọc. TraceID rất quan trọng để theo dõi một request qua nhiều service.

### #503. Làm thế nào để truyền traceID qua nhiều microservices trong Go?
**Mức độ:** `Senior`

traceID phải được truyền qua các header HTTP (X-Trace-Id, X-Request-Id) hoặc metadata gRPC. Ở phía server, trích xuất traceID từ header và inject vào context.Context bằng context.WithValue(). Tất cả các lệnh gọi downstream truyền context này. Ở phía client, lấy traceID từ context và thêm vào các header đi ra. Các thư viện OpenTelemetry và Jaeger xử lý điều này tự động với propagator.

### #504. Sự khác biệt giữa metric RED và USE để giám sát microservices là gì?
**Mức độ:** `Senior`

RED (Rate, Errors, Duration) tập trung vào request: tốc độ request/s, tỷ lệ lỗi và thời lượng (độ trễ p50/p95/p99). Lý tưởng để giám sát các service hướng request (API). USE (Utilization, Saturation, Errors) tập trung vào tài nguyên: mức sử dụng CPU/bộ nhớ, độ bão hòa (queue depth) và lỗi. Lý tưởng để giám sát hạ tầng. RED = góc nhìn người dùng, USE = góc nhìn hệ thống.

### #505. Thư viện Go nào là chuẩn để expose metric ở định dạng Prometheus?
**Mức độ:** `Senior`

Thư viện github.com/prometheus/client_golang là thư viện Prometheus chính thức cho Go. Nó cho phép tạo metric (Counter, Gauge, Histogram, Summary), expose chúng qua HTTP với promhttp.Handler() trên /metrics. Nó hỗ trợ label để định chiều cho metric. Dùng prometheus.MustRegister() để đăng ký metric khi khởi động. Metric được Prometheus thu thập tự động.

### #506. Loại metric Prometheus nào phù hợp để đo độ trễ của request HTTP?
**Mức độ:** `Senior`

Histogram là loại được khuyến nghị cho độ trễ vì nó tự động tính các percentile (p50, p95, p99) và tổng count. Nó tạo các bucket được định nghĩa trước (0.1s, 0.5s, 1s, 5s) cho phân phối. Summary cũng tính percentile nhưng ở phía client (tốn kém hơn). Tránh Gauge (tức thời) và Counter (đơn điệu). Histogram cho phép Prometheus tính percentile trên nhiều instance được tổng hợp.

### #507. Làm thế nào để triển khai rate limiting theo từng người dùng trong API Gateway bằng Go?
**Mức độ:** `Senior`

Dùng một map[userID]*rate.Limiter với package golang.org/x/time/rate. Với mỗi request, trích xuất userID (JWT, header), lấy hoặc tạo limiter của nó bằng rate.NewLimiter(rate.Limit(10), 10) cho 10 req/s. Gọi limiter.Allow() trước khi xử lý request. Thêm mutex cho map hoặc dùng sync.Map. Đối với phân tán: dùng Redis với INCR và EXPIRE cho các bộ đếm theo cửa sổ thời gian.

### #508. Thư viện Go nào phổ biến để triển khai distributed tracing tương thích với OpenTelemetry?
**Mức độ:** `Senior`

Thư viện go.opentelemetry.io/otel là chuẩn cho distributed tracing trong Go. Nó triển khai chuẩn OpenTelemetry (kế thừa OpenTracing và OpenCensus). Nó cho phép tạo span, truyền ngữ cảnh, tự động instrument HTTP/gRPC và export tới Jaeger, Zipkin hoặc các backend cloud. Dùng otel.Tracer() để tạo span với SpanContext cho việc truyền.

### #509. Làm thế nào để triển khai một health check endpoint trong một microservice Go?
**Mức độ:** `Senior`

Tạo một endpoint /health hoặc /healthz trả về 200 OK nếu service hoạt động. Kiểm tra các phụ thuộc quan trọng: database.Ping(), Redis.Ping(), kết nối message broker. Đối với Kubernetes, triển khai /readiness (sẵn sàng nhận lưu lượng) và /liveness (tiến trình còn sống). Readiness thất bại nếu phụ thuộc lỗi, liveness thất bại nếu deadlock. Dùng timeout ngắn (1-2 giây) để không chặn Kubernetes.

### #510. Chiến lược triển khai nào giảm thiểu rủi ro khi triển khai một microservice lên production?
**Mức độ:** `Senior`

Triển khai Blue-Green triển khai phiên bản mới (Green) song song với phiên bản cũ (Blue). Sau khi kiểm thử, lưu lượng chuyển ngay sang Green. Rollback nhanh bằng cách chuyển lại Blue. Triển khai Canary gửi 5-10% lưu lượng tới phiên bản mới, rồi tăng dần nếu metric tốt. Canary phát hiện bug nhanh với tác động hạn chế. Kubernetes hỗ trợ các chiến lược này với Deployment và Service.

### #511. Trong Kubernetes, sự khác biệt giữa Deployment và StatefulSet cho microservices là gì?
**Mức độ:** `Senior`

Deployment quản lý các pod stateless có thể thay thế với tên ngẫu nhiên, horizontal scaling đơn giản và rollout/rollback dễ dàng. Lý tưởng cho các API stateless. StatefulSet quản lý các pod stateful với danh tính ổn định (pod-0, pod-1), mạng bền vững và volume có thứ tự. Cần thiết cho database, Kafka, Zookeeper. StatefulSet đảm bảo thứ tự khởi động/tắt và tính bền vững của dữ liệu. Dùng Deployment theo mặc định trừ khi cần trạng thái.
