# 16. ActionMailer

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#325** (`Mid-level`) — Lệnh nào tạo một mailer mới trong ứng dụng Rails?
- **#326** (`Mid-level`) — Tất cả mailer phải kế thừa từ class nào trong ứng dụng Rails?
- **#327** (`Mid-level`) — Trong ứng dụng Rails, các template view của email nằm ở thư mục nào?
- **#328** (`Mid-level`) — Nên dùng phương thức nào để gửi email bất đồng bộ thông qua ActiveJob?
- **#329** (`Mid-level`) — Làm thế nào để định nghĩa địa chỉ người gửi mặc định cho tất cả email trong một mailer?
- **#330** (`Mid-level`) — Phương thức nào cho phép thêm tệp đính kèm vào email trong ActionMailer?
- **#331** (`Mid-level`) — Tệp cấu hình nào chứa các thiết lập SMTP để gửi email trong môi trường production?
- **#332** (`Mid-level`) — Làm thế nào để xem trước email trong môi trường phát triển mà không thực sự gửi chúng?
- **#333** (`Mid-level`) — Sự khác biệt giữa deliver_now và deliver_later trong ActionMailer là gì?
- **#334** (`Mid-level`) — Làm thế nào để truy cập các email đã gửi trong các test RSpec cho ActionMailer?
- **#335** (`Mid-level`) — Parameterized mailer trong Rails là gì và lợi ích chính của nó là gì?
- **#336** (`Mid-level`) — Vai trò của một interceptor trong ActionMailer là gì?
- **#337** (`Mid-level`) — Làm thế nào để gửi một email multipart (HTML và văn bản thuần) với ActionMailer?
- **#338** (`Mid-level`) — Gem nào phổ biến để tự động mở email trong trình duyệt trong quá trình phát triển?
- **#339** (`Mid-level`) — Làm thế nào để định nghĩa một layout cụ thể cho tất cả email trong một mailer?
- **#340** (`Mid-level`) — Vai trò của một observer trong ActionMailer so với một interceptor là gì?
- **#341** (`Mid-level`) — Làm thế nào để thêm một hình ảnh inline (nhúng) vào phần thân của email HTML?
- **#342** (`Mid-level`) — Làm thế nào để cấu hình ActionMailer sử dụng các callback before_action và after_action?

---

## Câu hỏi & Câu trả lời nhanh

### #325. Lệnh nào tạo một mailer mới trong ứng dụng Rails?
**Mức độ:** `Mid-level`

Lệnh rails generate mailer (hoặc rails g mailer) tạo một mailer mới với class tương ứng trong app/mailers, view trong app/views và các file test. Lệnh này tuân theo các quy ước của Rails và tự động tạo cấu trúc file cần thiết để gửi email.

### #326. Tất cả mailer phải kế thừa từ class nào trong ứng dụng Rails?
**Mức độ:** `Mid-level`

Tất cả mailer của Rails kế thừa từ ApplicationMailer, mà bản thân nó kế thừa từ ActionMailer::Base. ApplicationMailer được tạo mặc định trong app/mailers và cho phép định nghĩa các cấu hình chung cho mọi mailer trong ứng dụng, chẳng hạn như layout mặc định hoặc địa chỉ người gửi.

### #327. Trong ứng dụng Rails, các template view của email nằm ở thư mục nào?
**Mức độ:** `Mid-level`

Các template view của email nằm trong app/views/mailer_name/. Mỗi phương thức của mailer tương ứng với một template (ví dụ welcome_email.html.erb và welcome_email.text.erb). Rails tự động tìm các template khớp với tên phương thức của mailer.

### #328. Nên dùng phương thức nào để gửi email bất đồng bộ thông qua ActiveJob?
**Mức độ:** `Mid-level`

Phương thức deliver_later gửi email bất đồng bộ bằng cách đưa nó vào một hàng đợi ActiveJob. Điều này tránh chặn thread chính và cải thiện hiệu năng ứng dụng. Email sẽ được xử lý bởi job backend đã cấu hình (Sidekiq, DelayedJob, v.v.).

### #329. Làm thế nào để định nghĩa địa chỉ người gửi mặc định cho tất cả email trong một mailer?
**Mức độ:** `Mid-level`

Tùy chọn default from: cho phép định nghĩa địa chỉ người gửi mặc định ở cấp class của mailer. Cấu hình này có thể được đặt trong ApplicationMailer để áp dụng cho tất cả mailer, hoặc trong một mailer cụ thể. Nó có thể được ghi đè trong từng phương thức riêng lẻ nếu cần.

### #330. Phương thức nào cho phép thêm tệp đính kèm vào email trong ActionMailer?
**Mức độ:** `Mid-level`

Phương thức attachments cho phép thêm tệp đính kèm vào email. Nó nhận một tên tệp làm key và nội dung tệp làm value. Đối với tệp nhị phân, có thể chỉ định kiểu MIME và mã hóa. Các attachments inline cũng được hỗ trợ thông qua attachments.inline.

### #331. Tệp cấu hình nào chứa các thiết lập SMTP để gửi email trong môi trường production?
**Mức độ:** `Mid-level`

Các thiết lập SMTP được cấu hình trong config/environments/production.rb thông qua config.action_mailer.smtp_settings. Mỗi môi trường (development, test, production) có thể có cấu hình delivery method riêng. Trong môi trường phát triển, chế độ :test hoặc các gem như Letter Opener thường được sử dụng.

### #332. Làm thế nào để xem trước email trong môi trường phát triển mà không thực sự gửi chúng?
**Mức độ:** `Mid-level`

Rails cung cấp một hệ thống xem trước tích hợp sẵn thông qua ActionMailer::Preview. Bằng cách tạo một class trong test/mailers/previews/, email có thể được xem trong trình duyệt tại URL /rails/mailers. Gem Letter Opener là một giải pháp thay thế phổ biến tự động mở email trong trình duyệt.

### #333. Sự khác biệt giữa deliver_now và deliver_later trong ActionMailer là gì?
**Mức độ:** `Mid-level`

deliver_now gửi email một cách đồng bộ và chặn thread cho đến khi việc gửi hoàn tất. deliver_later đặt email vào hàng đợi ActiveJob để xử lý bất đồng bộ, giải phóng thread ngay lập tức. Trong production, deliver_later được khuyến nghị để tránh chặn các request HTTP.

### #334. Làm thế nào để truy cập các email đã gửi trong các test RSpec cho ActionMailer?
**Mức độ:** `Mid-level`

Trong môi trường test, Rails mặc định sử dụng delivery method :test, lưu trữ email trong ActionMailer::Base.deliveries. Mảng này chứa tất cả email được gửi trong quá trình test và có thể được xóa giữa các test bằng clear. Các assertion có thể kiểm tra nội dung, người nhận, tiêu đề, v.v.

### #335. Parameterized mailer trong Rails là gì và lợi ích chính của nó là gì?
**Mức độ:** `Mid-level`

Một parameterized mailer cho phép truyền các tham số chung qua phương thức with() trước khi gọi một action của mailer. Các tham số này sau đó có thể được truy cập qua phương thức params. Điều này tránh việc lặp lại cùng các đối số trong mỗi phương thức và cho phép định nghĩa các callback dựa trên các tham số chung này.

### #336. Vai trò của một interceptor trong ActionMailer là gì?
**Mức độ:** `Mid-level`

Một interceptor cho phép sửa đổi một email trước khi gửi. Nó được đăng ký qua register_interceptor và phải triển khai một phương thức delivering_email nhận đối tượng mail. Các trường hợp sử dụng bao gồm sửa đổi người nhận trong staging, thêm header, hoặc lọc email đến một số domain nhất định.

### #337. Làm thế nào để gửi một email multipart (HTML và văn bản thuần) với ActionMailer?
**Mức độ:** `Mid-level`

Rails tự động tạo một email multipart nếu cả hai template đều tồn tại: action_name.html.erb và action_name.text.erb. ActionMailer phát hiện cả hai định dạng và đưa chúng vào cùng một email. Trình khách email sẽ hiển thị phiên bản HTML hoặc văn bản dựa trên khả năng của nó và tùy chọn của người dùng.

### #338. Gem nào phổ biến để tự động mở email trong trình duyệt trong quá trình phát triển?
**Mức độ:** `Mid-level`

Letter Opener là một gem rất phổ biến chặn email và tự động mở chúng trong trình duyệt thay vì gửi đi. Nó được cấu hình qua config.action_mailer.delivery_method = :letter_opener trong môi trường phát triển. Letter Opener Web cung cấp giao diện web để xem tất cả email đã gửi.

### #339. Làm thế nào để định nghĩa một layout cụ thể cho tất cả email trong một mailer?
**Mức độ:** `Mid-level`

Khai báo layout 'layout_name' trong một mailer thiết lập layout mặc định cho tất cả email trong mailer đó. Tệp layout phải nằm trong app/views/layouts/mailer/ hoặc app/views/layouts/. Một layout của mailer có thể được chia sẻ giữa nhiều mailer hoặc tùy chỉnh cho từng mailer.

### #340. Vai trò của một observer trong ActionMailer so với một interceptor là gì?
**Mức độ:** `Mid-level`

Một observer được thông báo sau khi email được gửi qua phương thức delivered_email, khác với interceptor can thiệp trước đó. Observer hữu ích để ghi log, theo dõi analytics, hoặc kích hoạt các hành động sau khi gửi. Chúng không thể sửa đổi email vì email đã được gửi đi.

### #341. Làm thế nào để thêm một hình ảnh inline (nhúng) vào phần thân của email HTML?
**Mức độ:** `Mid-level`

Hình ảnh inline sử dụng attachments.inline để đính kèm hình ảnh với một Content-ID. Trong view HTML, hình ảnh được tham chiếu qua image_tag attachments['logo.png'].url. Kỹ thuật này nhúng hình ảnh trực tiếp vào email thay vì tải nó từ một máy chủ bên ngoài, đảm bảo nó được hiển thị.

### #342. Làm thế nào để cấu hình ActionMailer sử dụng các callback before_action và after_action?
**Mức độ:** `Mid-level`

ActionMailer hỗ trợ các callback before_action, after_action và around_action tương tự như controller. Chúng cho phép thực thi mã trước hoặc sau các phương thức của mailer. Các trường hợp sử dụng bao gồm ghi log, thiết lập các biến chung, hoặc thêm header một cách hệ thống vào tất cả email.
