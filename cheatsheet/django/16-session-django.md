# 16. Session Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#321** (`Mid-level`) — Vai trò chính của session framework của Django là gì?
- **#322** (`Mid-level`) — Middleware nào phải được bật để sử dụng session trong Django?
- **#323** (`Mid-level`) — Làm thế nào để truy cập dữ liệu session trong một view Django?
- **#324** (`Mid-level`) — Session backend mặc định trong Django là gì?
- **#325** (`Mid-level`) — Làm thế nào để cấu hình Django sử dụng session dựa trên cookie đã ký?
- **#326** (`Mid-level`) — Sự khác biệt chính giữa session backend cache và cached_db là gì?
- **#327** (`Mid-level`) — Làm thế nào để đặt thời gian tồn tại của session theo giây trong Django?
- **#328** (`Mid-level`) — Phương thức request.session.flush() làm gì?
- **#329** (`Mid-level`) — Mục đích của cài đặt SESSION_COOKIE_HTTPONLY là gì?
- **#330** (`Mid-level`) — Làm thế nào để buộc gửi session cookie chỉ qua HTTPS?
- **#331** (`Mid-level`) — Lệnh Django nào dọn dẹp các session đã hết hạn khỏi cơ sở dữ liệu?
- **#332** (`Mid-level`) — Làm thế nào để đặt thời gian hết hạn tùy chỉnh cho một session cụ thể?
- **#333** (`Mid-level`) — Rủi ro chính của session dựa trên cookie đã ký là gì?
- **#334** (`Mid-level`) — Làm thế nào để tái tạo session ID trong quá trình xác thực?
- **#335** (`Mid-level`) — Mục đích của cài đặt SESSION_COOKIE_SAMESITE là gì?
- **#336** (`Mid-level`) — Làm thế nào để cấu hình Django sử dụng session backend dựa trên tệp?
- **#337** (`Mid-level`) — Điều gì xảy ra nếu SESSION_SAVE_EVERY_REQUEST được đặt thành True?
- **#338** (`Mid-level`) — Làm thế nào để buộc lưu một session ngay cả khi nó dường như không thay đổi?

---

## Câu hỏi & Câu trả lời nhanh

### #321. Vai trò chính của session framework của Django là gì?
**Mức độ:** `Mid-level`

Session framework của Django cho phép lưu trữ và truy xuất dữ liệu tùy ý theo từng người truy cập trên máy chủ. Nó trừu tượng hóa quá trình gửi và nhận session cookie, lưu trữ dữ liệu phía máy chủ trong khi chỉ gửi session ID cho client qua cookie.

### #322. Middleware nào phải được bật để sử dụng session trong Django?
**Mức độ:** `Mid-level`

SessionMiddleware là middleware chịu trách nhiệm quản lý session trong Django. Nó phải có trong MIDDLEWARE để request.session khả dụng. Middleware này đọc và ghi dữ liệu session, quản lý toàn bộ vòng đời của session.

### #323. Làm thế nào để truy cập dữ liệu session trong một view Django?
**Mức độ:** `Mid-level`

Dữ liệu session được truy cập qua request.session, hoạt động giống như một dictionary Python. Việc đọc, ghi và xóa giá trị hoạt động với cú pháp dictionary tiêu chuẩn. Django tự động xử lý việc tuần tự hóa và lưu trữ dữ liệu.

### #324. Session backend mặc định trong Django là gì?
**Mức độ:** `Mid-level`

Theo mặc định, Django sử dụng django.contrib.sessions.backends.db lưu trữ session trong cơ sở dữ liệu thông qua model django_session. Backend này yêu cầu django.contrib.sessions có trong INSTALLED_APPS và các migration được áp dụng.

### #325. Làm thế nào để cấu hình Django sử dụng session dựa trên cookie đã ký?
**Mức độ:** `Mid-level`

Backend signed_cookies lưu trữ tất cả dữ liệu session trực tiếp trong cookie, được ký bằng mật mã với SECRET_KEY. Điều này tránh các yêu cầu máy chủ để đọc session nhưng giới hạn kích thước dữ liệu khoảng 4KB và để lộ dữ liệu dạng văn bản thuần cho client.

### #326. Sự khác biệt chính giữa session backend cache và cached_db là gì?
**Mức độ:** `Mid-level`

Backend cache chỉ lưu trữ trong cache bộ nhớ và session bị mất nếu cache được xóa. Backend cached_db ghi vào CẢ cache VÀ cơ sở dữ liệu: đọc từ cache trước để tăng hiệu suất, sau đó từ DB làm dự phòng, cung cấp cả tính bền vững và tốc độ.

### #327. Làm thế nào để đặt thời gian tồn tại của session theo giây trong Django?
**Mức độ:** `Mid-level`

SESSION_COOKIE_AGE xác định thời gian tồn tại của session cookie theo giây. Giá trị mặc định là 1209600 (2 tuần). Giá trị này xác định khi nào cookie hết hạn ở phía trình duyệt. Đối với session cơ sở dữ liệu, tác vụ dọn dẹp clearsessions nên được chạy định kỳ.

### #328. Phương thức request.session.flush() làm gì?
**Mức độ:** `Mid-level`

flush() xóa hoàn toàn session hiện tại: tất cả dữ liệu bị xóa ở phía máy chủ và một session cookie mới được tạo. Phương thức này được khuyến nghị khi đăng xuất để ngăn việc tái sử dụng session ID cũ (bảo vệ chống session fixation).

### #329. Mục đích của cài đặt SESSION_COOKIE_HTTPONLY là gì?
**Mức độ:** `Mid-level`

SESSION_COOKIE_HTTPONLY (mặc định True) thêm cờ HttpOnly vào session cookie, ngăn JavaScript truy cập cookie này qua document.cookie. Đây là biện pháp bảo vệ thiết yếu chống lại các cuộc tấn công XSS cố gắng đánh cắp định danh session.

### #330. Làm thế nào để buộc gửi session cookie chỉ qua HTTPS?
**Mức độ:** `Mid-level`

SESSION_COOKIE_SECURE = True thêm cờ Secure vào session cookie, đảm bảo nó chỉ được truyền qua các kết nối HTTPS được mã hóa. Trong môi trường production, tùy chọn này luôn nên được bật để ngăn việc chặn cookie trên các kết nối không an toàn.

### #331. Lệnh Django nào dọn dẹp các session đã hết hạn khỏi cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Lệnh clearsessions xóa tất cả các session đã hết hạn khỏi cơ sở dữ liệu. Nó phải được chạy định kỳ (qua cron hoặc Celery beat) vì Django không tự động dọn dẹp các session cũ. Không có việc dọn dẹp này, bảng django_session có thể phát triển vô hạn.

### #332. Làm thế nào để đặt thời gian hết hạn tùy chỉnh cho một session cụ thể?
**Mức độ:** `Mid-level`

request.session.set_expiry(value) cho phép đặt thời gian hết hạn tùy chỉnh cho session hiện tại. Giá trị có thể là số giây, đối tượng datetime, timedelta, hoặc 0 cho session hết hạn khi đóng trình duyệt. None đặt lại về giá trị toàn cục SESSION_COOKIE_AGE.

### #333. Rủi ro chính của session dựa trên cookie đã ký là gì?
**Mức độ:** `Mid-level`

Với backend signed_cookies, dữ liệu session hiển thị dạng văn bản thuần đối với người dùng (chỉ có chữ ký ngăn việc sửa đổi). Do đó không bao giờ nên lưu trữ thông tin nhạy cảm. Ngoài ra, kích thước bị giới hạn khoảng 4KB theo đặc tả cookie.

### #334. Làm thế nào để tái tạo session ID trong quá trình xác thực?
**Mức độ:** `Mid-level`

cycle_key() thay đổi session ID trong khi vẫn giữ dữ liệu. Điều này bảo vệ chống lại các cuộc tấn công cố định session: sau khi xác thực, ID cũ có thể đã được kẻ tấn công biết trở nên không hợp lệ. Hệ thống xác thực của Django tự động sử dụng phương thức này khi đăng nhập.

### #335. Mục đích của cài đặt SESSION_COOKIE_SAMESITE là gì?
**Mức độ:** `Mid-level`

SESSION_COOKIE_SAMESITE kiểm soát thuộc tính SameSite của cookie, bảo vệ chống lại các cuộc tấn công CSRF bằng cách giới hạn việc gửi cookie trong các yêu cầu cross-site. Các giá trị có thể là 'Strict', 'Lax' (mặc định trong Django 2.1+), 'None', hoặc False để vô hiệu hóa thuộc tính.

### #336. Làm thế nào để cấu hình Django sử dụng session backend dựa trên tệp?
**Mức độ:** `Mid-level`

Backend file lưu trữ mỗi session trong một tệp riêng biệt. SESSION_FILE_PATH xác định thư mục lưu trữ (mặc định là tempfile.gettempdir()). Backend này hữu ích khi cơ sở dữ liệu không khả dụng nhưng có vấn đề về hiệu suất với nhiều session.

### #337. Điều gì xảy ra nếu SESSION_SAVE_EVERY_REQUEST được đặt thành True?
**Mức độ:** `Mid-level`

Theo mặc định (False), Django chỉ lưu session nếu nó đã được sửa đổi. Với True, session được lưu trên mỗi yêu cầu, điều này cũng cập nhật ngày hết hạn. Điều này hữu ích cho các session hết hạn sau thời gian không hoạt động nhưng làm tăng tải máy chủ.

### #338. Làm thế nào để buộc lưu một session ngay cả khi nó dường như không thay đổi?
**Mức độ:** `Mid-level`

request.session.modified = True báo cho Django biết session phải được lưu, ngay cả khi không có khóa nào được sửa đổi trực tiếp. Điều này cần thiết khi sửa đổi các đối tượng có thể thay đổi được lưu trong session (như list hoặc dictionary) vì Django không phát hiện các sửa đổi nội bộ này.
