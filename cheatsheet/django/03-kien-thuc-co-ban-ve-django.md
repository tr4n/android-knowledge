# 03. Kiến thức cơ bản về Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Trong kiến trúc Django, từ viết tắt MVT có nghĩa là gì?
- **#47** (`Junior`) — Lệnh nào được dùng để tạo một dự án Django mới tên là 'myproject'?
- **#48** (`Junior`) — Tệp nào chứa cấu hình chính của một dự án Django, chẳng hạn như cơ sở dữ liệu và các ứng dụng đã cài đặt?
- **#49** (`Junior`) — Trong kiến trúc MVT của Django, thành phần nào chịu trách nhiệm xử lý các yêu cầu HTTP và tạo ra phản hồi?
- **#50** (`Junior`) — Lệnh nào được dùng để khởi động máy chủ phát triển của Django?
- **#51** (`Junior`) — Sự khác biệt giữa một dự án Django và một ứng dụng Django là gì?
- **#52** (`Junior`) — Làm thế nào để tạo một ứng dụng Django mới tên là 'blog' trong một dự án hiện có?
- **#53** (`Junior`) — Một ứng dụng Django cần được đăng ký ở đâu để được dự án nhận diện?
- **#54** (`Junior`) — Vai trò của tệp urls.py trong Django là gì?
- **#55** (`Junior`) — Làm thế nào để bao gồm các URL của một ứng dụng Django vào tệp urls.py chính?
- **#56** (`Junior`) — Function-based view (FBV) trong Django là gì?
- **#57** (`Junior`) — Hàm nào được dùng để trả về một template HTML từ một view của Django?
- **#58** (`Junior`) — Cú pháp nào được dùng để hiển thị một biến trong template Django?
- **#59** (`Junior`) — Cú pháp nào được dùng cho vòng lặp for trong template Django?
- **#60** (`Junior`) — Làm thế nào để cấu hình thư mục tệp tĩnh trong Django?
- **#61** (`Junior`) — Tag nào được dùng để tải và chèn một tệp CSS tĩnh trong template Django?
- **#62** (`Junior`) — Kế thừa template trong Django hoạt động như thế nào?
- **#63** (`Junior`) — Tham số nào trong settings.py nên được đặt thành False trong môi trường sản xuất vì lý do bảo mật?
- **#64** (`Junior`) — Làm thế nào để bắt một tham số động trong URL của Django?
- **#65** (`Junior`) — Vai trò của tệp manage.py trong một dự án Django là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Trong kiến trúc Django, từ viết tắt MVT có nghĩa là gì?
**Mức độ:** `Junior`

MVT là viết tắt của Model-View-Template. Đây là mô hình kiến trúc của Django, tương tự MVC nhưng dùng thuật ngữ khác. Model xử lý dữ liệu và logic nghiệp vụ, View xử lý các yêu cầu và trả về phản hồi, còn Template lo phần trình bày HTML. Django dùng sự phân tách trách nhiệm này để tổ chức mã rõ ràng và dễ bảo trì.

### #47. Lệnh nào được dùng để tạo một dự án Django mới tên là 'myproject'?
**Mức độ:** `Junior`

Lệnh django-admin startproject project_name tạo một dự án Django mới với cấu trúc cơ bản. Lệnh này tạo thư mục dự án chứa manage.py (script quản lý) và một thư mục con với settings.py, urls.py, asgi.py và wsgi.py. Nên kích hoạt môi trường ảo trước khi chạy lệnh này.

### #48. Tệp nào chứa cấu hình chính của một dự án Django, chẳng hạn như cơ sở dữ liệu và các ứng dụng đã cài đặt?
**Mức độ:** `Junior`

Tệp settings.py chứa toàn bộ cấu hình của dự án Django. Nó bao gồm INSTALLED_APPS cho các ứng dụng đang hoạt động, DATABASES cho kết nối cơ sở dữ liệu, MIDDLEWARE cho các lớp trung gian, TEMPLATES cho cấu hình template, và nhiều tùy chọn khác như SECRET_KEY, DEBUG, ALLOWED_HOSTS và các thiết lập bảo mật.

### #49. Trong kiến trúc MVT của Django, thành phần nào chịu trách nhiệm xử lý các yêu cầu HTTP và tạo ra phản hồi?
**Mức độ:** `Junior`

Trong Django, View chịu trách nhiệm xử lý các yêu cầu HTTP. Nó nhận một yêu cầu, thực thi logic nghiệp vụ cần thiết, có thể tương tác với Model để truy cập dữ liệu, rồi trả về một phản hồi HTTP. View làm cầu nối giữa các URL (định tuyến yêu cầu) và Template (định dạng phần trình bày). Đây là controller trong kiến trúc MVC truyền thống.

### #50. Lệnh nào được dùng để khởi động máy chủ phát triển của Django?
**Mức độ:** `Junior`

Lệnh python manage.py runserver khởi động máy chủ phát triển tích hợp của Django. Theo mặc định, nó lắng nghe trên cổng 8000 (localhost:8000). Có thể chỉ định một cổng khác bằng python manage.py runserver 8080. Máy chủ này chỉ nên dùng trong quá trình phát triển vì nó không được thiết kế để xử lý lưu lượng sản xuất.

### #51. Sự khác biệt giữa một dự án Django và một ứng dụng Django là gì?
**Mức độ:** `Junior`

Một dự án Django là vùng chứa tổng thể bao gồm cấu hình và nhiều ứng dụng. Một ứng dụng là một module có thể tái sử dụng để thực hiện một chức năng cụ thể (blog, xác thực, giỏ hàng). Một dự án có thể chứa nhiều ứng dụng, và một ứng dụng có thể được tái sử dụng trong các dự án khác nhau. Sự phân tách này thúc đẩy tính module hóa và việc tái sử dụng mã.

### #52. Làm thế nào để tạo một ứng dụng Django mới tên là 'blog' trong một dự án hiện có?
**Mức độ:** `Junior`

Lệnh python manage.py startapp app_name tạo một ứng dụng Django mới. Nó tạo một thư mục chứa models.py, views.py, admin.py, apps.py, tests.py và thư mục migrations. Sau khi tạo, ứng dụng phải được thêm vào INSTALLED_APPS trong settings.py để được Django nhận diện và sử dụng các tính năng như migration.

### #53. Một ứng dụng Django cần được đăng ký ở đâu để được dự án nhận diện?
**Mức độ:** `Junior`

Một ứng dụng phải được thêm vào danh sách INSTALLED_APPS trong settings.py. Danh sách này chứa tất cả ứng dụng đang hoạt động trong dự án, bao gồm các ứng dụng tích hợp sẵn của Django (django.contrib.admin, django.contrib.auth), ứng dụng bên thứ ba và ứng dụng tùy chỉnh. Nếu không đăng ký, migration, template và các tính năng khác của ứng dụng sẽ không khả dụng.

### #54. Vai trò của tệp urls.py trong Django là gì?
**Mức độ:** `Junior`

Tệp urls.py định nghĩa việc định tuyến URL đến các view tương ứng. Nó chứa danh sách urlpatterns ánh xạ các mẫu URL tới hàm hoặc lớp view. Django duyệt danh sách này theo thứ tự để tìm mục khớp. Dự án có một urls.py chính có thể bao gồm các urls.py của ứng dụng qua hàm include() để tổ chức tốt hơn.

### #55. Làm thế nào để bao gồm các URL của một ứng dụng Django vào tệp urls.py chính?
**Mức độ:** `Junior`

Hàm include() cho phép bao gồm các URL của một ứng dụng vào tệp urls.py chính. Khi dùng path('blog/', include('blog.urls')), tất cả URL được định nghĩa trong blog/urls.py sẽ có tiền tố 'blog/'. Cách tiếp cận này thúc đẩy tính module hóa và cho phép mỗi ứng dụng quản lý URL của riêng mình một cách độc lập.

### #56. Function-based view (FBV) trong Django là gì?
**Mức độ:** `Junior`

Function-based view (FBV) là một hàm Python nhận đối tượng HttpRequest làm tham số đầu tiên và trả về đối tượng HttpResponse. Đây là cách tiếp cận ban đầu của Django để tạo view, đơn giản và rõ ràng. FBV lý tưởng cho các view đơn giản hoặc khi cần logic rất cụ thể. Với các thao tác CRUD tiêu chuẩn, class-based view có thể phù hợp hơn.

### #57. Hàm nào được dùng để trả về một template HTML từ một view của Django?
**Mức độ:** `Junior`

Hàm render() là cách tiêu chuẩn để trả về một template HTML. Nó nhận request, tên template và một dictionary context tùy chọn, rồi trả về một HttpResponse với HTML đã được render. Hàm này kết hợp việc tải template, render với context và tạo phản hồi trong một thao tác tiện lợi duy nhất.

### #58. Cú pháp nào được dùng để hiển thị một biến trong template Django?
**Mức độ:** `Junior`

Cặp dấu ngoặc nhọn kép {{ variable }} được dùng để hiển thị giá trị của một biến trong template Django. Nội dung được tự động escape để ngăn các cuộc tấn công XSS. Biến có thể là đối tượng, và các thuộc tính của chúng được truy cập bằng ký hiệu dấu chấm ({{ user.username }}). Bộ lọc có thể được áp dụng bằng ký tự pipe ({{ name|upper }}).

### #59. Cú pháp nào được dùng cho vòng lặp for trong template Django?
**Mức độ:** `Junior`

Cú pháp {% for item in list %} ... {% endfor %} cho phép lặp qua một collection trong template Django. Các tag template dùng {% %} và phải được đóng bằng một tag tương ứng. Bên trong vòng lặp, các biến đặc biệt như forloop.counter, forloop.first và forloop.last khả dụng để xử lý logic lặp.

### #60. Làm thế nào để cấu hình thư mục tệp tĩnh trong Django?
**Mức độ:** `Junior`

Biến STATICFILES_DIRS trong settings.py định nghĩa các thư mục bổ sung nơi Django tìm tệp tĩnh trong môi trường phát triển. STATIC_URL định nghĩa tiền tố URL để truy cập chúng (thường là '/static/'). Trong môi trường sản xuất, STATIC_ROOT chỉ định nơi collectstatic tập hợp tất cả các tệp. Cấu hình này phân tách rõ ràng các asset phát triển và sản xuất.

### #61. Tag nào được dùng để tải và chèn một tệp CSS tĩnh trong template Django?
**Mức độ:** `Junior`

Trước tiên hãy tải module static bằng {% load static %} ở đầu template, sau đó dùng {% static 'path/file.css' %} để tạo URL của tệp. Cách tiếp cận này đảm bảo URL được tạo chính xác bất kể môi trường (phát triển hay sản xuất). Tag static được cung cấp bởi django.contrib.staticfiles.

### #62. Kế thừa template trong Django hoạt động như thế nào?
**Mức độ:** `Junior`

Kế thừa template cho phép định nghĩa một template cha (base.html) với các block {% block tên %} mà template con có thể ghi đè. Template con dùng {% extends 'base.html' %} rồi chỉ định nghĩa lại các block cần thiết bằng {% block tên %}nội dung{% endblock %}. Cách tiếp cận này tránh trùng lặp mã và giúp dễ bảo trì các layout dùng chung.

### #63. Tham số nào trong settings.py nên được đặt thành False trong môi trường sản xuất vì lý do bảo mật?
**Mức độ:** `Junior`

Tham số DEBUG phải là False trong môi trường sản xuất. Khi DEBUG là True, Django hiển thị các trang lỗi chi tiết với thông tin nhạy cảm (traceback, biến, settings). Trong môi trường sản xuất, thông tin này có thể bị kẻ tấn công khai thác. Với DEBUG=False, Django hiển thị các trang lỗi chung và lỗi được gửi qua email tới ADMINS.

### #64. Làm thế nào để bắt một tham số động trong URL của Django?
**Mức độ:** `Junior`

Django sử dụng các path converter trong path() để bắt các đoạn URL. Cú pháp <int:id> bắt một số nguyên, <str:slug> bắt một chuỗi, <slug:slug> bắt một slug an toàn cho URL. Tham số được bắt sẽ được truyền làm đối số cho view. Các converter đảm bảo việc xác thực kiểu tự động và trả về 404 nếu định dạng không khớp.

### #65. Vai trò của tệp manage.py trong một dự án Django là gì?
**Mức độ:** `Junior`

Tệp manage.py là một tiện ích dòng lệnh cho phép tương tác với dự án Django. Nó cung cấp các lệnh quản lý như runserver, migrate, makemigrations, createsuperuser, shell, collectstatic và nhiều lệnh khác. Script này tự động cấu hình settings của dự án trước khi thực thi các lệnh. Nó đặc thù cho từng dự án, khác với django-admin vốn mang tính toàn cục.
