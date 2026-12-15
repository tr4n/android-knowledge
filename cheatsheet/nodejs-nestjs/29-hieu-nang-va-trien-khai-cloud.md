# 29. Hiệu năng và triển khai Cloud

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 30
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#614** (`Senior`) — Cách tiếp cận nào tối ưu việc triển khai container NestJS trong AWS ECS?
- **#615** (`Senior`) — Các pha chính của event loop trong Node.js là gì?
- **#616** (`Senior`) — Tác động của một thao tác chặn (blocking I/O) trong Node.js là gì?
- **#617** (`Senior`) — Làm thế nào để xác định memory leak trong ứng dụng Node.js ở môi trường production?
- **#618** (`Senior`) — Dùng công cụ nào để profiling hiệu năng CPU trong ứng dụng NestJS?
- **#619** (`Senior`) — Sự khác biệt giữa setImmediate() và process.nextTick() là gì?
- **#620** (`Senior`) — Làm thế nào để tối ưu một query TypeORM gây ra N+1 queries?
- **#621** (`Senior`) — Chiến lược nén HTTP nào được khuyến nghị cho API NestJS?
- **#622** (`Senior`) — Làm thế nào để đo thời gian phản hồi của một request trong NestJS?
- **#623** (`Senior`) — Nguyên nhân phổ biến nhất gây memory leak trong Node.js là gì?
- **#624** (`Senior`) — Clustering hoạt động như thế nào trong Node.js?
- **#625** (`Senior`) — Sự khác biệt giữa cluster module và worker threads là gì?
- **#626** (`Senior`) — Khi nào nên dùng worker threads trong ứng dụng NestJS?
- **#627** (`Senior`) — Làm thế nào để xử lý load balancing với nhiều instance NestJS?
- **#628** (`Senior`) — Chiến lược caching HTTP nào cải thiện hiệu năng phía client?
- **#629** (`Senior`) — Làm thế nào để triển khai cache Redis với chiến lược Cache-Aside trong NestJS?
- **#630** (`Senior`) — Hạn chế mở rộng theo chiều ngang của một ứng dụng Node.js stateful là gì?
- **#631** (`Senior`) — Làm thế nào để tối ưu các kết nối cơ sở dữ liệu trong một pool?
- **#632** (`Senior`) — Kỹ thuật nào giúp giảm latency cho các API công khai quốc tế?
- **#633** (`Senior`) — Làm thế nào để phát hiện bottleneck I/O trong Node.js?
- **#634** (`Senior`) — Dịch vụ AWS nào phù hợp nhất để triển khai một ứng dụng NestJS đã được container hóa?
- **#635** (`Senior`) — Lợi ích của kiến trúc serverless với AWS Lambda cho Node.js là gì?
- **#636** (`Senior`) — Làm thế nào để giảm cold start của một hàm Lambda Node.js?
- **#637** (`Senior`) — Chiến lược deployment nào giảm thiểu downtime trong một release?
- **#638** (`Senior`) — Một deployment Canary hoạt động như thế nào?
- **#639** (`Senior`) — Sự khác biệt giữa vertical scaling và horizontal scaling là gì?
- **#640** (`Senior`) — Pattern cloud-native nào cải thiện khả năng phục hồi của ứng dụng NestJS?
- **#641** (`Senior`) — Làm thế nào để giám sát hiệu năng của một ứng dụng NestJS ở môi trường production?
- **#642** (`Senior`) — Lợi thế chính của auto-scaling theo chiều ngang dựa trên metric là gì?
- **#643** (`Senior`) — Cách tiếp cận nào tối ưu việc triển khai container NestJS trong AWS ECS?

---

## Câu hỏi & Câu trả lời nhanh

### #614. Cách tiếp cận nào tối ưu việc triển khai container NestJS trong AWS ECS?
**Mức độ:** `Senior`

Để tối ưu việc triển khai ECS cho container NestJS: dùng multi-stage Docker builds để giảm kích thước image cuối (build stage + production stage tối thiểu), tận dụng Docker layer caching để tăng tốc build, dùng ECR (Elastic Container Registry) cùng region để giảm latency, cấu hình health checks phù hợp, dùng Fargate để đơn giản hóa quản lý, định nghĩa resource limits (CPU/memory) tối ưu, triển khai graceful shutdown cho SIGTERM. Một image Node.js alpine được tối ưu có thể <100MB so với >1GB khi không tối ưu.

### #615. Các pha chính của event loop trong Node.js là gì?
**Mức độ:** `Senior`

Event loop của Node.js có sáu pha chính: timers (setTimeout/setInterval), pending callbacks (các I/O callback bị trì hoãn), idle/prepare (nội bộ), poll (lấy các sự kiện I/O mới), check (setImmediate), và close callbacks. Mỗi pha có một hàng đợi FIFO các callback để thực thi. Pha poll quan trọng nhất vì nó xử lý các sự kiện I/O.

### #616. Tác động của một thao tác chặn (blocking I/O) trong Node.js là gì?
**Mức độ:** `Senior`

Một thao tác chặn trong Node.js sẽ chặn toàn bộ event loop, ngăn tất cả các thao tác khác được xử lý. Điều này làm giảm hiệu năng nghiêm trọng vì Node.js là đơn luồng. Các thao tác đồng bộ như fs.readFileSync, crypto.pbkdf2Sync, hoặc các vòng lặp nặng sẽ chặn thread chính. Luôn dùng phiên bản bất đồng bộ hoặc ủy thác cho worker threads.

### #617. Làm thế nào để xác định memory leak trong ứng dụng Node.js ở môi trường production?
**Mức độ:** `Senior`

Để xác định memory leak trong production, hãy giám sát mức sử dụng bộ nhớ bằng các công cụ APM như New Relic, Datadog hoặc PM2, quan sát sự tăng trưởng liên tục của heap, và chụp heap snapshot bằng Chrome DevTools hoặc clinic.js. Dấu hiệu bao gồm sự gia tăng liên tục của process.memoryUsage().heapUsed và crash với FATAL ERROR: HEAP OUT OF MEMORY. Heap snapshot cho phép so sánh bộ nhớ ở các thời điểm khác nhau và xác định các đối tượng không được giải phóng.

### #618. Dùng công cụ nào để profiling hiệu năng CPU trong ứng dụng NestJS?
**Mức độ:** `Senior`

Để profiling hiệu năng CPU, hãy dùng clinic.js (clinic doctor, clinic flame, clinic bubbleprof) cung cấp phân tích toàn diện về bottleneck CPU, hoặc profiler tích hợp sẵn của Node.js với cờ --prof rồi node --prof-process. Chrome DevTools cũng có thể profiling qua --inspect. Các công cụ này xác định các hàm tiêu tốn CPU nhiều nhất, các hot path, và cơ hội tối ưu. Clinic flame tạo ra các flamegraph trực quan rất hữu ích.

### #619. Sự khác biệt giữa setImmediate() và process.nextTick() là gì?
**Mức độ:** `Senior`

process.nextTick() thực thi callback ở cuối pha hiện tại của event loop, trước khi chuyển sang pha tiếp theo, trong khi setImmediate() thực thi callback trong pha check của lần lặp event loop tiếp theo. process.nextTick() có độ ưu tiên cao hơn và có thể chặn event loop nếu dùng đệ quy. setImmediate() an toàn hơn cho các thao tác bất đồng bộ vì nó cho phép event loop xử lý I/O giữa các lần thực thi.

### #620. Làm thế nào để tối ưu một query TypeORM gây ra N+1 queries?
**Mức độ:** `Senior`

Vấn đề N+1 xảy ra khi một query tải các entity rồi thực hiện thêm một query cho mỗi relation. Giải pháp là dùng eager loading với relations trong find() hoặc leftJoinAndSelect trong QueryBuilder. Điều này biến N+1 queries thành một query duy nhất với JOIN. Một cách khác là dùng DataLoaders để batch các query. Giám sát bằng query logging giúp phát hiện các vấn đề này. Một query được tối ưu sẽ tải toàn bộ dữ liệu một lần với JOIN thay vì thực hiện N query riêng lẻ.

### #621. Chiến lược nén HTTP nào được khuyến nghị cho API NestJS?
**Mức độ:** `Senior`

Đối với API NestJS, hãy dùng middleware compression với gzip (mặc định) hoặc Brotli cho các asset tĩnh. Gzip mang lại sự cân bằng tốt giữa hiệu năng/nén cho JSON, trong khi Brotli cho khả năng nén tốt hơn nhưng tiêu tốn nhiều CPU hơn. Cấu hình một threshold tối thiểu (ví dụ: 1kb) để tránh nén các response nhỏ. Tắt nén cho stream và các hình ảnh đã được nén. Các reverse proxy như NGINX cũng có thể xử lý nén một cách hiệu quả.

### #622. Làm thế nào để đo thời gian phản hồi của một request trong NestJS?
**Mức độ:** `Senior`

Để đo thời gian phản hồi, hãy tạo một interceptor ghi lại timestamp ở đầu request và tính chênh lệch ở cuối bằng toán tử tap của RxJS. Một cách khác là dùng middleware Express ghi lại thời gian bằng performance.now() hoặc Date.now(). Ghi log các metric bằng Winston/Pino và gửi đến hệ thống giám sát như Prometheus, Datadog hoặc New Relic. Interceptor được ưu tiên hơn vì chúng tích hợp với hệ thống NestJS và có thể xử lý lỗi.

### #623. Nguyên nhân phổ biến nhất gây memory leak trong Node.js là gì?
**Mức độ:** `Senior`

Nguyên nhân phổ biến nhất gây memory leak là quên dọn dẹp các event listener, timer (setTimeout/setInterval), hoặc callback giữ tham chiếu đến đối tượng. Các closure bắt giữ biến lớn, cache không giới hạn kích thước, và biến toàn cục tích lũy dữ liệu cũng là những nguyên nhân phổ biến. Luôn dùng clearTimeout, clearInterval, removeListener và triển khai chiến lược cache với TTL và limit. WeakMap và WeakSet cho phép garbage collection tự động.

### #624. Clustering hoạt động như thế nào trong Node.js?
**Mức độ:** `Senior`

Module cluster của Node.js cho phép tạo các tiến trình con (worker) chia sẻ cùng một cổng server. Tiến trình master fork nhiều worker (thường mỗi CPU core một worker) và phân phối các kết nối đến qua round-robin. Mỗi worker là một tiến trình Node.js hoàn chỉnh với event loop và bộ nhớ riêng. Điều này cho phép tận dụng CPU đa lõi và cải thiện tính khả dụng vì nếu một worker bị crash, các worker khác vẫn tiếp tục chạy.

### #625. Sự khác biệt giữa cluster module và worker threads là gì?
**Mức độ:** `Senior`

Cluster module tạo các tiến trình hoàn chỉnh, biệt lập với bộ nhớ và event loop riêng, lý tưởng để mở rộng các server HTTP trên nhiều CPU core. Worker threads tạo các thread nhẹ trong cùng một tiến trình chia sẻ bộ nhớ qua SharedArrayBuffer, phù hợp cho các phép tính nặng về CPU mà không chặn event loop chính. Cluster = mở rộng I/O và request HTTP, Worker threads = chuyển giao các phép tính nặng. PM2 có thể xử lý clustering tự động.

### #626. Khi nào nên dùng worker threads trong ứng dụng NestJS?
**Mức độ:** `Senior`

Dùng worker threads cho các thao tác nặng về CPU có thể chặn event loop: xử lý hình ảnh, nén/giải nén, encryption/hashing nặng, parsing tệp lớn, các phép tính phức tạp. Không dùng cho các thao tác I/O (DB, HTTP) vốn đã bất đồng bộ. NestJS có thể tích hợp worker threads qua custom provider hoặc microservices. Luôn đo overhead giao tiếp giữa các thread để xác nhận lợi ích về hiệu năng.

### #627. Làm thế nào để xử lý load balancing với nhiều instance NestJS?
**Mức độ:** `Senior`

Đối với load balancing, hãy dùng một reverse proxy như NGINX, HAProxy, hoặc cloud load balancer (AWS ALB, GCP Load Balancer). Cấu hình chiến lược round-robin, least connections, hoặc IP hash tùy theo nhu cầu. Đối với session, hãy dùng một store bên ngoài như Redis mà mọi instance đều truy cập được. Sticky session (session affinity) có thể được cấu hình nhưng làm giảm tính linh hoạt. Health check endpoint cho phép load balancer phát hiện các instance bị lỗi.

### #628. Chiến lược caching HTTP nào cải thiện hiệu năng phía client?
**Mức độ:** `Senior`

Đối với caching HTTP phía client, hãy dùng các header Cache-Control, ETag và Last-Modified. Cache-Control: max-age=3600 cho phép browser cache response. ETag cho phép xác thực có điều kiện với If-None-Match để trả về 304 Not Modified nếu không thay đổi. Kết hợp với CDN cho các asset tĩnh. Đối với API, dùng Cache-Control: no-cache với ETag để luôn xác thực nhưng tránh tải lại nếu không thay đổi. Stale-while-revalidate mang lại sự cân bằng tốt giữa UX và freshness.

### #629. Làm thế nào để triển khai cache Redis với chiến lược Cache-Aside trong NestJS?
**Mức độ:** `Senior`

Chiến lược Cache-Aside (lazy loading) đọc cache trước, nếu miss thì đọc DB rồi cache lại. Trong NestJS, hãy tạo CacheInterceptor tùy chỉnh hoặc dùng @nestjs/cache-manager với store Redis. Kiểm tra cache.get(key), nếu null thì gọi DB, rồi cache.set(key, value, ttl). Định nghĩa TTL phù hợp để cân bằng freshness và hiệu năng. Triển khai cache invalidation khi có mutation (POST/PUT/DELETE). Chiến lược này đơn giản và bền bỉ vì app vẫn hoạt động ngay cả khi Redis bị down.

### #630. Hạn chế mở rộng theo chiều ngang của một ứng dụng Node.js stateful là gì?
**Mức độ:** `Senior`

Các ứng dụng stateful (lưu trạng thái trong bộ nhớ cục bộ) không thể mở rộng theo chiều ngang một cách suôn sẻ vì mỗi instance có trạng thái riêng. Session trong bộ nhớ, cache cục bộ, và biến toàn cục không được chia sẻ giữa các instance. Giải pháp: đưa trạng thái ra ngoài vào Redis, dùng sticky session (chưa tối ưu), hoặc làm app stateless. Các app stateless mở rộng vô hạn vì bất kỳ instance nào cũng có thể xử lý bất kỳ request nào. Stateless là điều kiện tiên quyết cho cloud-native và container.

### #631. Làm thế nào để tối ưu các kết nối cơ sở dữ liệu trong một pool?
**Mức độ:** `Senior`

Để tối ưu connection pool, cấu hình số lượng kết nối phù hợp dựa trên CPU core (công thức phổ biến: cores * 2 + effective_spindle_count). Định nghĩa min và max để tránh tạo/hủy thường xuyên. Cấu hình connection timeout, idle timeout, và max lifetime. Giám sát các metric: active connections, idle connections, wait time. Pool quá nhỏ gây timeout, quá lớn làm quá tải DB. Kiểm thử tải để tìm giá trị tối ưu. TypeORM và Prisma cung cấp cấu hình pool chi tiết.

### #632. Kỹ thuật nào giúp giảm latency cho các API công khai quốc tế?
**Mức độ:** `Senior`

Để giảm latency quốc tế, hãy triển khai ứng dụng tại nhiều khu vực địa lý (multi-region deployment) và dùng CDN toàn cầu với edge location (Cloudflare, CloudFront). Triển khai geo-routing để định tuyến người dùng đến server gần nhất. Dùng edge caching để phục vụ response trực tiếp từ các edge location. Cân nhắc các cơ sở dữ liệu phân tán như DynamoDB Global Tables hoặc CockroachDB để sao chép dữ liệu gần người dùng. Latency mạng liên lục địa bị giới hạn về mặt vật lý bởi tốc độ ánh sáng.

### #633. Làm thế nào để phát hiện bottleneck I/O trong Node.js?
**Mức độ:** `Senior`

Để phát hiện bottleneck I/O, hãy giám sát các metric event loop delay bằng các thư viện như event-loop-stats hoặc perf_hooks. Event loop lag cao (>100ms) cho thấy event loop bị bão hòa do chờ I/O. Dùng clinic.js doctor để tự động phát hiện bottleneck I/O so với CPU. Giám sát pending callback và độ sâu của callback queue. Các công cụ APM như New Relic hiển thị thời gian dành cho I/O bên ngoài (DB, HTTP). Nếu CPU thấp nhưng latency cao, thì có lẽ là do I/O.

### #634. Dịch vụ AWS nào phù hợp nhất để triển khai một ứng dụng NestJS đã được container hóa?
**Mức độ:** `Senior`

AWS ECS (Elastic Container Service) hoặc EKS (Elastic Kubernetes Service) phù hợp nhất để triển khai NestJS đã container hóa. ECS Fargate cung cấp triển khai serverless mà không cần quản lý server, lý tưởng để đơn giản hóa hạ tầng. EKS phù hợp với nhu cầu Kubernetes nâng cao. AWS App Runner là một lựa chọn đơn giản cho các trường hợp sử dụng cơ bản. Cả ba đều cung cấp auto-scaling, load balancing, và tích hợp CloudWatch. ECS Fargate thường là sự cân bằng tốt nhất giữa tính đơn giản/sức mạnh cho hầu hết các app NestJS.

### #635. Lợi ích của kiến trúc serverless với AWS Lambda cho Node.js là gì?
**Mức độ:** `Senior`

Lợi ích của Lambda bao gồm: zero server management, auto-scaling tự động lên đến hàng nghìn lần thực thi đồng thời, pay-per-invocation (tối ưu chi phí cho lưu lượng biến động), cold start thấp hơn cho Node.js so với Java, tích hợp native với các dịch vụ AWS (API Gateway, DynamoDB, S3). Nhược điểm: cold start (có thể tối ưu bằng provisioned concurrency), timeout tối đa 15 phút, trạng thái không bền vững. Lý tưởng cho workload không thường xuyên, API đơn giản, event-driven processing. Ít phù hợp cho websocket dài hạn hoặc workload nặng CPU liên tục.

### #636. Làm thế nào để giảm cold start của một hàm Lambda Node.js?
**Mức độ:** `Senior`

Để giảm cold start Lambda: giảm thiểu kích thước bundle (loại trừ devDependencies, tree-shaking), dùng ARM64 (Graviton2) nhanh hơn x86, tăng RAM được cấp phát (cũng cải thiện CPU), dùng provisioned concurrency cho các hàm quan trọng (chi phí thêm), khởi tạo kết nối DB/cache bên ngoài handler (tái sử dụng giữa các lần gọi), tránh các import nặng, cân nhắc Lambda SnapStart (Java) hoặc tương đương. Cold start Node.js thường là 200-500ms, có thể tối ưu xuống <200ms.

### #637. Chiến lược deployment nào giảm thiểu downtime trong một release?
**Mức độ:** `Senior`

Triển khai Blue/Green giảm thiểu downtime xuống gần như bằng không. Duy trì hai môi trường giống hệt nhau (Blue = production hiện tại, Green = phiên bản mới). Triển khai lên Green, kiểm thử, rồi chuyển traffic qua load balancer. Rollback tức thì bằng cách chuyển lại Blue nếu có vấn đề. Rolling update và Canary deployment cũng cung cấp zero downtime. Rolling thay thế các instance dần dần, Canary định tuyến một % nhỏ traffic đến phiên bản mới rồi tăng dần. Blue/Green đơn giản và an toàn nhất nhưng tốn gấp đôi tài nguyên tạm thời.

### #638. Một deployment Canary hoạt động như thế nào?
**Mức độ:** `Senior`

Triển khai Canary định tuyến traffic dần dần đến phiên bản mới để phát hiện vấn đề trước khi rollout toàn bộ. Bắt đầu với 5% traffic đến phiên bản mới, giám sát các metric (lỗi, latency, business metrics), tăng dần lên 10%, 25%, 50%, 100% nếu mọi thứ ổn. Rollback ngay lập tức nếu phát hiện bất thường. Cần một load balancer có khả năng weighted routing (ALB, NGINX, Istio). An toàn hơn triển khai trực tiếp nhưng phức tạp hơn để điều phối. Các công cụ như Flagger tự động hóa quy trình.

### #639. Sự khác biệt giữa vertical scaling và horizontal scaling là gì?
**Mức độ:** `Senior`

Vertical scaling (scale up) tăng tài nguyên của một server đơn (nhiều CPU, RAM, ổ đĩa hơn). Đơn giản nhưng bị giới hạn bởi phần cứng tối đa và single point of failure. Horizontal scaling (scale out) thêm nhiều server giống hệt nhau phía sau một load balancer. Phức tạp hơn nhưng cung cấp khả năng mở rộng gần như vô hạn và tính sẵn sàng cao. Node.js ưa chuộng horizontal scaling vì đơn luồng theo mỗi tiến trình. Các app cloud-native ưu tiên horizontal scaling với container và auto-scaling group. Vertical scaling hữu ích để mở rộng nhanh trong ngắn hạn.

### #640. Pattern cloud-native nào cải thiện khả năng phục hồi của ứng dụng NestJS?
**Mức độ:** `Senior`

Các pattern cloud-native thiết yếu bao gồm: Circuit Breaker (dừng các lệnh gọi đến dịch vụ bị lỗi), Retry with exponential backoff (thử lại với độ trễ tăng dần), Timeout (giới hạn thời gian chờ), Bulkhead (cô lập tài nguyên theo dịch vụ), Health checks (phát hiện các instance bị lỗi). Triển khai bằng các thư viện như opossum (circuit breaker), axios-retry, hoặc dùng service mesh như Istio. Các pattern này ngăn cascading failure và cải thiện fault tolerance. Circuit Breaker đặc biệt quan trọng cho các lệnh gọi dịch vụ bên ngoài.

### #641. Làm thế nào để giám sát hiệu năng của một ứng dụng NestJS ở môi trường production?
**Mức độ:** `Senior`

Để giám sát hiệu năng ở production, hãy dùng một stack observability hoàn chỉnh: APM (New Relic, Datadog, Dynatrace) cho metric ứng dụng, Prometheus + Grafana cho metric hạ tầng và custom metrics, distributed tracing (Jaeger, Zipkin) để theo dõi các request cross-service, structured logging với Winston/Pino tới ELK stack hoặc CloudWatch. Giám sát: latency P50/P95/P99, error rate, throughput, CPU/memory, event loop lag, database query time. Cấu hình cảnh báo ở các ngưỡng quan trọng. Distributed tracing rất quan trọng cho kiến trúc microservices.

### #642. Lợi thế chính của auto-scaling theo chiều ngang dựa trên metric là gì?
**Mức độ:** `Senior`

Auto-scaling theo chiều ngang dựa trên metric (CPU, memory, request count, custom metrics) tự động điều chỉnh số lượng instance dựa trên tải thực tế. Điều này tối ưu chi phí (scale down trong giai đoạn thấp) đồng thời đảm bảo hiệu năng (scale up khi cao điểm). Cấu hình target value (ví dụ: duy trì CPU ở 70%), cooldown period để tránh flapping, và giới hạn min/max. AWS Auto Scaling Groups, Kubernetes HPA, và ECS Service Auto Scaling triển khai pattern này. Custom metrics (ví dụ: queue depth) cung cấp khả năng scaling chính xác hơn so với chỉ dùng CPU.

### #643. Cách tiếp cận nào tối ưu việc triển khai container NestJS trong AWS ECS?
**Mức độ:** `Senior`

Để tối ưu việc triển khai ECS cho container NestJS: dùng multi-stage Docker builds để giảm kích thước image cuối (build stage + production stage tối thiểu), tận dụng Docker layer caching để tăng tốc build, dùng ECR (Elastic Container Registry) cùng region để giảm latency, cấu hình health checks phù hợp, dùng Fargate để đơn giản hóa quản lý, định nghĩa resource limits (CPU/memory) tối ưu, triển khai graceful shutdown cho SIGTERM. Một image Node.js alpine được tối ưu có thể <100MB so với >1GB khi không tối ưu.
