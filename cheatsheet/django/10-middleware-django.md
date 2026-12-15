# 10. Middleware Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#195** (`Mid-level`) — Middleware trong Django là gì?
- **#196** (`Mid-level`) — Danh sách các middleware đang hoạt động nên được định nghĩa trong tệp cấu hình Django nào?
- **#197** (`Mid-level`) — Vai trò của SecurityMiddleware trong Django là gì?
- **#198** (`Mid-level`) — Các middleware được thực thi theo thứ tự nào khi xử lý một request đến?
- **#199** (`Mid-level`) — Phương thức middleware nào được gọi trước khi view xử lý request?
- **#200** (`Mid-level`) — Làm thế nào để tạo một middleware tùy chỉnh bằng kiểu mới của Django (từ 1.10)?
- **#201** (`Mid-level`) — Middleware Django nào tự động quản lý session người dùng?
- **#202** (`Mid-level`) — Điều gì xảy ra nếu một middleware trả về một HttpResponse trước khi gọi get_response?
- **#203** (`Mid-level`) — Vai trò của phương thức process_exception trong một middleware là gì?
- **#204** (`Mid-level`) — Middleware nào phải được đặt trước AuthenticationMiddleware và tại sao?
- **#205** (`Mid-level`) — Làm thế nào để vô hiệu hóa một middleware cho một view cụ thể trong Django?
- **#206** (`Mid-level`) — Middleware Django nào tự động thêm thuộc tính user vào đối tượng request?
- **#207** (`Mid-level`) — Sự khác biệt giữa process_view và process_template_response trong một middleware là gì?
- **#208** (`Mid-level`) — Làm thế nào để tạo một middleware bất đồng bộ tương thích với Django 4.1+ và ASGI?
- **#209** (`Mid-level`) — Vai trò của CommonMiddleware trong Django là gì?
- **#210** (`Mid-level`) — Làm thế nào một middleware có thể thêm dữ liệu vào context của tất cả các template?
- **#211** (`Mid-level`) — Làm thế nào để triển khai một middleware rate limiting cơ bản trong Django?
- **#212** (`Mid-level`) — Thực hành tốt nhất để quản lý thứ tự middleware trong một ứng dụng Django production là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #195. Middleware trong Django là gì?
**Mức độ:** `Mid-level`

Middleware là một lớp xử lý nằm giữa request HTTP đến và view Django, sau đó nằm giữa response của view và response HTTP đi ra. Middleware cho phép sửa đổi request và response một cách toàn cục, bổ sung các tính năng xuyên suốt như xác thực, quản lý session hoặc bảo vệ CSRF.

### #196. Danh sách các middleware đang hoạt động nên được định nghĩa trong tệp cấu hình Django nào?
**Mức độ:** `Mid-level`

Danh sách các middleware đang hoạt động được định nghĩa trong tệp settings.py thông qua biến MIDDLEWARE, là một danh sách các chuỗi biểu thị đường dẫn import của các lớp middleware. Thứ tự các middleware trong danh sách này rất quan trọng vì nó quyết định thứ tự thực thi khi xử lý request và response.

### #197. Vai trò của SecurityMiddleware trong Django là gì?
**Mức độ:** `Mid-level`

SecurityMiddleware cung cấp một số cải tiến bảo mật cho request và response HTTP. Nó xử lý chuyển hướng HTTPS, thêm header Strict-Transport-Security (HSTS), bảo vệ khỏi content sniffing thông qua X-Content-Type-Options và quản lý referrer policy. Middleware này nên được đặt ở đầu danh sách MIDDLEWARE.

### #198. Các middleware được thực thi theo thứ tự nào khi xử lý một request đến?
**Mức độ:** `Mid-level`

Khi xử lý một request đến, các middleware được thực thi từ trên xuống dưới theo thứ tự của chúng trong danh sách MIDDLEWARE. Đối với response, thứ tự bị đảo ngược: các middleware được thực thi từ dưới lên trên. Kiến trúc lớp vỏ hành này cho phép mỗi middleware bao bọc lớp xử lý tiếp theo.

### #199. Phương thức middleware nào được gọi trước khi view xử lý request?
**Mức độ:** `Mid-level`

Trong middleware kiểu mới của Django (từ 1.10), logic tiền xử lý request được đặt trước lệnh gọi get_response(request) trong phương thức __call__. Đối với các hook cụ thể, process_view được gọi ngay trước view, sau khi phân giải URL. Phương thức cũ process_request đã bị deprecated để nhường chỗ cho mẫu mới này.

### #200. Làm thế nào để tạo một middleware tùy chỉnh bằng kiểu mới của Django (từ 1.10)?
**Mức độ:** `Mid-level`

Middleware kiểu mới sử dụng một lớp với __init__(self, get_response) và __call__(self, request). Hàm khởi tạo nhận hàm get_response đại diện cho middleware hoặc view tiếp theo. Phương thức __call__ xử lý request, gọi get_response để lấy response, sau đó có thể sửa đổi response này trước khi trả về.

### #201. Middleware Django nào tự động quản lý session người dùng?
**Mức độ:** `Mid-level`

SessionMiddleware quản lý session người dùng trong Django. Nó thêm thuộc tính session vào mỗi đối tượng request, cho phép lưu trữ và truy xuất dữ liệu giữa các request. Middleware này phải được đặt trước AuthenticationMiddleware vì middleware sau phụ thuộc vào session để nhận diện người dùng đã đăng nhập.

### #202. Điều gì xảy ra nếu một middleware trả về một HttpResponse trước khi gọi get_response?
**Mức độ:** `Mid-level`

Nếu một middleware trả về một HttpResponse mà không gọi get_response, chuỗi xử lý sẽ bị ngắt (short-circuit). View và các middleware tiếp theo sẽ không được thực thi. Response trả về sẽ đi trực tiếp qua các middleware trước đó theo thứ tự ngược lại cho giai đoạn hậu xử lý của chúng.

### #203. Vai trò của phương thức process_exception trong một middleware là gì?
**Mức độ:** `Mid-level`

Phương thức process_exception(self, request, exception) được gọi khi một view ném ra một ngoại lệ chưa được xử lý. Nó cho phép xử lý lỗi tập trung, chẳng hạn như ghi log lỗi, gửi thông báo hoặc trả về trang lỗi tùy chỉnh. Nếu nó trả về None, ngoại lệ tiếp tục lan truyền lên chuỗi.

### #204. Middleware nào phải được đặt trước AuthenticationMiddleware và tại sao?
**Mức độ:** `Mid-level`

SessionMiddleware phải được đặt trước AuthenticationMiddleware vì middleware sau sử dụng session để lưu trữ và truy xuất thông tin của người dùng đã đăng nhập. Nếu không có session đang hoạt động, AuthenticationMiddleware sẽ không thể liên kết request.user với người dùng đã được xác thực giữa các request.

### #205. Làm thế nào để vô hiệu hóa một middleware cho một view cụ thể trong Django?
**Mức độ:** `Mid-level`

Django cung cấp các decorator như csrf_exempt để vô hiệu hóa một số middleware trên các view cụ thể. Đối với class-based view, sử dụng method_decorator. Cũng có thể tạo một middleware có điều kiện kiểm tra URL hoặc một thuộc tính của view để quyết định có áp dụng hay không.

### #206. Middleware Django nào tự động thêm thuộc tính user vào đối tượng request?
**Mức độ:** `Mid-level`

AuthenticationMiddleware thêm thuộc tính user vào mỗi đối tượng request. Thuộc tính này chứa instance của người dùng đã đăng nhập hoặc một instance AnonymousUser nếu không có ai đăng nhập. Middleware này sử dụng dữ liệu session để truy xuất người dùng thông qua backend xác thực được cấu hình.

### #207. Sự khác biệt giữa process_view và process_template_response trong một middleware là gì?
**Mức độ:** `Mid-level`

process_view(request, view_func, view_args, view_kwargs) được gọi ngay trước khi thực thi view, sau khi phân giải URL. process_template_response(request, response) được gọi sau view nếu response có thuộc tính render, cho phép sửa đổi template hoặc context trước khi render cuối cùng.

### #208. Làm thế nào để tạo một middleware bất đồng bộ tương thích với Django 4.1+ và ASGI?
**Mức độ:** `Mid-level`

Đối với middleware async Django 4.1+, định nghĩa phương thức __call__ là async def và sử dụng await cho get_response. Middleware có thể chỉ ra bản chất của nó bằng sync_capable = False và async_capable = True. Django tự động điều chỉnh middleware sync/async dựa trên server đang được sử dụng.

### #209. Vai trò của CommonMiddleware trong Django là gì?
**Mức độ:** `Mid-level`

CommonMiddleware cung cấp một số tính năng phổ biến: chuyển hướng các URL không có dấu gạch chéo cuối sang URL có dấu gạch chéo (APPEND_SLASH), thiết lập header Content-Length và xử lý các request có điều kiện thông qua header ETag. Nó cũng thực hiện kiểm tra các User-Agent bị cấm được định nghĩa trong DISALLOWED_USER_AGENTS.

### #210. Làm thế nào một middleware có thể thêm dữ liệu vào context của tất cả các template?
**Mức độ:** `Mid-level`

Một middleware không thể trực tiếp sửa đổi context của template. Để làm điều đó, hãy sử dụng một context processor được định nghĩa trong TEMPLATES['OPTIONS']['context_processors']. Tuy nhiên, một middleware có thể gắn dữ liệu vào request (ví dụ: request.custom_data) và dữ liệu này sẽ truy cập được trong template thông qua biến request.

### #211. Làm thế nào để triển khai một middleware rate limiting cơ bản trong Django?
**Mức độ:** `Mid-level`

Một middleware rate limiting có thể sử dụng cache của Django để lưu trữ số lượng request theo từng IP trong một khoảng thời gian. Trong __call__, kiểm tra bộ đếm trước get_response, tăng nếu dưới giới hạn, hoặc trả về HttpResponse 429 nếu đạt giới hạn. Sử dụng cache.get và cache.set với khóa dựa trên IP.

### #212. Thực hành tốt nhất để quản lý thứ tự middleware trong một ứng dụng Django production là gì?
**Mức độ:** `Mid-level`

Thứ tự được khuyến nghị đặt SecurityMiddleware trước tiên cho các biện pháp bảo vệ an ninh, tiếp theo là SessionMiddleware, rồi CommonMiddleware. AuthenticationMiddleware đến sau SessionMiddleware vì nó phụ thuộc vào đó. CsrfViewMiddleware nên đứng trước các middleware truy cập request.user. Các middleware tùy chỉnh thường được đặt sau các middleware của Django.
