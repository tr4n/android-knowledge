# 28. Chiến lược nâng cấp Rails

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#571** (`Senior`) — Bước đầu tiên được khuyến nghị trước khi bắt đầu nâng cấp lớn của Rails là gì?
- **#572** (`Senior`) — Công cụ Rails nào tạo ra một tệp liệt kê các thay đổi cần thiết trong quá trình nâng cấp?
- **#573** (`Senior`) — Chiến lược 'dual boot' trong bối cảnh nâng cấp Rails là gì?
- **#574** (`Senior`) — Rails báo hiệu các tính năng sẽ bị loại bỏ trong phiên bản tương lai như thế nào?
- **#575** (`Senior`) — Cấu hình nào xử lý deprecation warnings như lỗi trong môi trường test?
- **#576** (`Senior`) — Breaking change lớn nào đã được giới thiệu trong Rails 7 liên quan đến việc quản lý asset JavaScript?
- **#577** (`Senior`) — Gem nào giúp dễ dàng xác định các gem không tương thích với phiên bản Rails đích?
- **#578** (`Senior`) — Tệp cấu hình nào cho phép kích hoạt dần các giá trị mặc định mới của Rails?
- **#579** (`Senior`) — Thay đổi lớn nào liên quan đến tham số request đã được giới thiệu trong Rails 5?
- **#580** (`Senior`) — Làm thế nào để kiểm thử việc di chuyển phiên bản Rails trên một ứng dụng production có lưu lượng truy cập cao?
- **#581** (`Senior`) — Thay đổi nào liên quan đến callback của ActiveRecord đã được giới thiệu trong Rails 5?
- **#582** (`Senior`) — Chiến lược được khuyến nghị để cập nhật Ruby song song với Rails là gì?
- **#583** (`Senior`) — Thay đổi nào liên quan đến ActiveRecord::Relation đã được giới thiệu trong Rails 6?
- **#584** (`Senior`) — Làm thế nào để xử lý các migration cơ sở dữ liệu trong quá trình nâng cấp Rails với zero-downtime?
- **#585** (`Senior`) — Thay đổi lớn nào liên quan đến Zeitwerk đã được giới thiệu trong Rails 6?
- **#586** (`Senior`) — Nên áp dụng cách tiếp cận nào cho các gem chưa hỗ trợ phiên bản Rails mới?
- **#587** (`Senior`) — Công cụ Rails nào hiển thị báo cáo chi tiết về sự tuân thủ Zeitwerk của ứng dụng?
- **#588** (`Senior`) — Thực hành tốt nhất để ghi lại và truyền đạt một bản nâng cấp Rails trong một nhóm là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #571. Bước đầu tiên được khuyến nghị trước khi bắt đầu nâng cấp lớn của Rails là gì?
**Mức độ:** `Senior`

Trước bất kỳ nâng cấp lớn nào, điều cần thiết là đảm bảo ứng dụng có độ bao phủ kiểm thử vững chắc. Không có kiểm thử, không thể phát hiện các hồi quy do thay đổi phiên bản gây ra. Độ bao phủ 80% trở lên trên các tính năng quan trọng cho phép xác định nhanh các vấn đề sau mỗi bước di chuyển.

### #572. Công cụ Rails nào tạo ra một tệp liệt kê các thay đổi cần thiết trong quá trình nâng cấp?
**Mức độ:** `Senior`

Lệnh rails app:update tạo ra một script tương tác so sánh ứng dụng hiện tại với các tệp cấu hình của một ứng dụng Rails mới. Nó đề xuất cập nhật các tệp cấu hình như config/application.rb, config/environments/*.rb và tạo một tệp diff để tạo thuận lợi cho việc di chuyển.

### #573. Chiến lược 'dual boot' trong bối cảnh nâng cấp Rails là gì?
**Mức độ:** `Senior`

Chiến lược dual boot cho phép chạy ứng dụng với hai phiên bản Rails khác nhau cùng lúc bằng cách sử dụng các Gemfile có điều kiện. Điều này cho phép sửa các sự không tương thích một cách dần dần trong khi vẫn giữ ứng dụng hoạt động trên cả hai phiên bản. Gem bootboot của Shopify tạo thuận lợi cho cách tiếp cận này bằng cách tự động quản lý các phụ thuộc cho mỗi phiên bản.

### #574. Rails báo hiệu các tính năng sẽ bị loại bỏ trong phiên bản tương lai như thế nào?
**Mức độ:** `Senior`

Rails sử dụng deprecation warnings để cảnh báo các nhà phát triển về những tính năng sẽ bị loại bỏ. Những cảnh báo này xuất hiện trong log với cấp độ DEPRECATION và chỉ ra phiên bản mà việc loại bỏ sẽ xảy ra. Nên cấu hình ActiveSupport::Deprecation.behavior để thu thập các cảnh báo này và xử lý chúng một cách có hệ thống trước khi nâng cấp.

### #575. Cấu hình nào xử lý deprecation warnings như lỗi trong môi trường test?
**Mức độ:** `Senior`

Cấu hình ActiveSupport::Deprecation.behavior = :raise biến mỗi deprecation warning thành một exception Ruby. Cách tiếp cận này đặc biệt hữu ích trong môi trường test để buộc sửa các cách dùng đã lỗi thời trước khi triển khai production. Trong production, người ta thường ưu tiên :log hoặc :notify để tránh gián đoạn dịch vụ.

### #576. Breaking change lớn nào đã được giới thiệu trong Rails 7 liên quan đến việc quản lý asset JavaScript?
**Mức độ:** `Senior`

Rails 7 đã thay thế Webpacker bằng importmap-rails làm giải pháp mặc định để quản lý asset JavaScript. Importmap cho phép sử dụng các module ES gốc mà không cần bundler hay transpilation, giúp đơn giản hóa đáng kể việc cấu hình. Đối với các dự án cần bundler, jsbundling-rails cung cấp một giải pháp thay thế với esbuild, rollup hoặc webpack.

### #577. Gem nào giúp dễ dàng xác định các gem không tương thích với phiên bản Rails đích?
**Mức độ:** `Senior`

Lệnh bundle outdated --strict hiển thị các gem có bản cập nhật khả dụng tương thích với các ràng buộc của Gemfile. Để phân tích sâu hơn, các công cụ như bundler-audit kiểm tra lỗ hổng và rails_best_practices xác định các pattern lỗi thời. Gem next_rails của GitHub hỗ trợ cụ thể việc quản lý di chuyển phiên bản Rails.

### #578. Tệp cấu hình nào cho phép kích hoạt dần các giá trị mặc định mới của Rails?
**Mức độ:** `Senior`

Tệp config/initializers/new_framework_defaults_X_X.rb được tạo ra khi chạy rails app:update. Nó chứa các giá trị mặc định mới được comment lại, cho phép kích hoạt từng cái một. Sau khi tất cả các tùy chọn được kích hoạt và kiểm thử, chỉ cần sửa config.load_defaults trong application.rb để áp dụng vĩnh viễn phiên bản mới.

### #579. Thay đổi lớn nào liên quan đến tham số request đã được giới thiệu trong Rails 5?
**Mức độ:** `Senior`

Rails 5 đã giới thiệu ActionController::Parameters không còn kế thừa từ HashWithIndifferentAccess. Các tham số không còn được tự động cho phép và phải đi qua permit() một cách rõ ràng trước khi sử dụng với các phương thức tạo hoặc cập nhật. Thay đổi này tăng cường bảo mật chống lại các cuộc tấn công mass assignment bằng cách bắt buộc một whitelist rõ ràng.

### #580. Làm thế nào để kiểm thử việc di chuyển phiên bản Rails trên một ứng dụng production có lưu lượng truy cập cao?
**Mức độ:** `Senior`

Chiến lược được khuyến nghị là sử dụng shadow testing, trong đó một bản sao của ứng dụng chạy với phiên bản mới và nhận một bản sao lưu lượng truy cập production mà không ảnh hưởng đến người dùng thực. Kết hợp với dual boot cho phát triển cục bộ, cách tiếp cận này cho phép phát hiện các hồi quy hiệu năng và lỗi trước khi triển khai thực tế lên môi trường production.

### #581. Thay đổi nào liên quan đến callback của ActiveRecord đã được giới thiệu trong Rails 5?
**Mức độ:** `Senior`

Trong Rails 5, việc trả về false trong một callback before_* không còn dừng chuỗi callback nữa. Bây giờ bạn phải sử dụng throw(:abort) một cách rõ ràng để dừng thực thi. Thay đổi này ngăn chặn các gián đoạn vô tình do các phương thức vô ý trả về false và làm cho mã rõ ràng hơn về ý định hủy một thao tác.

### #582. Chiến lược được khuyến nghị để cập nhật Ruby song song với Rails là gì?
**Mức độ:** `Senior`

Nên cập nhật Ruby và Rails riêng biệt để cô lập các vấn đề. Bắt đầu bằng cách cập nhật Ruby lên phiên bản được yêu cầu bởi phiên bản Rails mới trong khi vẫn giữ phiên bản Rails cũ. Khi ổn định, tiến hành cập nhật Rails. Cách tiếp cận này cho phép xác định rõ ràng nguồn gốc của các lỗi tiềm ẩn.

### #583. Thay đổi nào liên quan đến ActiveRecord::Relation đã được giới thiệu trong Rails 6?
**Mức độ:** `Senior`

Rails 6 đã làm cho các relation của ActiveRecord nghiêm ngặt hơn bằng cách ném ra một exception khi lặp qua một relation trong khi sửa đổi nó. Ngoài ra, phương thức where.not với nhiều điều kiện giờ đây sử dụng OR thay vì AND cho các mệnh đề NOT. Những thay đổi này làm cho hành vi dễ dự đoán hơn nhưng có thể phá vỡ mã hiện có phụ thuộc vào hành vi cũ.

### #584. Làm thế nào để xử lý các migration cơ sở dữ liệu trong quá trình nâng cấp Rails với zero-downtime?
**Mức độ:** `Senior`

Để triển khai zero-downtime, các migration phải backward-compatible. Điều này có nghĩa là thêm các cột mới trước khi triển khai mã mới, sau đó xóa các cột cũ trong một migration sau đó. Gem strong_migrations giúp xác định các migration nguy hiểm như khóa bảng hoặc xóa các cột vẫn đang được mã cũ sử dụng.

### #585. Thay đổi lớn nào liên quan đến Zeitwerk đã được giới thiệu trong Rails 6?
**Mức độ:** `Senior`

Rails 6 đã giới thiệu Zeitwerk làm autoloader mặc định, thay thế classic autoloader. Zeitwerk sử dụng các quy ước đặt tên tệp để tự động phân giải các hằng số, yêu cầu tên tệp khớp chính xác với tên lớp ở dạng snake_case. Để di chuyển, hãy kiểm tra tất cả các tệp tuân thủ các quy ước này bằng lệnh zeitwerk:check.

### #586. Nên áp dụng cách tiếp cận nào cho các gem chưa hỗ trợ phiên bản Rails mới?
**Mức độ:** `Senior`

Có một số chiến lược: fork tạm thời gem và áp dụng các bản sửa lỗi cần thiết, đóng góp cho repository upstream bằng một PR, hoặc sử dụng một gem thay thế được bảo trì tích cực. Gem bootboot cho phép chỉ định các phiên bản khác nhau trong Gemfile cho dual boot. Việc ghi lại các giải pháp tạm thời này rất quan trọng để loại bỏ chúng khi các gem được cập nhật chính thức.

### #587. Công cụ Rails nào hiển thị báo cáo chi tiết về sự tuân thủ Zeitwerk của ứng dụng?
**Mức độ:** `Senior`

Lệnh rails zeitwerk:check xác minh rằng tất cả các tệp của ứng dụng tuân thủ các quy ước đặt tên của Zeitwerk. Nó liệt kê các tệp có vấn đề kèm theo gợi ý sửa chữa, như đổi tên user_api.rb thành user_API.rb nếu lớp có tên UserAPI. Việc kiểm tra này là cần thiết khi di chuyển từ classic autoloader sang Zeitwerk.

### #588. Thực hành tốt nhất để ghi lại và truyền đạt một bản nâng cấp Rails trong một nhóm là gì?
**Mức độ:** `Senior`

Tạo một tài liệu di chuyển nêu chi tiết các breaking changes, các thay đổi hành vi và các bước cập nhật mã cục bộ. Bao gồm một checklist các gem cần cập nhật, các quy ước mới cần áp dụng và các bài kiểm thử thủ công cần thực hiện. Chia sẻ những điều học được thông qua các buổi pair programming hoặc các bài thuyết trình kỹ thuật để truyền đạt kiến thức thu được trong quá trình di chuyển.
