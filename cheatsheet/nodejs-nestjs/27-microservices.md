# 27. Microservices

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 30
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#559** (`Senior`) — Modular monolith là gì?
- **#560** (`Senior`) — Sự khác biệt chính giữa monolith và microservices là gì?
- **#561** (`Senior`) — Message pattern trong NestJS Microservices là gì?
- **#562** (`Senior`) — Vai trò của transporter trong NestJS Microservices là gì?
- **#563** (`Senior`) — Sự khác biệt giữa @MessagePattern() và @EventPattern() là gì?
- **#564** (`Senior`) — Làm thế nào để tạo một microservice NestJS với transporter TCP?
- **#565** (`Senior`) — Nên chọn transporter nào cho hệ thống yêu cầu đảm bảo giao tin nhắn?
- **#566** (`Senior`) — Kafka là gì và khi nào nên dùng nó?
- **#567** (`Senior`) — Sự khác biệt giữa Redis pub/sub và RabbitMQ là gì?
- **#568** (`Senior`) — NATS là gì và ưu điểm của nó là gì?
- **#569** (`Senior`) — Khi nào nên ưu tiên giao tiếp đồng bộ giữa các microservices?
- **#570** (`Senior`) — Kiến trúc event-driven là gì và ưu điểm của nó là gì?
- **#571** (`Senior`) — CQRS (Command Query Responsibility Segregation) là gì?
- **#572** (`Senior`) — Event Sourcing là gì?
- **#573** (`Senior`) — Một client NestJS giao tiếp với microservice như thế nào?
- **#574** (`Senior`) — Hybrid application trong NestJS là gì?
- **#575** (`Senior`) — Làm thế nào để xử lý lỗi trong giao tiếp giữa các microservices?
- **#576** (`Senior`) — Eventual consistency trong microservices là gì?
- **#577** (`Senior`) — API Gateway là gì và vai trò của nó là gì?
- **#578** (`Senior`) — Làm thế nào để xử lý xác thực trong kiến trúc microservices?
- **#579** (`Senior`) — Saga pattern cho các transaction phân tán là gì?
- **#580** (`Senior`) — Circuit Breaker pattern là gì và tại sao nên dùng nó?
- **#581** (`Senior`) — Làm thế nào để xử lý service discovery?
- **#582** (`Senior`) — Database per Service pattern là gì?
- **#583** (`Senior`) — Làm thế nào để triển khai monitoring và observability trong microservices?
- **#584** (`Senior`) — Outbox pattern để đảm bảo tính nhất quán giữa DB và tin nhắn là gì?
- **#585** (`Senior`) — Sự khác biệt giữa orchestration và choreography trong Saga là gì?
- **#586** (`Senior`) — Strangler Fig pattern để di chuyển sang microservices là gì?
- **#587** (`Senior`) — Làm thế nào để xử lý versioning API trong kiến trúc microservices?
- **#588** (`Senior`) — Khi nào KHÔNG nên sử dụng kiến trúc microservices?

---

## Câu hỏi & Câu trả lời nhanh

### #559. Modular monolith là gì?
**Mức độ:** `Senior`

Modular monolith là một ứng dụng được deploy như một đơn vị duy nhất nhưng được cấu trúc thành các module được tách rời mạnh mẽ với các boundaries rõ ràng. Khác với monolith cổ điển nơi mọi thứ trộn lẫn, modular monolith tổ chức code thành các module độc lập giao tiếp qua các interface được định nghĩa rõ ràng. Cách tiếp cận này kết hợp sự đơn giản của monolith (deploy duy nhất, transaction ACID đơn giản) với khả năng bảo trì của microservices (tách biệt trách nhiệm, boundaries rõ ràng).

### #560. Sự khác biệt chính giữa monolith và microservices là gì?
**Mức độ:** `Senior`

Sự khác biệt chính nằm ở deployment và tính độc lập: monolith được deploy như một đơn vị duy nhất nơi tất cả thành phần chia sẻ cùng một process và database, trong khi microservices là các service độc lập được deploy riêng biệt với database riêng. Monolith mang lại sự đơn giản và transaction ACID dễ dàng nhưng gặp vấn đề về khả năng mở rộng và bảo trì ở quy mô lớn. Microservices cho phép mở rộng độc lập và deploy tự chủ nhưng đưa vào sự phức tạp phân tán.

### #561. Message pattern trong NestJS Microservices là gì?
**Mức độ:** `Senior`

Message pattern trong NestJS định nghĩa chế độ giao tiếp giữa các microservices. Có hai loại chính: request-response (đồng bộ với phản hồi được mong đợi) và event-based (bất đồng bộ không chờ phản hồi). Decorator @MessagePattern() định nghĩa handler cho request-response, trong khi @EventPattern() xử lý các event bất đồng bộ. Việc chọn pattern phụ thuộc vào trường hợp sử dụng: request-response cho các thao tác cần phản hồi tức thì, event-based cho thông báo và eventual consistency.

### #562. Vai trò của transporter trong NestJS Microservices là gì?
**Mức độ:** `Senior`

Transporter định nghĩa tầng giao tiếp và giao thức được dùng để trao đổi tin nhắn giữa các microservices. NestJS hỗ trợ nhiều transporter: TCP (mặc định, nhanh nhưng coupled), Redis (pub/sub nhẹ), NATS (hiệu năng cao, cloud-native), RabbitMQ (message broker với đảm bảo giao hàng), Kafka (streaming phân tán cho khối lượng lớn). Lựa chọn phụ thuộc vào nhu cầu: TCP để bắt đầu, Redis/NATS cho sự đơn giản và hiệu năng, RabbitMQ cho độ tin cậy, Kafka cho event streaming quy mô lớn.

### #563. Sự khác biệt giữa @MessagePattern() và @EventPattern() là gì?
**Mức độ:** `Senior`

@MessagePattern() triển khai pattern request-response: client gửi một tin nhắn và chờ phản hồi đồng bộ, chặn cho đến khi nhận được. @EventPattern() triển khai pattern event-based: client phát ra một event mà không chờ phản hồi, cho phép giao tiếp bất đồng bộ được tách rời. Dùng @MessagePattern() cho các thao tác quan trọng cần xác nhận (vd: tạo user), và @EventPattern() cho thông báo và eventual consistency (vd: gửi email sau khi đăng ký).

### #564. Làm thế nào để tạo một microservice NestJS với transporter TCP?
**Mức độ:** `Senior`

Để tạo một microservice TCP, dùng createMicroservice() trong main.ts với transport Transport.TCP và chỉ định host/port. TCP là transporter mặc định của NestJS, mang lại sự đơn giản và hiệu năng để bắt đầu. Nó phù hợp với môi trường mà các service giao tiếp trực tiếp mà không cần broker bên ngoài. Cho production, nên dùng các transporter như NATS hoặc RabbitMQ cung cấp khả năng phục hồi, tách rời và khả năng mở rộng theo chiều ngang tốt hơn.

### #565. Nên chọn transporter nào cho hệ thống yêu cầu đảm bảo giao tin nhắn?
**Mức độ:** `Senior`

RabbitMQ là lựa chọn tốt nhất để đảm bảo giao tin nhắn nhờ các cơ chế acknowledgement, persistence và durable queue. Nó cung cấp delivery guarantee (at-least-once), tự động retry tin nhắn, dead letter queue cho tin nhắn thất bại, và persistence trên đĩa. Kafka cũng phù hợp cho event streaming với thời gian giữ có thể cấu hình. Tránh TCP (không đảm bảo), Redis (dễ mất trong bộ nhớ) và NATS cơ bản (at-most-once) cho các trường hợp quan trọng cần đảm bảo mạnh.

### #566. Kafka là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

Kafka là một nền tảng streaming phân tán được thiết kế để xử lý khối lượng event lớn với hiệu năng cao và lưu giữ durable. Nó lưu event trong các topic được phân vùng, cho phép replay, nhiều consumer và xử lý thời gian thực. Dùng Kafka cho event sourcing quy mô lớn, analytics thời gian thực, log phân tán và các hệ thống cần replay event. Cho giao tiếp request-response đơn giản hoặc khối lượng thấp, nên dùng RabbitMQ hoặc NATS nhẹ hơn và dễ vận hành hơn.

### #567. Sự khác biệt giữa Redis pub/sub và RabbitMQ là gì?
**Mức độ:** `Senior`

Redis pub/sub là một hệ thống messaging in-memory nhẹ cung cấp độ trễ thấp nhưng không đảm bảo giao hàng hay persistence: nếu không có subscriber kết nối, tin nhắn bị mất. RabbitMQ là một message broker hoàn chỉnh với queue bền vững, acknowledgement, đảm bảo giao hàng (at-least-once), dead letter queue và routing phức tạp. Dùng Redis pub/sub cho thông báo thời gian thực không quan trọng, RabbitMQ cho messaging đáng tin cậy với đảm bảo giao hàng và xử lý bất đồng bộ các tác vụ quan trọng.

### #568. NATS là gì và ưu điểm của nó là gì?
**Mức độ:** `Senior`

NATS là một hệ thống messaging cloud-native hiệu năng cao được thiết kế cho sự đơn giản và tốc độ. Nó cung cấp độ trễ cực thấp (dưới mili giây), dung lượng bộ nhớ nhỏ, triển khai đơn giản không cần cấu hình phức tạp, và hỗ trợ pub/sub, request-reply và queuing. NATS JetStream bổ sung persistence, exactly-once delivery và replay. Dùng NATS cho microservices cloud-native cần hiệu năng cao, độ trễ thấp và sự đơn giản trong vận hành. Nên dùng RabbitMQ cho routing phức tạp hoặc Kafka cho event sourcing quy mô lớn.

### #569. Khi nào nên ưu tiên giao tiếp đồng bộ giữa các microservices?
**Mức độ:** `Senior`

Giao tiếp đồng bộ (request-response) phù hợp khi client cần phản hồi tức thì để tiếp tục xử lý: xác thực dữ liệu, lấy thông tin quan trọng, các thao tác giao dịch cần xác nhận. Tuy nhiên, nó tạo ra sự ghép nối chặt và giảm khả năng phục hồi: nếu service đích bị down, bên gọi bị chặn. Nên dùng giao tiếp bất đồng bộ (event-driven) để tách rời, phục hồi và mở rộng, trừ khi phản hồi tức thì là thiết yếu cho quy trình nghiệp vụ.

### #570. Kiến trúc event-driven là gì và ưu điểm của nó là gì?
**Mức độ:** `Senior`

Kiến trúc event-driven dựa trên việc phát ra và tiêu thụ event: các service phát event khi trạng thái của chúng thay đổi, và các service khác phản ứng bất đồng bộ mà không ghép nối trực tiếp. Ưu điểm: tách rời mạnh (service độc lập), khả năng mở rộng (xử lý song song), khả năng phục hồi (service có thể down tạm thời), khả năng mở rộng (thêm consumer mới mà không sửa producer). Nhược điểm: độ phức tạp tăng (eventual consistency, debugging khó), cần hạ tầng messaging vững chắc (Kafka, RabbitMQ).

### #571. CQRS (Command Query Responsibility Segregation) là gì?
**Mức độ:** `Senior`

CQRS tách các thao tác ghi (command) và đọc (query) thành các mô hình riêng biệt, thường với các cơ sở dữ liệu khác nhau. Command sửa đổi trạng thái và phát event, query đọc từ một mô hình được tối ưu cho việc đọc. Ưu điểm: khả năng mở rộng độc lập (mở rộng read so với write), tối ưu cụ thể (index cho read, write đơn giản), bảo mật tốt hơn. Dùng CQRS cho các hệ thống phức tạp với nhiều đọc và ít ghi. Tránh dùng cho ứng dụng CRUD đơn giản nơi độ phức tạp không được biện minh.

### #572. Event Sourcing là gì?
**Mức độ:** `Senior`

Event Sourcing lưu trữ tất cả thay đổi trạng thái dưới dạng một chuỗi event bất biến thay vì chỉ lưu trạng thái hiện tại. Trạng thái hiện tại được tái tạo bằng cách phát lại các event từ đầu. Ưu điểm: audit trail đầy đủ, time travel (trạng thái tại bất kỳ thời điểm nào), debugging dễ hơn, replay cho analytics. Nhược điểm: độ phức tạp tăng, các truy vấn phức tạp cần projection/snapshot, lưu trữ tăng dần. Dùng cho các lĩnh vực cần khả năng truy vết mạnh (tài chính, pháp lý) hoặc analytics lịch sử. Thường kết hợp với CQRS.

### #573. Một client NestJS giao tiếp với microservice như thế nào?
**Mức độ:** `Senior`

Client dùng ClientProxy lấy qua @Inject() để gửi tin nhắn đến microservice. Hai phương thức chính: send() cho request-response (trả về Observable kèm phản hồi), emit() cho event-based (fire-and-forget, không phản hồi). ClientProxy phải được cấu hình với cùng transporter như microservice (TCP, Redis, NATS, v.v.). Dùng send() khi cần phản hồi, emit() cho thông báo bất đồng bộ. Kết hợp với các RxJS operator (timeout, retry, catchError) để xử lý lỗi và timeout.

### #574. Hybrid application trong NestJS là gì?
**Mức độ:** `Senior`

Một hybrid application kết hợp HTTP (REST API/GraphQL) và microservices trong cùng một ứng dụng NestJS. Nó có thể phục vụ các yêu cầu HTTP cổ điển trong khi lắng nghe tin nhắn microservices qua các transporter khác nhau. Tạo bằng app.connectMicroservice() sau createApplicationContext(). Hữu ích cho API Gateway lắng nghe event, hoặc ứng dụng vừa cung cấp API HTTP công khai vừa giao tiếp microservices nội bộ. Cho phép tái sử dụng cùng code, module và DI cho HTTP và messaging.

### #575. Làm thế nào để xử lý lỗi trong giao tiếp giữa các microservices?
**Mức độ:** `Senior`

Dùng các RxJS operator trên ClientProxy: catchError() để xử lý lỗi, timeout() để tránh chờ vô hạn, retry()/retryWhen() để tự động thử lại. Phía microservice, ném RpcException sẽ được truyền đến client. Triển khai circuit breaker pattern để tránh cascading failure. Ghi log lỗi với correlation ID để truy vết. Định nghĩa chiến lược fallback (giá trị mặc định, cache). Với event bất đồng bộ, dùng dead letter queue (DLQ) cho các tin nhắn thất bại cần điều tra thủ công.

### #576. Eventual consistency trong microservices là gì?
**Mức độ:** `Senior`

Eventual consistency nghĩa là dữ liệu ở các microservices khác nhau không nhất quán ngay lập tức nhưng trở nên nhất quán sau một độ trễ qua sự lan truyền event bất đồng bộ. Khác với strong consistency (transaction ACID tức thì của monolith), microservices chấp nhận sự không nhất quán tạm thời để có được khả năng mở rộng và tính sẵn sàng. Ví dụ: sau khi tạo user, service email có thể xử lý event vài giây sau. Đánh đổi của định lý CAP: ưu tiên Availability và Partition tolerance hơn Consistency tức thì.

### #577. API Gateway là gì và vai trò của nó là gì?
**Mức độ:** `Senior`

API Gateway là điểm vào duy nhất cho tất cả client bên ngoài, định tuyến các yêu cầu đến microservices phù hợp. Vai trò: routing và composition API, xác thực/phân quyền tập trung, rate limiting, caching, biến đổi request/response, tổng hợp dữ liệu từ nhiều service, quản lý phiên bản. Ưu điểm: đơn giản hóa phía client (một URL duy nhất), bảo mật tập trung, tách rời client-service. Triển khai: custom NestJS, Kong, AWS API Gateway. Tránh đặt quá nhiều logic nghiệp vụ (trở thành bottleneck).

### #578. Làm thế nào để xử lý xác thực trong kiến trúc microservices?
**Mức độ:** `Senior`

Hai cách tiếp cận chính: (1) Xác thực tập trung tại API Gateway xác thực JWT và truyền user context đến microservices qua header/metadata, hoặc (2) Mỗi microservice xác thực JWT độc lập với public key dùng chung. Cách (1) đơn giản và hiệu năng hơn (xác thực một lần), nhưng API Gateway trở thành điểm lỗi. Cách (2) cung cấp khả năng phục hồi tốt hơn nhưng xác thực lặp lại. Dùng JWT gọn, truyền user ID/role trong payload, refresh token cho bảo mật, và correlation ID cho truy vết.

### #579. Saga pattern cho các transaction phân tán là gì?
**Mức độ:** `Senior`

Saga pattern quản lý các transaction phân tán bằng cách phân tách chúng thành chuỗi các transaction cục bộ, mỗi cái có hành động bù trừ khi thất bại. Hai cách tiếp cận: Choreography (event phi tập trung, mỗi service lắng nghe và phản ứng) hoặc Orchestration (bộ điều phối trung tâm kiểm soát workflow). Khi thất bại, các bù trừ hoàn tác hiệu ứng của các bước trước. Dùng Saga khi cần transaction phân tán nhưng 2PC quá tốn kém. Độ phức tạp: quản lý bù trừ, eventual consistency, debugging khó. Ví dụ: đơn hàng e-commerce (đặt giữ kho, trừ tiền thẻ, tạo giao hàng).

### #580. Circuit Breaker pattern là gì và tại sao nên dùng nó?
**Mức độ:** `Senior`

Circuit Breaker bảo vệ hệ thống khỏi cascading failure bằng cách tạm dừng các lệnh gọi đến service bị lỗi. Ba trạng thái: Closed (bình thường, yêu cầu đi qua), Open (service down, yêu cầu thất bại ngay), Half-Open (kiểm tra xem service đã phục hồi chưa). Sau ngưỡng lỗi, chuyển sang Open trong thời gian timeout, rồi Half-Open để kiểm tra. Tránh làm quá tải service bị lỗi, giảm độ trễ (fail fast), cải thiện khả năng phục hồi tổng thể. Triển khai: opossum (Node.js), Resilience4j (Java). Kết hợp với giá trị fallback và monitoring để có observability.

### #581. Làm thế nào để xử lý service discovery?
**Mức độ:** `Senior`

Service discovery cho phép microservices tìm địa chỉ của các service khác một cách động. Hai cách tiếp cận: Client-side (client truy vấn registry như Consul, Eureka và chọn instance) hoặc Server-side (load balancer truy vấn registry và định tuyến). Trong Kubernetes, dùng Services DNS gốc. Ưu điểm: khả năng mở rộng động (thêm/bớt instance), health check tự động, load balancing. Không có service discovery, phải quản lý URL thủ công (gây vấn đề trong production). NestJS hỗ trợ qua @nestjs/microservices với các transporter hỗ trợ discovery (NATS, Consul).

### #582. Database per Service pattern là gì?
**Mức độ:** `Senior`

Database per Service nghĩa là mỗi microservice có cơ sở dữ liệu riêng tư của mình, không thể truy cập trực tiếp bởi các service khác. Giao tiếp chỉ qua API hoặc event. Ưu điểm: tách rời mạnh (thay đổi schema độc lập), khả năng mở rộng độc lập, lựa chọn công nghệ phù hợp (SQL, NoSQL theo nhu cầu). Nhược điểm: không có transaction phân tán (dùng Saga), trùng lặp dữ liệu, các truy vấn cross-service phức tạp cần tổng hợp. Pattern nền tảng cho sự độc lập thực sự của microservices, nhưng độ phức tạp tăng so với cơ sở dữ liệu dùng chung của monolith.

### #583. Làm thế nào để triển khai monitoring và observability trong microservices?
**Mức độ:** `Senior`

Observability dựa trên ba trụ cột: Logs (structured logging với Winston/Pino, tổng hợp với ELK/Loki), Metrics (Prometheus cho metric hệ thống và nghiệp vụ, trực quan hóa Grafana), Traces (distributed tracing với Jaeger/Zipkin, lan truyền correlation ID). Triển khai health check (/health, /readiness), alerting (PagerDuty, Slack), APM (Application Performance Monitoring). Quan trọng cho debugging phân tán, phát hiện sự cố, phân tích hiệu năng. Không có observability, không thể chẩn đoán vấn đề trong hệ thống phân tán phức tạp. Thêm context (service name, version, correlation ID) vào tất cả log.

### #584. Outbox pattern để đảm bảo tính nhất quán giữa DB và tin nhắn là gì?
**Mức độ:** `Senior`

Outbox pattern giải quyết vấn đề dual writes (ghi DB + gửi tin nhắn) bằng cách lưu các event cần publish vào bảng outbox trong cùng một transaction DB, sau đó một process riêng đọc outbox và publish các event. Đảm bảo rằng nếu transaction DB thành công, event sẽ được publish (at-least-once delivery). Tránh tình trạng không nhất quán khi DB được sửa đổi nhưng tin nhắn thất bại, hoặc ngược lại. Triển khai: polling bảng outbox, CDC (Change Data Capture) với Debezium. Thiết yếu cho event-driven architecture đáng tin cậy. Phương án thay thế: Transaction Log Tailing.

### #585. Sự khác biệt giữa orchestration và choreography trong Saga là gì?
**Mức độ:** `Senior`

Orchestration: một bộ điều phối trung tâm (orchestrator) kiểm soát việc thực thi saga tuần tự, gọi từng service và quản lý các bù trừ. Dễ hiểu hơn, debugging dễ, workflow tường minh ở một nơi. Choreography: mỗi service lắng nghe event và quyết định làm gì, không có bộ điều phối trung tâm. Tách rời hơn, khả năng mở rộng tốt hơn, nhưng workflow ngầm phân tán, debugging khó. Chọn orchestration cho workflow phức tạp cần kiểm soát trung tâm, choreography cho event đơn giản và tách rời tối đa.

### #586. Strangler Fig pattern để di chuyển sang microservices là gì?
**Mức độ:** `Senior`

Strangler Fig cho phép di chuyển dần dần từ monolith sang microservices bằng cách trích xuất các chức năng từng cái một. Tính năng mới hoặc tái cấu trúc lớn → tạo microservice mới, định tuyến lưu lượng qua proxy/gateway đến service mới, triển khai cũ vẫn hoạt động cho các tính năng chưa di chuyển. Ưu điểm: di chuyển tăng dần không có big bang rủi ro, khả năng rollback, các nhóm có thể tiếp tục bàn giao. Khi tất cả tính năng đã được di chuyển, gỡ bỏ monolith. Đặt tên theo cây sung bóp nghẹt mọc quanh cây chủ rồi thay thế nó.

### #587. Làm thế nào để xử lý versioning API trong kiến trúc microservices?
**Mức độ:** `Senior`

Nhiều chiến lược versioning: URL versioning (/v1/users, /v2/users - rõ ràng nhưng gây gia tăng endpoint), Header versioning (Accept: application/vnd.api+json; version=2 - sạch nhưng ít dễ thấy hơn), Query params (?version=2 - đơn giản nhưng làm rối URL). Trong microservices, mỗi service quản lý các phiên bản của mình một cách độc lập. API Gateway có thể định tuyến theo phiên bản. Best practices: hỗ trợ N-1 phiên bản, thông báo deprecation trước, ghi lại breaking changes, dùng semantic versioning, tránh quá nhiều phiên bản hoạt động đồng thời (độ phức tạp vận hành).

### #588. Khi nào KHÔNG nên sử dụng kiến trúc microservices?
**Mức độ:** `Senior`

Không dùng microservices cho: ứng dụng nhỏ/startup (overhead quá cao so với lợi ích), nhóm nhỏ (<5 dev, không đủ nguồn lực để xử lý độ phức tạp), domain nghiệp vụ đơn giản (CRUD cơ bản không cần khả năng mở rộng độc lập), hạ tầng hạn chế (chưa có CI/CD trưởng thành, monitoring, orchestration). Microservices làm tăng độ phức tạp: distributed debugging khó, eventual consistency, network latency, chi phí vận hành cao. Bắt đầu với monolith có cấu trúc tốt (modular monolith), chuyển sang microservices khi được biện minh bởi tăng trưởng, nhu cầu mở rộng hoặc nhiều nhóm.
