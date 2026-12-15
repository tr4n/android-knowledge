# 20. Mailer Component

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#405** (`Mid-level`) — Nên dùng interface nào để inject dịch vụ gửi email trong Symfony?
- **#406** (`Mid-level`) — Làm thế nào để cấu hình DSN của mailer trong Symfony?
- **#407** (`Mid-level`) — Nên dùng lớp nào để tạo email với template Twig?
- **#408** (`Mid-level`) — Làm thế nào để thêm tệp đính kèm vào email Symfony?
- **#409** (`Mid-level`) — Phương thức nào cho phép nhúng hình ảnh trực tiếp vào phần thân HTML của email?
- **#410** (`Mid-level`) — Định dạng đúng của một DSN SMTP cho Symfony Mailer là gì?
- **#411** (`Mid-level`) — Sự kiện nào được kích hoạt ngay trước khi Symfony Mailer gửi email?
- **#412** (`Mid-level`) — Làm thế nào để chỉ định nhiều người nhận cho một email Symfony?
- **#413** (`Mid-level`) — Làm thế nào để tham chiếu một hình ảnh nhúng trong template Twig cho một TemplatedEmail?
- **#414** (`Mid-level`) — Nên dùng DSN nào để vô hiệu hóa việc gửi email thực trong môi trường phát triển?
- **#415** (`Mid-level`) — Làm thế nào để cấu hình một transport bên thứ ba như Mailgun trong Symfony Mailer?
- **#416** (`Mid-level`) — Sự kiện nào cho phép bắt lỗi khi gửi email?
- **#417** (`Mid-level`) — Làm thế nào để gửi email bất đồng bộ với Symfony Mailer?
- **#418** (`Mid-level`) — Sự khác biệt giữa Email và RawMessage trong Symfony Mailer là gì?
- **#419** (`Mid-level`) — Làm thế nào để đặt mức ưu tiên cho một email trong Symfony?
- **#420** (`Mid-level`) — Làm thế nào để kiểm thử các email đã gửi trong một test chức năng Symfony?

---

## Câu hỏi & Câu trả lời nhanh

### #405. Nên dùng interface nào để inject dịch vụ gửi email trong Symfony?
**Mức độ:** `Mid-level`

MailerInterface là interface chính để gửi email trong Symfony. Nó cung cấp phương thức send() nhận một đối tượng RawMessage hoặc Email. Việc inject interface này cho phép sử dụng autowiring và giúp việc mocking trong unit test dễ dàng hơn.

### #406. Làm thế nào để cấu hình DSN của mailer trong Symfony?
**Mức độ:** `Mid-level`

DSN của mailer được cấu hình thông qua biến môi trường MAILER_DSN. Cách tiếp cận này tuân theo các best practice của Symfony bằng cách tách cấu hình nhạy cảm khỏi mã. Định dạng DSN thay đổi tùy theo transport được sử dụng (smtp, sendmail hoặc các dịch vụ bên thứ ba như mailgun, postmark, sendgrid).

### #407. Nên dùng lớp nào để tạo email với template Twig?
**Mức độ:** `Mid-level`

TemplatedEmail là lớp chuyên dụng để tạo email sử dụng template Twig. Nó mở rộng lớp Email và bổ sung các phương thức htmlTemplate() và textTemplate() để chỉ định template. Phương thức context() cho phép truyền biến vào template Twig.

### #408. Làm thế nào để thêm tệp đính kèm vào email Symfony?
**Mức độ:** `Mid-level`

Phương thức attachFromPath() cho phép đính kèm một tệp từ hệ thống tệp. Nó nhận đường dẫn tệp và tùy chọn một tên tệp tùy chỉnh cùng một kiểu MIME. Ngoài ra còn có attach() cho dữ liệu nhị phân và attachFromFlySystem() cho các tệp được lưu trữ trong hệ thống tệp trừu tượng.

### #409. Phương thức nào cho phép nhúng hình ảnh trực tiếp vào phần thân HTML của email?
**Mức độ:** `Mid-level`

Phương thức embedFromPath() cho phép nhúng hình ảnh vào phần thân email (inline). Nó trả về một Content-ID (CID) có thể dùng trong template Twig thông qua cú pháp cid:image_name. Khác với các tệp đính kèm thông thường, hình ảnh được nhúng sẽ hiển thị trực tiếp trong nội dung HTML.

### #410. Định dạng đúng của một DSN SMTP cho Symfony Mailer là gì?
**Mức độ:** `Mid-level`

Định dạng chuẩn của DSN SMTP là smtp://user:password@server:port. Các tham số tùy chọn như encryption (ssl, tls) hoặc auth_mode có thể được thêm dưới dạng query string. Port 587 được dùng cho STARTTLS, port 465 cho SSL/TLS ngầm định. Các ký tự đặc biệt trong mật khẩu phải được mã hóa URL.

### #411. Sự kiện nào được kích hoạt ngay trước khi Symfony Mailer gửi email?
**Mức độ:** `Mid-level`

MessageEvent được kích hoạt trước khi mỗi email được gửi, cho phép sửa đổi thông điệp hoặc hủy việc gửi. Sự kiện này cung cấp quyền truy cập vào thông điệp và tên envelope. Nó hữu ích để thêm header toàn cục, ghi log email, hoặc chuyển hướng tất cả email đến một địa chỉ test trong môi trường phát triển.

### #412. Làm thế nào để chỉ định nhiều người nhận cho một email Symfony?
**Mức độ:** `Mid-level`

Phương thức to() chấp nhận nhiều địa chỉ email dưới dạng các đối số riêng biệt hoặc nhiều lời gọi chuỗi. Các phương thức addTo(), addCc() và addBcc() cho phép thêm người nhận. Mỗi địa chỉ có thể là một chuỗi đơn giản hoặc một đối tượng Address với tên và email.

### #413. Làm thế nào để tham chiếu một hình ảnh nhúng trong template Twig cho một TemplatedEmail?
**Mức độ:** `Mid-level`

Trong một TemplatedEmail, hàm Twig email.image() cho phép tham chiếu các hình ảnh nhúng được định nghĩa qua embed(). Hàm này tự động trả về CID (Content-ID) của hình ảnh. Hình ảnh có thể được nhúng trực tiếp từ template mà không cần cấu hình trước trong mã PHP.

### #414. Nên dùng DSN nào để vô hiệu hóa việc gửi email thực trong môi trường phát triển?
**Mức độ:** `Mid-level`

DSN null://null vô hiệu hóa hoàn toàn việc gửi email, hữu ích trong phát triển hoặc kiểm thử. Email chỉ đơn giản bị bỏ qua mà không có lỗi. Để xem email mà không gửi chúng, cũng có thể dùng các dịch vụ như Mailtrap hoặc MailHog với DSN tương ứng.

### #415. Làm thế nào để cấu hình một transport bên thứ ba như Mailgun trong Symfony Mailer?
**Mức độ:** `Mid-level`

Mỗi dịch vụ bên thứ ba có DSN riêng. Với Mailgun, định dạng là mailgun+api://KEY:DOMAIN@default. Symfony cung cấp các bridge chính thức cho các dịch vụ lớn (Mailgun, Postmark, SendGrid, Amazon SES). Các bridge này phải được cài đặt qua Composer (ví dụ symfony/mailgun-mailer).

### #416. Sự kiện nào cho phép bắt lỗi khi gửi email?
**Mức độ:** `Mid-level`

FailedMessageEvent được kích hoạt khi một email gửi thất bại. Nó cung cấp quyền truy cập vào thông điệp gốc và exception được ném ra. Sự kiện này cho phép triển khai các chiến lược retry, ghi log lỗi hoặc thông báo thất bại. Nó bổ sung cho SentMessageEvent vốn xác nhận các lần gửi thành công.

### #417. Làm thế nào để gửi email bất đồng bộ với Symfony Mailer?
**Mức độ:** `Mid-level`

Việc tích hợp với Symfony Messenger cho phép gửi bất đồng bộ bằng cách định tuyến thông điệp SendEmailMessage đến một transport async trong messenger.yaml. Email sau đó được đưa vào hàng đợi và xử lý bởi một worker. Cách tiếp cận này cải thiện thời gian phản hồi và khả năng phục hồi khi máy chủ SMTP không khả dụng.

### #418. Sự khác biệt giữa Email và RawMessage trong Symfony Mailer là gì?
**Mức độ:** `Mid-level`

Email là một lớp fluent cấp cao với các phương thức như from(), to(), subject(), html(). RawMessage đại diện cho một email thô ở định dạng MIME, hữu ích cho các trường hợp nâng cao như forwarding hoặc nhập email hiện có. Trong phân cấp lớp, Email mở rộng Message và Message mở rộng RawMessage.

### #419. Làm thế nào để đặt mức ưu tiên cho một email trong Symfony?
**Mức độ:** `Mid-level`

Phương thức priority() chấp nhận một hằng số Email::PRIORITY_* (HIGHEST, HIGH, NORMAL, LOW, LOWEST). Mức ưu tiên này được chuyển thành header X-Priority trong email. Tuy nhiên, hầu hết các email client hiện đại bỏ qua header này, nên tác động thực tế đến khả năng gửi đến là hạn chế.

### #420. Làm thế nào để kiểm thử các email đã gửi trong một test chức năng Symfony?
**Mức độ:** `Mid-level`

Symfony cung cấp các assertion chuyên dụng qua MailerAssertionsTrait. Phương thức assertEmailCount() xác minh số lượng email đã gửi và getMailerMessage() lấy email để thực hiện các assertion chi tiết. Trong môi trường test, email được profiler bắt lại mà không thực sự được gửi đi.
