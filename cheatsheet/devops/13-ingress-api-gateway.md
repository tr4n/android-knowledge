# 13. Ingress & API Gateway

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#267** (`Mid-level`) — Vai trò chính của Ingress trong Kubernetes là gì?
- **#268** (`Mid-level`) — Sự khác biệt giữa Ingress và Service kiểu LoadBalancer là gì?
- **#269** (`Mid-level`) — Ingress Controller trong Kubernetes là gì?
- **#270** (`Mid-level`) — Các Ingress Controller phổ biến nhất năm 2025 là gì?
- **#271** (`Mid-level`) — Làm thế nào để cấu hình routing dựa trên host với Ingress?
- **#272** (`Mid-level`) — Làm thế nào để cấu hình routing dựa trên path với Ingress?
- **#273** (`Mid-level`) — TLS termination trong ngữ cảnh Ingress là gì?
- **#274** (`Mid-level`) — cert-manager là gì và nó tích hợp với Ingress như thế nào?
- **#275** (`Mid-level`) — Annotation Ingress nào kích hoạt tạo chứng chỉ tự động với cert-manager?
- **#276** (`Mid-level`) — Gateway API trong Kubernetes là gì và nó so sánh với Ingress như thế nào?
- **#277** (`Mid-level`) — Làm thế nào để debug một vấn đề Ingress trả về lỗi 503 Service Unavailable?
- **#278** (`Mid-level`) — Làm thế nào để xác minh các rule Ingress được áp dụng đúng bởi controller?
- **#279** (`Mid-level`) — Sự khác biệt giữa IngressClass và Ingress Controller là gì?
- **#280** (`Mid-level`) — Làm thế nào để triển khai chuyển hướng HTTP sang HTTPS với Ingress?
- **#281** (`Mid-level`) — Challenge ACME HTTP-01 trong ngữ cảnh của cert-manager là gì?
- **#282** (`Mid-level`) — Làm thế nào để cấu hình nhiều Ingress Controller trong cùng một cluster Kubernetes?
- **#283** (`Mid-level`) — Làm thế nào để triển khai canary deployment với Ingress?
- **#284** (`Mid-level`) — Làm thế nào để triển khai rate limiting với Ingress?
- **#285** (`Mid-level`) — Làm thế nào để chẩn đoán vấn đề chứng chỉ TLS hết hạn trên Ingress với cert-manager?
- **#286** (`Mid-level`) — Đâu là best practice để bảo mật Ingress trong production?

---

## Câu hỏi & Câu trả lời nhanh

### #267. Vai trò chính của Ingress trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Ingress expose các dịch vụ HTTP và HTTPS từ bên ngoài cluster đến các dịch vụ nội bộ, với routing dựa trên rule (host, path). Cho phép quản lý nhiều dịch vụ qua một IP public duy nhất, không giống các dịch vụ LoadBalancer cần một IP cho mỗi dịch vụ. Ingress cũng cung cấp TLS termination, redirect và routing dựa trên nội dung.

### #268. Sự khác biệt giữa Ingress và Service kiểu LoadBalancer là gì?
**Mức độ:** `Mid-level`

Service LoadBalancer tạo ra một load balancer cloud chuyên dụng với một IP public duy nhất cho mỗi dịch vụ, có thể tốn kém với nhiều dịch vụ. Ingress sử dụng một điểm vào duy nhất (một IP) để định tuyến traffic đến nhiều dịch vụ backend qua các rule routing (host-based, path-based). Ingress cần Ingress Controller để hoạt động, trong khi LoadBalancer được quản lý trực tiếp bởi cloud provider.

### #269. Ingress Controller trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Ingress Controller là một thành phần theo dõi Kubernetes API để phát hiện các resource Ingress, sau đó tự động cấu hình reverse proxy (như NGINX, Traefik, HAProxy) để triển khai các rule routing được định nghĩa. Không giống các controller Kubernetes khác được tích hợp mặc định, Ingress Controller phải được cài đặt riêng. Nó dịch các rule Ingress thành cấu hình proxy thực tế.

### #270. Các Ingress Controller phổ biến nhất năm 2025 là gì?
**Mức độ:** `Mid-level`

NGINX Ingress Controller được sử dụng nhiều nhất nhờ tính ổn định và hiệu năng. Traefik được đánh giá cao về tính đơn giản và các tính năng hiện đại (hỗ trợ Gateway API gốc, dashboard tích hợp). HAProxy Ingress cung cấp hiệu năng cao. AWS ALB Ingress Controller tích hợp gốc với Application Load Balancer. Istio Ingress Gateway là một phần của service mesh. Việc lựa chọn phụ thuộc vào nhu cầu (đơn giản, hiệu năng, tích hợp cloud, service mesh).

### #271. Làm thế nào để cấu hình routing dựa trên host với Ingress?
**Mức độ:** `Mid-level`

Routing dựa trên host được cấu hình qua trường 'host' trong các rule Ingress. Ví dụ, api.example.com có thể route đến dịch vụ backend-api, và app.example.com đến frontend-app. Mỗi rule 'host' có thể chứa nhiều path. Bạn có thể định nghĩa nhiều host trong một Ingress duy nhất, hoặc tạo các Ingress riêng cho mỗi domain. Một host trống khớp với tất cả các request không có khớp host.

### #272. Làm thế nào để cấu hình routing dựa trên path với Ingress?
**Mức độ:** `Mid-level`

Routing dựa trên path sử dụng trường 'paths' trong các rule Ingress. Ví dụ, '/api' có thể route đến backend-service, '/app' đến frontend-service. Có hai kiểu khớp: 'Prefix' (tiền tố, ví dụ: /api/users khớp với /api) và 'Exact' (khớp chính xác, ví dụ: chỉ /api). Thứ tự rule và độ ưu tiên khớp phụ thuộc vào Ingress Controller được sử dụng. Kết hợp host + path cho phép routing rất chi tiết.

### #273. TLS termination trong ngữ cảnh Ingress là gì?
**Mức độ:** `Mid-level`

TLS termination có nghĩa là Ingress Controller giải mã traffic HTTPS đến bằng cách sử dụng chứng chỉ TLS được lưu trữ trong Secret Kubernetes, sau đó chuyển tiếp traffic dưới dạng HTTP (không mã hóa) đến các dịch vụ backend. Điều này mang lại lợi ích: tập trung hóa chứng chỉ, giảm tải CPU trên backend, đơn giản hóa quản lý TLS. Secret phải chứa tls.crt và tls.key. Hoặc, bạn có thể sử dụng TLS passthrough nơi traffic vẫn được mã hóa đến backend.

### #274. cert-manager là gì và nó tích hợp với Ingress như thế nào?
**Mức độ:** `Mid-level`

cert-manager là một operator Kubernetes tự động hóa quản lý chứng chỉ TLS. Nó tích hợp với các Certificate Authority như Let's Encrypt để tự động cấp, gia hạn và thu hồi chứng chỉ. Sử dụng các annotation Ingress (ví dụ: cert-manager.io/cluster-issuer), cert-manager tự động tạo Secret TLS cho Ingress. Nó xử lý các challenge ACME (HTTP-01 hoặc DNS-01) và gia hạn chứng chỉ trước khi hết hạn, loại bỏ quản lý chứng chỉ thủ công.

### #275. Annotation Ingress nào kích hoạt tạo chứng chỉ tự động với cert-manager?
**Mức độ:** `Mid-level`

Annotation 'cert-manager.io/cluster-issuer' (hoặc 'cert-manager.io/issuer' cho một Issuer namespaced) chỉ định Issuer hoặc ClusterIssuer nào sẽ sử dụng để cấp chứng chỉ. cert-manager theo dõi các Ingress với annotation này và tự động tạo một resource Certificate và Secret TLS. Trường 'tls' của Ingress cũng phải được cấu hình với các host và tên Secret. cert-manager sẽ tự động gia hạn chứng chỉ trước khi hết hạn.

### #276. Gateway API trong Kubernetes là gì và nó so sánh với Ingress như thế nào?
**Mức độ:** `Mid-level`

Gateway API là thế hệ tiếp theo của quản lý traffic Kubernetes, được thiết kế để thay thế Ingress với tính linh hoạt và biểu cảm hơn. Nó giới thiệu các resource riêng biệt (Gateway, HTTPRoute, GRPCRoute) để phân tách trách nhiệm tốt hơn giữa các operator hạ tầng và các nhà phát triển. Nó hỗ trợ gốc các trường hợp sử dụng nâng cao (traffic splitting, header matching, retry policies) cần annotation tùy chỉnh trong Ingress. Gateway API đã trở nên ổn định (GA) và được áp dụng bởi các Ingress Controllers hiện đại như Traefik, Istio, Envoy Gateway.

### #277. Làm thế nào để debug một vấn đề Ingress trả về lỗi 503 Service Unavailable?
**Mức độ:** `Mid-level`

Lỗi 503 có nghĩa là Ingress Controller không thể tiếp cận backend. Đầu tiên kiểm tra Service tồn tại và có Endpoints hoạt động với 'kubectl get endpoints'. Xác minh pod backend đang Running và Ready. Kiểm tra log Ingress Controller bằng 'kubectl logs' để xem lỗi kết nối. Kiểm tra các rule Ingress (serviceName, servicePort đúng). Kiểm tra kết nối trực tiếp đến Service với port-forward. Kiểm tra NetworkPolicies có thể chặn traffic.

### #278. Làm thế nào để xác minh các rule Ingress được áp dụng đúng bởi controller?
**Mức độ:** `Mid-level`

Sử dụng 'kubectl describe ingress' để xem các sự kiện, địa chỉ IP được gán và các rule đã cấu hình. Kiểm tra rằng trường 'Address' được điền (cho biết controller đã cấp load balancer). Kiểm tra log pod Ingress Controller để xem các lần reload cấu hình. Kiểm tra với curl chỉ định header Host để xác minh routing host-based. Sử dụng 'kubectl get ingress -o yaml' để xem annotation và status. Một số controller như NGINX cung cấp endpoint trạng thái phơi bày cấu hình hiện tại.

### #279. Sự khác biệt giữa IngressClass và Ingress Controller là gì?
**Mức độ:** `Mid-level`

IngressClass là một resource Kubernetes định nghĩa Ingress Controller nào nên xử lý một Ingress cụ thể. Nó cho phép có nhiều controller trong cùng một cluster (ví dụ: nginx và traefik đồng thời). Ingress tham chiếu một IngressClass qua trường 'ingressClassName'. Ingress Controller là thành phần thực tế (pod) đọc Ingress với class của nó và cấu hình proxy. Một IngressClass có thể được đánh dấu là default với annotation 'ingressclass.kubernetes.io/is-default-class', áp dụng cho Ingress không có class được chỉ định.

### #280. Làm thế nào để triển khai chuyển hướng HTTP sang HTTPS với Ingress?
**Mức độ:** `Mid-level`

Phương pháp phụ thuộc vào Ingress Controller được sử dụng. Đối với NGINX Ingress, thêm annotation 'nginx.ingress.kubernetes.io/ssl-redirect: "true"' buộc chuyển hướng 301 từ HTTP sang HTTPS. Đối với Traefik, sử dụng 'traefik.ingress.kubernetes.io/redirect-entry-point: https'. Bạn cũng phải cấu hình khối 'tls' trong Ingress với chứng chỉ. Một số controller tự động chuyển hướng nếu TLS được cấu hình. Bạn cũng có thể tạo hai Ingress riêng biệt (HTTP và HTTPS) để kiểm soát chi tiết hơn.

### #281. Challenge ACME HTTP-01 trong ngữ cảnh của cert-manager là gì?
**Mức độ:** `Mid-level`

Challenge HTTP-01 là một phương pháp xác thực domain được Let's Encrypt sử dụng để chứng minh người yêu cầu kiểm soát domain. cert-manager tạm thời tạo một pod và Ingress expose một token cụ thể tại http://domain.com/.well-known/acme-challenge/TOKEN. Máy chủ ACME của Let's Encrypt thực hiện một request HTTP để xác minh token. Nếu được xác thực, chứng chỉ được phát hành. Phương pháp này yêu cầu port 80 phải có thể truy cập công khai và hoạt động tốt cho các domain công khai, nhưng không cho các chứng chỉ wildcard (yêu cầu DNS-01).

### #282. Làm thế nào để cấu hình nhiều Ingress Controller trong cùng một cluster Kubernetes?
**Mức độ:** `Mid-level`

Tạo nhiều IngressClass với tên khác nhau (ví dụ: nginx, traefik). Triển khai mỗi Ingress Controller với một tham số chỉ định IngressClass nào nó nên theo dõi (ví dụ: --ingress-class=nginx cho NGINX Ingress Controller). Mỗi Ingress tham chiếu class của nó qua trường 'ingressClassName'. Bạn có thể đánh dấu một class là default với annotation 'ingressclass.kubernetes.io/is-default-class: "true"'. Các trường hợp sử dụng: nginx cho các ứng dụng công khai, traefik cho các ứng dụng nội bộ, hoặc tách dev/prod trong cùng một cluster.

### #283. Làm thế nào để triển khai canary deployment với Ingress?
**Mức độ:** `Mid-level`

Với NGINX Ingress Controller, sử dụng các annotation canary: 'nginx.ingress.kubernetes.io/canary: "true"' kích hoạt chế độ canary. Sau đó, kiểm soát traffic với 'nginx.ingress.kubernetes.io/canary-weight: "20"' để gửi 20% traffic đến phiên bản mới. Bạn cũng có thể sử dụng 'canary-by-header' để kiểm tra với người dùng cụ thể, hoặc 'canary-by-cookie'. Tạo hai Ingress trỏ đến các Service khác nhau (v1 và v2). Tăng dần trọng số đến 100%. Gateway API cung cấp hỗ trợ traffic splitting gốc nâng cao hơn.

### #284. Làm thế nào để triển khai rate limiting với Ingress?
**Mức độ:** `Mid-level`

Đối với NGINX Ingress Controller, sử dụng các annotation 'nginx.ingress.kubernetes.io/limit-rps: "10"' để giới hạn 10 request mỗi giây cho mỗi IP. Cũng có 'limit-connections' để giới hạn các kết nối đồng thời và 'limit-rpm' cho request mỗi phút. Traefik sử dụng middleware RateLimit trong CRD. Đối với rate limiting nâng cao hơn (mỗi người dùng, mỗi API key), tích hợp một API Gateway như Kong hoặc sử dụng service mesh như Istio với EnvoyFilters. Các annotation cơ bản là đủ để bảo vệ chống lại các lạm dụng đơn giản.

### #285. Làm thế nào để chẩn đoán vấn đề chứng chỉ TLS hết hạn trên Ingress với cert-manager?
**Mức độ:** `Mid-level`

Kiểm tra trạng thái resource Certificate với 'kubectl get certificate' và 'kubectl describe certificate' để xem events và status. Kiểm tra TLS Secret được tham chiếu để xác minh ngày hết hạn với 'kubectl get secret tls-secret -o yaml' rồi decode chứng chỉ với openssl. Kiểm tra log cert-manager để xem lỗi gia hạn. Xác minh ACME challenge (HTTP-01 hoặc DNS-01) có thể hoàn thành. Kiểm tra resource CertificateRequest và Order được tạo bởi cert-manager. Nếu bị kẹt, xóa resource Certificate để buộc tạo lại.

### #286. Đâu là best practice để bảo mật Ingress trong production?
**Mức độ:** `Mid-level`

Best practices bao gồm: bật HTTPS với TLS termination và redirect HTTP sang HTTPS, sử dụng cert-manager để tự động hóa chứng chỉ với Let's Encrypt, cấu hình chính sách bảo mật nghiêm ngặt (HSTS, CSP) qua annotation, triển khai rate limiting để ngăn lạm dụng, hạn chế truy cập với IP allowlist nếu cần, sử dụng OAuth2 proxy hoặc middleware xác thực cho các ứng dụng nhạy cảm, bật WAF (Web Application Firewall) như ModSecurity, giám sát access log và cấu hình cảnh báo về các bất thường, giữ Ingress Controller được cập nhật với các bản vá bảo mật.
