# 26. Triển khai & Sản xuất

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#531** (`Senior`) — Nên sử dụng lệnh nào để precompile assets của Rails trước khi triển khai lên production?
- **#532** (`Senior`) — Rails 7+ lưu trữ credentials được mã hóa cho production trong file nào?
- **#533** (`Senior`) — Vai trò chính của Capistrano trong quy trình deployment Rails là gì?
- **#534** (`Senior`) — Làm thế nào để truy cập một credential được lưu trong credentials.yml.enc từ code Rails?
- **#535** (`Senior`) — Cấu hình nào trong database.yml cho phép quản lý nhiều read replica cho môi trường production?
- **#536** (`Senior`) — Trong một Dockerfile cho Rails, tại sao nên tách việc cài đặt gem thành một bước riêng biệt?
- **#537** (`Senior`) — Heroku sử dụng cơ chế nào để tự động phát hiện và cấu hình một ứng dụng Rails?
- **#538** (`Senior`) — Biến môi trường nào là thiết yếu để Rails hoạt động đúng trong môi trường production?
- **#539** (`Senior`) — Làm thế nào để thực hiện rollback nhanh với Capistrano sau một lần triển khai gặp sự cố?
- **#540** (`Senior`) — Sự khác biệt giữa SECRET_KEY_BASE và RAILS_MASTER_KEY trong môi trường production là gì?
- **#541** (`Senior`) — Dịch vụ AWS nào được khuyến nghị để lưu trữ cơ sở dữ liệu PostgreSQL trong môi trường production của Rails?
- **#542** (`Senior`) — Làm thế nào để cấu hình Puma cho một bản deploy production với multi-workers và threading?
- **#543** (`Senior`) — Chiến lược nào cho phép thực hiện migration cơ sở dữ liệu mà không có downtime trong production?
- **#544** (`Senior`) — Làm thế nào để chỉnh sửa Rails credentials từ dòng lệnh một cách an toàn?
- **#545** (`Senior`) — Lợi ích của việc sử dụng multi-stage Docker build cho ứng dụng Rails là gì?
- **#546** (`Senior`) — Làm thế nào để cấu hình health check cho ứng dụng Rails trong một orchestrator như Kubernetes?
- **#547** (`Senior`) — Cấu hình nào cho phép phục vụ static assets một cách hiệu quả trong môi trường production của Rails?
- **#548** (`Senior`) — Gem nào được khuyến nghị để phát hiện các migration nguy hiểm trước khi deploy lên production?
- **#549** (`Senior`) — Làm thế nào để quản lý các kết nối cơ sở dữ liệu trong môi trường Rails đa worker với Puma?
- **#550** (`Senior`) — Nên áp dụng cách tiếp cận nào cho việc deploy blue-green với một ứng dụng Rails?

---

## Câu hỏi & Câu trả lời nhanh

### #531. Nên sử dụng lệnh nào để precompile assets của Rails trước khi triển khai lên production?
**Mức độ:** `Senior`

Lệnh rails assets:precompile biên dịch tất cả assets (JavaScript, CSS, hình ảnh) thành các file đã được tối ưu với fingerprinting để cache busting. Bước này là thiết yếu trước bất kỳ lần triển khai production nào nhằm đảm bảo assets sẵn sàng được phục vụ hiệu quả. Biến RAILS_ENV=production đảm bảo quá trình biên dịch sử dụng cấu hình production.

### #532. Rails 7+ lưu trữ credentials được mã hóa cho production trong file nào?
**Mức độ:** `Senior`

Rails 7+ sử dụng config/credentials.yml.enc để lưu trữ secrets dưới dạng mã hóa. File này có thể được commit vào repository vì nó được mã hóa bằng master key. Đối với các môi trường cụ thể, Rails cũng hỗ trợ config/credentials/production.yml.enc với khóa giải mã riêng của nó.

### #533. Vai trò chính của Capistrano trong quy trình deployment Rails là gì?
**Mức độ:** `Senior`

Capistrano là một công cụ tự động hóa deployment thực thi các lệnh trên máy chủ từ xa thông qua SSH. Nó quản lý các release bằng hệ thống symlink cho phép rollback tức thì, chạy migration, precompile asset và khởi động lại các máy chủ ứng dụng. Cách tiếp cận dựa trên các release được đánh phiên bản giúp đơn giản hóa việc quản lý deployment.

### #534. Làm thế nào để truy cập một credential được lưu trong credentials.yml.enc từ code Rails?
**Mức độ:** `Senior`

Rails.application.credentials cho phép truy cập an toàn các secret được mã hóa. Cú pháp dig cho phép truy cập các giá trị lồng nhau mà không gây ra exception nếu thiếu một key trung gian. Ví dụ, Rails.application.credentials.dig(:aws, :access_key_id) truy cập key access_key_id trong section aws.

### #535. Cấu hình nào trong database.yml cho phép quản lý nhiều read replica cho môi trường production?
**Mức độ:** `Senior`

Rails 6+ hỗ trợ multi-database một cách native với cấu hình database.yml được tổ chức thành primary và replica. Thiết lập này tự động điều hướng các thao tác ghi đến database primary và các thao tác đọc đến replica, cải thiện đáng kể hiệu năng cho các ứng dụng có lưu lượng đọc cao.

### #536. Trong một Dockerfile cho Rails, tại sao nên tách việc cài đặt gem thành một bước riêng biệt?
**Mức độ:** `Senior`

Docker sử dụng hệ thống cache theo từng lớp. Bằng cách sao chép Gemfile và Gemfile.lock trước rồi chạy bundle install trước khi sao chép phần code còn lại, chúng ta tận dụng được cache của Docker. Các gem chỉ được cài đặt lại nếu Gemfile thay đổi, giúp tăng tốc đáng kể các lần build sau chỉ thay đổi code ứng dụng.

### #537. Heroku sử dụng cơ chế nào để tự động phát hiện và cấu hình một ứng dụng Rails?
**Mức độ:** `Senior`

Heroku sử dụng buildpack tự động phát hiện loại ứng dụng thông qua các tệp chỉ báo như Gemfile cho Ruby. Sau đó buildpack Ruby tự động chạy bundle install, biên dịch trước asset và cấu hình môi trường. Cách tiếp cận zero-config này đơn giản hóa đáng kể việc triển khai.

### #538. Biến môi trường nào là thiết yếu để Rails hoạt động đúng trong môi trường production?
**Mức độ:** `Senior`

RAILS_ENV=production yêu cầu Rails sử dụng các cấu hình production: bật caching, log ít chi tiết hơn, asset được phục vụ từ public, và không hiển thị lỗi chi tiết cho người dùng. Nếu không có biến này, Rails mặc định dùng development, làm lộ thông tin nhạy cảm và giảm hiệu suất.

### #539. Làm thế nào để thực hiện rollback nhanh với Capistrano sau một lần triển khai gặp sự cố?
**Mức độ:** `Senior`

Lệnh cap production deploy:rollback thay đổi symlink current để trỏ về release trước đó, cho phép rollback gần như tức thì mà không cần triển khai lại. Capistrano mặc định giữ lại 5 release gần nhất trong thư mục releases, giúp dễ dàng quay lui khi xảy ra sự cố.

### #540. Sự khác biệt giữa SECRET_KEY_BASE và RAILS_MASTER_KEY trong môi trường production là gì?
**Mức độ:** `Senior`

SECRET_KEY_BASE được dùng để ký và mã hóa cookie phiên cùng các token CSRF, đảm bảo tính toàn vẹn dữ liệu người dùng. RAILS_MASTER_KEY chỉ được dùng để giải mã tệp credentials.yml.enc chứa các secret của ứng dụng. Hai khóa này có vai trò khác biệt và bổ trợ cho nhau.

### #541. Dịch vụ AWS nào được khuyến nghị để lưu trữ cơ sở dữ liệu PostgreSQL trong môi trường production của Rails?
**Mức độ:** `Senior`

Amazon RDS (Relational Database Service) cung cấp cơ sở dữ liệu PostgreSQL được quản lý với sao lưu tự động, read replica, failover tự động và cập nhật bảo mật được quản lý. Điều này giải phóng nhóm khỏi việc bảo trì vận hành cơ sở dữ liệu trong khi vẫn đảm bảo tính sẵn sàng cao và khả năng mở rộng.

### #542. Làm thế nào để cấu hình Puma cho một bản deploy production với multi-workers và threading?
**Mức độ:** `Senior`

Puma cho phép cấu hình workers (tiến trình) và threads thông qua config/puma.rb hoặc các biến môi trường. Trong production, việc kết hợp nhiều workers (để tận dụng tất cả CPU) với nhiều threads cho mỗi worker (cho tính đồng thời I/O) sẽ tối đa hóa hiệu năng. Quy tắc chung là 1 worker cho mỗi CPU core khả dụng.

### #543. Chiến lược nào cho phép thực hiện migration cơ sở dữ liệu mà không có downtime trong production?
**Mức độ:** `Senior`

Chiến lược expand-contract bao gồm việc trước tiên thêm các cột/bảng mới (expand), deploy mã tương thích với cả hai schema, sau đó xóa các cấu trúc cũ (contract) trong một lần deploy thứ hai. Điều này tránh các migration phá hủy làm hỏng mã đang chạy trong quá trình deploy.

### #544. Làm thế nào để chỉnh sửa Rails credentials từ dòng lệnh một cách an toàn?
**Mức độ:** `Senior`

Lệnh rails credentials:edit mở file credentials.yml.enc đã được giải mã trong trình soạn thảo mặc định. Khi lưu, Rails tự động mã hóa lại file. Đối với credentials theo từng môi trường, hãy dùng rails credentials:edit --environment production sử dụng một master key riêng.

### #545. Lợi ích của việc sử dụng multi-stage Docker build cho ứng dụng Rails là gì?
**Mức độ:** `Senior`

Multi-stage build cho phép tách bước build (với tất cả công cụ biên dịch) khỏi image production cuối cùng. Image cuối cùng chỉ chứa runtime và mã đã biên dịch, giảm kích thước của nó từ 50 đến 70 phần trăm và thu hẹp bề mặt tấn công bằng cách loại bỏ các công cụ phát triển.

### #546. Làm thế nào để cấu hình health check cho ứng dụng Rails trong một orchestrator như Kubernetes?
**Mức độ:** `Senior`

Một endpoint chuyên dụng như /health hoặc /up kiểm tra các phụ thuộc quan trọng (database, Redis, dịch vụ bên ngoài) cho phép các orchestrator phát hiện các instance bị lỗi. Rails 7.1+ mặc định bao gồm rails/health_controller. Endpoint này phải trả về 200 OK nhanh chóng và không cần xác thực.

### #547. Cấu hình nào cho phép phục vụ static assets một cách hiệu quả trong môi trường production của Rails?
**Mức độ:** `Senior`

Sử dụng một CDN (CloudFront, Cloudflare) đặt trước các assets đã biên dịch sẵn với config.asset_host cho phép phục vụ chúng từ các edge location gần người dùng. Rails tự động thêm fingerprint vào tên file để cache busting, cho phép cache dài hạn mà không có nguy cơ phục vụ các phiên bản cũ.

### #548. Gem nào được khuyến nghị để phát hiện các migration nguy hiểm trước khi deploy lên production?
**Mức độ:** `Senior`

Strong_migrations phân tích các migration và chặn những migration có thể gây ra sự cố trong production: thêm index mà không có CONCURRENTLY, xóa các cột đang được sử dụng, thay đổi kiểu dữ liệu không tương thích. Nó đề xuất các phương án an toàn và có thể tích hợp vào CI để ngăn các lần deploy rủi ro.

### #549. Làm thế nào để quản lý các kết nối cơ sở dữ liệu trong môi trường Rails đa worker với Puma?
**Mức độ:** `Senior`

Với Puma ở cluster mode, mỗi worker fork từ tiến trình cha. Các kết nối DB của tiến trình cha không thể chia sẻ và phải được thiết lập lại. Callback on_worker_boot trong config/puma.rb gọi ActiveRecord::Base.establish_connection để tạo các kết nối mới trong mỗi worker.

### #550. Nên áp dụng cách tiếp cận nào cho việc deploy blue-green với một ứng dụng Rails?
**Mức độ:** `Senior`

Deploy blue-green duy trì hai môi trường giống hệt nhau. Mã mới được deploy lên môi trường không hoạt động (green), được kiểm thử, sau đó load balancer chuyển traffic. Nếu phát sinh sự cố, rollback diễn ra tức thì bằng cách chuyển lại môi trường cũ (blue). Cách tiếp cận này đảm bảo zero downtime.
