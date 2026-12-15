# 24. Bảo mật Rails

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#489** (`Senior`) — Rails sử dụng cơ chế nào theo mặc định để bảo vệ chống lại các cuộc tấn công CSRF?
- **#490** (`Senior`) — Làm thế nào để vô hiệu hóa bảo vệ CSRF cho một action cụ thể trong API controller?
- **#491** (`Senior`) — Lỗ hổng nào bị khai thác trong đoạn code này: User.where("name = '#{params[:name]}'")?
- **#492** (`Senior`) — Phương thức ActiveRecord nào tự động bảo vệ chống lại SQL injection?
- **#493** (`Senior`) — Rails tự động bảo vệ chống lại các cuộc tấn công XSS trong view ERB như thế nào?
- **#494** (`Senior`) — Rủi ro của việc sử dụng .html_safe trên nội dung đến từ người dùng là gì?
- **#495** (`Senior`) — Làm thế nào để sử dụng helper sanitize để làm sạch HTML đến từ người dùng?
- **#496** (`Senior`) — Lỗ hổng Mass Assignment là gì và Rails ngăn chặn nó như thế nào?
- **#497** (`Senior`) — Cú pháp đúng để định nghĩa Strong Parameters trong một controller là gì?
- **#498** (`Senior`) — Rails lưu trữ các secrets của ứng dụng ở đâu kể từ Rails 5.2+?
- **#499** (`Senior`) — Làm thế nào để truy cập credentials đã mã hóa trong code Rails?
- **#500** (`Senior`) — Làm thế nào để bắt buộc sử dụng HTTPS trong ứng dụng Rails ở môi trường production?
- **#501** (`Senior`) — Rails cấu hình HTTP header nào để ngăn chặn clickjacking?
- **#502** (`Senior`) — Gem nào được khuyến nghị để cấu hình toàn diện các header bảo mật HTTP?
- **#503** (`Senior`) — Vai trò của header Content-Security-Policy (CSP) trong ứng dụng Rails là gì?
- **#504** (`Senior`) — Làm thế nào để cấu hình bcrypt cho việc băm mật khẩu với has_secure_password?
- **#505** (`Senior`) — Sự khác biệt giữa session[:user_id] và cookies.signed[:user_id] khi lưu trữ danh tính người dùng là gì?
- **#506** (`Senior`) — Làm thế nào để ngăn chặn timing attack khi so sánh các token bí mật?
- **#507** (`Senior`) — Rủi ro bảo mật với redirect_to params[:url] là gì?
- **#508** (`Senior`) — Làm thế nào để bảo mật việc tải lên tệp với ActiveStorage nhằm ngăn chặn việc thực thi mã độc?
- **#509** (`Senior`) — Làm thế nào để bảo vệ một ứng dụng Rails chống lại các cuộc tấn công brute force vào trang đăng nhập?
- **#510** (`Senior`) — Công cụ nào cho phép tự động kiểm tra các lỗ hổng đã biết trong các gem Ruby?

---

## Câu hỏi & Câu trả lời nhanh

### #489. Rails sử dụng cơ chế nào theo mặc định để bảo vệ chống lại các cuộc tấn công CSRF?
**Mức độ:** `Senior`

Rails tạo một CSRF token duy nhất cho mỗi phiên và tự động đưa vào form thông qua một field hidden. Token này được xác minh ở phía server cho mỗi request không phải GET. Helper form_with tự động chèn token này, và protect_from_forgery được bật theo mặc định trong ApplicationController.

### #490. Làm thế nào để vô hiệu hóa bảo vệ CSRF cho một action cụ thể trong API controller?
**Mức độ:** `Senior`

Phương thức skip_before_action :verify_authenticity_token vô hiệu hóa việc xác minh CSRF cho các action cụ thể. Điều này phổ biến với các API sử dụng xác thực dựa trên token (JWT, API key) thay vì session. Nên giới hạn ngoại lệ này chỉ cho những action thực sự cần thiết bằng tùy chọn only.

### #491. Lỗ hổng nào bị khai thác trong đoạn code này: User.where("name = '#{params[:name]}'")?
**Mức độ:** `Senior`

Việc nội suy trực tiếp params vào câu truy vấn SQL cho phép SQL injection. Kẻ tấn công có thể gửi name="'; DROP TABLE users; --" để thực thi mã SQL tùy ý. Thay vào đó hãy dùng placeholder của ActiveRecord: User.where(name: params[:name]) hoặc User.where("name = ?", params[:name]).

### #492. Phương thức ActiveRecord nào tự động bảo vệ chống lại SQL injection?
**Mức độ:** `Senior`

Phương thức where với hash hoặc placeholder tự động escape các giá trị. User.where(name: params[:name]) chuyển giá trị thành một tham số đã chuẩn bị, khiến SQL injection trở nên bất khả thi. ActiveRecord xử lý việc escape phù hợp dựa trên driver cơ sở dữ liệu đang được sử dụng.

### #493. Rails tự động bảo vệ chống lại các cuộc tấn công XSS trong view ERB như thế nào?
**Mức độ:** `Senior`

Rails tự động escape tất cả đầu ra với cú pháp <%= %>. Nội dung HTML có khả năng nguy hiểm được chuyển đổi thành các thực thể HTML (< trở thành &lt;). Để hiển thị HTML thô đáng tin cậy, bạn phải sử dụng raw() hoặc .html_safe một cách rõ ràng, điều này sẽ vô hiệu hóa việc escape.

### #494. Rủi ro của việc sử dụng .html_safe trên nội dung đến từ người dùng là gì?
**Mức độ:** `Senior`

Phương thức .html_safe đánh dấu một chuỗi là an toàn, vô hiệu hóa việc escape tự động của Rails. Nếu nội dung của người dùng chứa JavaScript độc hại, nó sẽ được thực thi trong trình duyệt. Không bao giờ sử dụng .html_safe trên dữ liệu chưa được lọc. Sử dụng sanitize() để làm sạch HTML trước khi hiển thị.

### #495. Làm thế nào để sử dụng helper sanitize để làm sạch HTML đến từ người dùng?
**Mức độ:** `Senior`

Helper sanitize lọc HTML, chỉ giữ lại các tags và attributes được cho phép. Theo mặc định, nó cho phép các tags cơ bản như p, br, strong, em. Bạn có thể tùy chỉnh bằng tags: và attributes: để chỉ định chính xác những gì được phép, do đó chặn mọi JavaScript tiềm ẩn.

### #496. Lỗ hổng Mass Assignment là gì và Rails ngăn chặn nó như thế nào?
**Mức độ:** `Senior`

Mass Assignment cho phép kẻ tấn công sửa đổi các thuộc tính không mong muốn bằng cách thêm tham số vào request (ví dụ: admin=true). Rails sử dụng Strong Parameters thông qua permit() để định nghĩa rõ ràng các thuộc tính được phép. Nếu không có biện pháp bảo vệ này, User.create(params[:user]) sẽ chấp nhận tất cả các tham số.

### #497. Cú pháp đúng để định nghĩa Strong Parameters trong một controller là gì?
**Mức độ:** `Senior`

Phương thức private user_params sử dụng require(:user) để đảm bảo tham số user tồn tại, sau đó dùng permit() để liệt kê rõ ràng các thuộc tính được phép. Cách tiếp cận whitelist này đảm bảo chỉ name và email có thể được gán, ngay cả khi kẻ tấn công gửi các tham số khác.

### #498. Rails lưu trữ các secrets của ứng dụng ở đâu kể từ Rails 5.2+?
**Mức độ:** `Senior`

Rails 5.2+ sử dụng credentials.yml.enc, một tệp được mã hóa lưu trữ trong repository. Khóa giải mã nằm trong config/master.key (không được commit) hoặc biến môi trường RAILS_MASTER_KEY. Cách tiếp cận này cho phép quản lý phiên bản các secrets một cách an toàn trong khi vẫn giữ chúng có thể truy cập được cho cả nhóm.

### #499. Làm thế nào để truy cập credentials đã mã hóa trong code Rails?
**Mức độ:** `Senior`

Phương thức Rails.application.credentials trả về một đối tượng cho phép truy cập các secret bằng cú pháp đối tượng hoặc hash. Ví dụ Rails.application.credentials.aws[:secret_key] để truy cập một khóa lồng nhau. Trong môi trường production, Rails tự động sử dụng RAILS_MASTER_KEY để giải mã.

### #500. Làm thế nào để bắt buộc sử dụng HTTPS trong ứng dụng Rails ở môi trường production?
**Mức độ:** `Senior`

Cài đặt config.force_ssl = true trong config/environments/production.rb bật một số biện pháp bảo vệ: chuyển hướng HTTP sang HTTPS, header Strict-Transport-Security (HSTS) và cookie bảo mật. Cấu hình duy nhất này đảm bảo tất cả giao tiếp đều được mã hóa.

### #501. Rails cấu hình HTTP header nào để ngăn chặn clickjacking?
**Mức độ:** `Senior`

Rails tự động đặt X-Frame-Options: SAMEORIGIN theo mặc định, ngăn ứng dụng bị nhúng vào iframe từ một domain khác. Điều này bảo vệ chống lại clickjacking, nơi kẻ tấn công phủ một trang web độc hại lên ứng dụng hợp pháp để đánh cắp các cú nhấp chuột.

### #502. Gem nào được khuyến nghị để cấu hình toàn diện các header bảo mật HTTP?
**Mức độ:** `Senior`

Gem secure_headers của Twitter cho phép dễ dàng cấu hình tất cả các header bảo mật: Content-Security-Policy, X-Frame-Options, X-XSS-Protection, X-Content-Type-Options, v.v. Nó cung cấp cấu hình tập trung và các giá trị mặc định an toàn, giúp đơn giản hóa việc triển khai các thực hành tốt nhất.

### #503. Vai trò của header Content-Security-Policy (CSP) trong ứng dụng Rails là gì?
**Mức độ:** `Senior`

Content-Security-Policy xác định các nguồn được phép cho script, style, hình ảnh và các tài nguyên khác. Nó ngăn chặn các cuộc tấn công XSS bằng cách chặn việc thực thi các script trái phép, ngay cả khi kẻ tấn công chèn được mã. Rails 7+ hỗ trợ CSP một cách native thông qua config.content_security_policy.

### #504. Làm thế nào để cấu hình bcrypt cho việc băm mật khẩu với has_secure_password?
**Mức độ:** `Senior`

has_secure_password tự động thêm việc băm bcrypt vào model. Nó yêu cầu một cột password_digest trong cơ sở dữ liệu và gem bcrypt. Mật khẩu được băm với một salt duy nhất được tạo tự động. Phương thức authenticate cho phép xác minh mật khẩu bằng cách so sánh nó với hash đã lưu.

### #505. Sự khác biệt giữa session[:user_id] và cookies.signed[:user_id] khi lưu trữ danh tính người dùng là gì?
**Mức độ:** `Senior`

session lưu trữ dữ liệu ở phía máy chủ (hoặc mã hóa trong một cookie) và mặc định hết hạn khi đóng trình duyệt. cookies.signed tồn tại ở phía máy khách với chữ ký mật mã nhưng không được mã hóa. Đối với dữ liệu nhạy cảm, hãy dùng session hoặc cookies.encrypted vốn mã hóa nội dung.

### #506. Làm thế nào để ngăn chặn timing attack khi so sánh các token bí mật?
**Mức độ:** `Senior`

ActiveSupport::SecurityUtils.secure_compare thực hiện so sánh thời gian không đổi, mất cùng một khoảng thời gian bất kể vị trí của ký tự khác biệt đầu tiên ở đâu. So sánh tiêu chuẩn (==) làm lộ thông tin qua thời gian phản hồi, cho phép đoán token theo từng ký tự.

### #507. Rủi ro bảo mật với redirect_to params[:url] là gì?
**Mức độ:** `Senior`

Open Redirect cho phép kẻ tấn công giả mạo một liên kết chuyển hướng đến trang web độc hại sau khi xác thực. URL trông hợp pháp vì nó bắt đầu bằng domain đáng tin cậy. Hãy xác thực URL bằng một whitelist các domain được phép hoặc dùng only_path: true để giới hạn trong các đường dẫn nội bộ.

### #508. Làm thế nào để bảo mật việc tải lên tệp với ActiveStorage nhằm ngăn chặn việc thực thi mã độc?
**Mức độ:** `Senior`

Xác thực content_type thực sự của tệp (không chỉ phần mở rộng), giới hạn kích thước, lưu trữ trên dịch vụ bên ngoài (S3) thay vì cục bộ, và phục vụ tệp với Content-Disposition: attachment để ngăn việc thực thi trong trình duyệt. Sử dụng một gem như active_storage_validations cho các xác thực.

### #509. Làm thế nào để bảo vệ một ứng dụng Rails chống lại các cuộc tấn công brute force vào trang đăng nhập?
**Mức độ:** `Senior`

Gem rack-attack cho phép giới hạn số lần thử đăng nhập theo IP hoặc theo tài khoản. Các quy tắc throttling được cấu hình để chặn tạm thời sau X lần thất bại. Kết hợp với captcha và thông báo về các lần thử đáng ngờ, điều này bảo vệ hiệu quả chống lại brute force.

### #510. Công cụ nào cho phép tự động kiểm tra các lỗ hổng đã biết trong các gem Ruby?
**Mức độ:** `Senior`

Bundler-audit so sánh các phiên bản gem trong Gemfile.lock với cơ sở dữ liệu các lỗ hổng đã biết (ruby-advisory-db). Nó xác định các gem dễ bị tấn công và đề xuất các phiên bản đã được vá. Tích hợp nó vào CI/CD cho phép chặn các lần triển khai có lỗ hổng chưa được vá.
