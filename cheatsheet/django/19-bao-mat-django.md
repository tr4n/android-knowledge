# 19. Bảo mật Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#379** (`Mid-level`) — Mục đích chính của token CSRF trong Django là gì?
- **#380** (`Mid-level`) — Làm thế nào để bao gồm token CSRF trong một biểu mẫu Django?
- **#381** (`Mid-level`) — Decorator nào cho phép miễn trừ một view khỏi việc kiểm tra CSRF?
- **#382** (`Mid-level`) — Django tự động bảo vệ chống lại các cuộc tấn công XSS trong template như thế nào?
- **#383** (`Mid-level`) — Bộ lọc template nào cho phép hiển thị nội dung HTML chưa được escape trong Django?
- **#384** (`Mid-level`) — Django ORM bảo vệ chống lại SQL injection như thế nào?
- **#385** (`Mid-level`) — Phương thức nào gây ra rủi ro SQL injection nếu sử dụng sai cách?
- **#386** (`Mid-level`) — Middleware Django nào bảo vệ chống lại clickjacking?
- **#387** (`Mid-level`) — Giá trị nào của setting X_FRAME_OPTIONS cho phép hiển thị trong iframe từ cùng một miền?
- **#388** (`Mid-level`) — Setting Django nào buộc sử dụng HTTPS cho cookie phiên?
- **#389** (`Mid-level`) — Thuộc tính cookie nào ngăn truy cập qua JavaScript?
- **#390** (`Mid-level`) — Setting nào bật chuyển hướng tự động từ HTTP sang HTTPS?
- **#391** (`Mid-level`) — Tiêu đề HTTP nào yêu cầu trình duyệt sử dụng HTTPS trong một khoảng thời gian xác định?
- **#392** (`Mid-level`) — Middleware Django nào xử lý các thiết lập bảo mật như HSTS và chuyển hướng SSL?
- **#393** (`Mid-level`) — Thiết lập nào ngăn trình duyệt đoán kiểu MIME của một phản hồi?
- **#394** (`Mid-level`) — Django băm (hash) mật khẩu theo mặc định như thế nào?
- **#395** (`Mid-level`) — Thuật toán băm nào được khuyến nghị làm giải pháp thay thế an toàn hơn cho PBKDF2?
- **#396** (`Mid-level`) — Thiết lập nào định nghĩa các trình xác thực mật khẩu trong Django?
- **#397** (`Mid-level`) — Làm thế nào để kiểm tra cài đặt bảo mật của một dự án Django trước khi triển khai?
- **#398** (`Mid-level`) — Tại sao việc giữ DEBUG = False trong môi trường production lại quan trọng?
- **#399** (`Mid-level`) — Cài đặt nào xác định các domain được phép lưu trữ ứng dụng Django?
- **#400** (`Mid-level`) — Làm thế nào để bảo vệ SECRET_KEY trong một dự án Django ở môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #379. Mục đích chính của token CSRF trong Django là gì?
**Mức độ:** `Mid-level`

Token CSRF bảo vệ chống lại các cuộc tấn công Cross-Site Request Forgery, trong đó một trang web độc hại gửi yêu cầu thay mặt cho người dùng đã xác thực. Django tạo một token duy nhất cho mỗi phiên và xác minh sự hiện diện của nó trong các biểu mẫu POST. Điều này ngăn kẻ tấn công giả mạo yêu cầu vì chúng không thể đoán được token ngẫu nhiên.

### #380. Làm thế nào để bao gồm token CSRF trong một biểu mẫu Django?
**Mức độ:** `Mid-level`

Thẻ template csrf_token tự động tạo một trường hidden chứa token CSRF. Nó phải được đặt bên trong thẻ form cho các yêu cầu POST. Django sau đó xác minh token này thông qua middleware CsrfViewMiddleware. Nếu không có thẻ này, biểu mẫu sẽ bị từ chối với lỗi 403 Forbidden.

### #381. Decorator nào cho phép miễn trừ một view khỏi việc kiểm tra CSRF?
**Mức độ:** `Mid-level`

Decorator csrf_exempt vô hiệu hóa bảo vệ CSRF cho một view cụ thể. Nó hữu ích cho các endpoint API bên ngoài không thể cung cấp token CSRF. Tuy nhiên, việc sử dụng nó nên được hạn chế vì nó khiến view bị phơi bày trước các cuộc tấn công CSRF. Đối với API, nên dùng xác thực dựa trên token.

### #382. Django tự động bảo vệ chống lại các cuộc tấn công XSS trong template như thế nào?
**Mức độ:** `Mid-level`

Django tự động escape tất cả các biến được hiển thị trong template, chuyển đổi các ký tự HTML đặc biệt (<, >, &, ', ") thành các thực thể HTML. Điều này ngăn việc chèn các script độc hại. Bộ lọc safe hoặc thẻ autoescape off vô hiệu hóa bảo vệ này khi cần thiết cho nội dung HTML đáng tin cậy.

### #383. Bộ lọc template nào cho phép hiển thị nội dung HTML chưa được escape trong Django?
**Mức độ:** `Mid-level`

Bộ lọc safe cho Django biết rằng nội dung an toàn và không nên được escape. Nó được dùng để hiển thị HTML được tạo ở phía máy chủ hoặc từ các nguồn đáng tin cậy. Cảnh báo: sử dụng safe trên nội dung người dùng chưa được làm sạch sẽ tạo ra lỗ hổng XSS. Luôn xác thực và làm sạch nội dung trước khi dùng safe.

### #384. Django ORM bảo vệ chống lại SQL injection như thế nào?
**Mức độ:** `Mid-level`

Django ORM sử dụng các truy vấn được tham số hóa (prepared statements) trong đó các giá trị của người dùng được truyền dưới dạng tham số tách biệt với truy vấn SQL. Điều này ngăn nội dung người dùng bị diễn giải thành mã SQL. Các phương thức QuerySet như filter() và exclude() là an toàn. Các truy vấn raw() và extra() đòi hỏi sự chú ý đặc biệt.

### #385. Phương thức nào gây ra rủi ro SQL injection nếu sử dụng sai cách?
**Mức độ:** `Mid-level`

Phương thức raw() cho phép thực thi các truy vấn SQL thô. Nếu dữ liệu người dùng được nối trực tiếp vào chuỗi SQL thay vì sử dụng tham số, điều này tạo ra lỗ hổng SQL injection. Luôn sử dụng placeholder %s và truyền giá trị làm đối số thứ hai: Model.objects.raw('SELECT * FROM app WHERE id = %s', [user_id]).

### #386. Middleware Django nào bảo vệ chống lại clickjacking?
**Mức độ:** `Mid-level`

XFrameOptionsMiddleware thêm tiêu đề HTTP X-Frame-Options vào các phản hồi. Theo mặc định, nó được đặt thành DENY, ngăn trang được hiển thị trong iframe. Điều này bảo vệ chống lại clickjacking, trong đó kẻ tấn công phủ một iframe vô hình lên để đánh lừa người dùng. Setting X_FRAME_OPTIONS cho phép thay đổi hành vi này.

### #387. Giá trị nào của setting X_FRAME_OPTIONS cho phép hiển thị trong iframe từ cùng một miền?
**Mức độ:** `Mid-level`

SAMEORIGIN chỉ cho phép hiển thị trang trong iframe nếu iframe đến từ cùng một miền. Điều này hữu ích khi ứng dụng sử dụng iframe nội bộ. DENY chặn tất cả iframe, ALLOW-FROM cho phép chỉ định một miền bên ngoài (đã lỗi thời trên các trình duyệt hiện đại, hãy dùng CSP frame-ancestors thay thế).

### #388. Setting Django nào buộc sử dụng HTTPS cho cookie phiên?
**Mức độ:** `Mid-level`

SESSION_COOKIE_SECURE = True yêu cầu trình duyệt chỉ gửi cookie phiên qua các kết nối HTTPS. Điều này ngăn chặn việc chặn bắt cookie trên các kết nối không được mã hóa. Trong môi trường phát triển cục bộ không có HTTPS, setting này phải là False. Trong môi trường sản xuất có HTTPS, nó phải luôn là True.

### #389. Thuộc tính cookie nào ngăn truy cập qua JavaScript?
**Mức độ:** `Mid-level`

Thuộc tính HttpOnly ngăn JavaScript truy cập cookie qua document.cookie. Điều này giảm nguy cơ đánh cắp phiên qua XSS. Django đặt thuộc tính này theo mặc định trên cookie phiên với SESSION_COOKIE_HTTPONLY = True. Cookie CSRF không phải là HttpOnly theo mặc định vì nó cần được truy cập cho các yêu cầu AJAX.

### #390. Setting nào bật chuyển hướng tự động từ HTTP sang HTTPS?
**Mức độ:** `Mid-level`

SECURE_SSL_REDIRECT = True tự động chuyển hướng tất cả các yêu cầu HTTP sang HTTPS thông qua SecurityMiddleware. Việc chuyển hướng này sử dụng mã trạng thái 301 (vĩnh viễn). Trong môi trường phát triển không có HTTPS, setting này phải là False. SECURE_REDIRECT_EXEMPT cho phép loại trừ một số URL khỏi việc chuyển hướng nếu cần.

### #391. Tiêu đề HTTP nào yêu cầu trình duyệt sử dụng HTTPS trong một khoảng thời gian xác định?
**Mức độ:** `Mid-level`

Tiêu đề Strict-Transport-Security (HSTS) yêu cầu trình duyệt chỉ sử dụng HTTPS trong một khoảng thời gian xác định (max-age tính bằng giây). Django bật nó bằng SECURE_HSTS_SECONDS. Sau khi nhận được, trình duyệt từ chối các kết nối HTTP ngay cả khi người dùng gõ http://. Việc thêm includeSubDomains cũng bảo vệ các tên miền phụ.

### #392. Middleware Django nào xử lý các thiết lập bảo mật như HSTS và chuyển hướng SSL?
**Mức độ:** `Mid-level`

SecurityMiddleware từ django.middleware.security xử lý một số tính năng bảo mật: chuyển hướng SSL (SECURE_SSL_REDIRECT), tiêu đề HSTS (SECURE_HSTS_SECONDS), X-Content-Type-Options (SECURE_CONTENT_TYPE_NOSNIFF) và chính sách referrer. Nó nên được đặt ở đầu danh sách MIDDLEWARE để xử lý các yêu cầu trước tiên.

### #393. Thiết lập nào ngăn trình duyệt đoán kiểu MIME của một phản hồi?
**Mức độ:** `Mid-level`

SECURE_CONTENT_TYPE_NOSNIFF = True thêm tiêu đề X-Content-Type-Options: nosniff. Điều này ngăn trình duyệt thực hiện MIME sniffing, nơi nó cố gắng đoán kiểu nội dung. Nếu không có tiêu đề này, một tệp văn bản chứa JavaScript có thể được thực thi nếu trình duyệt phát hiện nó là một script.

### #394. Django băm (hash) mật khẩu theo mặc định như thế nào?
**Mức độ:** `Mid-level`

Django sử dụng PBKDF2 (Password-Based Key Derivation Function 2) với SHA256 theo mặc định. Thuật toán bao gồm một salt ngẫu nhiên duy nhất cho mỗi mật khẩu và nhiều lần lặp (mặc định 600000 trong Django 5.x) để làm chậm các cuộc tấn công brute force. Thiết lập PASSWORD_HASHERS cho phép cấu hình các thuật toán khác như Argon2 hoặc bcrypt.

### #395. Thuật toán băm nào được khuyến nghị làm giải pháp thay thế an toàn hơn cho PBKDF2?
**Mức độ:** `Mid-level`

Argon2 là người chiến thắng của Password Hashing Competition (2015) và hiện được coi là thuật toán mạnh mẽ nhất. Nó chống lại các cuộc tấn công GPU tốt hơn nhờ mức tiêu thụ bộ nhớ có thể cấu hình. Django hỗ trợ nó thông qua django.contrib.auth.hashers.Argon2PasswordHasher. Cài đặt: pip install argon2-cffi.

### #396. Thiết lập nào định nghĩa các trình xác thực mật khẩu trong Django?
**Mức độ:** `Mid-level`

AUTH_PASSWORD_VALIDATORS là một danh sách các trình xác thực được áp dụng khi tạo hoặc thay đổi mật khẩu. Django bao gồm các trình xác thực cho: độ dài tối thiểu, sự tương đồng với thông tin người dùng, mật khẩu phổ biến và mật khẩu hoàn toàn là số. Có thể tạo các trình xác thực tùy chỉnh bằng cách triển khai các phương thức validate() và get_help_text().

### #397. Làm thế nào để kiểm tra cài đặt bảo mật của một dự án Django trước khi triển khai?
**Mức độ:** `Mid-level`

Lệnh manage.py check --deploy chạy các kiểm tra bảo mật dành riêng cho môi trường production. Nó xác minh DEBUG, SECRET_KEY, các cài đặt HTTPS, HSTS, cookie an toàn, ALLOWED_HOSTS và nhiều hơn nữa. Lệnh này nên được tích hợp vào pipeline CI/CD để đảm bảo các cài đặt production là chính xác.

### #398. Tại sao việc giữ DEBUG = False trong môi trường production lại quan trọng?
**Mức độ:** `Mid-level`

Với DEBUG = True, Django hiển thị các trang lỗi chi tiết bao gồm traceback đầy đủ, biến cục bộ, các cài đặt và mã nguồn. Thông tin này giúp kẻ tấn công xác định các lỗ hổng. Ngoài ra, Django giữ tất cả các truy vấn SQL đã thực thi trong bộ nhớ, gây rò rỉ bộ nhớ trong môi trường production.

### #399. Cài đặt nào xác định các domain được phép lưu trữ ứng dụng Django?
**Mức độ:** `Mid-level`

ALLOWED_HOSTS là danh sách các domain/IP được phép phục vụ ứng dụng. Django xác minh Host header của mỗi yêu cầu so với danh sách này. Nếu không có kiểm tra này, kẻ tấn công có thể khai thác các cuộc tấn công HTTP Host header injection. Trong môi trường production, hãy xác định các domain chính xác. Trong môi trường phát triển, ['localhost', '127.0.0.1'] là đủ.

### #400. Làm thế nào để bảo vệ SECRET_KEY trong một dự án Django ở môi trường production?
**Mức độ:** `Mid-level`

SECRET_KEY nên được lưu trong một biến môi trường hoặc trình quản lý secrets, không bao giờ lưu trong mã nguồn hay repository Git. Django sử dụng khóa này cho các chữ ký mật mã (sessions, token CSRF, password reset). Một khóa bị lộ cho phép giả mạo sessions và token. Hãy sử dụng các công cụ như python-decouple hoặc django-environ.
