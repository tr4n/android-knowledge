# 28. Service Mesh & Istio

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#591** (`Senior`) — Vai trò chính của một service mesh như Istio trong kiến trúc microservices là gì?
- **#592** (`Senior`) — Mô hình sidecar hoạt động như thế nào trong Istio và proxy nào được sử dụng mặc định?
- **#593** (`Senior`) — Sự khác biệt giữa control plane và data plane trong Istio là gì?
- **#594** (`Senior`) — Vai trò của VirtualService trong Istio là gì?
- **#595** (`Senior`) — Sự khác biệt giữa Gateway và VirtualService trong Istio là gì?
- **#596** (`Senior`) — Làm thế nào để triển khai canary deployment với Istio?
- **#597** (`Senior`) — mTLS (mutual TLS) trong Istio là gì và được kích hoạt mặc định như thế nào?
- **#598** (`Senior`) — Vai trò của DestinationRule trong Istio là gì?
- **#599** (`Senior`) — Istio cung cấp khả năng observability của microservices như thế nào?
- **#600** (`Senior`) — Làm thế nào để cấu hình circuit breaker trong Istio?
- **#601** (`Senior`) — Sự khác biệt giữa Ingress Gateway và Egress Gateway trong Istio là gì?
- **#602** (`Senior`) — Istio xử lý việc tiêm sidecar tự động như thế nào?
- **#603** (`Senior`) — AuthorizationPolicy trong Istio là gì và được sử dụng để làm gì?
- **#604** (`Senior`) — Làm thế nào để cấu hình retry và timeout trong Istio?
- **#605** (`Senior`) — Fault injection trong Istio là gì và tại sao sử dụng nó?
- **#606** (`Senior`) — Sự khác biệt giữa chế độ PERMISSIVE và STRICT cho mTLS trong Istio là gì?
- **#607** (`Senior`) — Istio xử lý load balancing giữa các instance service như thế nào?
- **#608** (`Senior`) — Sự khác biệt kiến trúc chính giữa Istio và Linkerd là gì?
- **#609** (`Senior`) — Làm thế nào để debug một vấn đề kết nối giữa các service trong Istio?
- **#610** (`Senior`) — Traffic mirroring (shadowing) trong Istio là gì và được sử dụng để làm gì?
- **#611** (`Senior`) — Istio xử lý multi-cluster service mesh như thế nào?
- **#612** (`Senior`) — ServiceEntry trong Istio là gì và khi nào sử dụng nó?
- **#613** (`Senior`) — Các trường hợp sử dụng chính để áp dụng một service mesh như Istio là gì?
- **#614** (`Senior`) — Tác động của sidecar Istio đối với tài nguyên là gì và cách tối ưu hóa như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #591. Vai trò chính của một service mesh như Istio trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

Service mesh quản lý giao tiếp giữa các microservices bằng cách cung cấp các tính năng traffic management, observability và security mà không cần sửa đổi code ứng dụng. Istio tiêm một sidecar proxy (Envoy) bên cạnh mỗi pod để chặn và quản lý toàn bộ lưu lượng mạng. Điều này tập trung hóa cấu hình retry, timeout, circuit breaking, mTLS và distributed tracing ở cấp độ hạ tầng thay vì cấp độ ứng dụng.

### #592. Mô hình sidecar hoạt động như thế nào trong Istio và proxy nào được sử dụng mặc định?
**Mức độ:** `Senior`

Istio tự động tiêm một container Envoy proxy làm sidecar vào mỗi pod ứng dụng thông qua mutating admission webhook. Sidecar này chặn tất cả lưu lượng vào và ra từ container ứng dụng, cho phép áp dụng các chính sách traffic management, security và observability mà không cần thay đổi code. Envoy được chọn vì hiệu suất cao, hỗ trợ các giao thức hiện đại (HTTP/2, gRPC) và khả năng xử lý dynamic configuration thông qua xDS APIs.

### #593. Sự khác biệt giữa control plane và data plane trong Istio là gì?
**Mức độ:** `Senior`

Control plane (Istiod) quản lý cấu hình, khám phá các service và phân phối các quy tắc đến proxy thông qua xDS APIs. Nó chứa Pilot cho service discovery, Citadel cho certificate management và Galley cho configuration validation. Data plane bao gồm các Envoy sidecar thực thi các quy tắc lưu lượng bằng cách chặn và định tuyến các yêu cầu giữa các service. Istiod không bao giờ chạm vào lưu lượng ứng dụng, chỉ có sidecar mới làm vậy.

### #594. Vai trò của VirtualService trong Istio là gì?
**Mức độ:** `Senior`

Một VirtualService xác định các quy tắc định tuyến lưu lượng đến một hoặc nhiều service đích. Nó cho phép các chiến lược nâng cao như traffic splitting (canary deployment), retry, timeout, fault injection và chuyển hướng HTTP. VirtualService gắn vào một Gateway cho lưu lượng bên ngoài hoặc áp dụng trực tiếp cho mesh nội bộ cho lưu lượng giữa các service. Nó sử dụng match condition (header, URI, method) để định tuyến các yêu cầu một cách thông minh.

### #595. Sự khác biệt giữa Gateway và VirtualService trong Istio là gì?
**Mức độ:** `Senior`

Một Gateway cấu hình một edge load balancer proxy để quản lý lưu lượng vào hoặc ra khỏi mesh (ingress/egress). Nó xác định các port được mở, các giao thức (HTTP, HTTPS, TCP) và các chứng chỉ TLS. Một VirtualService xác định các quy tắc định tuyến áp dụng cho lưu lượng sau khi đã đi qua Gateway. Gateway và VirtualService được liên kết thông qua trường gateway trong VirtualService. Gateway quản lý điểm vào, VirtualService quản lý định tuyến.

### #596. Làm thế nào để triển khai canary deployment với Istio?
**Mức độ:** `Senior`

Sử dụng VirtualService với traffic splitting bằng cách định nghĩa các subset trong DestinationRule dựa trên các label phiên bản. VirtualService định tuyến một phần trăm lưu lượng đến mỗi subset (ví dụ: 90% đến v1, 10% đến v2 canary). Tăng dần phần trăm đến phiên bản mới trong khi quan sát các chỉ số. DestinationRule định nghĩa các subset với selector trên các label như version: v1 và version: v2. Kết hợp với match condition để định tuyến lưu lượng kiểm thử chỉ đến canary.

### #597. mTLS (mutual TLS) trong Istio là gì và được kích hoạt mặc định như thế nào?
**Mức độ:** `Senior`

mTLS cho phép xác thực lẫn nhau giữa các service nơi client và server xác minh danh tính của họ bằng chứng chỉ. Istio kích hoạt mTLS tự động thông qua chế độ PERMISSIVE mặc định (chấp nhận cả lưu lượng mTLS và plaintext) để tránh phá vỡ các service hiện có. Istiod tự động tạo và xoay các chứng chỉ ngắn hạn (24h) cho mỗi workload. Sử dụng PeerAuthentication với chế độ STRICT để chỉ bắt buộc mTLS. mTLS minh bạch không yêu cầu thay đổi code ứng dụng.

### #598. Vai trò của DestinationRule trong Istio là gì?
**Mức độ:** `Senior`

Một DestinationRule xác định các chính sách áp dụng cho lưu lượng sau khi định tuyến bởi VirtualService. Nó cấu hình các subset (phiên bản) dựa trên label, các chính sách load balancing (ROUND_ROBIN, LEAST_REQUEST), cài đặt connection pool, outlier detection (circuit breaker) và cài đặt TLS. DestinationRule áp dụng cho một đích cụ thể (service) và cho phép cô lập các cấu hình lưu lượng cho từng subset. Nó rất cần thiết cho canary deployment, A/B testing và fault tolerance.

### #599. Istio cung cấp khả năng observability của microservices như thế nào?
**Mức độ:** `Senior`

Istio tự động tạo các chỉ số (latency, traffic, errors, saturation), access log và distributed tracing cho mỗi yêu cầu thông qua các Envoy sidecar. Các chỉ số được hiển thị ở định dạng Prometheus, các trace tuân theo tiêu chuẩn OpenTelemetry và có thể được gửi đến Jaeger hoặc Zipkin. Istio tiêm các header tracing (x-request-id, x-b3-traceid) để liên kết các yêu cầu. Observability minh bạch mà không cần thiết bị đo lường ứng dụng, nhưng các ứng dụng phải truyền bá các header tracing.

### #600. Làm thế nào để cấu hình circuit breaker trong Istio?
**Mức độ:** `Senior`

Sử dụng phần outlierDetection trong DestinationRule để cấu hình circuit breaker. Xác định consecutiveErrors (số lỗi trước khi loại bỏ), interval (thời gian phân tích), baseEjectionTime (thời gian loại bỏ) và maxEjectionPercent (số host bị loại bỏ tối đa). Circuit breaker tạm thời loại bỏ các instance bị lỗi khỏi load balancing pool để tránh cascading failures. Kết hợp với connectionPool limits (maxConnections, http1MaxPendingRequests) để giới hạn tài nguyên và ngăn ngừa quá tải.

### #601. Sự khác biệt giữa Ingress Gateway và Egress Gateway trong Istio là gì?
**Mức độ:** `Senior`

Một Ingress Gateway quản lý lưu lượng đi vào mesh từ bên ngoài (client bên ngoài đến service nội bộ). Nó thay thế các Ingress Controller Kubernetes cổ điển và cung cấp nhiều kiểm soát hơn với VirtualService cho định tuyến nâng cao. Một Egress Gateway quản lý lưu lượng ra khỏi mesh đến các service bên ngoài (ví dụ: API của bên thứ ba). Nó tập trung hóa và bảo mật lưu lượng ra, cho phép áp dụng các chính sách truy cập và tạo điều kiện cho việc kiểm toán. Cả hai đều sử dụng cùng một Envoy proxy nhưng theo các hướng ngược nhau.

### #602. Istio xử lý việc tiêm sidecar tự động như thế nào?
**Mức độ:** `Senior`

Istio sử dụng một mutating admission webhook chặn việc tạo pod và tự động tiêm container Envoy sidecar và một init container để cấu hình iptables. Việc tiêm được kích hoạt bằng label namespace (istio-injection=enabled) hoặc annotation pod. Webhook tiêm các spec sidecar từ một ConfigMap và cấu hình mạng để chuyển hướng lưu lượng đến Envoy. Việc tiêm có thể bị tắt với annotation sidecar.istio.io/inject: false cho các pod cụ thể.

### #603. AuthorizationPolicy trong Istio là gì và được sử dụng để làm gì?
**Mức độ:** `Senior`

Một AuthorizationPolicy xác định các quy tắc ủy quyền để kiểm soát ai có thể truy cập cái gì trong mesh (RBAC cấp service). Nó chỉ định các action (ALLOW, DENY, AUDIT), rule với from (danh tính nguồn qua mTLS), to (các thao tác trên service) và when (điều kiện trên header, IP). Các policy áp dụng theo namespace hoặc toàn cục. Kết hợp với PeerAuthentication cho mTLS và RequestAuthentication cho việc xác thực JWT cho phép bảo mật đa lớp (xác thực rồi ủy quyền).

### #604. Làm thế nào để cấu hình retry và timeout trong Istio?
**Mức độ:** `Senior`

Cấu hình retry và timeout trong phần http của VirtualService. Đối với retry, xác định attempts (số lần thử lại), perTryTimeout (timeout cho mỗi lần thử) và retryOn (các điều kiện như 5xx, gateway-error, reset). Đối với timeout, sử dụng timeout để đặt độ trễ tối đa. Các retry exponential backoff là tự động. Kết hợp với circuit breaker (outlierDetection) để tránh retry trên các instance bị lỗi. Retry tăng khả năng phục hồi nhưng có thể khuếch đại tải, vì vậy hãy giới hạn attempts.

### #605. Fault injection trong Istio là gì và tại sao sử dụng nó?
**Mức độ:** `Senior`

Fault injection cho phép tiêm lỗi nhân tạo (delay, abort) vào lưu lượng để kiểm tra khả năng phục hồi của microservices (chaos engineering). Cấu hình trong VirtualService với fault.delay (tiêm độ trễ) và fault.abort (tiêm lỗi HTTP) với các phần trăm để mô phỏng điều kiện sản xuất. Sử dụng để xác thực rằng timeout, retry và circuit breaker hoạt động chính xác trước một sự cố thực tế. Fault injection xảy ra ở cấp độ proxy mà không sửa đổi code, cho phép các thử nghiệm có thể tái tạo và kiểm soát.

### #606. Sự khác biệt giữa chế độ PERMISSIVE và STRICT cho mTLS trong Istio là gì?
**Mức độ:** `Senior`

Chế độ PERMISSIVE chấp nhận cả lưu lượng mTLS và plaintext, cho phép di chuyển dần đến mTLS mà không phá vỡ các service non-mesh hiện có. Chế độ STRICT chỉ bắt buộc lưu lượng mTLS, từ chối tất cả lưu lượng plaintext để có bảo mật tối đa. Sử dụng PERMISSIVE trong quá trình áp dụng ban đầu của Istio hoặc cho các service legacy, sau đó di chuyển sang STRICT khi tất cả các service đã ở trong mesh. Cấu hình thông qua PeerAuthentication ở cấp độ namespace hoặc workload. Chế độ AUTO (mặc định) để proxy tự quyết định.

### #607. Istio xử lý load balancing giữa các instance service như thế nào?
**Mức độ:** `Senior`

Istio cung cấp load balancing client-side nâng cao thông qua Envoy với nhiều thuật toán có thể cấu hình trong DestinationRule: ROUND_ROBIN (mặc định), LEAST_REQUEST (ưu tiên các instance ít tải hơn), RANDOM và PASSTHROUGH. Load balancing được thực hiện ở cấp độ sidecar (không có load balancer tập trung), giảm độ trễ và các điểm lỗi đơn. Kết hợp với locality-aware routing để ưu tiên các instance trong cùng zone/region. Health checking tự động thông qua outlier detection loại bỏ các instance bị lỗi khỏi pool.

### #608. Sự khác biệt kiến trúc chính giữa Istio và Linkerd là gì?
**Mức độ:** `Senior`

Istio sử dụng Envoy (C++ proxy) làm data plane với control plane phong phú (Istiod) cung cấp nhiều tính năng nâng cao nhưng phức tạp hơn. Linkerd sử dụng một proxy Rust tùy chỉnh (linkerd2-proxy) được tối ưu hóa cho sự đơn giản và hiệu suất, với control plane tối giản. Linkerd nhẹ hơn về tài nguyên và đơn giản hơn để vận hành (tập trung vào sự đơn giản), trong khi Istio cung cấp nhiều linh hoạt và tính năng hơn (traffic management nâng cao, multi-cluster phức tạp). Linkerd ưu tiên tính ổn định và bảo mật theo thiết kế, Istio ưu tiên khả năng cấu hình.

### #609. Làm thế nào để debug một vấn đề kết nối giữa các service trong Istio?
**Mức độ:** `Senior`

Đầu tiên kiểm tra các sidecar với kubectl get pods và các log sidecar istio-proxy. Sử dụng istioctl proxy-status để xem trạng thái đồng bộ hóa proxy với control plane. Phân tích các log Envoy với kubectl logs pod -c istio-proxy. Xác minh các cấu hình với istioctl proxy-config routes/clusters/listeners. Kiểm tra các VirtualServices và DestinationRules cho các lỗi cấu hình. Kiểm tra mTLS với istioctl authn tls-check. Sử dụng istioctl analyze để phát hiện các vấn đề cấu hình. Kiểm tra các chỉ số Envoy để xem nơi các yêu cầu thất bại.

### #610. Traffic mirroring (shadowing) trong Istio là gì và được sử dụng để làm gì?
**Mức độ:** `Senior`

Traffic mirroring gửi một bản sao của lưu lượng live đến phiên bản test (canary) mà không ảnh hưởng đến các request gốc. Cấu hình với mirror và mirrorPercentage trong VirtualService để sao chép một tỷ lệ phần trăm lưu lượng đến một subset test. Lưu lượng được mirror là fire-and-forget (response bị bỏ qua), cho phép kiểm tra phiên bản mới trong điều kiện thực tế mà không có rủi ro. Sử dụng để xác thực hành vi, hiệu năng và tải của phiên bản mới trước khi định tuyến lưu lượng thực. Lý tưởng để kiểm tra các thay đổi lớn với sự tự tin.

### #611. Istio xử lý multi-cluster service mesh như thế nào?
**Mức độ:** `Senior`

Istio hỗ trợ nhiều topology multi-cluster: single control plane (một Istiod quản lý nhiều cluster), multi-primary (mỗi cluster có control plane riêng), primary-remote (một primary kiểm soát các remote không có control plane). Sử dụng ServiceEntry để hiển thị các service từ một cluster sang các cluster khác. Cấu hình east-west gateway cho lưu lượng inter-cluster. Service discovery cross-cluster cho phép định tuyến lưu lượng giữa các cluster một cách trong suốt. Sử dụng cho high availability, disaster recovery hoặc migration tiến triển giữa các môi trường. mTLS hoạt động cross-cluster với root CA dùng chung.

### #612. ServiceEntry trong Istio là gì và khi nào sử dụng nó?
**Mức độ:** `Senior`

Một ServiceEntry cho phép thêm các service bên ngoài (ngoài mesh) vào registry nội bộ của Istio để làm chúng hiển thị và có thể quản lý. Sử dụng cho các API bên ngoài (ví dụ: api.stripe.com), cơ sở dữ liệu cloud hoặc các service legacy ngoài mesh. ServiceEntry kích hoạt traffic management (timeout, retry), security (egress policy) và observability trên lưu lượng đi ra. Kết hợp với Egress Gateway để tập trung hóa và kiểm toán truy cập bên ngoài. Định nghĩa hosts, port, location (MESH_EXTERNAL hoặc MESH_INTERNAL) và resolution (DNS, STATIC).

### #613. Các trường hợp sử dụng chính để áp dụng một service mesh như Istio là gì?
**Mức độ:** `Senior`

Các trường hợp sử dụng chính bao gồm: microservices phức tạp yêu cầu observability chi tiết (trace, metric theo service), bảo mật zero-trust với mTLS tự động giữa các service, traffic management nâng cao (canary, A/B testing, mirroring), khả năng phục hồi với retry/timeout/circuit breaker mà không cần thay đổi code, multi-cluster cho HA hoặc migration cloud, compliance yêu cầu kiểm toán lưu lượng và migration tiến triển từ monolith sang microservices. Tránh cho các ứng dụng đơn giản hoặc các nhóm không có chuyên môn ops vì Istio thêm độ phức tạp vận hành.

### #614. Tác động của sidecar Istio đối với tài nguyên là gì và cách tối ưu hóa như thế nào?
**Mức độ:** `Senior`

Mỗi sidecar Envoy tiêu thụ khoảng 50-100 MB bộ nhớ và 0.1-0.2 vCPU khi nhàn rỗi, làm tăng đáng kể mức tiêu thụ trong các cluster lớn. Tối ưu hóa bằng cách cấu hình resource requests/limits phù hợp cho sidecar, sử dụng tài nguyên Sidecar để giới hạn cấu hình được phân phối đến các proxy (giảm bộ nhớ), bật resource auto-tuning, loại trừ các pod không quan trọng khỏi việc inject thông qua annotation, xem xét Istio Ambient Mesh (không có sidecar) để giảm overhead. Giám sát các metric sidecar để điều chỉnh giới hạn và tránh OOMKilled.
