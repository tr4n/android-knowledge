# 05. Django Views

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#88** (`Junior`) — Trong Django, function-based view (FBV) là gì?
- **#89** (`Junior`) — Chữ ký tối thiểu của một function-based view trong Django là gì?
- **#90** (`Junior`) — Làm thế nào để lấy phương thức HTTP được dùng trong một request bên trong một view Django?
- **#91** (`Junior`) — Hàm Django nào render một template với context và trả về một HttpResponse?
- **#92** (`Junior`) — Class-based view (CBV) trong Django là gì?
- **#93** (`Junior`) — Làm thế nào để kết nối một class-based view với một URL trong urls.py?
- **#94** (`Junior`) — Dùng generic view nào để hiển thị danh sách các đối tượng từ một model Django?
- **#95** (`Junior`) — Dùng generic view nào để hiển thị chi tiết của một đối tượng đơn lẻ?
- **#96** (`Junior`) — Làm thế nào để truy cập dữ liệu POST do một form gửi trong một view Django?
- **#97** (`Junior`) — Làm thế nào để truy cập các tham số URL (query string) trong một view Django?
- **#98** (`Junior`) — Sự khác biệt chính giữa CreateView và UpdateView là gì?
- **#99** (`Junior`) — Mixin trong ngữ cảnh class-based view của Django là gì?
- **#100** (`Junior`) — Làm thế nào để trả về một phản hồi JSON từ một view Django?
- **#101** (`Junior`) — Làm thế nào để thực hiện chuyển hướng HTTP từ một view Django?
- **#102** (`Junior`) — Làm thế nào để phát sinh lỗi 404 trong một view Django khi một đối tượng không tồn tại?
- **#103** (`Junior`) — Thuộc tính nào của một generic view cho phép tùy chỉnh QuerySet được sử dụng?
- **#104** (`Junior`) — Làm thế nào để thêm dữ liệu bổ sung vào context của một class-based view?
- **#105** (`Junior`) — Dùng generic view nào để xóa một đối tượng với một trang xác nhận?
- **#106** (`Junior`) — Làm thế nào để lấy người dùng đã đăng nhập trong một view Django?
- **#107** (`Junior`) — Làm thế nào để giới hạn một class-based view chỉ cho người dùng đã xác thực?

---

## Câu hỏi & Câu trả lời nhanh

### #88. Trong Django, function-based view (FBV) là gì?
**Mức độ:** `Junior`

Function-based view là một hàm Python nhận đối tượng HttpRequest làm tham số đầu tiên và trả về một đối tượng HttpResponse. Đây là cách tiếp cận đơn giản nhất để tạo view trong Django, lý tưởng cho logic đơn giản và trực tiếp. FBV mang lại sự linh hoạt cao và rõ ràng hơn so với class-based view.

### #89. Chữ ký tối thiểu của một function-based view trong Django là gì?
**Mức độ:** `Junior`

Chữ ký tối thiểu của một FBV là một hàm nhận request làm đối số đầu tiên và trả về một HttpResponse. Tham số request là một đối tượng HttpRequest chứa metadata của yêu cầu HTTP. Quy ước này cho phép Django tự động truyền thông tin yêu cầu đến cho view.

### #90. Làm thế nào để lấy phương thức HTTP được dùng trong một request bên trong một view Django?
**Mức độ:** `Junior`

Thuộc tính request.method trả về một chuỗi đại diện cho phương thức HTTP được dùng (GET, POST, PUT, DELETE, v.v.). Thuộc tính này luôn viết hoa và cho phép xử lý khác nhau tùy theo loại request. Nó thường được dùng trong FBV để xử lý các hành động khác nhau trong cùng một view.

### #91. Hàm Django nào render một template với context và trả về một HttpResponse?
**Mức độ:** `Junior`

Hàm render() từ django.shortcuts kết hợp việc nạp template, render với context và tạo HttpResponse trong một thao tác duy nhất. Nó nhận tham số là đối tượng request, tên template và tùy chọn một từ điển context. Đây là hàm được dùng phổ biến nhất để trả về các trang HTML.

### #92. Class-based view (CBV) trong Django là gì?
**Mức độ:** `Junior`

Class-based view là một lớp Python kế thừa từ View hoặc một trong các lớp con của nó và triển khai các phương thức tương ứng với các động từ HTTP (get, post, put, delete). CBV cho phép tái sử dụng mã thông qua kế thừa và mixin, đặc biệt hữu ích cho các mẫu lặp lại như các thao tác CRUD. Mỗi phương thức HTTP được xử lý bởi một phương thức riêng của lớp.

### #93. Làm thế nào để kết nối một class-based view với một URL trong urls.py?
**Mức độ:** `Junior`

Phương thức as_view() chuyển một class-based view thành một hàm có thể gọi được mà bộ định tuyến URL của Django có thể sử dụng. Phương thức này tạo một thể hiện của lớp cho mỗi request và gọi phương thức phù hợp dựa trên động từ HTTP. Nếu không có as_view(), Django không thể định tuyến request tới CBV.

### #94. Dùng generic view nào để hiển thị danh sách các đối tượng từ một model Django?
**Mức độ:** `Junior`

ListView là một generic view tự động hiển thị danh sách các đối tượng từ một model. Chỉ cần định nghĩa thuộc tính model là view sẽ lấy tất cả các đối tượng và truyền chúng đến template trong biến object_list. ListView tự động xử lý phân trang, QuerySet tùy chỉnh và context.

### #95. Dùng generic view nào để hiển thị chi tiết của một đối tượng đơn lẻ?
**Mức độ:** `Junior`

DetailView hiển thị chi tiết của một đối tượng đơn lẻ được xác định bằng khóa chính (pk) hoặc slug trong URL. View tự động lấy đối tượng và truyền nó đến template trong biến object. Nếu đối tượng không tồn tại, lỗi 404 sẽ được phát sinh tự động.

### #96. Làm thế nào để truy cập dữ liệu POST do một form gửi trong một view Django?
**Mức độ:** `Junior`

request.POST là một QueryDict giống từ điển chứa tất cả dữ liệu được gửi qua phương thức HTTP POST. Truy cập các giá trị bằng request.POST['field_name'] hoặc request.POST.get('field_name') để tránh KeyError. QueryDict này mặc định là bất biến và xử lý nhiều giá trị cho cùng một trường.

### #97. Làm thế nào để truy cập các tham số URL (query string) trong một view Django?
**Mức độ:** `Junior`

request.GET là một QueryDict chứa các tham số được truyền trong URL sau ký tự ?. Ví dụ, với URL /search/?q=django, giá trị được truy cập bằng request.GET.get('q'). Giống như request.POST, đây là một từ điển bất biến hỗ trợ nhiều giá trị thông qua getlist().

### #98. Sự khác biệt chính giữa CreateView và UpdateView là gì?
**Mức độ:** `Junior`

CreateView tạo một đối tượng mới trong cơ sở dữ liệu từ một form trống, trong khi UpdateView sửa đổi một đối tượng hiện có được xác định bằng pk hoặc slug. UpdateView điền sẵn form với dữ liệu của đối tượng hiện có. Cả hai đều dùng một ModelForm và chuyển hướng đến success_url sau khi xác thực.

### #99. Mixin trong ngữ cảnh class-based view của Django là gì?
**Mức độ:** `Junior`

Mixin là một lớp Python thêm chức năng cụ thể vào một view mà bản thân nó không phải là một view hoàn chỉnh. Mixin sử dụng đa kế thừa để kết hợp các hành vi. Ví dụ, LoginRequiredMixin thêm việc xác minh xác thực vào bất kỳ CBV nào. Mixin thường nên được đặt trước view trong thứ tự kế thừa.

### #100. Làm thế nào để trả về một phản hồi JSON từ một view Django?
**Mức độ:** `Junior`

JsonResponse từ django.http tự động tuần tự hóa một từ điển Python thành JSON và đặt Content-Type phù hợp. Đối với dữ liệu không phải dict như một danh sách, dùng tham số safe=False. JsonResponse kế thừa từ HttpResponse và chấp nhận các tham số tương tự như status cho mã HTTP.

### #101. Làm thế nào để thực hiện chuyển hướng HTTP từ một view Django?
**Mức độ:** `Junior`

Hàm redirect() từ django.shortcuts trả về một HttpResponseRedirect đến URL được chỉ định. Nó chấp nhận một tên view với reverse(), một URL tuyệt đối, hoặc một đối tượng có get_absolute_url(). Mặc định, đây là chuyển hướng 302 (tạm thời), nhưng có thể dùng permanent=True cho 301.

### #102. Làm thế nào để phát sinh lỗi 404 trong một view Django khi một đối tượng không tồn tại?
**Mức độ:** `Junior`

Hàm get_object_or_404() từ django.shortcuts lấy một đối tượng hoặc tự động phát sinh Http404 nếu nó không tồn tại. Nó ngắn gọn hơn việc viết try/except DoesNotExist. Bạn cũng có thể dùng raise Http404('Message') để phát sinh ngoại lệ thủ công với thông báo tùy chỉnh.

### #103. Thuộc tính nào của một generic view cho phép tùy chỉnh QuerySet được sử dụng?
**Mức độ:** `Junior`

Thuộc tính queryset hoặc phương thức get_queryset() cho phép định nghĩa QuerySet được view sử dụng. get_queryset() linh hoạt hơn vì nó có thể truy cập self.request để lọc động. Ví dụ, lọc các đối tượng thuộc về người dùng đã đăng nhập. Nếu cả queryset và model đều được định nghĩa, queryset được ưu tiên.

### #104. Làm thế nào để thêm dữ liệu bổ sung vào context của một class-based view?
**Mức độ:** `Junior`

Phương thức get_context_data() cho phép làm phong phú context được truyền đến template. Cần gọi super().get_context_data(**kwargs) để giữ context mặc định, sau đó thêm các khóa mới. Phương thức này có sẵn trong tất cả các view sử dụng ContextMixin, bao gồm hầu hết các generic view.

### #105. Dùng generic view nào để xóa một đối tượng với một trang xác nhận?
**Mức độ:** `Junior`

DeleteView hiển thị một trang xác nhận khi GET và xóa đối tượng khi POST. Thuộc tính success_url định nghĩa chuyển hướng sau khi xóa. Template mặc định có tên là model_confirm_delete.html. View này bảo vệ khỏi việc xóa nhầm bằng cách yêu cầu người dùng xác nhận rõ ràng.

### #106. Làm thế nào để lấy người dùng đã đăng nhập trong một view Django?
**Mức độ:** `Junior`

Thuộc tính request.user chứa người dùng đã được xác thực hoặc một thể hiện AnonymousUser nếu chưa đăng nhập. Phương thức request.user.is_authenticated cho phép kiểm tra xem người dùng đã đăng nhập hay chưa. Cơ chế này được cung cấp bởi AuthenticationMiddleware, tự động thêm người dùng vào mỗi request.

### #107. Làm thế nào để giới hạn một class-based view chỉ cho người dùng đã xác thực?
**Mức độ:** `Junior`

LoginRequiredMixin từ django.contrib.auth.mixins xác minh rằng người dùng đã được xác thực trước khi truy cập view. Mixin phải được đặt đầu tiên trong thứ tự kế thừa. Người dùng chưa đăng nhập sẽ được chuyển hướng đến settings.LOGIN_URL. Đối với FBV, decorator @login_required cung cấp chức năng tương tự.
