# 33. Observability & Monitoring

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#701** (`Senior`) — Observability trong bối cảnh ứng dụng Django là gì?
- **#702** (`Senior`) — Ba trụ cột của observability là gì?
- **#703** (`Senior`) — Làm thế nào để cấu hình structured logging trong Django với định dạng JSON?
- **#704** (`Senior`) — Lợi thế chính của structured logging so với logs văn bản truyền thống là gì?
- **#705** (`Senior`) — Correlation ID là gì và tại sao nó thiết yếu trong kiến trúc phân tán?
- **#706** (`Senior`) — Làm thế nào để triển khai correlation ID trong Django bằng middleware?
- **#707** (`Senior`) — Vai trò của Sentry trong observability của ứng dụng Django là gì?
- **#708** (`Senior`) — Làm thế nào để cấu hình Sentry SDK trong ứng dụng Django?
- **#709** (`Senior`) — APM (Application Performance Monitoring) là gì và nó thu thập những metric nào?
- **#710** (`Senior`) — Công cụ nào cho phép thu thập metric ứng dụng Django và đưa chúng ra Prometheus?
- **#711** (`Senior`) — Làm thế nào để triển khai một health check endpoint trong Django cho Kubernetes?
- **#712** (`Senior`) — Sự khác biệt giữa liveness probe và readiness probe trong Kubernetes là gì?
- **#713** (`Senior`) — Làm thế nào để giám sát hiệu năng truy vấn SQL trong Django?
- **#714** (`Senior`) — Làm thế nào để cấu hình cảnh báo dựa trên metric của ứng dụng Django?
- **#715** (`Senior`) — Distributed tracing là gì và làm thế nào để triển khai nó trong Django?
- **#716** (`Senior`) — Làm thế nào để thêm ngữ cảnh người dùng vào các lỗi Sentry trong Django?
- **#717** (`Senior`) — Mục đích của sampling trong tracing là gì và làm thế nào để cấu hình nó trong Sentry?
- **#718** (`Senior`) — Làm thế nào để giám sát các tác vụ Celery với Sentry trong ứng dụng Django?
- **#719** (`Senior`) — Những metric cơ sở dữ liệu nào cần giám sát cho ứng dụng Django trong production?
- **#720** (`Senior`) — Làm thế nào để sử dụng log level của Python một cách hiệu quả trong ứng dụng Django?
- **#721** (`Senior`) — Làm thế nào để triển khai log aggregation cho một ứng dụng Django được triển khai trên nhiều instance?
- **#722** (`Senior`) — Làm thế nào để cấu hình các dashboard monitoring hiệu quả cho ứng dụng Django?
- **#723** (`Senior`) — Làm thế nào để tránh để lộ dữ liệu nhạy cảm trong logs Django?
- **#724** (`Senior`) — Chiến lược nào nên áp dụng cho việc giám sát một ứng dụng Django trong kiến trúc microservices?

---

## Câu hỏi & Câu trả lời nhanh

### #701. Observability trong bối cảnh ứng dụng Django là gì?
**Mức độ:** `Senior`

Observability là khả năng hiểu trạng thái nội bộ của hệ thống thông qua các đầu ra bên ngoài của nó. Nó dựa trên ba trụ cột: logs (sự kiện), metrics (dữ liệu số) và traces (đường đi của request). Khác với monitoring đơn giản chỉ kiểm tra xem hệ thống có hoạt động hay không, observability cho phép chẩn đoán tại sao một vấn đề xảy ra.

### #702. Ba trụ cột của observability là gì?
**Mức độ:** `Senior`

Ba trụ cột của observability là logs (ghi lại các sự kiện rời rạc), metrics (dữ liệu số được tổng hợp theo thời gian) và traces (theo dõi đường đi của một request qua các service). Ba yếu tố này kết hợp lại cho phép hiểu hành vi của một hệ thống phân tán.

### #703. Làm thế nào để cấu hình structured logging trong Django với định dạng JSON?
**Mức độ:** `Senior`

Structured logging bao gồm việc phát ra logs dưới dạng dữ liệu có cấu trúc (JSON) thay vì văn bản tự do. Điều này tạo điều kiện cho việc phân tích tự động bằng các công cụ như ELK hoặc Datadog. Thư viện python-json-logger thường được dùng với hệ thống logging chuẩn của Django để định dạng logs thành JSON.

### #704. Lợi thế chính của structured logging so với logs văn bản truyền thống là gì?
**Mức độ:** `Senior`

Structured logging cho phép phân tích tự động hiệu quả vì các trường được định nghĩa rõ ràng và có thể parse. Các công cụ như Elasticsearch, Datadog hoặc CloudWatch có thể lọc, tổng hợp và cảnh báo trên các trường cụ thể mà không cần biểu thức chính quy phức tạp. Điều này giảm đáng kể thời gian chẩn đoán trong production.

### #705. Correlation ID là gì và tại sao nó thiết yếu trong kiến trúc phân tán?
**Mức độ:** `Senior`

Correlation ID là một định danh duy nhất được tạo ở đầu một request và lan truyền qua tất cả các service. Nó cho phép truy vết toàn bộ đường đi của một request trong kiến trúc phân tán, tạo điều kiện cho việc debug bằng cách tương quan logs từ các service khác nhau. Không có correlation ID, gần như không thể theo dõi một request qua nhiều microservice.

### #706. Làm thế nào để triển khai correlation ID trong Django bằng middleware?
**Mức độ:** `Senior`

Một middleware Django có thể chặn từng request, trích xuất hoặc tạo một correlation ID (thường là UUID), lưu nó trong ngữ cảnh thread-local hoặc contextvars, và thêm vào header response. Mẫu thiết kế này cho phép tự động đưa correlation ID vào tất cả logs mà không cần sửa đổi mã nghiệp vụ.

### #707. Vai trò của Sentry trong observability của ứng dụng Django là gì?
**Mức độ:** `Senior`

Sentry là một nền tảng theo dõi lỗi tự động ghi lại các exception, stack trace của chúng, ngữ cảnh request và breadcrumbs. Nó cho phép nhóm các lỗi tương tự, theo dõi tần suất và tác động của chúng đến người dùng. Sentry cũng cung cấp các tính năng performance monitoring với transaction.

### #708. Làm thế nào để cấu hình Sentry SDK trong ứng dụng Django?
**Mức độ:** `Senior`

Sentry SDK được cấu hình bằng cách gọi sentry_sdk.init() khi khởi động ứng dụng, thường trong settings.py hoặc wsgi.py. Bạn cần chỉ định DSN (Data Source Name), kích hoạt DjangoIntegration, và cấu hình sample rate cho tracing. Tích hợp Django tự động ghi lại lỗi và transaction HTTP.

### #709. APM (Application Performance Monitoring) là gì và nó thu thập những metric nào?
**Mức độ:** `Senior`

Một APM thu thập các metric hiệu năng ứng dụng: thời gian phản hồi endpoint, throughput, tỷ lệ lỗi, độ trễ truy vấn DB, thời gian dành cho mỗi hàm. Các công cụ như Datadog APM, New Relic hoặc Elastic APM giúp xác định các điểm nghẽn và sự suy giảm hiệu năng.

### #710. Công cụ nào cho phép thu thập metric ứng dụng Django và đưa chúng ra Prometheus?
**Mức độ:** `Senior`

django-prometheus là một thư viện tự động instrument Django và đưa ra metric ở định dạng Prometheus. Nó thu thập request HTTP (duration, status code), query DB, hoạt động cache và cho phép thêm metric tùy chỉnh. Metric được đưa ra trên một endpoint /metrics.

### #711. Làm thế nào để triển khai một health check endpoint trong Django cho Kubernetes?
**Mức độ:** `Senior`

Một health check endpoint xác minh tính khả dụng của ứng dụng và các phụ thuộc của nó. Đối với Kubernetes, cần triển khai hai endpoint: liveness (ứng dụng còn sống) và readiness (ứng dụng có thể nhận traffic). Readiness check thường xác minh kết nối DB và các service bên ngoài. Thư viện django-health-check đơn giản hóa việc triển khai này.

### #712. Sự khác biệt giữa liveness probe và readiness probe trong Kubernetes là gì?
**Mức độ:** `Senior`

Liveness probe kiểm tra xem ứng dụng có còn sống không và nên được khởi động lại nếu thất bại. Readiness probe kiểm tra xem ứng dụng có sẵn sàng nhận traffic không. Một ứng dụng có thể còn sống nhưng chưa sẵn sàng (ví dụ: đang tải cache). Kubernetes loại bỏ khỏi load balancer các pod có readiness thất bại mà không khởi động lại chúng.

### #713. Làm thế nào để giám sát hiệu năng truy vấn SQL trong Django?
**Mức độ:** `Senior`

Django lưu trữ các truy vấn SQL trong connection.queries ở chế độ DEBUG. Đối với production, bạn có thể dùng django-debug-toolbar trong khi phát triển, sau đó là các công cụ APM như Sentry Performance hoặc Datadog tự động instrument các truy vấn DB. Thư viện django-querycount cảnh báo các trang có quá nhiều truy vấn (N+1).

### #714. Làm thế nào để cấu hình cảnh báo dựa trên metric của ứng dụng Django?
**Mức độ:** `Senior`

Cảnh báo được cấu hình trong các nền tảng monitoring như Prometheus Alertmanager, Datadog Monitors hoặc PagerDuty. Các ngưỡng được định nghĩa trên các metric chính: tỷ lệ lỗi > 1%, độ trễ P95 > 500ms, số truy vấn DB > 100 mỗi trang. Cảnh báo có thể kích hoạt thông báo Slack, email hoặc SMS tùy theo mức độ nghiêm trọng.

### #715. Distributed tracing là gì và làm thế nào để triển khai nó trong Django?
**Mức độ:** `Senior`

Distributed tracing cho phép theo dõi một request qua nhiều service bằng cách tạo các span phân cấp. OpenTelemetry là tiêu chuẩn mở để instrument Django. Mỗi span đại diện cho một thao tác (request HTTP, query DB) cùng với metadata của nó. Trace được trực quan hóa trong Jaeger, Zipkin hoặc các công cụ APM thương mại.

### #716. Làm thế nào để thêm ngữ cảnh người dùng vào các lỗi Sentry trong Django?
**Mức độ:** `Senior`

Sentry tự động ghi lại người dùng Django đã xác thực thông qua tích hợp DjangoIntegration. Để làm phong phú ngữ cảnh, dùng sentry_sdk.set_user() để thêm thông tin tùy chỉnh (email, subscription), set_tag() cho các nhãn có thể lọc và set_context() cho dữ liệu có cấu trúc. Điều này tạo điều kiện cho việc debug trong production.

### #717. Mục đích của sampling trong tracing là gì và làm thế nào để cấu hình nó trong Sentry?
**Mức độ:** `Senior`

Sampling giảm khối lượng trace được thu thập để hạn chế chi phí và overhead hiệu năng. Sentry dùng traces_sample_rate (0.0 đến 1.0) cho một tỷ lệ cố định, hoặc traces_sampler cho một hàm động dựa trên loại transaction. Nên sample nhiều hơn các transaction quan trọng và ít hơn các health check.

### #718. Làm thế nào để giám sát các tác vụ Celery với Sentry trong ứng dụng Django?
**Mức độ:** `Senior`

Sentry cung cấp một tích hợp CeleryIntegration tự động ghi lại lỗi của các tác vụ, thời lượng và ngữ cảnh thực thi của chúng. Mỗi tác vụ trở thành một transaction với các span của nó. Bạn cũng có thể dùng Flower để giám sát thời gian thực và metric Prometheus qua celery-exporter cho các dashboard.

### #719. Những metric cơ sở dữ liệu nào cần giám sát cho ứng dụng Django trong production?
**Mức độ:** `Senior`

Các metric DB thiết yếu bao gồm: số kết nối hoạt động vs pool tối đa, thời gian phản hồi truy vấn (P50, P95, P99), số truy vấn trên mỗi request HTTP (N+1), slow query (> 100ms), deadlock và lock wait. Những metric này giúp dự đoán các vấn đề scaling và xác định các truy vấn cần tối ưu.

### #720. Làm thế nào để sử dụng log level của Python một cách hiệu quả trong ứng dụng Django?
**Mức độ:** `Senior`

Các log level của Python là: DEBUG (chi tiết debug), INFO (sự kiện bình thường), WARNING (tình huống bất thường không chặn), ERROR (lỗi có thể khôi phục) và CRITICAL (lỗi nghiêm trọng). Trong production, đặt mức tối thiểu là INFO hoặc WARNING để tránh khối lượng quá mức. Dùng ERROR cho các exception đã bắt và CRITICAL cho lỗi hệ thống.

### #721. Làm thế nào để triển khai log aggregation cho một ứng dụng Django được triển khai trên nhiều instance?
**Mức độ:** `Senior`

Log aggregation tập trung logs từ tất cả các instance vào một hệ thống duy nhất. Các giải pháp phổ biến là ELK Stack (Elasticsearch, Logstash, Kibana), Datadog Logs hoặc CloudWatch Logs. Logs được gửi qua Fluentd, Filebeat hoặc trực tiếp từ ứng dụng với các handler tùy chỉnh. Điều này cho phép tìm kiếm thống nhất và tương quan giữa các instance.

### #722. Làm thế nào để cấu hình các dashboard monitoring hiệu quả cho ứng dụng Django?
**Mức độ:** `Senior`

Một dashboard hiệu quả hiển thị các metric RED (Rate, Errors, Duration) cho mỗi endpoint, metric USE (Utilization, Saturation, Errors) cho tài nguyên và các metric kinh doanh chính. Sử dụng Grafana với Prometheus, hoặc các dashboard tích hợp sẵn của Datadog/New Relic. Sắp xếp theo mức độ quan trọng: tổng quan toàn cục, sau đó chi tiết theo từng service.

### #723. Làm thế nào để tránh để lộ dữ liệu nhạy cảm trong logs Django?
**Mức độ:** `Senior`

Để bảo vệ dữ liệu nhạy cảm: dùng các filter trong cấu hình LOGGING để che các trường (password, token), cấu hình sensitive_post_parameters và sensitive_variables trong các view, và triển khai một log processor che các mẫu nhạy cảm. Sentry cũng cung cấp các tùy chọn scrubbing dữ liệu PII tự động.

### #724. Chiến lược nào nên áp dụng cho việc giám sát một ứng dụng Django trong kiến trúc microservices?
**Mức độ:** `Senior`

Trong microservices, áp dụng cách tiếp cận tập trung với OpenTelemetry cho distributed tracing, một hệ thống metric thống nhất (Prometheus + Grafana) và một bộ tổng hợp logs (ELK/Datadog). Triển khai SLO (Service Level Objectives) theo từng service, dùng correlation ID lan truyền qua header HTTP, và giám sát các mẫu giao tiếp giữa các service.
