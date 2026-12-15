# 33. Tối ưu hóa hiệu suất

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#699** (`Senior`) — CDN là gì và lợi ích chính của nó là gì?
- **#700** (`Senior`) — Sự khác biệt chính giữa load testing và stress testing là gì?
- **#701** (`Senior`) — Chỉ số nào quan trọng nhất để đo lường hiệu suất mà người dùng cảm nhận trong một load test?
- **#702** (`Senior`) — Công cụ profiling nào trực quan hóa các lệnh gọi hàm và thời gian thực thi của chúng dưới dạng biểu đồ ngang?
- **#703** (`Senior`) — Từ viết tắt RED có ý nghĩa gì trong bối cảnh monitoring dịch vụ?
- **#704** (`Senior`) — Khi nào nên sử dụng chiến lược cache write-through thay vì write-back?
- **#705** (`Senior`) — Sự khác biệt chính giữa Redis và Memcached trong caching phân tán là gì?
- **#706** (`Senior`) — Chiến lược invalidation cache nào hiệu quả nhất cho một danh mục sản phẩm thay đổi thường xuyên?
- **#707** (`Senior`) — Origin shield hoạt động như thế nào trong một CDN như CloudFront?
- **#708** (`Senior`) — Kỹ thuật tối ưu database nào có tác động lớn nhất đến các query JOIN?
- **#709** (`Senior`) — Làm thế nào để chẩn đoán vấn đề N+1 query trong một ứng dụng?
- **#710** (`Senior`) — Ưu điểm chính của connection pooling đối với một database là gì?
- **#711** (`Senior`) — Khi nào nên dùng read replica thay vì cache ứng dụng?
- **#712** (`Senior`) — Sự khác biệt giữa horizontal scaling và vertical scaling là gì?
- **#713** (`Senior`) — Làm thế nào để cấu hình đúng Horizontal Pod Autoscaler (HPA) trong Kubernetes?
- **#714** (`Senior`) — Làm thế nào để chẩn đoán latency 5 giây trên một API endpoint truy vấn database?
- **#715** (`Senior`) — Cần giám sát những metric nào để phát hiện memory leak trong một ứng dụng Node.js?
- **#716** (`Senior`) — Làm thế nào để xác định một bottleneck I/O đĩa trong hệ thống production?
- **#717** (`Senior`) — Cách tiếp cận tốt nhất để tối ưu hóa một trang web có First Contentful Paint (FCP) là 4 giây là gì?
- **#718** (`Senior`) — Cách sử dụng distributed tracing để chẩn đoán latency giữa các service trong kiến trúc microservices là gì?
- **#719** (`Senior`) — Nên áp dụng chiến lược caching nào cho một dashboard analytics với dữ liệu tổng hợp phức tạp?
- **#720** (`Senior`) — Cách đo lường và tối ưu hóa Time To First Byte (TTFB) của một ứng dụng web là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #699. CDN là gì và lợi ích chính của nó là gì?
**Mức độ:** `Senior`

CDN (Content Delivery Network) phân phối các asset tĩnh (hình ảnh, CSS, JS) trên các máy chủ gần người dùng về mặt địa lý. Điều này giảm latency (thường từ 500ms xuống 50ms) và giảm tải cho máy chủ chính. CloudFront (AWS), Cloudflare và Fastly là những ví dụ phổ biến được dùng để cải thiện hiệu suất tổng thể của ứng dụng web.

### #700. Sự khác biệt chính giữa load testing và stress testing là gì?
**Mức độ:** `Senior`

Load testing đánh giá hiệu suất dưới tải bình thường hoặc dự kiến để xác minh hệ thống đáp ứng các SLA (thời gian phản hồi, throughput). Stress testing đẩy hệ thống vượt quá giới hạn của nó để xác định điểm gãy và quan sát hành vi trong điều kiện khắc nghiệt. Stress testing cũng cho thấy hệ thống phục hồi như thế nào sau khi quá tải.

### #701. Chỉ số nào quan trọng nhất để đo lường hiệu suất mà người dùng cảm nhận trong một load test?
**Mức độ:** `Senior`

Latency ở phân vị thứ 95 hoặc 99 (P95/P99) phản ánh trải nghiệm của những người dùng bị ảnh hưởng nhiều nhất, không giống như latency trung bình che giấu các đỉnh điểm. P99 là 2 giây nghĩa là 99% yêu cầu nhanh hơn, nhưng 1% gặp tình trạng chậm. Giám sát các phân vị cao giúp xác định các vấn đề hiệu suất trước khi chúng ảnh hưởng đến một phần đáng kể người dùng.

### #702. Công cụ profiling nào trực quan hóa các lệnh gọi hàm và thời gian thực thi của chúng dưới dạng biểu đồ ngang?
**Mức độ:** `Senior`

Flame graph biểu diễn các lệnh gọi hàm xếp chồng theo chiều dọc (call stack) với chiều rộng tỷ lệ với thời gian CPU tiêu thụ. Trục ngang hiển thị thời gian tương đối dành cho mỗi hàm, giúp dễ dàng xác định các hàm tốn kém nhất. Brendan Gregg đã phổ biến cách trực quan hóa này cho việc phân tích hiệu suất hệ thống và ứng dụng.

### #703. Từ viết tắt RED có ý nghĩa gì trong bối cảnh monitoring dịch vụ?
**Mức độ:** `Senior`

RED là viết tắt của Rate (tốc độ yêu cầu), Errors (tỷ lệ lỗi), Duration (latency hoặc thời lượng yêu cầu). Phương pháp này do Tom Wilkie phát triển tại Grafana Labs, cho phép giám sát hiệu quả các dịch vụ phân tán bằng cách tập trung vào ba chỉ số thiết yếu hướng người dùng. Nó bổ sung cho phương pháp USE (Utilization, Saturation, Errors) vốn hướng nhiều hơn đến tài nguyên hệ thống.

### #704. Khi nào nên sử dụng chiến lược cache write-through thay vì write-back?
**Mức độ:** `Senior`

Cache write-through ghi đồng thời vào cache và database, đảm bảo tính nhất quán dữ liệu ngay lập tức nhưng đánh đổi bằng latency ghi cao hơn. Write-back ghi vào cache trước rồi ghi bất đồng bộ vào database, mang lại hiệu suất tốt hơn nhưng có nguy cơ mất dữ liệu khi gặp sự cố. Write-through được ưu tiên cho dữ liệu quan trọng đòi hỏi tính nhất quán mạnh (giao dịch tài chính, tồn kho thời gian thực).

### #705. Sự khác biệt chính giữa Redis và Memcached trong caching phân tán là gì?
**Mức độ:** `Senior`

Redis hỗ trợ các cấu trúc dữ liệu nâng cao (list, set, sorted set, hash, stream) và cung cấp khả năng lưu trữ bền vững trên đĩa, trong khi Memcached là một cache key-value đơn giản chỉ trong bộ nhớ. Redis cũng cho phép các thao tác atomic, pub/sub và Lua scripting. Memcached đơn giản hơn và nhanh hơn một chút cho các trường hợp sử dụng cache thuần túy cơ bản, nhưng Redis đã trở thành tiêu chuẩn nhờ tính linh hoạt của nó.

### #706. Chiến lược invalidation cache nào hiệu quả nhất cho một danh mục sản phẩm thay đổi thường xuyên?
**Mức độ:** `Senior`

Cache tagging cho phép invalidation có chọn lọc các mục liên quan đến một sản phẩm hoặc danh mục cụ thể bằng cách sử dụng tag (ví dụ: product:123, category:electronics). Khi cập nhật, chỉ những cache có tag tương ứng được invalidate, qua đó tránh việc phải invalidate toàn bộ cache (TTL ngắn) hoặc để lại dữ liệu lỗi thời (TTL dài). CloudFront, Fastly và Varnish hỗ trợ tính năng này một cách native.

### #707. Origin shield hoạt động như thế nào trong một CDN như CloudFront?
**Mức độ:** `Senior`

Origin shield là một lớp caching bổ sung giữa các edge location của CDN và server origin. Khi nhiều edge location đồng thời gửi yêu cầu cho cùng một nội dung (cache miss), origin shield hợp nhất các yêu cầu này thành một yêu cầu duy nhất đến origin, giảm tải cho server backend. Điều này cải thiện cache hit ratio tổng thể và bảo vệ origin khỏi các đợt tăng đột biến traffic trong các lần invalidation hàng loạt.

### #708. Kỹ thuật tối ưu database nào có tác động lớn nhất đến các query JOIN?
**Mức độ:** `Senior`

Việc đánh index các foreign key được dùng trong JOIN giảm đáng kể thời gian tìm kiếm bằng cách tránh full table scan. Không có index, database phải quét tất cả các hàng trong bảng để tìm các kết quả khớp (độ phức tạp O(n)). Với index B-tree, việc tìm kiếm trở thành O(log n). Tạo index trên các cột join có thể giảm thời gian thực thi từ vài giây xuống còn vài mili giây trên các bảng lớn.

### #709. Làm thế nào để chẩn đoán vấn đề N+1 query trong một ứng dụng?
**Mức độ:** `Senior`

Vấn đề N+1 biểu hiện dưới dạng 1 query chính theo sau là N query bổ sung (một query cho mỗi kết quả). Phân tích log query SQL hoặc sử dụng công cụ APM sẽ tiết lộ pattern này: một query để lấy 100 người dùng, sau đó là 100 query riêng lẻ cho địa chỉ của họ. Giải pháp là sử dụng eager loading (JOIN hoặc SELECT IN) để giảm xuống còn 1 hoặc 2 query tổng cộng. Các ORM như Prisma, TypeORM hay Eloquent có cơ chế phát hiện vấn đề này.

### #710. Ưu điểm chính của connection pooling đối với một database là gì?
**Mức độ:** `Senior`

Connection pooling tái sử dụng các kết nối hiện có thay vì tạo mới cho mỗi query, loại bỏ chi phí thiết lập kết nối (TCP handshake, xác thực, khởi tạo). Tạo một kết nối có thể mất 50-100ms, trong khi tái sử dụng một kết nối từ pool chỉ mất <1ms. PgBouncer (PostgreSQL), HikariCP (Java) hay Prisma (Node.js) triển khai pattern này để cải thiện đáng kể throughput khi tải cao.

### #711. Khi nào nên dùng read replica thay vì cache ứng dụng?
**Mức độ:** `Senior`

Read replica phù hợp hơn cho dữ liệu thay đổi thường xuyên cần tính nhất quán mạnh mà không có logic invalidation phức tạp. Khác với cache có thể trả về dữ liệu cũ giữa các lần invalidation, read replica sao chép các thay đổi từ database chính với độ trễ tối thiểu (mili giây đến giây tùy cấu hình). Chúng phù hợp với dashboard analytics, báo cáo gần thời gian thực, hoặc các ứng dụng cần một góc nhìn nhất quán mà không phải quản lý invalidation cache thủ công.

### #712. Sự khác biệt giữa horizontal scaling và vertical scaling là gì?
**Mức độ:** `Senior`

Horizontal scaling (scale out) thêm nhiều server hoặc instance để phân phối tải, trong khi vertical scaling (scale up) tăng tài nguyên (CPU, RAM) của một server hiện có. Horizontal mang lại khả năng phục hồi tốt hơn (không có single point of failure) và khả năng mở rộng gần như không giới hạn, nhưng cần một load balancer và kiến trúc stateless. Vertical đơn giản hơn để triển khai nhưng bị giới hạn bởi năng lực tối đa của máy và tạo ra một điểm lỗi duy nhất.

### #713. Làm thế nào để cấu hình đúng Horizontal Pod Autoscaler (HPA) trong Kubernetes?
**Mức độ:** `Senior`

HPA cần các metric tài nguyên (CPU, bộ nhớ) hoặc metric custom (requests per second, queue length) thông qua Metrics Server. Cần xác định các ngưỡng kích hoạt thực tế (ví dụ: 70% CPU thay vì 90% để có biên độ), giới hạn min/max pod, và phải tính đến warmup time (thời gian khởi động ứng dụng). Scale-up tích cực (30 giây) kết hợp với scale-down thận trọng (5 phút) tránh được dao động và đảm bảo sự ổn định dưới tải biến động.

### #714. Làm thế nào để chẩn đoán latency 5 giây trên một API endpoint truy vấn database?
**Mức độ:** `Senior`

Sử dụng một APM (Datadog, New Relic) hoặc bật slow query log để xác định các query chậm. Kiểm tra các điểm sau: thiếu index trên các cột được lọc (EXPLAIN ANALYZE), vấn đề N+1, full table scan, kết nối không có pooling, timeout mạng, hoặc lock/contention trong database. Một profiler như pg_stat_statements (PostgreSQL) hoặc Performance Schema (MySQL) cho thấy chính xác thời gian được tiêu tốn ở đâu. So sánh tổng thời gian (5 giây) với thời gian query SQL thuần để cô lập vấn đề (mạng, database, ứng dụng).

### #715. Cần giám sát những metric nào để phát hiện memory leak trong một ứng dụng Node.js?
**Mức độ:** `Senior`

Giám sát heap size (RSS, heap used, heap total) qua process.memoryUsage() và quan sát sự tăng trưởng liên tục không có plateau mặc dù đã có garbage collection. Một memory leak điển hình cho thấy heap used tăng tuyến tính ngay cả khi không tăng tải. Sử dụng một heap profiler (Chrome DevTools, clinic.js) để xác định các object chưa được giải phóng. Các metric quan trọng bao gồm: heap growth rate (MB/giờ), GC frequency (tăng số lần tạm dừng) và external memory (buffer, socket chưa đóng).

### #716. Làm thế nào để xác định một bottleneck I/O đĩa trong hệ thống production?
**Mức độ:** `Senior`

Giám sát các metric iostat (Linux) hoặc Performance Monitor (Windows): iowait cao (>20%), disk queue length > 2, và disk utilization gần 100%. Các triệu chứng bao gồm latency cao với CPU thấp, cho thấy tiến trình đang chờ các thao tác đĩa. Sử dụng iotop để xác định các tiến trình tốn nhiều I/O. Các giải pháp bao gồm: tối ưu query để giảm số lần đọc, tăng cache (buffer pool), dùng SSD NVMe, hoặc triển khai sharding để phân phối I/O.

### #717. Cách tiếp cận tốt nhất để tối ưu hóa một trang web có First Contentful Paint (FCP) là 4 giây là gì?
**Mức độ:** `Senior`

FCP đo thời gian trước khi hiển thị nội dung hiển thị đầu tiên. Để giảm từ 4 giây xuống <1,8 giây (khuyến nghị của Google), hãy ưu tiên critical rendering path: nội tuyến CSS quan trọng, trì hoãn JS không thiết yếu, preload fonts, tối ưu hóa hình ảnh (WebP, lazy loading), sử dụng CDN và giảm TTFB (Time To First Byte) bằng cách tối ưu hóa server. Lighthouse và WebPageTest xác định chính xác các tài nguyên chặn render.

### #718. Cách sử dụng distributed tracing để chẩn đoán latency giữa các service trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

distributed tracing (Jaeger, Zipkin, OpenTelemetry) lan truyền một trace ID duy nhất qua tất cả các service được gọi trong một request. Mỗi service ghi lại một span (bắt đầu, kết thúc, thời lượng, metadata) cho phép trực quan hóa chuỗi gọi và xác định chính xác service hoặc dependency bên ngoài nào gây ra latency. Một trace điển hình cho thấy ví dụ: API Gateway 20ms → Service A 50ms → Service B 3000ms (bottleneck) → Database 2950ms. Điều này cho phép nhắm tối ưu hóa chính xác vào nơi cần thiết.

### #719. Nên áp dụng chiến lược caching nào cho một dashboard analytics với dữ liệu tổng hợp phức tạp?
**Mức độ:** `Senior`

Đối với một dashboard analytics, hãy sử dụng chiến lược materialized views hoặc cache tính toán trước với TTL phù hợp với nhu cầu về độ mới của dữ liệu (1-15 phút). Các phép tổng hợp phức tạp (SUM, AVG, GROUP BY trên hàng triệu hàng) tốn kém khi tính toán lại theo thời gian thực. Lưu trữ các kết quả đã tính toán trước trong Redis hoặc một bảng cache với một job CRON làm mới dữ liệu định kỳ. Đối với các dashboard thời gian thực quan trọng, hãy kết hợp với incremental caching (chỉ cập nhật dữ liệu mới).

### #720. Cách đo lường và tối ưu hóa Time To First Byte (TTFB) của một ứng dụng web là gì?
**Mức độ:** `Senior`

TTFB đo độ trễ giữa request HTTP và việc nhận byte phản hồi đầu tiên. TTFB cao (>600ms) cho thấy vấn đề ở phía server: thời gian xử lý ứng dụng dài, query database chậm, latency mạng server-client hoặc cold start (serverless). Để tối ưu hóa: giảm logic server (chuyển sang edge functions), triển khai server-side caching, tối ưu hóa query DB, sử dụng CDN với edge computing, hoặc tạo trước các trang tĩnh (SSG trong Next.js).
