# 27. Microservices với Symfony

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#543** (`Senior`) — API Gateway trong kiến trúc microservices là gì?
- **#544** (`Senior`) — Pattern nào cho phép quản lý distributed transactions trên nhiều microservices mà không cần global locking?
- **#545** (`Senior`) — Symfony Messenger hỗ trợ giao tiếp bất đồng bộ giữa các microservices như thế nào?
- **#546** (`Senior`) — Pattern Circuit Breaker là gì và làm thế nào để triển khai nó với Symfony?
- **#547** (`Senior`) — Ưu điểm chính của mẫu Database per Service trong kiến trúc microservices là gì?
- **#548** (`Senior`) — Làm thế nào để triển khai service discovery trong môi trường microservices Symfony?
- **#549** (`Senior`) — Sự khác biệt giữa orchestration và choreography trong mẫu Saga là gì?
- **#550** (`Senior`) — Eventual consistency là gì và tại sao nó phổ biến trong microservices?
- **#551** (`Senior`) — Symfony HttpClient xử lý timeout và retry cho các lời gọi giữa các service như thế nào?
- **#552** (`Senior`) — Service Mesh đóng vai trò gì trong kiến trúc microservices?
- **#553** (`Senior`) — Làm thế nào để triển khai mẫu CQRS trong bối cảnh microservices Symfony?
- **#554** (`Senior`) — Vai trò của mẫu Bulkhead trong khả năng phục hồi của microservices là gì?
- **#555** (`Senior`) — Làm thế nào để xử lý distributed tracing trong kiến trúc microservices Symfony?
- **#556** (`Senior`) — Mẫu Strangler Fig là gì và làm thế nào để áp dụng nó vào việc di chuyển sang microservices?
- **#557** (`Senior`) — Làm thế nào để quản lý secret và cấu hình trong môi trường microservices Symfony?
- **#558** (`Senior`) — Lợi ích của việc sử dụng hợp đồng API (API contracts) giữa các microservices là gì?
- **#559** (`Senior`) — Làm thế nào để triển khai mẫu Event Sourcing với Symfony trong ngữ cảnh microservices?
- **#560** (`Senior`) — Nên áp dụng chiến lược nào để đánh phiên bản API trong kiến trúc microservices?
- **#561** (`Senior`) — Làm thế nào để xử lý xác thực và phân quyền giữa các microservice Symfony?
- **#562** (`Senior`) — Vai trò của pattern Sidecar trong kiến trúc microservice được container hóa là gì?
- **#563** (`Senior`) — Làm thế nào để triển khai một health check hiệu quả cho một microservice Symfony?
- **#564** (`Senior`) — Nên ưu tiên phương pháp nào để triển khai microservice Symfony: blue-green hay canary?

---

## Câu hỏi & Câu trả lời nhanh

### #543. API Gateway trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

API Gateway là một điểm vào duy nhất cho mọi yêu cầu từ client đến các microservices. Nó hoạt động như một reverse proxy định tuyến các yêu cầu đến đúng dịch vụ, xử lý xác thực, rate limiting, caching và tổng hợp phản hồi. Trong hệ sinh thái Symfony, các giải pháp như Kong, Traefik hoặc các triển khai tùy chỉnh với Symfony có thể đóng vai trò Gateway.

### #544. Pattern nào cho phép quản lý distributed transactions trên nhiều microservices mà không cần global locking?
**Mức độ:** `Senior`

Pattern Saga quản lý distributed transactions bằng cách phân rã chúng thành một chuỗi các giao dịch cục bộ. Mỗi dịch vụ thực thi giao dịch cục bộ của mình và phát ra một sự kiện để kích hoạt giao dịch tiếp theo. Khi thất bại, các compensating transactions được thực thi để hoàn tác các thay đổi. Pattern này tránh được các khóa phân tán và cải thiện tính khả dụng.

### #545. Symfony Messenger hỗ trợ giao tiếp bất đồng bộ giữa các microservices như thế nào?
**Mức độ:** `Senior`

Symfony Messenger cho phép gửi thông điệp đến các transport bên ngoài như RabbitMQ, Amazon SQS hoặc Redis. Mỗi microservice có thể phát thông điệp lên một bus và các dịch vụ khác tiêu thụ chúng một cách bất đồng bộ. Thông điệp được tuần tự hóa (JSON, Protobuf) và có thể vượt qua ranh giới dịch vụ, cho phép liên kết lỏng.

### #546. Pattern Circuit Breaker là gì và làm thế nào để triển khai nó với Symfony?
**Mức độ:** `Senior`

Circuit Breaker bảo vệ một dịch vụ khỏi các lệnh gọi lặp lại tới một dịch vụ đang gặp sự cố. Sau khi vượt ngưỡng lỗi, mạch sẽ mở (open) và trả về lỗi ngay lập tức mà không thực hiện lệnh gọi. Sau một khoảng timeout, nó chuyển sang trạng thái half-open để kiểm tra xem dịch vụ đã phục hồi chưa. Với Symfony, các bundle như GuzzleBundle hoặc các thư viện như php-circuit-breaker cho phép triển khai điều này.

### #547. Ưu điểm chính của mẫu Database per Service trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

Mẫu Database per Service đảm bảo tính tự chủ và tách rời của từng microservice. Mỗi service sở hữu cơ sở dữ liệu riêng, chỉ có thể truy cập thông qua API của nó. Điều này cho phép mỗi nhóm chọn công nghệ lưu trữ phù hợp (PostgreSQL, MongoDB, Redis), phát triển độc lập và tránh các phụ thuộc về schema giữa các service.

### #548. Làm thế nào để triển khai service discovery trong môi trường microservices Symfony?
**Mức độ:** `Senior`

service discovery cho phép các microservices định vị lẫn nhau một cách động. Với Docker và Kubernetes, DNS nội bộ phân giải tên service. Các công cụ như Consul hoặc etcd cung cấp một service registry với health check. Về phía Symfony, HttpClient có thể được cấu hình với các base URI động lấy từ các registry này hoặc qua biến môi trường.

### #549. Sự khác biệt giữa orchestration và choreography trong mẫu Saga là gì?
**Mức độ:** `Senior`

Trong orchestration, một orchestrator trung tâm điều khiển luồng và cho từng service biết khi nào thực thi giao dịch của nó. Trong choreography, mỗi service phản ứng với các event từ các service khác mà không cần bộ điều phối trung tâm. Orchestration mang lại khả năng quan sát tốt hơn nhưng tạo ra một điểm lỗi duy nhất (single point of failure). Choreography phân tán hơn nhưng khó debug hơn.

### #550. Eventual consistency là gì và tại sao nó phổ biến trong microservices?
**Mức độ:** `Senior`

Eventual consistency có nghĩa là dữ liệu giữa các service không được đồng bộ ngay lập tức mà hội tụ về một trạng thái nhất quán sau một độ trễ nhất định. Trong microservices, các giao dịch ACID phân tán rất tốn kém và làm giảm khả năng sẵn sàng. Eventual consistency thông qua event cho phép tách rời mạnh mẽ trong khi vẫn đảm bảo dữ liệu cuối cùng trở nên nhất quán.

### #551. Symfony HttpClient xử lý timeout và retry cho các lời gọi giữa các service như thế nào?
**Mức độ:** `Senior`

Symfony HttpClient cho phép cấu hình timeout thông qua các tùy chọn timeout và max_duration. Đối với retry, có thể dùng RetryableHttpClient để bọc client tiêu chuẩn và thử lại các yêu cầu thất bại theo một chiến lược có thể cấu hình (exponential backoff, các mã HTTP cần thử lại). Các cơ chế này rất cần thiết cho khả năng phục hồi của giao tiếp giữa các service.

### #552. Service Mesh đóng vai trò gì trong kiến trúc microservices?
**Mức độ:** `Senior`

Một Service Mesh như Istio hoặc Linkerd quản lý giao tiếp giữa các dịch vụ một cách minh bạch thông qua các sidecar proxy. Nó cung cấp load balancing, mTLS, khả năng quan sát (tracing, metrics), circuit breaking và traffic management mà không cần sửa đổi mã ứng dụng. Đây là một lớp hạ tầng trừu tượng hóa các vấn đề mạng khỏi các nhà phát triển.

### #553. Làm thế nào để triển khai mẫu CQRS trong bối cảnh microservices Symfony?
**Mức độ:** `Senior`

CQRS (Command Query Responsibility Segregation) tách biệt các thao tác đọc và ghi. Với Symfony, Messenger có thể định tuyến các Command đến các handler thay đổi trạng thái, trong khi các Query sử dụng các repository được tối ưu cho việc đọc. Các sự kiện đồng bộ hóa các mô hình đọc. Sự tách biệt này cho phép mở rộng quy mô đọc và ghi một cách độc lập.

### #554. Vai trò của mẫu Bulkhead trong khả năng phục hồi của microservices là gì?
**Mức độ:** `Senior`

Mẫu Bulkhead cô lập tài nguyên giữa các thành phần khác nhau để ngăn một lỗi lan rộng. Giống như các khoang của một con tàu, nó giới hạn tác động của sự cố vào một phần của hệ thống. Điều này có thể là các connection pool riêng biệt, các thread pool riêng hoặc các instance chuyên dụng cho các loại yêu cầu khác nhau.

### #555. Làm thế nào để xử lý distributed tracing trong kiến trúc microservices Symfony?
**Mức độ:** `Senior`

Distributed tracing theo dõi một yêu cầu qua tất cả các dịch vụ. Một ID tương quan (trace ID) được lan truyền qua các header HTTP. Các công cụ như Jaeger, Zipkin hoặc OpenTelemetry thu thập các span từ mỗi dịch vụ. Với Symfony, các bundle như SentryBundle hoặc các tích hợp OpenTelemetry cho phép tự động instrument mã nguồn.

### #556. Mẫu Strangler Fig là gì và làm thế nào để áp dụng nó vào việc di chuyển sang microservices?
**Mức độ:** `Senior`

Mẫu Strangler Fig cho phép di chuyển dần dần từ một monolith sang microservices. Một proxy (thường là API Gateway) định tuyến các yêu cầu đến monolith hoặc các dịch vụ mới dựa trên các tính năng đã được di chuyển. Theo thời gian, ngày càng nhiều lưu lượng được hướng đến microservices cho đến khi monolith được thay thế hoàn toàn.

### #557. Làm thế nào để quản lý secret và cấu hình trong môi trường microservices Symfony?
**Mức độ:** `Senior`

Secret không bao giờ được nằm trong code. Symfony hỗ trợ biến môi trường, secret được mã hóa (Symfony Secrets) và tích hợp với các công cụ như HashiCorp Vault hoặc AWS Secrets Manager. Kubernetes cũng cung cấp Secrets và ConfigMaps riêng. Việc inject thông qua biến môi trường cho phép cấu hình khác nhau cho từng môi trường.

### #558. Lợi ích của việc sử dụng hợp đồng API (API contracts) giữa các microservices là gì?
**Mức độ:** `Senior`

Hợp đồng API (OpenAPI, Protocol Buffers, JSON Schema) định nghĩa chính thức các giao diện giữa các service. Chúng cho phép xác thực tính tương thích trước khi triển khai, tạo client và tài liệu, và phát hiện breaking changes. Consumer-Driven Contract Testing (ví dụ: Pact) xác minh rằng producer đáp ứng kỳ vọng của consumer.

### #559. Làm thế nào để triển khai mẫu Event Sourcing với Symfony trong ngữ cảnh microservices?
**Mức độ:** `Senior`

Event Sourcing lưu trữ tất cả các thay đổi trạng thái dưới dạng event bất biến thay vì trạng thái cuối cùng. Với Symfony, Messenger có thể dispatch các event và các thư viện như Broadway hoặc Prooph cung cấp hạ tầng. Trạng thái được tái dựng bằng cách replay các event. Mẫu này giúp dễ dàng kiểm toán, gỡ lỗi và đồng bộ hóa giữa các microservices.

### #560. Nên áp dụng chiến lược nào để đánh phiên bản API trong kiến trúc microservices?
**Mức độ:** `Senior`

Việc đánh phiên bản API cho phép phát triển các giao diện mà không làm hỏng các client hiện có. Các chiến lược phổ biến bao gồm: URL path (/v1/, /v2/), header (Accept-Version), query parameter. Thực hành tốt nhất là hỗ trợ nhiều phiên bản đồng thời trong giai đoạn chuyển tiếp và sử dụng semantic versioning để chỉ ra các breaking changes.

### #561. Làm thế nào để xử lý xác thực và phân quyền giữa các microservice Symfony?
**Mức độ:** `Senior`

API Gateway thường tập trung hóa việc xác thực và lan truyền danh tính qua JWT hoặc header. Đối với giao tiếp nội bộ, có thể dùng mTLS (mutual TLS) hoặc service token. Symfony Security có thể xác thực JWT và trích xuất các vai trò. Việc phân quyền có thể được tập trung hóa (policy server như OPA) hoặc phân tán trong từng service.

### #562. Vai trò của pattern Sidecar trong kiến trúc microservice được container hóa là gì?
**Mức độ:** `Senior`

Pattern Sidecar triển khai một container phụ trợ bên cạnh container ứng dụng chính trong cùng một pod Kubernetes. Sidecar này xử lý các mối quan tâm xuyên suốt như logging, monitoring, bảo mật mạng (Envoy proxy trong Istio) hoặc đồng bộ hóa config. Nó cô lập các tính năng này mà không cần sửa đổi mã ứng dụng Symfony.

### #563. Làm thế nào để triển khai một health check hiệu quả cho một microservice Symfony?
**Mức độ:** `Senior`

Một endpoint health check (/health hoặc /healthz) cho phép các orchestrator như Kubernetes xác minh trạng thái của service. Nó nên kiểm tra các phụ thuộc quan trọng (cơ sở dữ liệu, cache, các service bên ngoài) và trả về trạng thái nhanh chóng. Symfony có thể expose endpoint này thông qua một controller riêng hoặc dùng các bundle như liip/monitor-bundle.

### #564. Nên ưu tiên phương pháp nào để triển khai microservice Symfony: blue-green hay canary?
**Mức độ:** `Senior`

Blue-green duy trì hai môi trường giống hệt nhau và chuyển toàn bộ lưu lượng cùng một lúc sau khi xác thực. Canary triển khai dần dần đến một tỷ lệ nhỏ người dùng để phát hiện vấn đề trước khi rollout toàn bộ. Canary an toàn hơn cho các microservice quan trọng vì nó giới hạn tác động của lỗi. Lựa chọn phụ thuộc vào mức độ quan trọng và khả năng rollback.
