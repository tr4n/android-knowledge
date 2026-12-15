# 19. Thông báo & Mail

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#373** (`Mid-level`) — Mailable trong Laravel là gì?
- **#374** (`Mid-level`) — Lệnh artisan nào tạo một class Mailable mới?
- **#375** (`Mid-level`) — Kênh mặc định mà thông báo Laravel sử dụng nếu không có kênh nào được chỉ định là gì?
- **#376** (`Mid-level`) — Làm thế nào để định nghĩa tiêu đề của email trong một class Mailable?
- **#377** (`Mid-level`) — Method nào của class Notification định nghĩa các kênh gửi?
- **#378** (`Mid-level`) — Làm thế nào để gửi một Mailable một cách bất đồng bộ thông qua queue?
- **#379** (`Mid-level`) — Sự khác biệt chính giữa Mail::to() và Notification::send() là gì?
- **#380** (`Mid-level`) — Làm thế nào để tạo một email định dạng Markdown trong Laravel?
- **#381** (`Mid-level`) — Bảng cơ sở dữ liệu nào phải tồn tại để sử dụng kênh thông báo database?
- **#382** (`Mid-level`) — Làm thế nào để gửi một thông báo một cách bất đồng bộ?
- **#383** (`Mid-level`) — Method nào lấy các thông báo chưa đọc của một người dùng?
- **#384** (`Mid-level`) — Làm thế nào để đính kèm một tệp vào Mailable?
- **#385** (`Mid-level`) — Method nào đánh dấu một thông báo là đã đọc?
- **#386** (`Mid-level`) — Làm thế nào để tùy chỉnh địa chỉ email người gửi của một Mailable?
- **#387** (`Mid-level`) — Method nào của một thông báo định nghĩa nội dung cho kênh mail?
- **#388** (`Mid-level`) — Làm thế nào để kiểm thử việc gửi một Mailable mà không thực sự gửi email?
- **#389** (`Mid-level`) — Làm thế nào để gửi một thông báo on-demand đến người dùng không sử dụng trait Notifiable?
- **#390** (`Mid-level`) — Làm thế nào để tạo một kênh thông báo tùy chỉnh trong Laravel?
- **#391** (`Mid-level`) — Method nào tùy chỉnh queue được sử dụng bởi một thông báo bất đồng bộ?
- **#392** (`Mid-level`) — Làm thế nào để lắng nghe các sự kiện thông báo trong Laravel để thực hiện hành động sau khi gửi?

---

## Câu hỏi & Câu trả lời nhanh

### #373. Mailable trong Laravel là gì?
**Mức độ:** `Mid-level`

Mailable là một class PHP đại diện cho một email trong Laravel. Nó đóng gói toàn bộ logic xây dựng email (người nhận, tiêu đề, nội dung, tệp đính kèm) vào một class có thể tái sử dụng và kiểm thử được. Cách tiếp cận hướng đối tượng này giúp bảo trì dễ dàng hơn và cho phép tách logic nghiệp vụ khỏi phần hiển thị email.

### #374. Lệnh artisan nào tạo một class Mailable mới?
**Mức độ:** `Mid-level`

Lệnh make:mail tự động tạo một class Mailable mới trong thư mục app/Mail với cấu trúc cơ bản cần thiết. Lệnh này tạo ra một khung sườn bao gồm method envelope để định nghĩa tiêu đề và người nhận, content cho template, và attachments cho tệp đính kèm. Nó giúp tăng tốc đáng kể quá trình phát triển bằng cách tránh việc tạo thủ công.

### #375. Kênh mặc định mà thông báo Laravel sử dụng nếu không có kênh nào được chỉ định là gì?
**Mức độ:** `Mid-level`

Theo mặc định, nếu không có kênh nào được trả về một cách rõ ràng trong method via, Laravel sẽ không sử dụng bất kỳ kênh tự động nào. Bắt buộc phải định nghĩa các kênh trong method via của thông báo để xác định cách nó sẽ được gửi. Các kênh phổ biến bao gồm mail, database, broadcast, nexmo và slack, nhưng việc sử dụng chúng phải được khai báo rõ ràng.

### #376. Làm thế nào để định nghĩa tiêu đề của email trong một class Mailable?
**Mức độ:** `Mid-level`

Tiêu đề của email Mailable được định nghĩa thông qua method envelope, trả về một đối tượng Envelope chứa metadata của email. Method này tập trung hóa việc cấu hình tiêu đề, địa chỉ trả lời và các header khác. Ngoài ra, có thể sử dụng thuộc tính subject trực tiếp trong class, nhưng method envelope mang lại sự linh hoạt hơn và tuân theo các quy ước hiện đại của Laravel.

### #377. Method nào của class Notification định nghĩa các kênh gửi?
**Mức độ:** `Mid-level`

Method via xác định thông báo sẽ được gửi qua những kênh nào. Nó nhận thực thể notifiable làm tham số và trả về một mảng các kênh như mail, database hoặc broadcast. Kiến trúc này mang lại sự linh hoạt cao, đặc biệt là khả năng điều chỉnh động các kênh theo người dùng hoặc tùy chọn của họ. Đây là điểm vào bắt buộc cho mọi thông báo Laravel.

### #378. Làm thế nào để gửi một Mailable một cách bất đồng bộ thông qua queue?
**Mức độ:** `Mid-level`

Để gửi một Mailable một cách bất đồng bộ, chỉ cần triển khai interface ShouldQueue trong class Mailable. Laravel sẽ tự động phát hiện interface này và đặt email vào queue đã cấu hình thay vì gửi ngay lập tức. Cách tiếp cận này cải thiện đáng kể thời gian phản hồi của request HTTP bằng cách giao việc gửi email cho một worker chạy nền.

### #379. Sự khác biệt chính giữa Mail::to() và Notification::send() là gì?
**Mức độ:** `Mid-level`

Mail::to được thiết kế riêng để gửi email thông qua các class Mailable, trong khi Notification::send cho phép gửi thông báo đa kênh (mail, database, SMS, Slack, v.v.). Thông báo cung cấp một lớp trừu tượng linh hoạt hơn, cho phép sử dụng nhiều kênh đồng thời với một class duy nhất, trong khi Mailable được tối ưu hóa độc quyền cho giao tiếp qua email với khả năng kiểm soát render chi tiết.

### #380. Làm thế nào để tạo một email định dạng Markdown trong Laravel?
**Mức độ:** `Mid-level`

Để tạo một email Markdown, cần trả về một đối tượng Content với thuộc tính markdown trỏ đến một view Markdown trong method content của Mailable. Laravel sẽ tự động chuyển đổi cú pháp Markdown thành HTML được tạo kiểu bằng cách sử dụng các component tích hợp như @component('mail::message') và @component('mail::button'). Cách tiếp cận này đơn giản hóa việc tạo email chuyên nghiệp mà không cần viết HTML phức tạp.

### #381. Bảng cơ sở dữ liệu nào phải tồn tại để sử dụng kênh thông báo database?
**Mức độ:** `Mid-level`

Kênh database yêu cầu bảng notifications được tạo thông qua migration do lệnh make:notifications-table cung cấp. Bảng này lưu trữ các thông báo với các cột cho định danh notifiable, loại thông báo, dữ liệu JSON và dấu thời gian đã đọc. Nó cho phép xây dựng các hệ thống thông báo bền vững mà người dùng có thể xem lại sau này, chẳng hạn như trung tâm thông báo in-app.

### #382. Làm thế nào để gửi một thông báo một cách bất đồng bộ?
**Mức độ:** `Mid-level`

Để gửi một thông báo một cách bất đồng bộ, hãy triển khai interface ShouldQueue trong class thông báo. Laravel sẽ tự động phát hiện interface này và đặt thông báo vào queue đã cấu hình. Trait Queueable cũng có thể được thêm vào để tùy chỉnh hành vi của queue (kết nối, độ trễ, số lần thử). Cách tiếp cận này tránh chặn các request HTTP khi gửi các thông báo chậm hoặc nhiều thông báo.

### #383. Method nào lấy các thông báo chưa đọc của một người dùng?
**Mức độ:** `Mid-level`

Method unreadNotifications có thể truy cập thông qua trait Notifiable trả về một collection các thông báo chưa đọc được lưu trong cơ sở dữ liệu. Mối quan hệ Eloquent này cho phép dễ dàng lọc, phân trang và thao tác các thông báo đang chờ. Nó rất cần thiết để xây dựng giao diện người dùng hiển thị số lượng thông báo chưa đọc hoặc một trung tâm thông báo tương tác với khả năng đánh dấu đã đọc.

### #384. Làm thế nào để đính kèm một tệp vào Mailable?
**Mức độ:** `Mid-level`

Để đính kèm một tệp vào Mailable, cần trả về một mảng các đối tượng Attachment trong method attachments. Mỗi Attachment có thể được tạo qua Attachment::fromPath cho một tệp cục bộ, fromStorage cho một tệp từ hệ thống lưu trữ, hoặc fromData cho dữ liệu thô. Kiến trúc hiện đại này thay thế method attach cũ và cung cấp một API nhất quán hơn với các tùy chọn tùy chỉnh như tên hiển thị và kiểu MIME.

### #385. Method nào đánh dấu một thông báo là đã đọc?
**Mức độ:** `Mid-level`

Method markAsRead được gọi trên một instance thông báo sẽ cập nhật cột read_at với timestamp hiện tại trong bảng notifications. Hành động này theo dõi những thông báo nào đã được người dùng xem. Cũng có thể sử dụng markAsUnread để đảo ngược hành động này, hoặc notifications()->update để đánh dấu nhiều thông báo trong một query duy nhất, qua đó tối ưu hóa hiệu năng.

### #386. Làm thế nào để tùy chỉnh địa chỉ email người gửi của một Mailable?
**Mức độ:** `Mid-level`

Để tùy chỉnh người gửi, hãy sử dụng method from trong đối tượng Envelope được trả về bởi method envelope của Mailable. Method này nhận một địa chỉ email và tùy chọn một tên hiển thị. Nó ghi đè các giá trị mặc định được định nghĩa trong config/mail.php và cho phép tạo email với những người gửi khác nhau tùy theo ngữ cảnh, chẳng hạn như email thông báo so với email marketing.

### #387. Method nào của một thông báo định nghĩa nội dung cho kênh mail?
**Mức độ:** `Mid-level`

Method toMail xác định cách một thông báo sẽ được định dạng khi gửi qua kênh mail. Nó nhận thực thể notifiable làm tham số và trả về một đối tượng MailMessage cho phép xây dựng email bằng các method fluent như line, action, error và success. Cách tiếp cận này đơn giản hóa việc tạo email giao dịch chuẩn hóa mà không cần tạo một class Mailable riêng cho mỗi thông báo.

### #388. Làm thế nào để kiểm thử việc gửi một Mailable mà không thực sự gửi email?
**Mức độ:** `Mid-level`

Để kiểm thử một Mailable mà không gửi thực tế, hãy sử dụng Mail::fake ở đầu bài kiểm thử. Facade fake này chặn tất cả các lệnh gọi đến Mail::send và lưu các email trong bộ nhớ. Sau đó, các assertion như Mail::assertSent cho phép xác minh rằng một Mailable cụ thể đã được gửi với dữ liệu và người nhận đúng. Cách tiếp cận này đảm bảo các bài kiểm thử nhanh và đáng tin cậy mà không có phụ thuộc bên ngoài hoặc làm ô nhiễm hộp thư email.

### #389. Làm thế nào để gửi một thông báo on-demand đến người dùng không sử dụng trait Notifiable?
**Mức độ:** `Mid-level`

Để gửi một thông báo on-demand đến một thực thể không có trait Notifiable, hãy sử dụng Notification::route bằng cách chỉ định kênh và địa chỉ đích. Method này cho phép gửi thông báo đến các địa chỉ email hoặc số điện thoại tùy ý mà không cần chúng được gắn với một model Eloquent. Nó đặc biệt hữu ích để thông báo cho người dùng bên ngoài, email dịch vụ hoặc webhook.

### #390. Làm thế nào để tạo một kênh thông báo tùy chỉnh trong Laravel?
**Mức độ:** `Mid-level`

Để tạo một kênh tùy chỉnh, cần tạo một class với method send nhận notifiable và thông báo làm tham số. Class này triển khai logic gửi cụ thể (API bên thứ ba, webhook, SMS, v.v.). Sau đó, trả về tên class đầy đủ trong mảng của method via của thông báo. Kiến trúc này cho phép tích hợp bất kỳ dịch vụ bên ngoài nào mà không cần sửa đổi core của Laravel.

### #391. Method nào tùy chỉnh queue được sử dụng bởi một thông báo bất đồng bộ?
**Mức độ:** `Mid-level`

Method onQueue của trait Queueable cho phép chỉ định queue nào sẽ được sử dụng để xử lý thông báo. Method này có thể được gọi trong constructor của thông báo hoặc được nối chuỗi khi gửi. Nó cho phép định tuyến các thông báo khác nhau đến các queue chuyên dụng với các mức ưu tiên hoặc worker cụ thể, qua đó tối ưu hóa việc xử lý dựa trên mức độ khẩn cấp hoặc bản chất của thông báo.

### #392. Làm thế nào để lắng nghe các sự kiện thông báo trong Laravel để thực hiện hành động sau khi gửi?
**Mức độ:** `Mid-level`

Laravel kích hoạt các sự kiện như NotificationSending trước khi gửi và NotificationSent sau khi gửi thành công một thông báo. Để lắng nghe các sự kiện này, hãy tạo một listener và đăng ký nó trong EventServiceProvider bằng cách ánh xạ nó với sự kiện mong muốn. Điều này cho phép triển khai các tính năng xuyên suốt như ghi log, số liệu, hoặc các hành động tùy chỉnh được kích hoạt bởi việc gửi thông báo mà không cần sửa đổi mã của chính thông báo.
