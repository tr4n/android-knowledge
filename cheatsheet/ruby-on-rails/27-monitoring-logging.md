# 27. Monitoring & Logging

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#551** (`Senior`) — Logger mặc định được sử dụng trong một ứng dụng Rails là gì?
- **#552** (`Senior`) — Năm cấp độ log có sẵn trong Rails, từ ít quan trọng nhất đến quan trọng nhất, là gì?
- **#553** (`Senior`) — Làm thế nào để cấu hình cấp độ log trong môi trường production của Rails?
- **#554** (`Senior`) — Làm thế nào để ghi log một thông điệp với dữ liệu có cấu trúc trong Rails nhằm thuận tiện cho việc phân tích?
- **#555** (`Senior`) — Sự khác biệt giữa Rails.logger.debug và Rails.logger.debug { } với một block là gì?
- **#556** (`Senior`) — Làm thế nào để cấu hình Rails gửi log đến STDOUT trong môi trường production (hữu ích cho Docker/Kubernetes)?
- **#557** (`Senior`) — Vai trò của config.log_tags trong Rails là gì và cách sử dụng nó như thế nào?
- **#558** (`Senior`) — Làm thế nào để lọc các tham số nhạy cảm trong log Rails (mật khẩu, token)?
- **#559** (`Senior`) — Làm thế nào để cấu hình xoay vòng log trong Rails nhằm tránh các file log quá lớn?
- **#560** (`Senior`) — Làm thế nào để tắt log của asset và log yêu cầu health check trong log Rails ở môi trường production?
- **#561** (`Senior`) — Vai trò của Sentry trong một ứng dụng Rails là gì và làm thế nào để tích hợp nó?
- **#562** (`Senior`) — Làm thế nào để thêm ngữ cảnh người dùng vào các lỗi được Sentry bắt trong Rails?
- **#563** (`Senior`) — Vai trò của New Relic trong việc giám sát một ứng dụng Rails là gì?
- **#564** (`Senior`) — Làm thế nào để instrument một phương thức tùy chỉnh để nó xuất hiện trong New Relic?
- **#565** (`Senior`) — Sự khác biệt giữa Sentry và New Relic trong bối cảnh giám sát Rails là gì?
- **#566** (`Senior`) — Vai trò của ActiveSupport::Notifications trong Rails là gì và cách sử dụng nó ra sao?
- **#567** (`Senior`) — correlation ID là gì và làm thế nào để triển khai nó trong Rails?
- **#568** (`Senior`) — Ba trụ cột của observability là gì và Rails hỗ trợ chúng như thế nào?
- **#569** (`Senior`) — Làm thế nào để phát một sự kiện tùy chỉnh với ActiveSupport::Notifications nhằm đo lường một nghiệp vụ?
- **#570** (`Senior`) — Làm thế nào để cấu hình cảnh báo dựa trên log hoặc lỗi trong ứng dụng Rails ở môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #551. Logger mặc định được sử dụng trong một ứng dụng Rails là gì?
**Mức độ:** `Senior`

Rails sử dụng Rails.logger làm điểm truy cập chính vào hệ thống logging. Theo mặc định, đây là một instance của ActiveSupport::Logger ghi vào các file như log/development.log, log/production.log, v.v., tùy theo môi trường. Logger này được cấu hình tự động khi ứng dụng khởi động và có thể truy cập từ bất kỳ đâu trong mã Rails.

### #552. Năm cấp độ log có sẵn trong Rails, từ ít quan trọng nhất đến quan trọng nhất, là gì?
**Mức độ:** `Senior`

Rails sử dụng năm cấp độ log tiêu chuẩn: debug (thông tin chi tiết cho quá trình phát triển), info (thông tin vận hành tổng quát), warn (cảnh báo không chặn), error (lỗi có thể khôi phục) và fatal (lỗi nghiêm trọng gây dừng hệ thống). Mỗi cấp độ lọc bỏ các thông điệp ở cấp thấp hơn, cho phép điều chỉnh mức độ chi tiết theo môi trường.

### #553. Làm thế nào để cấu hình cấp độ log trong môi trường production của Rails?
**Mức độ:** `Senior`

Cấp độ log trong production được cấu hình trong config/environments/production.rb thông qua config.log_level. Giá trị mặc định là :info để tránh tạo ra quá nhiều dữ liệu trong production. Bạn cũng có thể đặt cấp độ một cách động qua một biến môi trường như ENV.fetch('RAILS_LOG_LEVEL', 'info').to_sym để có sự linh hoạt tối đa mà không cần triển khai lại.

### #554. Làm thế nào để ghi log một thông điệp với dữ liệu có cấu trúc trong Rails nhằm thuận tiện cho việc phân tích?
**Mức độ:** `Senior`

Đối với logging có cấu trúc, nên sử dụng tag với Rails.logger.tagged hoặc đưa dữ liệu JSON vào thông điệp. Phương thức tagged cho phép thêm các ngữ cảnh (request_id, user_id) sẽ được đặt làm tiền tố cho mỗi thông điệp trong khối. Đối với các hệ thống tổng hợp như ELK hay Datadog, ghi log ở định dạng JSON giúp việc phân tích và xử lý log tự động trở nên dễ dàng hơn.

### #555. Sự khác biệt giữa Rails.logger.debug và Rails.logger.debug { } với một block là gì?
**Mức độ:** `Senior`

Phiên bản có block là một tối ưu hóa hiệu năng quan trọng. Với Rails.logger.debug('message'), chuỗi luôn được tạo ngay cả khi mức debug bị tắt. Với Rails.logger.debug { 'message' }, block chỉ được đánh giá nếu mức debug đang hoạt động. Sự khác biệt này rất quan trọng đối với các thông điệp tốn kém để tạo (nội suy phức tạp, tuần tự hóa đối tượng).

### #556. Làm thế nào để cấu hình Rails gửi log đến STDOUT trong môi trường production (hữu ích cho Docker/Kubernetes)?
**Mức độ:** `Senior`

Trong môi trường container hóa, log phải được gửi đến STDOUT để được trình điều phối thu thập. Rails hỗ trợ điều này thông qua RAILS_LOG_TO_STDOUT=true hoặc bằng cách cấu hình config.logger = ActiveSupport::Logger.new(STDOUT). Cách tiếp cận này tuân theo các nguyên tắc 12-factor app và cho phép các công cụ như Docker, Kubernetes hoặc các dịch vụ log đám mây tự động thu thập log.

### #557. Vai trò của config.log_tags trong Rails là gì và cách sử dụng nó như thế nào?
**Mức độ:** `Senior`

config.log_tags cho phép tự động thêm thông tin ngữ cảnh vào mỗi dòng log. Bạn có thể truyền các symbol như :request_id, :remote_ip, hoặc các lambda tùy chỉnh. Ví dụ, config.log_tags = [:request_id, ->(req) { req.session[:user_id] }] sẽ thêm tiền tố là request ID và user ID vào mỗi log, giúp việc truy vết request trong môi trường production dễ dàng hơn.

### #558. Làm thế nào để lọc các tham số nhạy cảm trong log Rails (mật khẩu, token)?
**Mức độ:** `Senior`

Rails cung cấp config.filter_parameters để che giấu dữ liệu nhạy cảm. Theo mặc định, Rails lọc :password. Để thêm các tham số khác, hãy cấu hình config.filter_parameters += [:credit_card, :ssn, :token]. Các giá trị sẽ được thay thế bằng [FILTERED] trong log. Cấu hình này là thiết yếu để tuân thủ GDPR và bảo mật dữ liệu người dùng.

### #559. Làm thế nào để cấu hình xoay vòng log trong Rails nhằm tránh các file log quá lớn?
**Mức độ:** `Senior`

Rails hỗ trợ xoay vòng natively thông qua ActiveSupport::Logger. Bạn có thể cấu hình config.logger = ActiveSupport::Logger.new('log/production.log', 5, 100.megabytes) để giữ tối đa 5 file dung lượng 100MB. Ngoài ra, sử dụng logrotate ở cấp hệ thống thường được ưu tiên trong môi trường production vì nó linh hoạt hơn (nén, lưu giữ) và được quản lý độc lập với ứng dụng.

### #560. Làm thế nào để tắt log của asset và log yêu cầu health check trong log Rails ở môi trường production?
**Mức độ:** `Senior`

Các yêu cầu asset và health check có thể làm ô nhiễm log ở môi trường production. Để tắt chúng, dùng config.assets.quiet = true cho asset, và tạo một middleware Silencer hoặc dùng gem silencer cho các route cụ thể. Rails 6+ cũng cung cấp config.action_controller.silence_disabled_session_errors để giảm nhiễu. Những cấu hình này cải thiện khả năng đọc của log nghiệp vụ.

### #561. Vai trò của Sentry trong một ứng dụng Rails là gì và làm thế nào để tích hợp nó?
**Mức độ:** `Senior`

Sentry là một dịch vụ error tracking tự động bắt các exception chưa được xử lý và cung cấp ngữ cảnh phong phú (stack trace, user info, breadcrumbs). Việc tích hợp được thực hiện thông qua gem sentry-ruby và sentry-rails. Sau khi cấu hình bằng Sentry.init { |config| config.dsn = ENV['SENTRY_DSN'] }, Sentry tự động bắt các lỗi 500 và cũng cho phép bắt thủ công bằng Sentry.capture_exception(e).

### #562. Làm thế nào để thêm ngữ cảnh người dùng vào các lỗi được Sentry bắt trong Rails?
**Mức độ:** `Senior`

Sentry cho phép gắn ngữ cảnh người dùng vào các lỗi thông qua Sentry.set_user. Thông thường, điều này được cấu hình trong một before_action của ApplicationController: Sentry.set_user(id: current_user.id, email: current_user.email). Ngữ cảnh này giúp xác định người dùng nào bị ảnh hưởng bởi lỗi và tạo thuận lợi cho việc debugging. Bạn cũng có thể thêm tag và dữ liệu bổ sung bằng Sentry.set_tags và Sentry.set_extras.

### #563. Vai trò của New Relic trong việc giám sát một ứng dụng Rails là gì?
**Mức độ:** `Senior`

New Relic là một công cụ APM (Application Performance Monitoring) đo lường hiệu năng ứng dụng theo thời gian thực. Nó tự động theo dõi các yêu cầu HTTP, các truy vấn SQL, các lệnh gọi bên ngoài và xác định các điểm nghẽn. Việc tích hợp được thực hiện thông qua gem newrelic_rpm, công cụ này tự động instrument Rails. New Relic cung cấp dashboard, cảnh báo và distributed tracing để chẩn đoán các vấn đề về hiệu năng.

### #564. Làm thế nào để instrument một phương thức tùy chỉnh để nó xuất hiện trong New Relic?
**Mức độ:** `Senior`

New Relic cho phép instrument các phương thức tùy chỉnh bằng add_method_tracer. Bằng cách include NewRelic::Agent::MethodTracer trong một lớp và gọi add_method_tracer :method_name, phương thức sẽ được theo dõi. Đối với các segment tùy chỉnh, việc sử dụng NewRelic::Agent::Tracer.in_transaction và segment cho phép tạo các transaction và segment tùy chỉnh với các metric cụ thể.

### #565. Sự khác biệt giữa Sentry và New Relic trong bối cảnh giám sát Rails là gì?
**Mức độ:** `Senior`

Sentry và New Relic bổ sung cho nhau. Sentry tập trung vào error tracking: bắt exception, stack trace, ngữ cảnh lỗi và nhóm thông minh các lỗi tương tự. New Relic là một công cụ APM: đo thời gian phản hồi, phân tích truy vấn chậm, distributed tracing và các metric hiệu năng. Một ứng dụng production trưởng thành thường sử dụng cả hai.

### #566. Vai trò của ActiveSupport::Notifications trong Rails là gì và cách sử dụng nó ra sao?
**Mức độ:** `Senior`

ActiveSupport::Notifications là hệ thống instrumentation nội bộ của Rails. Nó cho phép đăng ký các sự kiện (process_action.action_controller, sql.active_record) và phát hành các sự kiện tùy chỉnh. Rails sử dụng hệ thống này để đo thời gian SQL, render view, v.v. Để tạo một subscriber: ActiveSupport::Notifications.subscribe('sql.active_record') { |*args| event = ActiveSupport::Notifications::Event.new(*args) }.

### #567. correlation ID là gì và làm thế nào để triển khai nó trong Rails?
**Mức độ:** `Senior`

Một correlation ID (hay request ID) là một định danh duy nhất theo dõi một yêu cầu xuyên suốt tất cả các dịch vụ và log. Rails tự động tạo một X-Request-Id có thể truy cập qua request.request_id. Để lan truyền nó, hãy thêm config.log_tags = [:request_id] và đưa nó vào các lệnh gọi HTTP đi ra. Trong kiến trúc microservices, correlation ID cho phép truy vết một yêu cầu từ đầu đến cuối qua tất cả các dịch vụ.

### #568. Ba trụ cột của observability là gì và Rails hỗ trợ chúng như thế nào?
**Mức độ:** `Senior`

Ba trụ cột của observability là: Logs (Rails.logger, các tệp log/), Metrics (qua các gem như prometheus-client, yabeda, hoặc dịch vụ APM) và Traces (ActiveSupport::Notifications, distributed tracing với New Relic/Datadog). Kết hợp lại, chúng cho phép hiểu được trạng thái nội bộ của hệ thống. Rails hỗ trợ logs và tracing một cách tự nhiên, còn metrics thường yêu cầu các gem của bên thứ ba.

### #569. Làm thế nào để phát một sự kiện tùy chỉnh với ActiveSupport::Notifications nhằm đo lường một nghiệp vụ?
**Mức độ:** `Senior`

Để phát một sự kiện tùy chỉnh, hãy dùng ActiveSupport::Notifications.instrument('operation.service_name', payload) { code_to_measure }. Khối lệnh được tính thời gian tự động. Sau đó các subscriber có thể lắng nghe sự kiện này để ghi log, gửi metric hoặc cảnh báo. Tên sự kiện tuân theo quy ước 'action.namespace' để tránh xung đột và thuận tiện cho việc lọc.

### #570. Làm thế nào để cấu hình cảnh báo dựa trên log hoặc lỗi trong ứng dụng Rails ở môi trường production?
**Mức độ:** `Senior`

Cảnh báo có thể được cấu hình ở nhiều cấp độ: Sentry cho phép định nghĩa cảnh báo về khối lượng lỗi hoặc các lỗi mới. New Relic cung cấp cảnh báo về các ngưỡng hiệu năng (Apdex, thời gian phản hồi). Các dịch vụ log (Datadog, Papertrail, CloudWatch) cho phép cảnh báo dựa trên các mẫu log. Nên kết hợp các cách tiếp cận này để có độ bao phủ đầy đủ.
