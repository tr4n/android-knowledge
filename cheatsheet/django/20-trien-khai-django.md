# 20. Triển khai Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#401** (`Mid-level`) — Trong bối cảnh triển khai Python, từ viết tắt WSGI có nghĩa là gì?
- **#402** (`Mid-level`) — Lệnh Django nào thu thập tất cả các tệp tĩnh vào một thư mục duy nhất cho môi trường production?
- **#403** (`Mid-level`) — Cài đặt DEBUG nên có giá trị nào trong môi trường production của Django?
- **#404** (`Mid-level`) — Vai trò chính của Gunicorn trong một stack triển khai Django là gì?
- **#405** (`Mid-level`) — Cài đặt ALLOWED_HOSTS trong Django có mục đích gì?
- **#406** (`Mid-level`) — Sự khác biệt chính giữa WSGI và ASGI là gì?
- **#407** (`Mid-level`) — Vai trò của nginx trong một kiến trúc triển khai Django điển hình là gì?
- **#408** (`Mid-level`) — Làm thế nào để cấu hình số lượng worker Gunicorn cho một máy chủ có 4 CPU?
- **#409** (`Mid-level`) — Phương pháp được khuyến nghị để quản lý các biến môi trường nhạy cảm (SECRET_KEY, thông tin xác thực) trong production là gì?
- **#410** (`Mid-level`) — Cài đặt Django nào định nghĩa thư mục mà collectstatic sao chép các tệp tĩnh vào?
- **#411** (`Mid-level`) — Gói Python nào cho phép phục vụ các tệp tĩnh trực tiếp từ Django trong production mà không cần nginx?
- **#412** (`Mid-level`) — Sự khác biệt giữa Gunicorn và uWSGI là gì?
- **#413** (`Mid-level`) — Lệnh Gunicorn nào khởi động một ứng dụng Django trong production?
- **#414** (`Mid-level`) — Cài đặt Django nào buộc sử dụng HTTPS cho cookie phiên trong production?
- **#415** (`Mid-level`) — Làm thế nào để tổ chức các tệp settings nhằm tách biệt phát triển và production?
- **#416** (`Mid-level`) — Công cụ nào quản lý Gunicorn như một dịch vụ hệ thống trên Linux?
- **#417** (`Mid-level`) — Cài đặt Django nào tự động chuyển hướng tất cả lưu lượng HTTP sang HTTPS?
- **#418** (`Mid-level`) — Làm thế nào để cấu hình Django chấp nhận các yêu cầu HTTPS phía sau một proxy nginx?
- **#419** (`Mid-level`) — Máy chủ ASGI nào được khuyến nghị để triển khai Django với hỗ trợ WebSocket?
- **#420** (`Mid-level`) — Lệnh Django nào kiểm tra các vấn đề cấu hình trước khi triển khai?
- **#421** (`Mid-level`) — Cài đặt Django nào cấu hình header HTTP Strict Transport Security (HSTS)?
- **#422** (`Mid-level`) — Làm thế nào để cấu hình cơ sở dữ liệu PostgreSQL trong production với các kết nối liên tục?
- **#423** (`Mid-level`) — Cấu hình nginx được khuyến nghị để tối ưu hóa reverse proxy đến Gunicorn là gì?
- **#424** (`Mid-level`) — Nên áp dụng chiến lược nào cho việc migration cơ sở dữ liệu trong quá trình triển khai zero-downtime?

---

## Câu hỏi & Câu trả lời nhanh

### #401. Trong bối cảnh triển khai Python, từ viết tắt WSGI có nghĩa là gì?
**Mức độ:** `Mid-level`

WSGI là viết tắt của Web Server Gateway Interface. Đây là một đặc tả chuẩn hóa (PEP 3333) định nghĩa cách một máy chủ web giao tiếp với một ứng dụng Python. Giao diện này cung cấp một lớp trừu tượng giữa máy chủ web và ứng dụng, giúp các ứng dụng Python có thể di chuyển giữa các máy chủ tương thích WSGI khác nhau như Gunicorn, uWSGI hoặc mod_wsgi.

### #402. Lệnh Django nào thu thập tất cả các tệp tĩnh vào một thư mục duy nhất cho môi trường production?
**Mức độ:** `Mid-level`

Lệnh collectstatic thu thập tất cả các tệp tĩnh từ mỗi ứng dụng Django và các thư mục được định nghĩa trong STATICFILES_DIRS vào thư mục được chỉ định bởi STATIC_ROOT. Bước này rất cần thiết trong môi trường production vì máy chủ web (ví dụ nginx) phục vụ các tệp này trực tiếp mà không cần thông qua Django, cải thiện hiệu suất đáng kể.

### #403. Cài đặt DEBUG nên có giá trị nào trong môi trường production của Django?
**Mức độ:** `Mid-level`

DEBUG phải được đặt thành False trong production. Khi DEBUG là True, Django hiển thị các trang lỗi chi tiết chứa thông tin nhạy cảm (biến môi trường, cấu hình, stack trace) có thể bị kẻ tấn công khai thác. Ngoài ra, Django giữ tất cả các truy vấn SQL đã thực thi trong bộ nhớ khi DEBUG là True, gây rò rỉ bộ nhớ trên trang web production.

### #404. Vai trò chính của Gunicorn trong một stack triển khai Django là gì?
**Mức độ:** `Mid-level`

Gunicorn (Green Unicorn) là một máy chủ HTTP WSGI cho Python. Nó nằm giữa reverse proxy (nginx) và ứng dụng Django, quản lý các worker thực thi mã Python. Gunicorn dịch các yêu cầu HTTP thành các lệnh gọi WSGI mà Django có thể hiểu và xử lý. Nó cũng quản lý pool worker, cho phép phục vụ nhiều yêu cầu đồng thời.

### #405. Cài đặt ALLOWED_HOSTS trong Django có mục đích gì?
**Mức độ:** `Mid-level`

ALLOWED_HOSTS là danh sách các tên miền/host được phép phục vụ ứng dụng Django. Đây là một biện pháp bảo mật chống lại các cuộc tấn công HTTP Host header. Khi DEBUG là False, Django từ chối mọi yêu cầu có header Host không khớp với một phần tử trong danh sách này. Trong môi trường production, cần đưa vào tên miền của trang web và có thể cả địa chỉ IP của máy chủ.

### #406. Sự khác biệt chính giữa WSGI và ASGI là gì?
**Mức độ:** `Mid-level`

WSGI là đồng bộ và xử lý một yêu cầu tại một thời điểm cho mỗi worker, trong khi ASGI (Asynchronous Server Gateway Interface) hỗ trợ các thao tác bất đồng bộ, cho phép xử lý nhiều yêu cầu đồng thời mà không bị chặn. ASGI cần thiết cho WebSockets, long-polling và server-sent events. Django hỗ trợ ASGI một cách native từ phiên bản 3.0 với tệp asgi.py.

### #407. Vai trò của nginx trong một kiến trúc triển khai Django điển hình là gì?
**Mức độ:** `Mid-level`

nginx hoạt động như một reverse proxy đứng trước Gunicorn/uWSGI. Nó nhận tất cả các yêu cầu HTTP/HTTPS, phục vụ trực tiếp các tệp tĩnh và media (hiệu quả hơn Python), xử lý việc kết thúc SSL/TLS, cân bằng tải giữa nhiều worker, nén gzip, và chuyển tiếp các yêu cầu động đến máy chủ WSGI. Sự phân tách này tối ưu hóa hiệu suất và bảo mật.

### #408. Làm thế nào để cấu hình số lượng worker Gunicorn cho một máy chủ có 4 CPU?
**Mức độ:** `Mid-level`

Quy tắc được Gunicorn khuyến nghị là (2 × số_CPU) + 1 worker. Với 4 CPU, điều này cho ra 9 worker. Công thức này tối ưu hóa việc sử dụng tài nguyên: trong khi một worker chờ phản hồi I/O (cơ sở dữ liệu, API bên ngoài), các worker khác có thể xử lý các yêu cầu. Quá nhiều worker sẽ gây ra context switching quá mức, quá ít sẽ không tận dụng hết máy chủ.

### #409. Phương pháp được khuyến nghị để quản lý các biến môi trường nhạy cảm (SECRET_KEY, thông tin xác thực) trong production là gì?
**Mức độ:** `Mid-level`

Bí mật không bao giờ được nằm trong mã hoặc các tệp được quản lý phiên bản. Phương pháp được khuyến nghị là sử dụng các biến môi trường được đọc qua os.environ hoặc một gói như python-decouple/django-environ. Bí mật có thể được lưu trong tệp .env (không quản lý phiên bản), biến hệ thống, hoặc trình quản lý bí mật (AWS Secrets Manager, HashiCorp Vault). Django đọc SECRET_KEY và thông tin xác thực từ các biến này.

### #410. Cài đặt Django nào định nghĩa thư mục mà collectstatic sao chép các tệp tĩnh vào?
**Mức độ:** `Mid-level`

STATIC_ROOT định nghĩa đường dẫn tuyệt đối đến thư mục mà collectstatic thu thập tất cả các tệp tĩnh. Thư mục này sau đó được nginx phục vụ trong production. STATIC_URL định nghĩa tiền tố URL để truy cập các tệp này. STATICFILES_DIRS liệt kê các thư mục bổ sung nơi Django tìm các tệp tĩnh ngoài các thư mục static/ trong các ứng dụng.

### #411. Gói Python nào cho phép phục vụ các tệp tĩnh trực tiếp từ Django trong production mà không cần nginx?
**Mức độ:** `Mid-level`

WhiteNoise là một middleware cho phép Django phục vụ các tệp tĩnh của chính nó một cách hiệu quả trong production. Nó nén các tệp, đặt các header cache chính xác và có thể phục vụ các tệp từ bộ nhớ. Nó lý tưởng cho các triển khai đơn giản (Heroku, PaaS) nơi việc cấu hình nginx không thực tế. Chỉ cần thêm WhiteNoise vào middleware của Django.

### #412. Sự khác biệt giữa Gunicorn và uWSGI là gì?
**Mức độ:** `Mid-level`

Gunicorn là một máy chủ WSGI thuần Python, đơn giản để cấu hình và hiệu quả. uWSGI được viết bằng C, nhanh hơn trong một số benchmark, nhưng phức tạp hơn để cấu hình với nhiều tùy chọn. uWSGI hỗ trợ nhiều giao thức hơn (uwsgi, HTTP, FastCGI) và cung cấp các tính năng nâng cao (emperor mode, mules). Gunicorn thường được ưa chuộng vì sự đơn giản, uWSGI vì hiệu suất và các tính năng nâng cao.

### #413. Lệnh Gunicorn nào khởi động một ứng dụng Django trong production?
**Mức độ:** `Mid-level`

Lệnh gunicorn project_name.wsgi:application trỏ đến đối tượng WSGI application được định nghĩa trong tệp wsgi.py của dự án Django. Các tùy chọn phổ biến bao gồm --workers (số lượng worker), --bind (địa chỉ:cổng), --timeout (thời gian chờ yêu cầu). Tệp wsgi.py được tạo tự động bởi django-admin startproject và chứa ứng dụng WSGI đã được cấu hình.

### #414. Cài đặt Django nào buộc sử dụng HTTPS cho cookie phiên trong production?
**Mức độ:** `Mid-level`

SESSION_COOKIE_SECURE = True buộc trình duyệt chỉ gửi cookie phiên qua các kết nối HTTPS. Điều này rất cần thiết trong production để ngăn việc đánh chặn cookie qua HTTP. Tương tự, CSRF_COOKIE_SECURE bảo vệ cookie CSRF. Các cài đặt này nên là False trong phát triển cục bộ không có HTTPS, và True trong production.

### #415. Làm thế nào để tổ chức các tệp settings nhằm tách biệt phát triển và production?
**Mức độ:** `Mid-level`

Cấu trúc được khuyến nghị sử dụng một package settings/ với base.py (cài đặt chung), development.py và production.py import base và bổ sung các đặc thù riêng. DJANGO_SETTINGS_MODULE được dùng để chọn tệp (project.settings.production). Điều này tránh các điều kiện if DEBUG và giữ các cài đặt production riêng biệt, an toàn và dễ bảo trì hơn.

### #416. Công cụ nào quản lý Gunicorn như một dịch vụ hệ thống trên Linux?
**Mức độ:** `Mid-level`

systemd là hệ thống init chuẩn trên các bản phân phối Linux hiện đại. Một tệp unit systemd (.service) định nghĩa cách khởi động Gunicorn, khởi động lại khi gặp sự cố, các biến môi trường và các phụ thuộc của nó. Các lệnh systemctl start/stop/restart/status quản lý dịch vụ. Supervisor là một lựa chọn cũ hơn nhưng vẫn được dùng vì sự đơn giản của nó.

### #417. Cài đặt Django nào tự động chuyển hướng tất cả lưu lượng HTTP sang HTTPS?
**Mức độ:** `Mid-level`

SECURE_SSL_REDIRECT = True khiến Django chuyển hướng tất cả các yêu cầu HTTP sang phiên bản HTTPS tương ứng thông qua chuyển hướng 301. Việc chuyển hướng này được SecurityMiddleware xử lý. Trong production phía sau một reverse proxy xử lý SSL, cũng cần cấu hình SECURE_PROXY_SSL_HEADER để Django phát hiện chính xác các yêu cầu HTTPS gốc.

### #418. Làm thế nào để cấu hình Django chấp nhận các yêu cầu HTTPS phía sau một proxy nginx?
**Mức độ:** `Mid-level`

Khi nginx xử lý SSL (SSL termination), các yêu cầu đến Gunicorn dưới dạng HTTP. nginx thêm một header X-Forwarded-Proto để chỉ ra giao thức gốc. SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https') yêu cầu Django coi yêu cầu là HTTPS nếu header này có mặt. Nếu không có cấu hình này, Django có thể từ chối các yêu cầu hoặc tạo ra các URL HTTP.

### #419. Máy chủ ASGI nào được khuyến nghị để triển khai Django với hỗ trợ WebSocket?
**Mức độ:** `Mid-level`

Uvicorn là một máy chủ ASGI hiệu quả dựa trên uvloop (vòng lặp sự kiện nhanh). Nó được khuyến nghị cho Django Channels và các ứng dụng async. Daphne là máy chủ ASGI lịch sử của Django Channels, ổn định nhưng kém hiệu quả hơn. Hypercorn là một lựa chọn thay thế hỗ trợ HTTP/2. Đối với production, Uvicorn với Gunicorn làm trình quản lý worker (gunicorn -k uvicorn.workers.UvicornWorker) mang lại điều tốt nhất của cả hai.

### #420. Lệnh Django nào kiểm tra các vấn đề cấu hình trước khi triển khai?
**Mức độ:** `Mid-level`

Lệnh python manage.py check --deploy xác minh các cài đặt bảo mật quan trọng cho production: DEBUG, SECRET_KEY, ALLOWED_HOSTS, cài đặt HTTPS, header bảo mật. Nó báo cáo các vấn đề tiềm ẩn mà không triển khai. Đây là một bước được khuyến nghị trong các pipeline CI/CD trước mỗi lần triển khai. Tùy chọn --fail-level có thể làm build thất bại nếu phát hiện các vấn đề nghiêm trọng.

### #421. Cài đặt Django nào cấu hình header HTTP Strict Transport Security (HSTS)?
**Mức độ:** `Mid-level`

SECURE_HSTS_SECONDS định nghĩa khoảng thời gian (tính bằng giây) mà trình duyệt phải buộc dùng HTTPS. Một giá trị phổ biến là 31536000 (1 năm). SECURE_HSTS_INCLUDE_SUBDOMAINS mở rộng chính sách này cho các tên miền phụ. SECURE_HSTS_PRELOAD cho phép đưa vào danh sách preload của trình duyệt. HSTS ngăn các cuộc tấn công man-in-the-middle bằng cách buộc dùng HTTPS ngay cả khi người dùng gõ HTTP.

### #422. Làm thế nào để cấu hình cơ sở dữ liệu PostgreSQL trong production với các kết nối liên tục?
**Mức độ:** `Mid-level`

CONN_MAX_AGE trong cấu hình DATABASES định nghĩa thời gian sống của kết nối tính bằng giây. Giá trị 0 đóng kết nối sau mỗi yêu cầu, None giữ chúng vô thời hạn, và giá trị dương (ví dụ: 600) tái sử dụng chúng trong khoảng thời gian đó. Các kết nối liên tục tránh chi phí thiết lập kết nối cho mỗi yêu cầu. Trong production với Gunicorn, hãy dùng một giá trị hợp lý (300-600 giây) với một connection pool ở phía cơ sở dữ liệu.

### #423. Cấu hình nginx được khuyến nghị để tối ưu hóa reverse proxy đến Gunicorn là gì?
**Mức độ:** `Mid-level`

Cấu hình nginx tối ưu sử dụng proxy_pass đến socket Unix hoặc TCP của Gunicorn, chuyển tiếp các header quan trọng (Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto), cấu hình các timeout phù hợp và sử dụng upstream để cân bằng tải. Socket Unix có hiệu suất cao hơn socket TCP đối với giao tiếp cục bộ. Các buffer proxy nên được điều chỉnh dựa trên tải.

### #424. Nên áp dụng chiến lược nào cho việc migration cơ sở dữ liệu trong quá trình triển khai zero-downtime?
**Mức độ:** `Mid-level`

Đối với triển khai zero-downtime, các migration phải tương thích ngược. Chiến lược được khuyến nghị là chạy migration trước khi triển khai mã mới, không phải sau. Các migration phá hủy (xóa cột, đổi tên) phải được thực hiện qua nhiều bước: trước tiên làm cho cột thành nullable, triển khai mã không còn dùng cột đó, rồi xóa cột trong một migration sau. Điều này cho phép các phiên bản cũ và mới cùng tồn tại.
