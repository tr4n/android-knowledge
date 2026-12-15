# 29. Deployment & DevOps

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#583** (`Senior`) — File Docker nào được khuyến nghị để định nghĩa các service của một ứng dụng Symfony (PHP-FPM, Nginx, PostgreSQL) trong môi trường phát triển cục bộ?
- **#584** (`Senior`) — Làm thế nào để định nghĩa đúng biến môi trường DATABASE_URL trong Symfony để nó khác nhau giữa môi trường phát triển và production?
- **#585** (`Senior`) — Lệnh Symfony nào cho phép quản lý secrets một cách an toàn trong production (API key, mật khẩu)?
- **#586** (`Senior`) — Deployer là gì và nó mang lại lợi thế chính nào cho việc triển khai ứng dụng Symfony?
- **#587** (`Senior`) — Trong một pipeline CI/CD cho Symfony, trình tự được khuyến nghị của các bước chính là gì?
- **#588** (`Senior`) — Cấu hình Dockerfile nào là tối ưu cho một image production Symfony với PHP-FPM?
- **#589** (`Senior`) — Lệnh nào nên được chạy trước khi triển khai production để tối ưu hiệu năng Symfony?
- **#590** (`Senior`) — Làm thế nào để cấu hình Monolog trong Symfony để gửi các log quan trọng đến một dịch vụ bên ngoài như Sentry?
- **#591** (`Senior`) — Chiến lược triển khai nào cho phép triển khai phiên bản mới mà không gián đoạn dịch vụ?
- **#592** (`Senior`) — Làm thế nào để cấu hình healthcheck trong Docker cho một ứng dụng Symfony?
- **#593** (`Senior`) — Thực hành tốt nhất để chạy migration Doctrine trong quá trình triển khai tự động là gì?
- **#594** (`Senior`) — Làm thế nào để cấu hình GitHub Actions để chạy các test PHPUnit cho một ứng dụng Symfony?
- **#595** (`Senior`) — Công cụ nào cho phép giám sát hiệu năng ứng dụng Symfony trong production theo thời gian thực?
- **#596** (`Senior`) — Làm thế nào để xử lý các asset frontend (CSS, JS) khi triển khai ứng dụng Symfony với Webpack Encore?
- **#597** (`Senior`) — Cấu hình được khuyến nghị cho log Symfony trong production với Docker là gì?
- **#598** (`Senior`) — Làm thế nào để bảo mật giao tiếp giữa các service trong kiến trúc microservices Symfony?
- **#599** (`Senior`) — Lệnh nào xác minh rằng cấu hình Symfony đúng trước khi triển khai?
- **#600** (`Senior`) — Làm thế nào để cấu hình reverse proxy Nginx phía trước PHP-FPM cho một ứng dụng Symfony production?
- **#601** (`Senior`) — Cách tiếp cận tốt nhất để quản lý các worker Messenger trong production với Docker là gì?
- **#602** (`Senior`) — Làm thế nào để triển khai rollback nhanh trong trường hợp có sự cố sau khi triển khai Symfony?

---

## Câu hỏi & Câu trả lời nhanh

### #583. File Docker nào được khuyến nghị để định nghĩa các service của một ứng dụng Symfony (PHP-FPM, Nginx, PostgreSQL) trong môi trường phát triển cục bộ?
**Mức độ:** `Senior`

Docker Compose (docker-compose.yml hoặc compose.yaml) cho phép định nghĩa và điều phối nhiều container Docker. Với Symfony, bạn thường định nghĩa một service PHP-FPM để chạy code, Nginx làm web server và PostgreSQL cho cơ sở dữ liệu. Cách tiếp cận này đảm bảo môi trường phát triển giống hệt nhau cho cả nhóm và gần với production.

### #584. Làm thế nào để định nghĩa đúng biến môi trường DATABASE_URL trong Symfony để nó khác nhau giữa môi trường phát triển và production?
**Mức độ:** `Senior`

Symfony sử dụng file .env cho các giá trị mặc định và .env.local cho các ghi đè cục bộ (không được version). Trong production, nên định nghĩa biến trực tiếp qua môi trường hệ thống hoặc secrets của server. File .env.local không bao giờ được commit và cho phép mỗi lập trình viên có cấu hình riêng của mình.

### #585. Lệnh Symfony nào cho phép quản lý secrets một cách an toàn trong production (API key, mật khẩu)?
**Mức độ:** `Senior`

Symfony Secrets cho phép lưu trữ dữ liệu nhạy cảm dưới dạng được mã hóa. Các secrets được lưu trong config/secrets/ và mã hóa bằng một khóa. Lệnh secrets:set thêm một secret mới, và chỉ môi trường có khóa giải mã mới đọc được các giá trị. Đây là phương pháp được khuyến nghị cho credentials trong production.

### #586. Deployer là gì và nó mang lại lợi thế chính nào cho việc triển khai ứng dụng Symfony?
**Mức độ:** `Senior`

Deployer là một công cụ triển khai PHP tự động hóa việc triển khai bằng các recipe được định nghĩa sẵn cho Symfony. Nó quản lý các release với versioning (rollback dễ dàng), thực thi các tác vụ triển khai (composer install, cache:clear, migration) và hỗ trợ triển khai zero-downtime. Đây là giải pháp thay thế PHP cho Capistrano (Ruby).

### #587. Trong một pipeline CI/CD cho Symfony, trình tự được khuyến nghị của các bước chính là gì?
**Mức độ:** `Senior`

Một pipeline CI/CD Symfony thường tuân theo trình tự này: cài đặt phụ thuộc (composer install), kiểm tra code (PHPStan, PHP-CS-Fixer), thực thi test (PHPUnit), sau đó build và triển khai nếu mọi thứ đều đạt. Cách tiếp cận này đảm bảo chỉ code hợp lệ và đã được kiểm thử mới đến được production.

### #588. Cấu hình Dockerfile nào là tối ưu cho một image production Symfony với PHP-FPM?
**Mức độ:** `Senior`

Một image production Symfony tối ưu sử dụng multi-stage build: stage đầu tiên để cài đặt phụ thuộc bằng Composer (bao gồm dev-dependencies cho autoloader), sau đó stage cuối cùng chỉ với PHP-FPM và các file cần thiết. Tùy chọn --no-dev của composer và APP_ENV=prod giảm kích thước image và cải thiện bảo mật.

### #589. Lệnh nào nên được chạy trước khi triển khai production để tối ưu hiệu năng Symfony?
**Mức độ:** `Senior`

Lệnh cache:warmup tạo trước tất cả file cache (container đã biên dịch, route, template Twig). Trong production với APP_ENV=prod, điều này tránh việc tạo cache ở request đầu tiên, giảm đáng kể thời gian phản hồi ban đầu. Đây là bước thiết yếu trong triển khai Symfony.

### #590. Làm thế nào để cấu hình Monolog trong Symfony để gửi các log quan trọng đến một dịch vụ bên ngoài như Sentry?
**Mức độ:** `Senior`

Monolog sử dụng các handler theo chuỗi. SentryHandler bắt các lỗi và gửi chúng đến Sentry. Một handler chuyên dụng được cấu hình trong monolog.yaml với mức tối thiểu (error hoặc critical) và thêm vào chuỗi. Gói sentry/sentry-symfony cung cấp tích hợp đầy đủ với autoconfiguration.

### #591. Chiến lược triển khai nào cho phép triển khai phiên bản mới mà không gián đoạn dịch vụ?
**Mức độ:** `Senior`

Triển khai blue-green duy trì hai môi trường giống hệt nhau: blue (production hiện tại) và green (phiên bản mới). Sau khi xác thực green, định tuyến chuyển đổi ngay lập tức. Nếu có sự cố, chuyển ngược lại blue. Chiến lược này đảm bảo zero downtime và rollback tức thì, lý tưởng cho các ứng dụng quan trọng.

### #592. Làm thế nào để cấu hình healthcheck trong Docker cho một ứng dụng Symfony?
**Mức độ:** `Senior`

Healthcheck của Docker xác minh ứng dụng phản hồi đúng. Với Symfony, thường tạo một endpoint /health trả về 200 nếu ứng dụng hoạt động (và có thể kiểm tra kết nối DB). HEALTHCHECK trong Dockerfile hoặc docker-compose dùng curl hoặc wget để kiểm tra endpoint này định kỳ.

### #593. Thực hành tốt nhất để chạy migration Doctrine trong quá trình triển khai tự động là gì?
**Mức độ:** `Senior`

Tùy chọn --no-interaction chạy migration mà không cần xác nhận, thiết yếu cho tự động hóa CI/CD. Trong production, nên kiểm tra trạng thái migration trước, rồi thực thi trong một transaction nếu có thể. Một số nhóm thích chạy migration thủ công đối với các thay đổi schema quan trọng.

### #594. Làm thế nào để cấu hình GitHub Actions để chạy các test PHPUnit cho một ứng dụng Symfony?
**Mức độ:** `Senior`

GitHub Actions sử dụng các workflow YAML trong .github/workflows/. Với Symfony, cấu hình PHP bằng shivammathur/setup-php, cài đặt phụ thuộc qua Composer, rồi chạy PHPUnit. Các service (MySQL, Redis) có thể được thêm dưới dạng container. Cache Composer giúp tăng tốc các build sau.

### #595. Công cụ nào cho phép giám sát hiệu năng ứng dụng Symfony trong production theo thời gian thực?
**Mức độ:** `Senior`

Blackfire là một profiler PHP được thiết kế cho production. Nó tích hợp liền mạch với Symfony và cho phép profiling các request cụ thể mà không ảnh hưởng đến hiệu năng tổng thể. Nó cung cấp call graph, phát hiện điểm nghẽn và so sánh hiệu năng giữa các phiên bản. New Relic và Datadog là các giải pháp thay thế phổ biến.

### #596. Làm thế nào để xử lý các asset frontend (CSS, JS) khi triển khai ứng dụng Symfony với Webpack Encore?
**Mức độ:** `Senior`

Webpack Encore biên dịch các asset ở chế độ production với encore prod, tạo ra các file được minify và đánh phiên bản (hash trong tên). manifest.json cho phép Symfony phân giải các đường dẫn có phiên bản. Build phải chạy trong pipeline CI/CD trước khi triển khai, và các file đã biên dịch được phục vụ từ thư mục public/build/.

### #597. Cấu hình được khuyến nghị cho log Symfony trong production với Docker là gì?
**Mức độ:** `Senior`

Trong môi trường Docker, nên ghi log ra stdout/stderr thay vì vào file. Docker bắt các luồng này và cung cấp qua docker logs. Điều này giúp việc tổng hợp log dễ dàng hơn với các công cụ như ELK Stack, Loki hoặc CloudWatch. Stream handler đến php://stderr là cấu hình Monolog được khuyến nghị.

### #598. Làm thế nào để bảo mật giao tiếp giữa các service trong kiến trúc microservices Symfony?
**Mức độ:** `Senior`

mTLS (mutual TLS) đảm bảo cả hai bên trong một giao tiếp được xác thực qua chứng chỉ. Mỗi service có chứng chỉ riêng và các kết nối không được xác thực sẽ bị từ chối. Các service mesh như Istio tự động hóa việc quản lý này. Ngoài ra, có thể dùng token JWT đã ký cho xác thực service-to-service.

### #599. Lệnh nào xác minh rằng cấu hình Symfony đúng trước khi triển khai?
**Mức độ:** `Senior`

Lệnh lint:container biên dịch service container và phát hiện các lỗi cấu hình (thiếu service, autowiring không thể, tham số sai). Nó thiết yếu trong pipeline CI/CD vì sẽ thất bại trước khi triển khai nếu cấu hình không hợp lệ, ngăn lỗi trong production.

### #600. Làm thế nào để cấu hình reverse proxy Nginx phía trước PHP-FPM cho một ứng dụng Symfony production?
**Mức độ:** `Senior`

Nginx phục vụ trực tiếp các file tĩnh và chuyển tiếp các request PHP đến PHP-FPM qua FastCGI. Cấu hình dùng try_files để định tuyến đến index.php (front controller của Symfony). Khối location ~ \.php$ định nghĩa các tham số FastCGI. Sự phân tách này tối ưu hiệu năng bằng cách tránh đi qua PHP cho các asset.

### #601. Cách tiếp cận tốt nhất để quản lý các worker Messenger trong production với Docker là gì?
**Mức độ:** `Senior`

Các worker Messenger nên chạy trong các container chuyên dụng, tách biệt với PHP-FPM. Dùng --time-limit hoặc --limit để khởi động lại định kỳ và tránh rò rỉ bộ nhớ. Trong production, kết hợp với supervisord hoặc restart policy của Docker (always hoặc on-failure) đảm bảo tính khả dụng. Scaling theo chiều ngang cho phép thêm worker dựa trên tải.

### #602. Làm thế nào để triển khai rollback nhanh trong trường hợp có sự cố sau khi triển khai Symfony?
**Mức độ:** `Senior`

Deployer và các chiến lược tương tự duy trì nhiều release trong các thư mục riêng với một symlink current trỏ đến phiên bản đang hoạt động. Để rollback, chỉ cần đổi symlink sang release trước đó (dep rollback). Cách tiếp cận này là tức thì và không cần rebuild. Phải lên kế hoạch cho các migration đảo ngược nếu có thay đổi schema.
