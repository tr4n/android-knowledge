# 30. Microservices với Spring

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 25
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#675** (`Senior`) — Khi migration một monolith sang microservices, pattern Strangler Fig khuyến nghị điều gì?
- **#676** (`Senior`) — Xác định vai trò của Eureka trong kiến trúc microservices Spring Cloud
- **#677** (`Senior`) — Giải thích pattern 'Database per Service' và lợi ích của nó trong microservices
- **#678** (`Senior`) — Mô tả chức năng của một API Gateway trong hệ sinh thái microservices Spring Cloud
- **#679** (`Senior`) — So sánh REST và gRPC cho giao tiếp giữa các microservices
- **#680** (`Senior`) — Giải thích pattern Circuit Breaker và cách triển khai với Resilience4j
- **#681** (`Senior`) — Xác định vai trò của Distributed Tracing với Micrometer và Zipkin trong microservices
- **#682** (`Senior`) — Mô tả pattern Saga và cách sử dụng nó cho các giao dịch phân tán
- **#683** (`Senior`) — So sánh orchestration và choreography trong mẫu Saga
- **#684** (`Senior`) — Giải thích việc tích hợp Istio như một service mesh trong kiến trúc microservices
- **#685** (`Senior`) — Làm thế nào để một client Spring Cloud gọi một service khác qua tên đã đăng ký với load balancing phía client?
- **#686** (`Senior`) — Filter RequestRateLimiter của Spring Cloud Gateway quyết định từ chối một yêu cầu như thế nào?
- **#687** (`Senior`) — Mẫu Bulkhead làm gì trong một hệ thống microservices?
- **#688** (`Senior`) — So sánh các phương pháp đồng bộ và bất đồng bộ cho giao tiếp giữa các service
- **#689** (`Senior`) — Mô tả các lợi ích và thách thức của việc triển khai microservices với Kubernetes
- **#690** (`Senior`) — Xác định các vấn đề bảo mật trong kiến trúc microservices phân tán
- **#691** (`Senior`) — Giải thích những thách thức về tính nhất quán dữ liệu trong kiến trúc microservices
- **#692** (`Senior`) — Một order service phải lưu đơn hàng và publish event OrderCreated một cách tin cậy. Cách tiếp cận nào tránh làm mất event hoặc phát sinh event không có thật?
- **#693** (`Senior`) — So sánh Kafka và RabbitMQ cho giao tiếp microservices hướng sự kiện
- **#694** (`Senior`) — Xác định các best practice cho versioning API trong kiến trúc microservices
- **#695** (`Senior`) — Giải thích sự cần thiết và việc triển khai monitoring trong kiến trúc microservices
- **#696** (`Senior`) — Mô tả pattern Event Sourcing và việc sử dụng nó trong microservices
- **#697** (`Senior`) — So sánh cách tiếp cận monolith và microservices để quyết định việc migration
- **#698** (`Senior`) — Giải thích những thách thức của testing trong kiến trúc microservices phân tán
- **#699** (`Senior`) — Xác định các yếu tố vận hành cần cân nhắc cho việc deployment và bảo trì microservices

---

## Câu hỏi & Câu trả lời nhanh

### #675. Khi migration một monolith sang microservices, pattern Strangler Fig khuyến nghị điều gì?
**Mức độ:** `Senior`

Pattern Strangler Fig đặt một facade, tức một proxy định tuyến các yêu cầu, phía trước monolith. Các tính năng được xây dựng lại thành service từng cái một và facade chuyển dần lưu lượng sang chúng, nhờ đó hệ thống vẫn chạy trong suốt quá trình migration. Một lần viết lại kiểu big-bang dồn toàn bộ rủi ro vào một lần chuyển đổi duy nhất.

### #676. Xác định vai trò của Eureka trong kiến trúc microservices Spring Cloud
**Mức độ:** `Senior`

Eureka là một service registry do Spring Cloud Netflix cung cấp. Nó cho phép các microservices đăng ký động và khám phá lẫn nhau mà không cần cấu hình tĩnh địa chỉ IP hoặc cổng. Điều này giúp đơn giản hóa việc mở rộng theo chiều ngang và khả năng thích ứng với các thay đổi của hạ tầng.

### #677. Giải thích pattern 'Database per Service' và lợi ích của nó trong microservices
**Mức độ:** `Senior`

Pattern 'Database per Service' gán một database riêng cho mỗi microservice. Điều này đảm bảo tính tự chủ của service, tránh phụ thuộc trực tiếp vào các schema dùng chung và cho phép mỗi service chọn công nghệ database phù hợp nhất. Tuy nhiên, điều này làm phức tạp các transaction phân tán và đòi hỏi các cơ chế như saga.

### #678. Mô tả chức năng của một API Gateway trong hệ sinh thái microservices Spring Cloud
**Mức độ:** `Senior`

Một API Gateway, chẳng hạn như Spring Cloud Gateway, là điểm vào duy nhất cho tất cả các lời gọi từ client. Nó quản lý việc định tuyến thông minh đến các service phù hợp, xác thực, rate limiting, nén phản hồi và tổng hợp dữ liệu. Nó cung cấp một lớp trừu tượng tách biệt client khỏi các chi tiết triển khai của từng service riêng lẻ.

### #679. So sánh REST và gRPC cho giao tiếp giữa các microservices
**Mức độ:** `Senior`

REST với JSON qua HTTP dễ sử dụng và debug từ hầu như mọi client, vì payload là văn bản đọc được. gRPC chạy trên HTTP/2 và mã hóa message bằng Protocol Buffers, một định dạng nhị phân gọn nhẹ, giúp thu nhỏ payload và giảm độ trễ cho các lời gọi nội bộ có lưu lượng lớn. Lựa chọn phụ thuộc vào client và lưu lượng.

### #680. Giải thích pattern Circuit Breaker và cách triển khai với Resilience4j
**Mức độ:** `Senior`

Circuit breaker theo dõi các lỗi và cuộc gọi chậm trên một cửa sổ trượt (sliding window). Khi vượt ngưỡng, nó chuyển sang trạng thái open và các cuộc gọi bị từ chối ngay lập tức mà không đến được dịch vụ, giúp dịch vụ có thời gian phục hồi. Sau một khoảng chờ, nó chuyển sang half-open và cho phép một vài cuộc gọi thử đi qua. Fallback là tùy chọn. Retry lặp lại các cuộc gọi, còn bulkhead giới hạn số lượng cuộc gọi đồng thời.

### #681. Xác định vai trò của Distributed Tracing với Micrometer và Zipkin trong microservices
**Mức độ:** `Senior`

Micrometer Tracing thu thập thông tin truy vết (traces, spans) giữa các dịch vụ, trong khi Zipkin tổng hợp và trực quan hóa chúng. Điều này cho phép theo dõi luồng của một yêu cầu qua nhiều dịch vụ, xác định các điểm nghẽn hiệu năng và gỡ lỗi các vấn đề phân tán. Đây là điều thiết yếu cho khả năng quan sát trong kiến trúc microservices phức tạp.

### #682. Mô tả pattern Saga và cách sử dụng nó cho các giao dịch phân tán
**Mức độ:** `Senior`

Một saga chia một thao tác nghiệp vụ thành các giao dịch cục bộ, mỗi dịch vụ một giao dịch, được commit trong database riêng của dịch vụ đó. Nếu một bước sau thất bại, các hành động bù trừ sẽ hoàn tác các bước trước đó. Không có khóa toàn cục hay two-phase commit, nên các trạng thái trung gian có thể được nhìn thấy và dữ liệu chỉ đạt tính nhất quán cuối cùng (eventual consistency).

### #683. So sánh orchestration và choreography trong mẫu Saga
**Mức độ:** `Senior`

Trong orchestration, một coordinator chỉ định cho từng service việc cần làm và kích hoạt các bù trừ, nên luồng được thể hiện rõ ràng nhưng coordinator nắm giữ logic. Trong choreography, các service phản ứng với event của nhau mà không có điều khiển trung tâm, giúp chúng tách rời nhưng khiến luồng khó theo dõi hơn khi số bước tăng lên. Cả hai đều cần bù trừ.

### #684. Giải thích việc tích hợp Istio như một service mesh trong kiến trúc microservices
**Mức độ:** `Senior`

Service mesh đưa các mối quan tâm về mạng ra khỏi ứng dụng. Routing, load balancing, retry, bảo mật và telemetry được xử lý bởi các proxy Envoy nằm ngoài mã ứng dụng, nên các service vẫn giữ các lời gọi đơn giản. Một thư viện như Resilience4j thì đảm nhận một phần công việc này bên trong từng service.

### #685. Làm thế nào để một client Spring Cloud gọi một service khác qua tên đã đăng ký với load balancing phía client?
**Mức độ:** `Senior`

Spring Cloud LoadBalancer chặn các lời gọi được thực hiện qua một builder bean được đánh dấu @LoadBalanced. Nó coi host là một service ID, tra cứu các instance qua service discovery và chọn một instance, mặc định theo round robin. Chỉ bật discovery thì không thay đổi các client thông thường, và luôn lấy instance đầu tiên thì không có cân bằng tải nào cả.

### #686. Filter RequestRateLimiter của Spring Cloud Gateway quyết định từ chối một yêu cầu như thế nào?
**Mức độ:** `Senior`

Redis RateLimiter triển khai một token bucket: replenishRate quy định tốc độ token được nạp lại và burstCapacity quy định kích thước của bucket. KeyResolver chọn đối tượng bị giới hạn, mặc định là tên principal. Các yêu cầu vượt giới hạn nhận HTTP 429 Too Many Requests, và các yêu cầu không phân giải được key sẽ bị từ chối theo mặc định.

### #687. Mẫu Bulkhead làm gì trong một hệ thống microservices?
**Mức độ:** `Senior`

Mẫu Bulkhead cô lập tài nguyên (thread, kết nối) để ngăn sự cố của một service ảnh hưởng đến các service khác. Ví dụ, giới hạn số thread được cấp cho một service sẽ ngăn một service bị lỗi tiêu thụ hết tất cả các thread khả dụng. Resilience4j triển khai mẫu này, đảm bảo các sự cố vẫn được khoanh vùng cục bộ và không ảnh hưởng đến toàn bộ hệ thống.

### #688. So sánh các phương pháp đồng bộ và bất đồng bộ cho giao tiếp giữa các service
**Mức độ:** `Senior`

Giao tiếp đồng bộ (REST, gRPC) cung cấp phản hồi tức thì nhưng tạo ra các phụ thuộc chặt chẽ và rủi ro sự cố lan truyền dây chuyền. Giao tiếp bất đồng bộ (messaging, sự kiện) tách rời các service nhưng đưa thêm độ phức tạp về tính nhất quán dữ liệu. Lựa chọn phụ thuộc vào nhu cầu: đồng bộ cho tương tác thời gian thực, bất đồng bộ cho các workflow được tách rời.

### #689. Mô tả các lợi ích và thách thức của việc triển khai microservices với Kubernetes
**Mức độ:** `Senior`

Kubernetes cung cấp khả năng điều phối tự động, khả năng mở rộng, khả năng phục hồi và quản lý tài nguyên cho microservices. Các lợi ích bao gồm tự phục hồi và triển khai liên tục. Các thách thức bao gồm đường cong học tập dốc, độ phức tạp của cấu hình và quản lý trạng thái. Kubernetes là thiết yếu cho các triển khai production phức tạp nhưng đòi hỏi chuyên môn đáng kể.

### #690. Xác định các vấn đề bảo mật trong kiến trúc microservices phân tán
**Mức độ:** `Senior`

Bảo mật microservices phải bao gồm: xác thực giữa các service (mTLS, OAuth2), phân quyền chi tiết, mã hóa dữ liệu khi truyền và khi lưu trữ, xác thực đầu vào trong từng service và giám sát truy cập. Vì mỗi service là một vector tấn công tiềm năng, bảo mật phải được phân tán và áp dụng ở từng cấp độ. Các service mesh như Istio giúp quản lý bảo mật một cách nhất quán.

### #691. Giải thích những thách thức về tính nhất quán dữ liệu trong kiến trúc microservices
**Mức độ:** `Senior`

Với pattern 'Database per Service', mỗi service có database riêng, loại bỏ tính nhất quán giao dịch ACID truyền thống. Điều này tạo ra thách thức về tính nhất quán cuối cùng (eventual consistency), nơi dữ liệu chỉ nhất quán sau một độ trễ. Pattern Saga giải quyết vấn đề này bằng cách điều phối các cập nhật phân tán, nhưng lại đưa vào sự phức tạp vận hành đáng kể.

### #692. Một order service phải lưu đơn hàng và publish event OrderCreated một cách tin cậy. Cách tiếp cận nào tránh làm mất event hoặc phát sinh event không có thật?
**Mức độ:** `Senior`

Ghi vào database và ghi vào broker là hai thao tác riêng biệt, nên một sự cố crash giữa chúng sẽ làm mất event hoặc publish event cho một đơn hàng đã bị rollback. Pattern outbox lưu event trong cùng transaction cục bộ với đơn hàng. Sau đó một relay sẽ publish event và retry khi thất bại, nên một event có thể đến hai lần và các consumer cần có tính idempotent.

### #693. So sánh Kafka và RabbitMQ cho giao tiếp microservices hướng sự kiện
**Mức độ:** `Senior`

Kafka được tối ưu hóa cho các luồng dữ liệu hiệu suất cao với khả năng lưu trữ bền vững và phát lại, lý tưởng cho event sourcing. RabbitMQ vượt trội trong nhắn tin điểm-tới-điểm với ngữ nghĩa phân phối phức tạp. Kafka phù hợp với các kiến trúc hướng sự kiện quy mô lớn, trong khi RabbitMQ phù hợp hơn với các workflow truyền thống và các pattern routing phức tạp.

### #694. Xác định các best practice cho versioning API trong kiến trúc microservices
**Mức độ:** `Senior`

Versioning API phải cho phép phát triển mà không làm hỏng các client. Các phương pháp bao gồm versioning trong URL (/v1/, /v2/), header (Accept: application/vnd.api+v1+json), hoặc content type. Duy trì nhiều phiên bản đồng thời làm phức tạp việc bảo trì. Hãy ưu tiên các phương pháp backward-compatible hoặc sử dụng deprecation dần dần.

### #695. Giải thích sự cần thiết và việc triển khai monitoring trong kiến trúc microservices
**Mức độ:** `Senior`

Monitoring trong microservices phải bao gồm metrics (CPU, bộ nhớ), log tập trung (ELK Stack) và distributed trace. Độ phức tạp gia tăng của microservices khiến monitoring trở nên thiết yếu để nhanh chóng xác định lỗi và nút thắt cổ chai. Các công cụ như Prometheus cho metrics và Zipkin cho trace là không thể thiếu.

### #696. Mô tả pattern Event Sourcing và việc sử dụng nó trong microservices
**Mức độ:** `Senior`

Event Sourcing lưu trữ trạng thái của mỗi entity dưới dạng một chuỗi các event thay vì trạng thái hiện tại. Điều này cung cấp lịch sử đầy đủ, tạo thuận lợi cho việc audit và cho phép replay để tái dựng trạng thái. Kết hợp với Kafka, nó hỗ trợ các kiến trúc hướng sự kiện mạnh mẽ. Tuy nhiên, nó phức tạp để triển khai và đòi hỏi quản lý cẩn thận tính nhất quán của event.

### #697. So sánh cách tiếp cận monolith và microservices để quyết định việc migration
**Mức độ:** `Senior`

Monolith giữ cho việc deployment, debug và transaction ACID đơn giản. Microservices phát huy giá trị khi các team độc lập cần deploy và mở rộng từng phần riêng biệt, với cái giá là lỗi mạng, dữ liệu phân tán và vận hành nặng nề hơn. Chỉ riêng kích thước code không phải là lý do để tách, và một modular monolith vẫn giữ lại lựa chọn đó.

### #698. Giải thích những thách thức của testing trong kiến trúc microservices phân tán
**Mức độ:** `Senior`

Testing microservices phải bao gồm unit test cho từng service, integration test cho giao tiếp giữa các service và end-to-end test. Các thách thức bao gồm cô lập các dependency bên ngoài, quản lý các trạng thái bất đồng bộ và độ phức tạp ngày càng tăng của các kịch bản phân tán. Container và mock service giúp quản lý những thách thức này.

### #699. Xác định các yếu tố vận hành cần cân nhắc cho việc deployment và bảo trì microservices
**Mức độ:** `Senior`

Vận hành microservices đòi hỏi: tự động hóa deployment (CI/CD), quản lý nhiều phiên bản đồng thời, monitoring tập trung và cảnh báo, khả năng deployment độc lập, và quy trình rollback nhanh. Kubernetes giúp ích nhưng độ phức tạp vận hành tăng lên đáng kể so với monolith. Văn hóa DevOps và các công cụ phù hợp là rất quan trọng.
