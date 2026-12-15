# 17. Email trong Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#339** (`Mid-level`) — Setting nào của Django cấu hình backend gửi email?
- **#340** (`Mid-level`) — Hàm nào của Django cho phép gửi một email đơn giản với chủ đề, nội dung và danh sách người nhận?
- **#341** (`Mid-level`) — Dùng backend email nào trong môi trường phát triển để hiển thị email trên console thay vì gửi đi?
- **#342** (`Mid-level`) — Dùng lớp Django nào để tạo email với nhiều quyền kiểm soát hơn send_mail, bao gồm cả thêm header tùy chỉnh?
- **#343** (`Mid-level`) — Làm thế nào để gửi email HTML kèm phiên bản văn bản dự phòng trong Django?
- **#344** (`Mid-level`) — Dùng phương thức nào của EmailMessage để thêm tệp đính kèm từ một tệp trên đĩa?
- **#345** (`Mid-level`) — Setting nào của Django định nghĩa địa chỉ email mặc định được dùng làm người gửi?
- **#346** (`Mid-level`) — Làm thế nào để gửi nhiều email một cách hiệu quả bằng một kết nối SMTP duy nhất?
- **#347** (`Mid-level`) — Hàm nào của Django cho phép gửi email tới nhiều người nhận mà mỗi người chỉ thấy địa chỉ của riêng mình?
- **#348** (`Mid-level`) — Dùng backend nào để lưu email vào tệp trong quá trình kiểm thử?
- **#349** (`Mid-level`) — Làm thế nào để thêm người nhận bản sao ẩn (BCC) vào một EmailMessage?
- **#350** (`Mid-level`) — Trong ngữ cảnh của send_mail, hàm trả về gì khi thành công?
- **#351** (`Mid-level`) — Cách tiếp cận tốt nhất để gửi email bất đồng bộ trong Django với Celery là gì?
- **#352** (`Mid-level`) — Làm thế nào để dùng template Django để tạo nội dung HTML cho email?
- **#353** (`Mid-level`) — Tham số nào của send_mail ngăn việc một ngoại lệ được ném ra khi gửi thất bại?
- **#354** (`Mid-level`) — Cần cấu hình những setting nào để gửi email qua máy chủ SMTP có xác thực?
- **#355** (`Mid-level`) — Làm thế nào để truy cập các email đã gửi trong unit test của Django?
- **#356** (`Mid-level`) — Làm thế nào để thêm một tệp đính kèm với nội dung được tạo trong bộ nhớ (không có tệp vật lý) vào EmailMessage?

---

## Câu hỏi & Câu trả lời nhanh

### #339. Setting nào của Django cấu hình backend gửi email?
**Mức độ:** `Mid-level`

Setting EMAIL_BACKEND cấu hình backend gửi email trong Django. Mặc định, nó dùng smtp.EmailBackend gửi email qua SMTP. Trong môi trường phát triển, người ta thường dùng console.EmailBackend để hiển thị email trên console hoặc filebased.EmailBackend để lưu chúng vào tệp.

### #340. Hàm nào của Django cho phép gửi một email đơn giản với chủ đề, nội dung và danh sách người nhận?
**Mức độ:** `Mid-level`

Hàm send_mail từ django.core.mail là phương thức đơn giản nhất để gửi email trong Django. Nó nhận các tham số bắt buộc gồm chủ đề, nội dung, người gửi và danh sách người nhận. Nó trả về số email được gửi thành công (0 hoặc 1).

### #341. Dùng backend email nào trong môi trường phát triển để hiển thị email trên console thay vì gửi đi?
**Mức độ:** `Mid-level`

Backend django.core.mail.backends.console.EmailBackend hiển thị email trên đầu ra chuẩn (console) thay vì thực sự gửi chúng. Nó lý tưởng cho việc phát triển vì cho phép kiểm tra nội dung email mà không cần cấu hình SMTP và không có rủi ro gửi email thử nghiệm đến người nhận thật.

### #342. Dùng lớp Django nào để tạo email với nhiều quyền kiểm soát hơn send_mail, bao gồm cả thêm header tùy chỉnh?
**Mức độ:** `Mid-level`

Lớp EmailMessage từ django.core.mail cung cấp toàn quyền kiểm soát email. Nó cho phép thêm header tùy chỉnh, bản sao (CC/BCC), tệp đính kèm và cấu hình loại nội dung. Đây là lớp cơ sở được send_mail sử dụng nội bộ.

### #343. Làm thế nào để gửi email HTML kèm phiên bản văn bản dự phòng trong Django?
**Mức độ:** `Mid-level`

Phương thức attach_alternative của EmailMessage cho phép thêm một phiên bản thay thế của email, thường là HTML. Phần thân chính của email vẫn là văn bản thuần, và phiên bản HTML được thêm như một lựa chọn thay thế. Các trình email hiện đại sẽ hiển thị HTML, trong khi các trình cũ hiển thị văn bản.

### #344. Dùng phương thức nào của EmailMessage để thêm tệp đính kèm từ một tệp trên đĩa?
**Mức độ:** `Mid-level`

Phương thức attach_file nhận một đường dẫn tệp và tự động thêm tệp làm tệp đính kèm với loại MIME chính xác. Nó phát hiện loại MIME từ phần mở rộng của tệp. Đối với tệp trong bộ nhớ, hãy dùng attach(filename, content, mimetype) thay thế.

### #345. Setting nào của Django định nghĩa địa chỉ email mặc định được dùng làm người gửi?
**Mức độ:** `Mid-level`

DEFAULT_FROM_EMAIL định nghĩa địa chỉ email được dùng mặc định khi from_email không được chỉ định trong send_mail hoặc EmailMessage. Điều này hữu ích để có một địa chỉ người gửi nhất quán trong toàn ứng dụng mà không cần lặp lại ở mọi nơi.

### #346. Làm thế nào để gửi nhiều email một cách hiệu quả bằng một kết nối SMTP duy nhất?
**Mức độ:** `Mid-level`

Hàm get_connection trả về một kết nối email có thể được tái sử dụng cho nhiều lần gửi. Bằng cách truyền kết nối này cho send_mail hoặc EmailMessage.send, ta tránh việc mở và đóng kết nối cho mỗi email, giúp cải thiện đáng kể hiệu suất khi gửi hàng loạt.

### #347. Hàm nào của Django cho phép gửi email tới nhiều người nhận mà mỗi người chỉ thấy địa chỉ của riêng mình?
**Mức độ:** `Mid-level`

Hàm send_mass_mail gửi một email riêng cho mỗi người nhận, không giống send_mail vốn đặt tất cả người nhận vào trường To. Điều này đảm bảo tính bảo mật của địa chỉ email và cho phép theo dõi tốt hơn. Nó nhận một danh sách các tuple (subject, message, from_email, recipient_list).

### #348. Dùng backend nào để lưu email vào tệp trong quá trình kiểm thử?
**Mức độ:** `Mid-level`

Backend django.core.mail.backends.filebased.EmailBackend lưu mỗi email vào một tệp riêng trong thư mục được chỉ định bởi EMAIL_FILE_PATH. Mỗi tệp chứa toàn bộ email ở định dạng văn bản. Điều này hữu ích cho kiểm thử tự động hoặc gỡ lỗi cục bộ.

### #349. Làm thế nào để thêm người nhận bản sao ẩn (BCC) vào một EmailMessage?
**Mức độ:** `Mid-level`

Tham số bcc của hàm khởi tạo EmailMessage chấp nhận một danh sách địa chỉ email sẽ nhận được email mà những người nhận khác không thể thấy địa chỉ của họ. Điều này hữu ích cho thông báo hoặc gửi hàng loạt nơi tính bảo mật là quan trọng.

### #350. Trong ngữ cảnh của send_mail, hàm trả về gì khi thành công?
**Mức độ:** `Mid-level`

Hàm send_mail trả về số email được gửi thành công, là 1 khi thành công hoặc 0 khi thất bại (trừ khi fail_silently=False, trong trường hợp đó một ngoại lệ được ném ra). Đối với việc gửi nhiều với send_mass_mail, nó trả về tổng số email đã gửi.

### #351. Cách tiếp cận tốt nhất để gửi email bất đồng bộ trong Django với Celery là gì?
**Mức độ:** `Mid-level`

Tạo một task Celery riêng để gửi email tránh chặn yêu cầu HTTP. Email được đưa vào hàng đợi và xử lý bởi một worker Celery ở chế độ nền. Điều này cải thiện thời gian phản hồi cho người dùng và cho phép xử lý việc thử lại khi thất bại.

### #352. Làm thế nào để dùng template Django để tạo nội dung HTML cho email?
**Mức độ:** `Mid-level`

Hàm render_to_string cho phép render một template Django với một context và lấy kết quả dưới dạng chuỗi. Chuỗi HTML này sau đó có thể được dùng với attach_alternative để tạo email HTML. Điều này cho phép tách nội dung khỏi cách trình bày.

### #353. Tham số nào của send_mail ngăn việc một ngoại lệ được ném ra khi gửi thất bại?
**Mức độ:** `Mid-level`

Tham số fail_silently, khi True, ngăn việc ném ngoại lệ khi gửi thất bại. Hàm chỉ đơn giản trả về 0 thay vì 1. Điều này hữu ích khi việc gửi email thất bại không nên chặn luồng chính, nhưng khi đó các lỗi phải được giám sát bằng cách khác.

### #354. Cần cấu hình những setting nào để gửi email qua máy chủ SMTP có xác thực?
**Mức độ:** `Mid-level`

Đối với cấu hình SMTP, bạn cần định nghĩa EMAIL_HOST (máy chủ), EMAIL_PORT (cổng, 587 cho TLS), EMAIL_HOST_USER (đăng nhập), EMAIL_HOST_PASSWORD (mật khẩu) và EMAIL_USE_TLS hoặc EMAIL_USE_SSL tùy theo giao thức. Những setting này cho phép Django kết nối với máy chủ SMTP.

### #355. Làm thế nào để truy cập các email đã gửi trong unit test của Django?
**Mức độ:** `Mid-level`

Django cung cấp django.core.mail.outbox là một danh sách chứa tất cả các đối tượng EmailMessage được gửi trong quá trình kiểm thử. Backend locmem.EmailBackend được dùng tự động khi kiểm thử. Mỗi phần tử trong outbox là một instance EmailMessage với tất cả thuộc tính có thể truy cập.

### #356. Làm thế nào để thêm một tệp đính kèm với nội dung được tạo trong bộ nhớ (không có tệp vật lý) vào EmailMessage?
**Mức độ:** `Mid-level`

Phương thức attach(filename, content, mimetype) cho phép thêm tệp đính kèm từ dữ liệu trong bộ nhớ. Nó nhận tên tệp như sẽ hiển thị, nội dung nhị phân hoặc văn bản, và loại MIME. Điều này hữu ích cho PDF được tạo, xuất CSV hoặc bất kỳ nội dung nào được tạo động.
