# 31. Observability & Monitoring

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#621** (`Senior`) — Structured logging trong Laravel là gì?
- **#622** (`Senior`) — Vai trò chính của log channels trong Laravel là gì?
- **#623** (`Senior`) — Thành phần Laravel nào sử dụng Monolog ở bên trong?
- **#624** (`Senior`) — Nên dùng mức log nào để theo dõi một hành động bình thường của người dùng không có lỗi?
- **#625** (`Senior`) — Khi nào nên tạo một custom log channel trong Laravel?
- **#626** (`Senior`) — Correlation ID trong bối cảnh logging phân tán là gì?
- **#627** (`Senior`) — Làm thế nào để triển khai correlation ID trong Laravel?
- **#628** (`Senior`) — Sự khác biệt chính giữa Sentry và Laravel Telescope là gì?
- **#629** (`Senior`) — Thông tin nào nên tránh gửi đến Sentry để tôn trọng quyền riêng tư?
- **#630** (`Senior`) — Mục đích chính của một endpoint health check là gì?
- **#631** (`Senior`) — Nên đưa những kiểm tra nào vào một health check Laravel hoàn chỉnh?
- **#632** (`Senior`) — Chỉ số nào là thiết yếu để giám sát tình trạng của một ứng dụng Laravel?
- **#633** (`Senior`) — Vai trò chính của Laravel Horizon là gì?
- **#634** (`Senior`) — Khi nào nên cấu hình cảnh báo trong Laravel Horizon?
- **#635** (`Senior`) — Distributed tracing trong kiến trúc microservices là gì?
- **#636** (`Senior`) — Nên áp dụng chiến lược nào để giám sát các queue Laravel trong production?
- **#637** (`Senior`) — Làm thế nào để tự động làm giàu log Laravel với ngữ cảnh nghiệp vụ?
- **#638** (`Senior`) — Làm thế nào để debug một lỗi gián đoạn trong production mà không ảnh hưởng đến người dùng?
- **#639** (`Senior`) — Nên áp dụng chiến lược lưu giữ log nào trong production?
- **#640** (`Senior`) — Sự đánh đổi chính của việc logging chuyên sâu trong production là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #621. Structured logging trong Laravel là gì?
**Mức độ:** `Senior`

Structured logging là việc ghi log dữ liệu ở định dạng có cấu trúc (JSON, mảng) thay vì văn bản thuần. Điều này giúp dễ dàng tìm kiếm, lọc và phân tích log bằng các công cụ như Elasticsearch hoặc Datadog. Laravel sử dụng Monolog, vốn hỗ trợ structured logging một cách native thông qua context và processor.

### #622. Vai trò chính của log channels trong Laravel là gì?
**Mức độ:** `Senior`

Log channels cho phép định tuyến log đến các đích khác nhau (tệp, Slack, Sentry) tùy theo ngữ cảnh. Được cấu hình trong config/logging.php, chúng cho phép ví dụ gửi các lỗi nghiêm trọng đến Slack trong khi vẫn giữ log INFO ở tệp cục bộ. Điều này mang lại sự linh hoạt tối đa cho observability đa đích.

### #623. Thành phần Laravel nào sử dụng Monolog ở bên trong?
**Mức độ:** `Senior`

Laravel sử dụng Monolog làm engine logging nền tảng thông qua facade Log và service LogManager. Monolog là một thư viện PHP tiêu chuẩn cung cấp các handler (tệp, Slack, Sentry), formatter (JSON, dòng) và processor (thêm context). Laravel bao bọc nó để cung cấp một API đơn giản và biểu cảm.

### #624. Nên dùng mức log nào để theo dõi một hành động bình thường của người dùng không có lỗi?
**Mức độ:** `Senior`

Mức INFO phù hợp để theo dõi các sự kiện bình thường của ứng dụng như đăng nhập người dùng hoặc tạo tài nguyên. DEBUG quá chi tiết cho production, WARNING báo hiệu một vấn đề tiềm ẩn, và ERROR chỉ ra một lỗi thực sự. INFO mang lại sự cân bằng phù hợp cho việc kiểm toán và monitoring mà không làm rối log.

### #625. Khi nào nên tạo một custom log channel trong Laravel?
**Mức độ:** `Senior`

Tạo một custom channel hữu ích để cô lập các log cụ thể (thanh toán, bảo mật, API bên ngoài) vào các tệp riêng hoặc đến các đích chuyên biệt. Ví dụ, ghi tất cả thanh toán Stripe vào logs/payments.log để kiểm toán tài chính, hoặc định tuyến log bảo mật đến một SIEM. Điều này cải thiện khả năng truy vết và tuân thủ quy định.

### #626. Correlation ID trong bối cảnh logging phân tán là gì?
**Mức độ:** `Senior`

Correlation ID là một định danh duy nhất (UUID) gắn với một request, cho phép theo dõi hành trình của nó qua nhiều service và log. Được tạo ra khi bắt đầu request và lan truyền trong tất cả log và lời gọi API, nó giúp debug dễ dàng bằng cách nhóm tất cả log của cùng một giao dịch phân tán.

### #627. Làm thế nào để triển khai correlation ID trong Laravel?
**Mức độ:** `Senior`

Tạo một middleware sinh ra UUID khi bắt đầu mỗi request, lưu nó vào context log qua Log::withContext(), và thêm vào các header phản hồi. Correlation ID này sau đó có thể được lan truyền đến các lời gọi API bên ngoài qua HTTP client middleware. Điều này cho phép theo dõi request end-to-end trong một hệ thống phân tán.

### #628. Sự khác biệt chính giữa Sentry và Laravel Telescope là gì?
**Mức độ:** `Senior`

Sentry là một dịch vụ giám sát lỗi bên ngoài cho production với alerting, release tracking và performance monitoring. Telescope là một công cụ debug cục bộ cho phát triển, ghi lại request, job, truy vấn SQL và exception. Sentry hướng đến production, Telescope hướng đến phát triển. Cả hai bổ trợ cho nhau.

### #629. Thông tin nào nên tránh gửi đến Sentry để tôn trọng quyền riêng tư?
**Mức độ:** `Senior`

Cần tránh gửi dữ liệu nhạy cảm (mật khẩu, token, thông tin cá nhân) đến Sentry. Sử dụng callback beforeSend để loại bỏ dữ liệu nhạy cảm, cấu hình các trường cần lọc trong config/sentry.php, và tuân thủ GDPR. Sentry lưu trữ dữ liệu trên các máy chủ bên ngoài, việc tuân thủ quy định là rất quan trọng.

### #630. Mục đích chính của một endpoint health check là gì?
**Mức độ:** `Senior`

Một health check endpoint cho phép các orchestrator (Kubernetes, load balancer) xác minh ứng dụng có đang hoạt động hay không. Nó kiểm tra các phụ thuộc quan trọng (database, Redis, S3) và trả về 200 nếu ổn, 503 nếu không. Điều này cho phép auto-healing, traffic routing và triển khai zero-downtime trong production.

### #631. Nên đưa những kiểm tra nào vào một health check Laravel hoàn chỉnh?
**Mức độ:** `Senior`

Một health check hoàn chỉnh nên xác minh kết nối database (SELECT 1), cache (Redis/Memcached), storage (S3), và tùy chọn queue (worker đang hoạt động). Mỗi kiểm tra nên có timeout ngắn để tránh chặn load balancer. Trả về trạng thái tổng thể và chi tiết theo từng service giúp chẩn đoán nhanh.

### #632. Chỉ số nào là thiết yếu để giám sát tình trạng của một ứng dụng Laravel?
**Mức độ:** `Senior`

Thời gian phản hồi trung bình (response time) là một chỉ số quan trọng vì nó tác động trực tiếp đến trải nghiệm người dùng. Cũng nên giám sát tỷ lệ lỗi (5xx), độ trễ database và mức sử dụng bộ nhớ. Các chỉ số này giúp xác định sự suy giảm hiệu năng trước khi chúng ảnh hưởng nghiêm trọng đến người dùng trong production.

### #633. Vai trò chính của Laravel Horizon là gì?
**Mức độ:** `Senior`

Horizon là một dashboard để giám sát và cấu hình các queue Redis của Laravel. Nó cung cấp các chỉ số thời gian thực (throughput, thời gian thực thi, failed jobs), một hệ thống cảnh báo, và cho phép cấu hình worker theo từng môi trường. Thiết yếu để giám sát các hệ thống bất đồng bộ tải cao với hàng nghìn job mỗi phút.

### #634. Khi nào nên cấu hình cảnh báo trong Laravel Horizon?
**Mức độ:** `Senior`

Cấu hình cảnh báo Horizon khi wait time vượt quá một ngưỡng quan trọng (ví dụ: 60 giây) hoặc khi failed jobs tích lũy nhanh chóng. Cảnh báo có thể được gửi qua email, Slack hoặc SMS để can thiệp nhanh. Wait time cao cho thấy một backlog nghiêm trọng có thể ảnh hưởng đến người dùng nếu job mang tính business-critical.

### #635. Distributed tracing trong kiến trúc microservices là gì?
**Mức độ:** `Senior`

Distributed tracing cho phép theo dõi một request qua nhiều service bằng cách ghi lại các span (đoạn thời gian) với một trace ID dùng chung. Các công cụ như Jaeger hoặc Zipkin trực quan hóa toàn bộ hành trình, xác định các điểm nghẽn và đo độ trễ của từng service. Quan trọng để debug các hệ thống phân tán phức tạp.

### #636. Nên áp dụng chiến lược nào để giám sát các queue Laravel trong production?
**Mức độ:** `Senior`

Kết hợp Horizon cho các chỉ số thời gian thực, cảnh báo về wait time và failed jobs, và một health check xác minh sự hiện diện của worker đang hoạt động. Cũng nên giám sát tỷ lệ throughput và xác định các job chậm qua percentile (p95, p99). Một backlog tăng dần đòi hỏi mở rộng worker theo chiều ngang.

### #637. Làm thế nào để tự động làm giàu log Laravel với ngữ cảnh nghiệp vụ?
**Mức độ:** `Senior`

Sử dụng Log::withContext() trong một middleware hoặc service provider để tự động thêm user_id, tenant_id, request_id vào tất cả log. Tạo một Monolog processor tùy chỉnh để thêm các tag nghiệp vụ (ví dụ: payment_provider, order_status). Điều này giúp lọc và phân tích log theo ngữ cảnh nghiệp vụ dễ dàng mà không làm rối mã ứng dụng.

### #638. Làm thế nào để debug một lỗi gián đoạn trong production mà không ảnh hưởng đến người dùng?
**Mức độ:** `Senior`

Tăng tạm thời log level cho tính năng liên quan qua một custom channel, ghi lại các snapshot Sentry kèm breadcrumbs để theo dõi ngữ cảnh, và phân tích các mẫu trong log có cấu trúc. Tránh bật DEBUG toàn cục vì sẽ làm rối log và làm giảm hiệu năng. Sử dụng feature flag để bật verbose logging chỉ cho một nhóm nhỏ người dùng.

### #639. Nên áp dụng chiến lược lưu giữ log nào trong production?
**Mức độ:** `Senior`

Giữ log ERROR/CRITICAL trong 30-90 ngày để kiểm toán và debug, lưu trữ log INFO/DEBUG sau 7-14 ngày để tiết kiệm storage. Sử dụng daily log files với xoay vòng tự động qua Monolog. Gửi các log quan trọng đến hệ thống tập trung (Elasticsearch, CloudWatch) để phân tích dài hạn và tuân thủ quy định.

### #640. Sự đánh đổi chính của việc logging chuyên sâu trong production là gì?
**Mức độ:** `Senior`

Logging chuyên sâu (DEBUG, INFO chi tiết) làm tăng I/O đĩa, độ trễ request và chi phí storage. Logging quá mức có thể làm giảm hiệu năng 10-30% trên các endpoint quan trọng có tải cao. Giải pháp: ghi log thông minh qua sampling (1% request), sử dụng các mức phù hợp và ưu tiên structured logging để giảm khối lượng trong khi vẫn duy trì khả năng khai thác.
