# 25. DevOps, Logging & CI/CD

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#509** (`Mid-level`) — Sự khác biệt chính giữa Winston và Pino là gì?
- **#510** (`Mid-level`) — Correlation ID trong ngữ cảnh logging là gì?
- **#511** (`Mid-level`) — Lợi ích chính của structured logging là gì?
- **#512** (`Mid-level`) — Các mức log tiêu chuẩn trong Winston và Pino là gì?
- **#513** (`Mid-level`) — Làm thế nào để triển khai một logger toàn cục trong NestJS?
- **#514** (`Mid-level`) — APM là gì?
- **#515** (`Mid-level`) — Sự khác biệt giữa transport và format trong Winston là gì?
- **#516** (`Mid-level`) — Làm thế nào để xử lý secret trong log production?
- **#517** (`Mid-level`) — GitHub Action là gì?
- **#518** (`Mid-level`) — Sự khác biệt giữa job và step trong GitHub Actions là gì?
- **#519** (`Mid-level`) — Làm thế nào để tối ưu thời gian build trong pipeline CI/CD?
- **#520** (`Mid-level`) — Artifact trong pipeline CI/CD là gì?
- **#521** (`Mid-level`) — Làm thế nào để triển khai tự động lên AWS với GitHub Actions?
- **#522** (`Mid-level`) — GitLab CI/CD pipeline là gì?
- **#523** (`Mid-level`) — Làm thế nào để quản lý secret trong GitHub Actions?
- **#524** (`Mid-level`) — Chiến lược triển khai blue-green là gì?
- **#525** (`Mid-level`) — Làm thế nào để chạy các bài kiểm thử tự động trong pipeline trước khi triển khai?
- **#526** (`Mid-level`) — Health check trong bối cảnh triển khai là gì?
- **#527** (`Mid-level`) — Làm thế nào để triển khai log rotation trong production?
- **#528** (`Mid-level`) — Sự khác biệt giữa monitoring và observability là gì?
- **#529** (`Mid-level`) — Làm thế nào để triển khai hệ thống alerting dựa trên log?
- **#530** (`Mid-level`) — Canary deployment là gì?
- **#531** (`Mid-level`) — Làm thế nào để truy vết các request giữa các microservice?
- **#532** (`Mid-level`) — Làm thế nào để quản lý rollback tự động trong một pipeline CI/CD?
- **#533** (`Mid-level`) — Infrastructure as Code (IaC) là gì và tại sao nên sử dụng nó?

---

## Câu hỏi & Câu trả lời nhanh

### #509. Sự khác biệt chính giữa Winston và Pino là gì?
**Mức độ:** `Mid-level`

Pino được thiết kế để cực kỳ nhanh với overhead thấp (bất đồng bộ theo mặc định), trong khi Winston có nhiều tính năng hơn nhưng chậm hơn một chút. Pino sử dụng JSON có cấu trúc theo mặc định và tránh các phép biến đổi đồng bộ, khiến nó lý tưởng cho các ứng dụng hiệu năng cao. Winston cung cấp nhiều transport và tùy chọn định dạng có sẵn hơn.

### #510. Correlation ID trong ngữ cảnh logging là gì?
**Mức độ:** `Mid-level`

Correlation ID là một định danh duy nhất (UUID) gắn với một request HTTP hoặc sự kiện, cho phép truy vết tất cả các thao tác liên quan qua các service và log khác nhau. Điều này giúp việc gỡ lỗi các hệ thống phân tán dễ dàng hơn bằng cách gom tất cả log của cùng một giao dịch. Nó thường được lan truyền qua các header HTTP (X-Correlation-ID).

### #511. Lợi ích chính của structured logging là gì?
**Mức độ:** `Mid-level`

Structured logging (log ở định dạng JSON với các trường khóa-giá trị) cho phép lọc, tìm kiếm và phân tích log dễ dàng với các công cụ như Elasticsearch, Grafana hoặc Datadog. Không giống log dạng văn bản thuần, log có cấu trúc có thể được lập chỉ mục và truy vấn một cách hiệu quả. Điều này cải thiện đáng kể khả năng quan sát và việc gỡ lỗi trong môi trường production.

### #512. Các mức log tiêu chuẩn trong Winston và Pino là gì?
**Mức độ:** `Mid-level`

Các mức tiêu chuẩn tuân theo quy ước syslog: error (lỗi nghiêm trọng), warn (cảnh báo), info (thông tin chung), debug (chi tiết gỡ lỗi), và trace (rất chi tiết). Trong môi trường production, thường dùng info hoặc warn để giới hạn lượng log. Trong môi trường phát triển, debug hoặc trace hữu ích cho việc chẩn đoán sự cố.

### #513. Làm thế nào để triển khai một logger toàn cục trong NestJS?
**Mức độ:** `Mid-level`

Tạo một service tùy chỉnh triển khai LoggerService của NestJS, sau đó inject nó toàn cục thông qua app.useLogger() trong main.ts. Service có thể bọc Winston hoặc Pino để chuẩn hóa logging trên toàn ứng dụng. Điều này cho phép tập trung hóa cấu hình (format, transports, mức) và thêm metadata tự động (correlation ID, timestamp).

### #514. APM là gì?
**Mức độ:** `Mid-level`

APM là một công cụ monitoring thu thập các chỉ số hiệu năng (thời gian phản hồi, throughput, lỗi) và truy vết các request qua ứng dụng và các phụ thuộc của nó (DB, API bên ngoài). Ví dụ bao gồm Datadog, New Relic, AppDynamics. APM giúp phát hiện các điểm nghẽn, truy vấn chậm và lỗi trong môi trường production.

### #515. Sự khác biệt giữa transport và format trong Winston là gì?
**Mức độ:** `Mid-level`

Một transport xác định nơi log được gửi đến (console, tệp, HTTP, Elasticsearch), trong khi một format xác định cách log được cấu trúc (JSON, văn bản có màu, timestamp). Winston cho phép kết hợp nhiều transport với các format khác nhau, ví dụ gửi JSON đến một tệp và văn bản có màu đến console.

### #516. Làm thế nào để xử lý secret trong log production?
**Mức độ:** `Mid-level`

Sử dụng cơ chế redaction/masking để tự động lọc dữ liệu nhạy cảm (mật khẩu, token, email) trước khi ghi log. Các thư viện như pino-noir hoặc regex tùy chỉnh cho phép thay thế secret bằng dấu sao. Không bao giờ ghi log toàn bộ đối tượng request/response mà không lọc, và tránh log mức debug trong production.

### #517. GitHub Action là gì?
**Mức độ:** `Mid-level`

GitHub Action là một workflow tự động được định nghĩa trong file YAML (.github/workflows) thực thi để phản hồi các sự kiện GitHub (push, pull request, release). Nó cho phép tự động hóa các tác vụ như testing, build, deploy hoặc kiểm tra mã. Action có thể sử dụng runner Linux, Windows hoặc macOS.

### #518. Sự khác biệt giữa job và step trong GitHub Actions là gì?
**Mức độ:** `Mid-level`

Job là một đơn vị thực thi chạy trên một runner và có thể chứa nhiều step. Step là các tác vụ riêng lẻ trong một job (checkout code, install deps, run tests). Job có thể chạy song song hoặc tuần tự với các phụ thuộc (needs). Các step trong cùng một job chia sẻ filesystem nhưng các job thì tách biệt.

### #519. Làm thế nào để tối ưu thời gian build trong pipeline CI/CD?
**Mức độ:** `Mid-level`

Sử dụng caching phụ thuộc (npm cache, Docker layer caching), chạy song song các job độc lập (tests, linting, build), dùng image Docker nhẹ hơn (Alpine), và tránh build lại những phần không thay đổi. Matrix builds cho phép kiểm thử nhiều phiên bản song song. Giới hạn các bài test e2e tốn kém cho các nhánh quan trọng (main, release).

### #520. Artifact trong pipeline CI/CD là gì?
**Mức độ:** `Mid-level`

Artifact là một file hoặc thư mục được tạo ra bởi một job và được lưu lại để các job khác tái sử dụng hoặc tải xuống. Ví dụ: binary đã biên dịch, bundle build, báo cáo test, coverage report. Trong GitHub Actions, dùng actions/upload-artifact và actions/download-artifact để quản lý chúng. Artifact cho phép truyền dữ liệu giữa các job mà không cần build lại.

### #521. Làm thế nào để triển khai tự động lên AWS với GitHub Actions?
**Mức độ:** `Mid-level`

Sử dụng action aws-actions/configure-aws-credentials để xác thực với AWS thông qua secret (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY), sau đó deploy lên ECS, Lambda hoặc S3 tùy theo dịch vụ đích. Ví dụ: build Docker image, push lên ECR, update ECS service. Sử dụng environment của GitHub (staging, production) để kiểm soát việc triển khai với phê duyệt thủ công.

### #522. GitLab CI/CD pipeline là gì?
**Mức độ:** `Mid-level`

GitLab CI/CD pipeline được định nghĩa trong tệp .gitlab-ci.yml và chứa các stage (build, test, deploy) cùng các job. Các job chạy trên runner GitLab và có thể dùng Docker, Kubernetes hoặc shell executor. GitLab cung cấp các tính năng như merge request pipeline, environment với review app, và deployment strategy (canary, blue-green).

### #523. Làm thế nào để quản lý secret trong GitHub Actions?
**Mức độ:** `Mid-level`

Lưu trữ secret trong Settings > Secrets > Actions của repository GitHub, sau đó tham chiếu chúng trong workflow bằng ${{ secrets.SECRET_NAME }}. Secret được mã hóa khi lưu trữ và được che trong log. Đối với triển khai đa môi trường, hãy dùng Environment secret yêu cầu phê duyệt. Không bao giờ commit secret vào code hoặc tệp YAML.

### #524. Chiến lược triển khai blue-green là gì?
**Mức độ:** `Mid-level`

Blue-green là chiến lược trong đó hai environment giống hệt nhau (blue và green) tồn tại đồng thời. Environment đang hoạt động (blue) phục vụ lưu lượng trong khi phiên bản mới được triển khai lên environment không hoạt động (green). Sau khi xác thực, lưu lượng được chuyển sang green. Nếu có vấn đề, rollback tức thì về blue. Điều này giảm thiểu downtime và rủi ro triển khai.

### #525. Làm thế nào để chạy các bài kiểm thử tự động trong pipeline trước khi triển khai?
**Mức độ:** `Mid-level`

Tạo một stage hoặc job riêng cho các bài kiểm thử (unit, e2e) chạy trước stage triển khai. Nếu kiểm thử thất bại, pipeline dừng lại và việc triển khai không diễn ra. Dùng các điều kiện (if: success()) để đảm bảo chỉ triển khai khi tất cả kiểm thử đều đạt. Tạo báo cáo kiểm thử và coverage dưới dạng artifact.

### #526. Health check trong bối cảnh triển khai là gì?
**Mức độ:** `Mid-level`

Health check là một HTTP endpoint (thường là GET /health hoặc /healthz) trả về 200 OK nếu ứng dụng sẵn sàng nhận lưu lượng. Nó xác minh các phụ thuộc quan trọng (DB, Redis, API bên ngoài). Các orchestrator (Kubernetes, ECS) dùng health check để biết khi nào định tuyến lưu lượng đến instance mới và phát hiện các instance bị lỗi.

### #527. Làm thế nào để triển khai log rotation trong production?
**Mức độ:** `Mid-level`

Sử dụng một hệ thống log rotation như logrotate (Linux), Winston daily rotate file transport, hoặc các giải pháp cloud (CloudWatch Logs với retention policy). Log nên được lưu trữ (nén) sau một khoảng thời gian nhất định và xóa sau khi hết hạn. Điều này tránh làm đầy ổ đĩa. Cấu hình rotation theo kích thước (size-based) hoặc theo thời gian (time-based) tùy nhu cầu.

### #528. Sự khác biệt giữa monitoring và observability là gì?
**Mức độ:** `Mid-level`

Monitoring thu thập các metric được định nghĩa trước (CPU, RAM, thời gian phản hồi) và kích hoạt cảnh báo dựa trên ngưỡng. Observability tiến xa hơn bằng cách cho phép khám phá và gỡ lỗi các vấn đề chưa biết thông qua log có cấu trúc, trace phân tán và metric chi tiết. Observability trả lời 'tại sao nó hỏng' trong khi monitoring trả lời 'nó có hỏng không'. Ba trụ cột là logs, metrics, traces.

### #529. Làm thế nào để triển khai hệ thống alerting dựa trên log?
**Mức độ:** `Mid-level`

Tập trung log vào hệ thống tổng hợp (Elasticsearch, Datadog, Splunk), sau đó cấu hình các quy tắc cảnh báo theo pattern hoặc ngưỡng (ví dụ: >10 lỗi 500 trong 5 phút). Cảnh báo có thể được gửi đến Slack, PagerDuty, email. Dùng query có cấu trúc (KQL, LogQL) để phát hiện bất thường. Xác định các mức cảnh báo (warning, critical) và on-call rotation.

### #530. Canary deployment là gì?
**Mức độ:** `Mid-level`

Một canary deployment triển khai phiên bản mới cho một phần nhỏ traffic (ví dụ: 5%) để xác thực trên production trước khi mở rộng ra phần còn lại (progressive rollout). Nếu phát hiện lỗi trên canary, có thể rollback nhanh mà không ảnh hưởng đến toàn bộ người dùng. Điều này giảm rủi ro so với triển khai big-bang. Sử dụng load balancer hoặc service mesh (Istio, Envoy).

### #531. Làm thế nào để truy vết các request giữa các microservice?
**Mức độ:** `Mid-level`

Sử dụng distributed tracing với các công cụ như Jaeger, Zipkin hoặc APM (Datadog, New Relic). Lan truyền một trace ID (và span ID) qua HTTP headers (X-B3-TraceId, traceparent) giữa các service. Mỗi service tạo ra các span (đơn vị công việc) được gửi đến một collector trung tâm. Điều này cho phép trực quan hóa toàn bộ luồng của một request qua tất cả các microservice và xác định các điểm nghẽn.

### #532. Làm thế nào để quản lý rollback tự động trong một pipeline CI/CD?
**Mức độ:** `Mid-level`

Cấu hình health check sau triển khai và smoke test để xác thực các chức năng quan trọng. Nếu các check thất bại hoặc các metric (error rate, latency) vượt ngưỡng, kích hoạt rollback tự động về phiên bản trước. Sử dụng các công cụ như ArgoCD (Kubernetes), AWS CodeDeploy hoặc script tùy chỉnh với phát hiện bất thường. Luôn giữ phiên bản N-1 sẵn sàng để rollback nhanh.

### #533. Infrastructure as Code (IaC) là gì và tại sao nên sử dụng nó?
**Mức độ:** `Mid-level`

IaC bao gồm việc định nghĩa hạ tầng (máy chủ, mạng, DB) thông qua code (Terraform, CloudFormation, Pulumi) được quản lý phiên bản trong Git. Điều này cho phép cung cấp và sửa đổi hạ tầng theo cách có thể tái lập, tự động và có thể kiểm toán. Lợi ích bao gồm quản lý phiên bản, review code, rollback hạ tầng và loại bỏ lỗi thủ công. IaC tích hợp vào các pipeline CI/CD để triển khai hạ tầng và ứng dụng cùng nhau.
