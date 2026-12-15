# 32. Settings & Cấu hình Production

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#679** (`Senior`) — Cấu trúc được khuyến nghị để tổ chức các file settings của một dự án Django trong production là gì?
- **#680** (`Senior`) — Làm thế nào để chỉ định file settings nào sẽ dùng khi khởi động một dự án Django?
- **#681** (`Senior`) — Chức năng của setting ALLOWED_HOSTS trong Django là gì?
- **#682** (`Senior`) — Giá trị ALLOWED_HOSTS nào chấp nhận bất kỳ host nào, và tại sao điều đó nguy hiểm trong production?
- **#683** (`Senior`) — Setting CSRF_TRUSTED_ORIGINS được giới thiệu trong Django 4.0 dùng để làm gì?
- **#684** (`Senior`) — Setting nào của Django bắt buộc sử dụng kết nối HTTPS cho session cookie?
- **#685** (`Senior`) — Sự khác biệt giữa SECURE_SSL_REDIRECT và cấu hình SSL ở cấp độ web server là gì?
- **#686** (`Senior`) — Vai trò của setting SECURE_HSTS_SECONDS là gì và tại sao cần thận trọng với giá trị của nó?
- **#687** (`Senior`) — Phương pháp được khuyến nghị để quản lý secret (SECRET_KEY, mật khẩu DB) trong production là gì?
- **#688** (`Senior`) — Làm thế nào để dùng python-decouple để tải một biến môi trường với giá trị mặc định?
- **#689** (`Senior`) — Nguy hiểm của việc để DEBUG = True trong production là gì?
- **#690** (`Senior`) — Làm thế nào để cấu hình Django phục vụ các file tĩnh trong môi trường production?
- **#691** (`Senior`) — Sự khác biệt giữa STATIC_ROOT và STATICFILES_DIRS là gì?
- **#692** (`Senior`) — Làm thế nào để cấu hình lưu trữ file media tải lên một dịch vụ đám mây (S3)?
- **#693** (`Senior`) — Setting nào bật bảo vệ chống clickjacking và nó hoạt động như thế nào?
- **#694** (`Senior`) — Làm thế nào để cấu hình nhiều database trong Django và định tuyến các query?
- **#695** (`Senior`) — CONN_MAX_AGE có tác động gì đến các kết nối cơ sở dữ liệu?
- **#696** (`Senior`) — Làm thế nào để cấu hình logging của Django cho môi trường production?
- **#697** (`Senior`) — Vai trò của cài đặt SECURE_PROXY_SSL_HEADER là gì và khi nào nên dùng nó?
- **#698** (`Senior`) — Làm thế nào để bảo mật cookie CSRF trong môi trường production?
- **#699** (`Senior`) — Làm thế nào để sử dụng django-environ để tải cấu hình cơ sở dữ liệu từ một URL?
- **#700** (`Senior`) — Các cài đặt SECURE_* được khuyến nghị cho một ứng dụng Django trong môi trường production với HTTPS là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #679. Cấu trúc được khuyến nghị để tổ chức các file settings của một dự án Django trong production là gì?
**Mức độ:** `Senior`

Cấu trúc được khuyến nghị là tạo một package settings với file base.py chứa các cấu hình chung, sau đó các file riêng biệt dev.py, staging.py và prod.py import và mở rộng base.py. Cách tiếp cận này cho phép chia sẻ cấu hình chung đồng thời tùy chỉnh các môi trường cụ thể, giúp việc bảo trì dễ dàng hơn và giảm trùng lặp code.

### #680. Làm thế nào để chỉ định file settings nào sẽ dùng khi khởi động một dự án Django?
**Mức độ:** `Senior`

Biến môi trường DJANGO_SETTINGS_MODULE cho phép chỉ định đường dẫn Python tới module settings cần dùng. Ví dụ, DJANGO_SETTINGS_MODULE=myproject.settings.prod báo cho Django sử dụng file prod.py từ package settings. Biến này có thể được thiết lập trong shell, các file cấu hình server hoặc script deployment.

### #681. Chức năng của setting ALLOWED_HOSTS trong Django là gì?
**Mức độ:** `Senior`

ALLOWED_HOSTS là danh sách các domain/host được phép phục vụ ứng dụng Django. Cơ chế bảo mật này bảo vệ khỏi các cuộc tấn công HTTP Host header bằng cách xác thực header Host của mỗi request. Trong production với DEBUG=False, setting này là bắt buộc và phải chứa các domain hợp lệ của ứng dụng để tránh lỗi 400 Bad Request.

### #682. Giá trị ALLOWED_HOSTS nào chấp nhận bất kỳ host nào, và tại sao điều đó nguy hiểm trong production?
**Mức độ:** `Senior`

Giá trị ['*'] trong ALLOWED_HOSTS chấp nhận mọi request bất kể header Host. Điều này nguy hiểm trong production vì nó cho phép các cuộc tấn công Host header injection, trong đó kẻ tấn công có thể thao túng các liên kết được tạo ra (đặt lại mật khẩu, xác nhận) để chuyển hướng đến một domain độc hại. Luôn chỉ định rõ ràng các domain được phép trong production.

### #683. Setting CSRF_TRUSTED_ORIGINS được giới thiệu trong Django 4.0 dùng để làm gì?
**Mức độ:** `Senior`

CSRF_TRUSTED_ORIGINS liệt kê các origin (scheme + host) được phép cho các request CSRF. Từ Django 4.0, một kiểm tra nghiêm ngặt header Origin được thực hiện. Nếu một request POST đến từ một origin không nằm trong danh sách (kể cả khi có token CSRF hợp lệ), nó sẽ bị từ chối. Setting này phải bao gồm scheme đầy đủ như https://example.com.

### #684. Setting nào của Django bắt buộc sử dụng kết nối HTTPS cho session cookie?
**Mức độ:** `Senior`

SESSION_COOKIE_SECURE = True yêu cầu trình duyệt chỉ gửi session cookie qua các kết nối HTTPS. Điều này ngăn việc truyền cookie qua HTTP không mã hóa, bảo vệ khỏi các cuộc tấn công man-in-the-middle. Cài đặt này phải luôn là True trong môi trường production có HTTPS để đảm bảo an toàn cho session của người dùng.

### #685. Sự khác biệt giữa SECURE_SSL_REDIRECT và cấu hình SSL ở cấp độ web server là gì?
**Mức độ:** `Senior`

SECURE_SSL_REDIRECT = True khiến Django chuyển hướng các yêu cầu HTTP sang HTTPS ở cấp độ ứng dụng. Tuy nhiên, nên xử lý việc chuyển hướng này ở cấp độ web server (nginx, Apache) để ngăn các yêu cầu HTTP đến được Django. Chuyển hướng ở phía server hiệu quả và an toàn hơn vì nó diễn ra sớm hơn trong pipeline xử lý.

### #686. Vai trò của setting SECURE_HSTS_SECONDS là gì và tại sao cần thận trọng với giá trị của nó?
**Mức độ:** `Senior`

SECURE_HSTS_SECONDS xác định khoảng thời gian (tính bằng giây) mà trình duyệt phải bắt buộc kết nối HTTPS thông qua header Strict-Transport-Security. Sau khi được kích hoạt, trình duyệt sẽ từ chối HTTP trong khoảng thời gian này. Nên bắt đầu với giá trị thấp (ví dụ: 3600) và tăng dần, vì một lỗi cấu hình HTTPS với thời gian HSTS dài sẽ khiến trang web không thể truy cập được.

### #687. Phương pháp được khuyến nghị để quản lý secret (SECRET_KEY, mật khẩu DB) trong production là gì?
**Mức độ:** `Senior`

Các secret nên được lưu trong biến môi trường hoặc các dịch vụ quản lý secret (HashiCorp Vault, AWS Secrets Manager). Không bao giờ commit secret vào mã nguồn. Sử dụng python-decouple hoặc django-environ để tải biến môi trường với giá trị mặc định cho môi trường phát triển. Trong production, secret được tiêm vào bởi orchestrator hoặc CI/CD.

### #688. Làm thế nào để dùng python-decouple để tải một biến môi trường với giá trị mặc định?
**Mức độ:** `Senior`

python-decouple cung cấp hàm config() tìm kiếm trước trong biến môi trường, sau đó trong tệp .env, và dùng giá trị mặc định nếu không tìm thấy. Ví dụ: DEBUG = config('DEBUG', default=False, cast=bool) tải DEBUG từ môi trường, chuyển thành boolean, và dùng False làm mặc định. Tham số cast cho phép chuyển đổi chuỗi sang các kiểu thích hợp.

### #689. Nguy hiểm của việc để DEBUG = True trong production là gì?
**Mức độ:** `Senior`

DEBUG = True trong production làm lộ thông tin nhạy cảm: traceback đầy đủ kèm mã nguồn, biến cục bộ, settings của Django, truy vấn SQL và đường dẫn tệp. Những thông tin này cho phép kẻ tấn công xác định các lỗ hổng. Ngoài ra, DEBUG = True lưu tất cả truy vấn SQL trong bộ nhớ, gây rò rỉ bộ nhớ. Django từ chối khởi động với DEBUG = True nếu ALLOWED_HOSTS rỗng.

### #690. Làm thế nào để cấu hình Django phục vụ các file tĩnh trong môi trường production?
**Mức độ:** `Senior`

Trong môi trường production, Django không nên phục vụ trực tiếp các file tĩnh. Cần chạy collectstatic để gom tất cả file vào STATIC_ROOT, sau đó cấu hình nginx hoặc CDN để phục vụ chúng. WhiteNoise là một giải pháp thay thế cho phép Django phục vụ file tĩnh hiệu quả với nén và cache headers, hữu ích cho các triển khai PaaS như Heroku.

### #691. Sự khác biệt giữa STATIC_ROOT và STATICFILES_DIRS là gì?
**Mức độ:** `Senior`

STATICFILES_DIRS liệt kê các thư mục bổ sung chứa file tĩnh để đưa vào khi chạy collectstatic (ngoài các thư mục static/ của mỗi app). STATIC_ROOT là thư mục đích duy nhất nơi collectstatic sao chép tất cả file tĩnh để triển khai. STATIC_ROOT không bao giờ được nằm trong STATICFILES_DIRS để tránh vòng lặp vô hạn.

### #692. Làm thế nào để cấu hình lưu trữ file media tải lên một dịch vụ đám mây (S3)?
**Mức độ:** `Senior`

Để dùng S3, cài đặt django-storages và boto3, sau đó cấu hình DEFAULT_FILE_STORAGE (Django < 4.2) hoặc STORAGES['default'] (Django 4.2+) với storages.backends.s3boto3.S3Boto3Storage. Thiết lập AWS_STORAGE_BUCKET_NAME, AWS_S3_REGION_NAME và AWS credentials. Các file tải lên sẽ tự động được gửi đến S3 thay vì hệ thống file cục bộ.

### #693. Setting nào bật bảo vệ chống clickjacking và nó hoạt động như thế nào?
**Mức độ:** `Senior`

X_FRAME_OPTIONS điều khiển header HTTP X-Frame-Options ngăn việc nhúng trang web vào iframe. Giá trị 'DENY' cấm mọi việc nhúng iframe, 'SAMEORIGIN' chỉ cho phép iframe từ cùng một domain. Middleware XFrameOptionsMiddleware thêm header này vào tất cả các response. Decorator @xframe_options_exempt cho phép loại trừ một số view nếu cần.

### #694. Làm thế nào để cấu hình nhiều database trong Django và định tuyến các query?
**Mức độ:** `Senior`

Setting DATABASES chấp nhận nhiều cấu hình có tên ('default', 'replica', v.v.). Để định tuyến các query, hãy tạo một lớp Database Router với các phương thức db_for_read(), db_for_write(), allow_relation() và allow_migrate(). Đăng ký router trong DATABASE_ROUTERS. Router cho phép định hướng các thao tác đọc đến replica và ghi đến database chính.

### #695. CONN_MAX_AGE có tác động gì đến các kết nối cơ sở dữ liệu?
**Mức độ:** `Senior`

CONN_MAX_AGE xác định thời gian tồn tại (tính bằng giây) của một kết nối DB liên tục. Theo mặc định (0), mỗi yêu cầu sẽ mở và đóng một kết nối. Giá trị dương sẽ tái sử dụng kết nối, giảm chi phí. None duy trì kết nối vô thời hạn. Hãy lưu ý đến giới hạn kết nối của máy chủ DB và các kết nối zombie từ các worker bị kết thúc mà không đóng đúng cách.

### #696. Làm thế nào để cấu hình logging của Django cho môi trường production?
**Mức độ:** `Senior`

Cài đặt LOGGING sử dụng cấu hình dictConfig của Python. Trong môi trường production, hãy cấu hình các handler để ghi vào các tệp xoay vòng hoặc các dịch vụ bên ngoài (Sentry, CloudWatch). Đặt mức là INFO hoặc WARNING để giảm nhiễu. Bật handler 'mail_admins' để nhận lỗi 500 qua email. Sử dụng các formatter có cấu trúc (JSON) để dễ dàng tổng hợp log.

### #697. Vai trò của cài đặt SECURE_PROXY_SSL_HEADER là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

SECURE_PROXY_SSL_HEADER yêu cầu Django tin tưởng vào một header HTTP để xác định xem yêu cầu ban đầu có phải là HTTPS hay không. Cần thiết khi đứng sau một proxy/load balancer kết thúc SSL. Ví dụ: ('HTTP_X_FORWARDED_PROTO', 'https'). Cảnh báo: chỉ cấu hình nếu proxy đáng tin cậy và loại bỏ header này khỏi các yêu cầu bên ngoài để ngăn chặn giả mạo.

### #698. Làm thế nào để bảo mật cookie CSRF trong môi trường production?
**Mức độ:** `Senior`

Ba cài đặt giúp bảo mật cookie CSRF: CSRF_COOKIE_SECURE = True chỉ gửi cookie qua HTTPS. CSRF_COOKIE_HTTPONLY = True ngăn JavaScript truy cập cookie (tùy chọn vì token cũng nằm trong DOM). CSRF_COOKIE_SAMESITE = 'Strict' hoặc 'Lax' giới hạn việc gửi cookie cho các yêu cầu same-site, tăng cường bảo vệ chống lại các cuộc tấn công CSRF cross-site.

### #699. Làm thế nào để sử dụng django-environ để tải cấu hình cơ sở dữ liệu từ một URL?
**Mức độ:** `Senior`

django-environ cho phép phân tích một DATABASE_URL ở định dạng chuẩn (postgres://user:pass@host:port/dbname) bằng env.db(). Phương thức này tự động chuyển đổi URL thành một dictionary tương thích với DATABASES. Ví dụ: DATABASES = {'default': env.db('DATABASE_URL', default='sqlite:///db.sqlite3')}. Điều này đơn giản hóa việc cấu hình trong các môi trường cloud như Heroku vốn cung cấp DATABASE_URL.

### #700. Các cài đặt SECURE_* được khuyến nghị cho một ứng dụng Django trong môi trường production với HTTPS là gì?
**Mức độ:** `Senior`

Để có một môi trường production HTTPS hoàn chỉnh: SECURE_SSL_REDIRECT = True (chuyển hướng HTTP sang HTTPS), SECURE_HSTS_SECONDS với giá trị tăng dần, SECURE_HSTS_INCLUDE_SUBDOMAINS = True, SECURE_HSTS_PRELOAD = True (sau khi kiểm thử), SECURE_CONTENT_TYPE_NOSNIFF = True (ngăn MIME sniffing), SECURE_BROWSER_XSS_FILTER = True (đã bị deprecated nhưng hữu ích). Kết hợp với SESSION_COOKIE_SECURE và CSRF_COOKIE_SECURE cho cookie.
