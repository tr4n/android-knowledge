# 31. Kiến trúc Microservices

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 25
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#627** (`Senior`) — Mẫu Bounded Context trong Domain-Driven Design áp dụng cho microservices là gì?
- **#628** (`Senior`) — Vai trò chính của một API Gateway trong kiến trúc microservices là gì?
- **#629** (`Senior`) — Service discovery hoạt động như thế nào trong Docker Compose?
- **#630** (`Senior`) — Nguyên lý của mẫu Circuit Breaker với Polly trong .NET là gì?
- **#631** (`Senior`) — Làm thế nào để cấu hình một retry policy với Polly cho HttpClient trong .NET?
- **#632** (`Senior`) — Các microservice giao tiếp qua integration event như thế nào trong .NET?
- **#633** (`Senior`) — Mẫu Saga là gì và tại sao sử dụng nó trong microservices?
- **#634** (`Senior`) — Tại sao nên ưu tiên eventual consistency hơn các giao dịch ACID phân tán trong microservices?
- **#635** (`Senior`) — Một manifest Kubernetes Deployment định nghĩa điều gì?
- **#636** (`Senior`) — Vai trò của một Kubernetes Service là gì?
- **#637** (`Senior`) — Docker Compose xử lý các phụ thuộc giữa các service với depends_on như thế nào?
- **#638** (`Senior`) — Gateway Aggregation pattern là gì?
- **#639** (`Senior`) — Vai trò của Ocelot trong kiến trúc microservice .NET là gì?
- **#640** (`Senior`) — Chiến lược tốt nhất để phân rã một monolith thành các microservice là gì?
- **#641** (`Senior`) — Data sovereignty trong microservice có nghĩa là gì?
- **#642** (`Senior`) — Làm thế nào để triển khai health check trong ASP.NET Core cho Kubernetes?
- **#643** (`Senior`) — Sự khác biệt giữa ConfigMap và Secret trong Kubernetes là gì?
- **#644** (`Senior`) — Khi nào nên dùng giao tiếp đồng bộ (HTTP) so với bất đồng bộ (event) giữa các microservice?
- **#645** (`Senior`) — Những lợi thế của gRPC cho giao tiếp giữa các dịch vụ trong microservice là gì?
- **#646** (`Senior`) — Service Mesh là gì và khi nào nên dùng nó trong microservice?
- **#647** (`Senior`) — Dapr là gì và nó đơn giản hóa việc phát triển microservice .NET như thế nào?
- **#648** (`Senior`) — Tại sao nên dùng distributed tracing với OpenTelemetry trong microservice?
- **#649** (`Senior`) — Blue-Green Deployment là gì và làm thế nào để triển khai nó trong Kubernetes?
- **#650** (`Senior`) — Những thách thức của mẫu Database per Service trong microservice là gì?
- **#651** (`Senior`) — Ba trụ cột của observability trong microservice là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #627. Mẫu Bounded Context trong Domain-Driven Design áp dụng cho microservices là gì?
**Mức độ:** `Senior`

Một Bounded Context định nghĩa một ranh giới rõ ràng xung quanh một mô hình domain với ngôn ngữ ubiquitous và cơ sở dữ liệu riêng. Trong kiến trúc microservices, mỗi Bounded Context thường trở thành một microservice phân tán độc lập. Điều này đảm bảo tính tự chủ của dữ liệu và ngăn việc chia sẻ mô hình giữa các service. Ví dụ, thực thể User trong context Profile có thể chia sẻ ID với thực thể Buyer trong context Ordering, nhưng chúng vẫn là các mô hình riêng biệt với các thuộc tính và logic nghiệp vụ riêng.

### #628. Vai trò chính của một API Gateway trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

Một API Gateway đóng vai trò là điểm vào duy nhất cho các nhóm microservices, hoạt động như một reverse proxy định tuyến các yêu cầu của client đến các service phù hợp. Nó triển khai mẫu Backend for Frontend (BFF) và xử lý các mối quan tâm xuyên suốt như xác thực, kết thúc SSL, caching và tổng hợp phản hồi. Điều này đơn giản hóa giao tiếp client-to-microservice bằng cách tránh nhiều lệnh gọi trực tiếp và tập trung hóa logic định tuyến.

### #629. Service discovery hoạt động như thế nào trong Docker Compose?
**Mức độ:** `Senior`

Docker Compose sử dụng DNS nội bộ cho service discovery. Mỗi service được định nghĩa trong docker-compose.yml có thể truy cập bằng tên service như một hostname. Ví dụ, nếu một service Redis có tên 'basketdata', các service khác có thể kết nối đến nó qua ConnectionString=basketdata. Docker tự động phân giải tên này thành địa chỉ IP nội bộ của container trên mạng Docker dùng chung, loại bỏ nhu cầu hardcode các địa chỉ IP.

### #630. Nguyên lý của mẫu Circuit Breaker với Polly trong .NET là gì?
**Mức độ:** `Senior`

Circuit Breaker tạm thời ngừng các lệnh gọi đến một service bị lỗi để ngăn chặn lỗi dây chuyền và cho phép service phục hồi. Nó có ba trạng thái: Closed (bình thường), Open (chặn các yêu cầu sau ngưỡng lỗi), và Half-Open (kiểm tra xem service đã được khôi phục chưa). Với Polly và IHttpClientFactory, cấu hình circuit breaker qua AddPolicyHandler để bảo vệ các lệnh gọi HTTP. Điều này cải thiện khả năng phục hồi bằng cách tránh làm quá tải một service vốn đã gặp khó khăn.

### #631. Làm thế nào để cấu hình một retry policy với Polly cho HttpClient trong .NET?
**Mức độ:** `Senior`

Polly cung cấp HandleTransientHttpError() để tự động xử lý các lỗi HTTP tạm thời (5xx, timeout mạng). Sử dụng WaitAndRetryAsync để định nghĩa số lần thử và chiến lược exponential backoff. Phương thức AddPolicyHandler tích hợp policy này vào IHttpClientFactory. Ví dụ, WaitAndRetryAsync(6, retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt))) thử lại 6 lần với độ trễ 2s, 4s, 8s, 16s, 32s, 64s. Điều này cải thiện khả năng phục hồi trước các lỗi tạm thời.

### #632. Các microservice giao tiếp qua integration event như thế nào trong .NET?
**Mức độ:** `Senior`

Các microservice sử dụng một event bus (IEventBus) với một message broker như RabbitMQ hoặc Azure Service Bus. Microservice gửi sẽ publish một integration event (ví dụ: ProductPriceChangedIntegrationEvent). Các microservice nhận đăng ký các event này qua Subscribe<TEvent, TEventHandler>() khi khởi động. Khi event được publish, các handler tương ứng được gọi một cách bất đồng bộ. Điều này triển khai giao tiếp event-driven và cho phép eventual consistency giữa các service.

### #633. Mẫu Saga là gì và tại sao sử dụng nó trong microservices?
**Mức độ:** `Senior`

Mẫu Saga triển khai các giao dịch phân tán bằng cách nhóm các giao dịch cục bộ được thực thi tuần tự. Nếu một giao dịch cục bộ thất bại, Saga gọi các giao dịch bù trừ để hoàn tác các thay đổi trước đó và khôi phục tính nhất quán của dữ liệu. Ví dụ, nếu Update Inventory thất bại, các giao dịch bù trừ sẽ hủy thanh toán và đơn hàng. Có hai cách tiếp cận: choreography (dựa trên event) và orchestration (dựa trên command với một orchestrator trung tâm). Điều này thay thế các giao dịch ACID/2PC không tương thích với microservices.

### #634. Tại sao nên ưu tiên eventual consistency hơn các giao dịch ACID phân tán trong microservices?
**Mức độ:** `Senior`

Các giao dịch ACID và two-phase commit (2PC) không tương thích với các nguyên tắc của microservices và thường không được hỗ trợ bởi các cơ sở dữ liệu NoSQL được sử dụng trong các kiến trúc phân tán. Eventual consistency thông qua giao tiếp event-driven và mẫu publish-subscribe cho phép các thay đổi lan truyền một cách bất đồng bộ giữa các microservice. Dữ liệu cuối cùng trở nên nhất quán mà không cần đến các giao dịch phân tán tốn kém. Điều này cải thiện khả năng mở rộng và khả năng phục hồi bằng cách tránh sự ghép nối chặt chẽ và các lock phân tán.

### #635. Một manifest Kubernetes Deployment định nghĩa điều gì?
**Mức độ:** `Senior`

Một Kubernetes Deployment định nghĩa trạng thái mong muốn của một ứng dụng: số lượng replica, image Docker, chiến lược cập nhật (RollingUpdate hoặc Recreate), tài nguyên CPU/bộ nhớ, health check (liveness/readiness probe). Kubernetes liên tục so sánh trạng thái hiện tại với trạng thái mong muốn và thực hiện các hành động để đồng bộ chúng. Ví dụ, nếu một pod gặp sự cố, Deployment tự động tạo lại nó. Điều này đảm bảo tính sẵn sàng cao và đơn giản hóa việc triển khai zero-downtime thông qua rolling update.

### #636. Vai trò của một Kubernetes Service là gì?
**Mức độ:** `Senior`

Một Kubernetes Service hiển thị một tập hợp pod thông qua một địa chỉ IP ảo ổn định (ClusterIP) và tên DNS. Nó hoạt động như một load balancer nội bộ định tuyến lưu lượng đến các pod tương ứng qua selector (label). Các loại service bao gồm ClusterIP (chỉ nội bộ), NodePort (hiển thị qua một port trên mỗi node) và LoadBalancer (hiển thị qua load balancer bên ngoài). Điều này giải quyết vấn đề IP pod tạm thời và cho phép service discovery trong cluster.

### #637. Docker Compose xử lý các phụ thuộc giữa các service với depends_on như thế nào?
**Mức độ:** `Senior`

Chỉ thị depends_on trong docker-compose.yml định nghĩa thứ tự khởi động của container. Ví dụ, nếu catalog-api depends_on sqldata, Docker Compose khởi động container sqldata trước catalog-api. Tuy nhiên, depends_on chỉ đợi container khởi động, không đợi nó sẵn sàng (ready). Bạn phải sử dụng health check hoặc script chờ để đảm bảo service phụ thuộc (SQL Server) chấp nhận kết nối trước khi catalog-api cố gắng kết nối. Điều này ngăn các lỗi kết nối khi khởi động.

### #638. Gateway Aggregation pattern là gì?
**Mức độ:** `Senior`

Gateway Aggregation pattern mở rộng API Gateway bằng cách thêm các service tổng hợp chuyên dụng kết hợp các phản hồi từ nhiều microservice thành một. Ví dụ, một aggregator có thể gọi các service Catalog, Basket và Ordering song song và hợp nhất các phản hồi của chúng trước khi trả về cho client. Điều này giảm số lượng cuộc gọi mạng ở phía client (ít round-trip hơn), đơn giản hóa mã client và tập trung hóa logic tổng hợp. Được triển khai trong eShopOnContainers thông qua các service ASP.NET Core Web API chuyên dụng.

### #639. Vai trò của Ocelot trong kiến trúc microservice .NET là gì?
**Mức độ:** `Senior`

Ocelot là một API Gateway nhẹ cho .NET triển khai routing, tổng hợp request, xác thực, rate limiting và xử lý lỗi. Nó được cấu hình qua một file JSON (ocelot.json) định nghĩa các route đến microservice. Ocelot cũng có thể tích hợp với Consul để service discovery động. Nó đơn giản hóa việc quản lý nhiều endpoint và tập trung hóa các mối quan tâm xuyên suốt (logging, CORS, caching). Giải pháp thay thế hiện đại hơn: YARP (Yet Another Reverse Proxy) của Microsoft.

### #640. Chiến lược tốt nhất để phân rã một monolith thành các microservice là gì?
**Mức độ:** `Senior`

Bắt đầu bằng cách xác định các Bounded Context theo Domain-Driven Design, mỗi cái có mô hình và cơ sở dữ liệu riêng. Phân rã dần dần theo miền nghiệp vụ (ví dụ: Catalog, Ordering, Basket) thay vì theo các lớp kỹ thuật. Tránh tạo quá nhiều microservice quá nhỏ (nano-service) làm tăng độ phức tạp. Ưu tiên tính tự chủ dữ liệu: mỗi microservice quản lý dữ liệu riêng mà không chia sẻ cơ sở dữ liệu. Sử dụng Strangler Fig pattern để di chuyển dần dần bằng cách để monolith tạm thời tồn tại song song với các service mới.

### #641. Data sovereignty trong microservice có nghĩa là gì?
**Mức độ:** `Senior`

Mỗi microservice phải sở hữu và quản lý dữ liệu riêng trong một cơ sở dữ liệu chuyên dụng, không chia sẻ schema với các service khác. Điều này đảm bảo tính tự chủ và cho phép sửa đổi mô hình dữ liệu mà không ảnh hưởng đến các service khác. Nếu nhiều service cần cùng dữ liệu, nó phải được đồng bộ qua các integration event thay vì join giữa các cơ sở dữ liệu. Ví dụ, service Ordering có thể có một bản sao cục bộ của một số dữ liệu Catalog, được đồng bộ qua ProductPriceChangedIntegrationEvent.

### #642. Làm thế nào để triển khai health check trong ASP.NET Core cho Kubernetes?
**Mức độ:** `Senior`

ASP.NET Core cung cấp AddHealthChecks() để cấu hình health check. Định nghĩa các endpoint như /health/live (liveness probe) và /health/ready (readiness probe). Liveness kiểm tra xem service có còn sống không, readiness kiểm tra xem nó đã sẵn sàng nhận lưu lượng chưa (ví dụ: kết nối DB đã được thiết lập). Kubernetes sử dụng các probe này để khởi động lại các pod bị lỗi (liveness) hoặc loại bỏ chúng khỏi load balancing (readiness). Thêm các check tùy chỉnh với IHealthCheck để xác minh SQL Server, Redis, API bên ngoài, v.v.

### #643. Sự khác biệt giữa ConfigMap và Secret trong Kubernetes là gì?
**Mức độ:** `Senior`

ConfigMap lưu trữ dữ liệu cấu hình không nhạy cảm (URL, feature flag, cài đặt) dưới dạng văn bản thuần. Secret lưu trữ dữ liệu nhạy cảm (mật khẩu, token, chứng chỉ) được mã hóa base64 và có thể được mã hóa at-rest trong etcd. Cả hai đều được chèn vào pod qua biến môi trường hoặc volume được mount. Để tăng cường bảo mật, sử dụng Azure Key Vault với CSI driver để quản lý secret thay vì Secret Kubernetes gốc. Không bao giờ commit Secret vào Git.

### #644. Khi nào nên dùng giao tiếp đồng bộ (HTTP) so với bất đồng bộ (event) giữa các microservice?
**Mức độ:** `Senior`

Giao tiếp đồng bộ (HTTP/gRPC): cho các yêu cầu/phản hồi tức thì khi client chờ kết quả (ví dụ: API Gateway gọi Catalog để hiển thị sản phẩm). Nhược điểm: ghép nối theo thời gian và độ trễ tăng. Giao tiếp bất đồng bộ (message broker): cho các sự kiện nghiệp vụ mà kết quả không tức thì (ví dụ: event OrderPlaced để kích hoạt giao hàng). Ưu điểm: tách rời, khả năng phục hồi, eventual consistency. Nguyên tắc: ưu tiên giao tiếp bất đồng bộ cho các tương tác giữa các dịch vụ, chỉ dùng đồng bộ cho API Gateway gọi dịch vụ hoặc các truy vấn chỉ đọc.

### #645. Những lợi thế của gRPC cho giao tiếp giữa các dịch vụ trong microservice là gì?
**Mức độ:** `Senior`

gRPC sử dụng HTTP/2 với tuần tự hóa nhị phân Protocol Buffers, mang lại hiệu năng tốt hơn REST JSON (payload nhỏ hơn, ít CPU hơn). Nó hỗ trợ streaming hai chiều, deadline, và sinh mã client/server tự động từ các file .proto. Lý tưởng cho giao tiếp nội bộ giữa các microservice (backend-to-backend) nơi hiệu năng là quan trọng. Nhược điểm: ít phù hợp cho client web (cần grpc-web) và khó debug hơn REST. ASP.NET Core 3.0+ hỗ trợ gRPC một cách tự nhiên.

### #646. Service Mesh là gì và khi nào nên dùng nó trong microservice?
**Mức độ:** `Senior`

Service Mesh (ví dụ: Dapr, Istio, Linkerd) là một hạ tầng chuyên dụng quản lý giao tiếp giữa các dịch vụ thông qua các proxy sidecar triển khai bên cạnh mỗi microservice. Nó cung cấp service discovery, load balancing, retry/circuit breaker, mTLS (mutual TLS) tự động, distributed tracing và metric mà không cần sửa mã ứng dụng. Sử dụng service mesh khi số lượng microservice trở nên đáng kể (>10-15 dịch vụ) và các vấn đề mạng trở nên phức tạp. Với kiến trúc đơn giản, nó là thừa thãi.

### #647. Dapr là gì và nó đơn giản hóa việc phát triển microservice .NET như thế nào?
**Mức độ:** `Senior`

Dapr (Distributed Application Runtime) là một runtime di động cung cấp các building block cho microservice: service invocation, state management, pub/sub, bindings, actors, secrets management. Nó trừu tượng hóa các triển khai cụ thể (ví dụ: dùng Redis hoặc Azure Service Bus cho pub/sub mà không cần đổi mã). Dapr chạy như một sidecar bên cạnh mỗi dịch vụ và cung cấp các API HTTP/gRPC. Điều này cho phép tập trung vào logic nghiệp vụ thay vì các vấn đề hạ tầng phân tán. Hỗ trợ .NET, Java, Python, Go, Node.js.

### #648. Tại sao nên dùng distributed tracing với OpenTelemetry trong microservice?
**Mức độ:** `Senior`

Distributed tracing cho phép theo dõi một yêu cầu qua tất cả các microservice liên quan bằng cách tương quan các log và span thông qua một trace ID duy nhất. OpenTelemetry chuẩn hóa việc thu thập trace, metric và log. Điều này giúp dễ dàng debug các vấn đề hiệu năng (xác định dịch vụ chậm) và các lỗi lan truyền giữa các dịch vụ. Trace được trực quan hóa trong các công cụ như Jaeger hoặc Zipkin. Cần thiết khi một yêu cầu đi qua hơn 5 dịch vụ và các log riêng lẻ không còn đủ để chẩn đoán.

### #649. Blue-Green Deployment là gì và làm thế nào để triển khai nó trong Kubernetes?
**Mức độ:** `Senior`

Blue-Green Deployment duy trì hai môi trường giống hệt nhau: Blue (phiên bản đang chạy trên production) và Green (phiên bản mới). Lưu lượng chuyển tức thì từ Blue sang Green qua việc thay đổi Service selector. Nếu phiên bản mới thất bại, rollback ngay lập tức về Blue. Trong Kubernetes, tạo hai Deployment (blue, green) và sửa Service selector để trỏ tới Deployment đúng. Ưu điểm: zero-downtime, rollback tức thì. Nhược điểm: tạm thời gấp đôi tài nguyên. Phương án thay thế: Canary deployment (triển khai dần dần).

### #650. Những thách thức của mẫu Database per Service trong microservice là gì?
**Mức độ:** `Senior`

Vì mỗi microservice có cơ sở dữ liệu riêng, các thách thức bao gồm: (1) Không có join giữa các cơ sở dữ liệu → cần tổng hợp ở phía ứng dụng hoặc API Composition, (2) Không có giao dịch ACID phân tán → dùng mẫu Saga hoặc eventual consistency, (3) Trùng lặp dữ liệu → đồng bộ qua các integration event, (4) Phức tạp về vận hành → quản lý nhiều cơ sở dữ liệu (SQL, NoSQL, Redis), (5) Báo cáo phức tạp → dùng CQRS với read model hoặc Event Sourcing. Ưu điểm: tự chủ, khả năng mở rộng độc lập, lựa chọn công nghệ linh hoạt.

### #651. Ba trụ cột của observability trong microservice là gì?
**Mức độ:** `Senior`

Ba trụ cột là: (1) Logs: các sự kiện chi tiết với structured logging (Serilog) để lọc và tìm kiếm, (2) Metrics: các số liệu định lượng (độ trễ, throughput, tỷ lệ lỗi) được thu thập qua Prometheus/OpenTelemetry, (3) Traces: distributed tracing của các yêu cầu qua các dịch vụ (Jaeger/Zipkin). Cùng nhau, chúng cho phép hiểu hành vi hệ thống trong production. Dùng Application Insights trên Azure hoặc stack Prometheus+Grafana+Jaeger để có observability đầy đủ. Health check bổ sung bằng cách kiểm tra tình trạng của các phụ thuộc.
