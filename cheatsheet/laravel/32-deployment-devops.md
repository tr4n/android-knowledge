# 32. Deployment & DevOps

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#641** (`Senior`) — Vai trò chính của Laravel Forge là gì?
- **#642** (`Senior`) — Sự khác biệt chính giữa Laravel Forge và Laravel Vapor là gì?
- **#643** (`Senior`) — Vai trò chính của Laravel Envoyer là gì?
- **#644** (`Senior`) — Nên dùng web server nào để phục vụ ứng dụng Laravel trong production?
- **#645** (`Senior`) — Ưu điểm chính của Docker cho phát triển Laravel là gì?
- **#646** (`Senior`) — File Laravel nào KHÔNG BAO GIỜ được versioning trong Git?
- **#647** (`Senior`) — Nên dùng chiến lược deployment nào cho một ứng dụng quan trọng với 0 downtime chấp nhận được?
- **#648** (`Senior`) — Nên chạy lệnh Laravel nào sau khi deployment để tối ưu hiệu năng?
- **#649** (`Senior`) — Làm thế nào để cấu hình một pipeline CI/CD GitHub Actions để kiểm thử và deploy Laravel?
- **#650** (`Senior`) — Vai trò của PHP-FPM trong deployment Laravel là gì?
- **#651** (`Senior`) — Tại sao chạy composer install --no-dev trong production?
- **#652** (`Senior`) — Làm thế nào để xử lý migration cơ sở dữ liệu trong production khi deployment?
- **#653** (`Senior`) — Vai trò của file docker-compose.yml trong Laravel Sail là gì?
- **#654** (`Senior`) — Sự khác biệt giữa deployment Rolling và deployment Canary là gì?
- **#655** (`Senior`) — Làm thế nào để cấu hình một health check để giám sát ứng dụng Laravel trong production?
- **#656** (`Senior`) — Nên áp dụng chiến lược nào để quản lý secret và thông tin xác thực trong production?
- **#657** (`Senior`) — Làm thế nào để xử lý deployment queue worker trong production khi cập nhật?
- **#658** (`Senior`) — Ưu điểm chính của Kubernetes khi deploy Laravel ở quy mô lớn là gì?
- **#659** (`Senior`) — Làm thế nào để tối ưu hóa Docker image Laravel để giảm kích thước và cải thiện build?
- **#660** (`Senior`) — Nên ưu tiên giám sát chỉ số nào để phát hiện vấn đề hiệu năng trong production?

---

## Câu hỏi & Câu trả lời nhanh

### #641. Vai trò chính của Laravel Forge là gì?
**Mức độ:** `Senior`

Laravel Forge là một nền tảng quản lý server VPS tự động hóa việc provisioning và cấu hình server cho các ứng dụng Laravel. Nó tự động cài đặt và cấu hình Nginx, MySQL, Redis, PHP-FPM và các dịch vụ cần thiết khác. Forge cho phép deployment lên DigitalOcean, Linode, AWS và các provider khác mà không cần quản lý cấu hình server thủ công.

### #642. Sự khác biệt chính giữa Laravel Forge và Laravel Vapor là gì?
**Mức độ:** `Senior`

Laravel Forge quản lý các server VPS truyền thống với hạ tầng ổn định, trong khi Laravel Vapor là nền tảng serverless dựa trên AWS Lambda với auto-scaling tự động. Forge phù hợp với các ứng dụng có lưu lượng dự đoán được cần kiểm soát server, trong khi Vapor vượt trội cho các ứng dụng có lưu lượng biến động và cần khả năng mở rộng vô hạn. Vapor tính phí theo mức sử dụng, Forge yêu cầu các server luôn hoạt động.

### #643. Vai trò chính của Laravel Envoyer là gì?
**Mức độ:** `Senior`

Laravel Envoyer là một công cụ deployment zero-downtime sử dụng chiến lược deployment nguyên tử với symlink. Nó tạo một thư mục release mới cho mỗi lần deployment, cài đặt các dependency, chạy migration và chuyển symlink current sang release mới trong một thao tác nguyên tử. Khi thất bại, rollback tức thì khôi phục symlink về release trước đó. Hoàn hảo cho các ứng dụng quan trọng yêu cầu 0 downtime.

### #644. Nên dùng web server nào để phục vụ ứng dụng Laravel trong production?
**Mức độ:** `Senior`

Nginx là lựa chọn được khuyến nghị để phục vụ Laravel trong production vì nó hiệu năng cao, nhẹ và tuyệt vời cho việc phục vụ các file tĩnh. Nó hoạt động như một reverse proxy đến PHP-FPM thực thi mã PHP. Apache là một lựa chọn thay thế hợp lệ nhưng kém hiệu năng hơn với nội dung tĩnh. Không bao giờ sử dụng server tích hợp php artisan serve trong production vì nó không được tối ưu và chỉ hỗ trợ một kết nối tại một thời điểm.

### #645. Ưu điểm chính của Docker cho phát triển Laravel là gì?
**Mức độ:** `Senior`

Docker đảm bảo một môi trường phát triển giống hệt nhau giữa tất cả các thành viên trong nhóm và với production, loại bỏ các vấn đề 'nó chạy trên máy của tôi'. Laravel Sail cung cấp một thiết lập Docker được cấu hình sẵn với PHP, MySQL, Redis và các dịch vụ khác. Điều này tránh được việc cài đặt thủ công và xung đột phiên bản giữa các developer. Trong production, Docker tạo điều kiện cho deployment với các image bất biến và có thể tái tạo.

### #646. File Laravel nào KHÔNG BAO GIỜ được versioning trong Git?
**Mức độ:** `Senior`

File .env chứa các biến môi trường nhạy cảm như API key, mật khẩu cơ sở dữ liệu và APP_KEY. Versioning nó trong Git sẽ làm lộ các bí mật này cho tất cả những ai có quyền truy cập repository. Thay vào đó, hãy versioning .env.example với các giá trị giả làm template. Trong production, tạo một .env riêng với thông tin xác thực thật và không bao giờ commit nó. File .gitignore của Laravel đã loại trừ .env theo mặc định.

### #647. Nên dùng chiến lược deployment nào cho một ứng dụng quan trọng với 0 downtime chấp nhận được?
**Mức độ:** `Senior`

Deployment Blue-Green duy trì hai môi trường giống hệt nhau: Blue đang hoạt động và Green không hoạt động. Deploy phiên bản mới lên Green, kiểm thử, sau đó chuyển lưu lượng từ Blue sang Green ngay lập tức qua load balancer. Nếu phát hiện vấn đề, rollback tức thì về Blue. Chiến lược này đảm bảo 0 downtime và rollback ngay lập tức nhưng yêu cầu gấp đôi tài nguyên. Lựa chọn thay thế: deployment nguyên tử với symlink như Envoyer.

### #648. Nên chạy lệnh Laravel nào sau khi deployment để tối ưu hiệu năng?
**Mức độ:** `Senior`

Lệnh php artisan optimize thực thi nhiều tối ưu hóa: cache route, config, view và autoload Composer. Nó kết hợp config:cache, route:cache và view:cache trong một lệnh duy nhất. Điều này tránh việc parse file ở mỗi request và cải thiện đáng kể thời gian phản hồi. Phải được thực thi một cách có hệ thống sau mỗi lần deployment production. Trong môi trường phát triển, dùng optimize:clear để tắt cache.

### #649. Làm thế nào để cấu hình một pipeline CI/CD GitHub Actions để kiểm thử và deploy Laravel?
**Mức độ:** `Senior`

Tạo một file .github/workflows/deploy.yml chạy kiểm thử PHPUnit và deploy khi thành công. Pipeline điển hình: checkout code, cài đặt PHP và Composer, sao chép .env.testing, tạo APP_KEY, cài đặt dependency, chạy kiểm thử. Nếu kiểm thử thành công, deploy qua SSH hoặc trigger Forge/Envoyer. Dùng GitHub secrets cho thông tin xác thực. Thêm cache Composer để tăng tốc build. Các branch được bảo vệ với kiểm thử bắt buộc trước khi merge.

### #650. Vai trò của PHP-FPM trong deployment Laravel là gì?
**Mức độ:** `Senior`

PHP-FPM (FastCGI Process Manager) quản lý một pool các tiến trình PHP worker thực thi mã Laravel. Nginx nhận các request HTTP và chuyển tiếp chúng đến PHP-FPM qua Unix socket hoặc TCP. PHP-FPM thực thi mã và trả về phản hồi cho Nginx. Cấu hình quan trọng: pm.max_children xác định số worker tối đa, pm.start_servers số lượng ban đầu. Monitoring thiết yếu: quá ít worker gây ra lỗi 502, quá nhiều tiêu thụ quá nhiều RAM.

### #651. Tại sao chạy composer install --no-dev trong production?
**Mức độ:** `Senior`

Tùy chọn --no-dev chỉ cài đặt các dependency production được định nghĩa trong require, loại trừ các dependency phát triển từ require-dev như PHPUnit, Laravel Debugbar, Telescope. Điều này giảm kích thước vendor/ từ 30-50%, giảm bề mặt tấn công bảo mật và cải thiện hiệu năng. Các package dev không bao giờ nên có trong production. Trong môi trường dev dùng composer install không có --no-dev để có các công cụ debug và kiểm thử.

### #652. Làm thế nào để xử lý migration cơ sở dữ liệu trong production khi deployment?
**Mức độ:** `Senior`

Chạy php artisan migrate --force vì Laravel mặc định yêu cầu xác nhận trong production. Tùy chọn --force bỏ qua xác nhận này cho tự động hóa CI/CD. Chiến lược: luôn tạo các migration tương thích ngược để tránh lỗi trong khi deployment Blue-Green. Ví dụ: thêm một cột nullable trước, điền vào, rồi đặt nó thành required trong một migration sau. Sao lưu cơ sở dữ liệu trước khi migration và kiểm thử trên staging giống hệt prod.

### #653. Vai trò của file docker-compose.yml trong Laravel Sail là gì?
**Mức độ:** `Senior`

File docker-compose.yml định nghĩa các dịch vụ Docker cần thiết cho Laravel: container PHP với các extension, MySQL/PostgreSQL, Redis, Mailpit cho email dev, MinIO cho S3 cục bộ. Sail dùng file này để điều phối tất cả container với một lệnh ./vendor/bin/sail up duy nhất. Mỗi dịch vụ được cô lập, volume lưu trữ dữ liệu lâu dài, network cho phép giao tiếp giữa các container. Có thể tùy chỉnh qua sail:publish để thêm các dịch vụ tùy chỉnh.

### #654. Sự khác biệt giữa deployment Rolling và deployment Canary là gì?
**Mức độ:** `Senior`

Deployment Rolling cập nhật server tuần tự từng cái một cho đến khi tất cả được migrate, luôn giữ N-1 server hoạt động để tránh downtime. Deployment Canary deploy trước cho một tập con nhỏ server với 5-10% lưu lượng, giám sát các chỉ số và lỗi, sau đó deploy dần lên 100% nếu ổn định. Canary phát hiện lỗi trước khi tác động hoàn toàn nhưng phức tạp hơn. Rolling đơn giản hơn nhưng tất cả lưu lượng nhận phiên bản mới nhanh hơn.

### #655. Làm thế nào để cấu hình một health check để giám sát ứng dụng Laravel trong production?
**Mức độ:** `Senior`

Tạo một route GET /health hoặc /up kiểm tra các thành phần quan trọng: kết nối cơ sở dữ liệu, Redis/cache, queue worker đang hoạt động, storage có thể truy cập. Trả về HTTP 200 nếu mọi thứ hoạt động, 503 nếu một thành phần thất bại. Dùng endpoint này cho monitoring bên ngoài (UptimeRobot, Pingdom), health check của load balancer và auto-scaling. Laravel 11+ bao gồm route /up theo mặc định. Thêm cache phản hồi 60s để tránh quá tải. Không để lộ thông tin nhạy cảm.

### #656. Nên áp dụng chiến lược nào để quản lý secret và thông tin xác thực trong production?
**Mức độ:** `Senior`

Không bao giờ versioning file .env trong Git. Dùng một secrets manager bên ngoài như AWS Secrets Manager, HashiCorp Vault hoặc Laravel Forge encrypted environment. Các biến được inject lúc runtime qua biến môi trường hệ thống hoặc API. Mã hóa APP_KEY với việc xoay vòng định kỳ. Tách biệt thông tin xác thực theo môi trường (staging, prod). Dùng AWS IAM role thay vì thông tin xác thực hardcode. Kiểm toán truy cập và bật logging các thay đổi secret.

### #657. Làm thế nào để xử lý deployment queue worker trong production khi cập nhật?
**Mức độ:** `Senior`

Chạy php artisan queue:restart sau khi deployment để thông báo cho các worker khởi động lại một cách nhẹ nhàng. Các worker hoàn thành job hiện tại rồi khởi động lại với mã mới. Dùng Supervisor để giám sát và tự động khởi động lại các worker bị crash. Cấu hình Supervisor quan trọng: numprocs xác định số worker, autorestart=true đảm bảo khởi động lại tự động. Không bao giờ giết worker một cách thô bạo vì nó làm gián đoạn các job đang chạy. Giám sát bằng Laravel Horizon.

### #658. Ưu điểm chính của Kubernetes khi deploy Laravel ở quy mô lớn là gì?
**Mức độ:** `Senior`

Kubernetes tự động hóa việc điều phối container với auto-scaling theo chiều ngang dựa trên CPU/RAM hoặc các chỉ số tùy chỉnh. Nó xử lý load balancing, rolling update, health check và auto-healing các pod bị crash. Đối với Laravel: deploy app và worker dưới dạng các pod riêng biệt, scaling độc lập, quản lý secret native, persistent volume cho storage. Service mesh cho giao tiếp giữa các dịch vụ. Phức tạp hơn Forge/Vapor nhưng cần thiết cho các kiến trúc microservice ở quy mô rất lớn (1000+ pod).

### #659. Làm thế nào để tối ưu hóa Docker image Laravel để giảm kích thước và cải thiện build?
**Mức độ:** `Senior`

Dùng multi-stage build để tách các dependency build khỏi các dependency runtime. Stage 1: cài đặt Composer và npm, build asset. Stage 2: chỉ sao chép vendor/ và public/build vào image cuối. Dùng image Alpine Linux nhẹ hơn Debian. Chạy composer install --no-dev --optimize-autoloader. Layer caching: sao chép composer.json trước code để cache dependency. Image cuối 200-300 MB so với 800+ MB không tối ưu. Dùng .dockerignore để loại trừ node_modules, tests, .git.

### #660. Nên ưu tiên giám sát chỉ số nào để phát hiện vấn đề hiệu năng trong production?
**Mức độ:** `Senior`

Thời gian phản hồi trung bình của request HTTP (p50, p95, p99) là chỉ số quan trọng vì nó phản ánh trực tiếp trải nghiệm người dùng. Cũng giám sát: số query SQL trên mỗi request, N+1 query, mức sử dụng RAM và CPU, thời gian chờ queue job, failed job. Dùng Laravel Telescope ở staging, các giải pháp bên ngoài ở prod như New Relic, Datadog, AppSignal. Cảnh báo tự động nếu p95 > 500ms. Tương quan với error log và chỉ số hạ tầng để chẩn đoán đầy đủ.
