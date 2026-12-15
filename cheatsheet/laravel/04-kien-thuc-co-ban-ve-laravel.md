# 04. Kiến thức cơ bản về Laravel

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#64** (`Junior`) — Artisan trong Laravel là gì?
- **#65** (`Junior`) — Thư mục nào chứa các tệp route trong ứng dụng Laravel?
- **#66** (`Junior`) — Lệnh Artisan nào liệt kê tất cả các routes đã định nghĩa?
- **#67** (`Junior`) — Các views Blade nằm ở đâu theo mặc định trong một dự án Laravel?
- **#68** (`Junior`) — Phần mở rộng tệp nào được dùng cho các templates Blade?
- **#69** (`Junior`) — Thư mục nào chứa các controllers trong một ứng dụng Laravel?
- **#70** (`Junior`) — Lệnh Artisan nào tạo một controller mới?
- **#71** (`Junior`) — Làm thế nào để định nghĩa một route GET đơn giản trỏ tới một hàm ẩn danh trong Laravel?
- **#72** (`Junior`) — Directive Blade nào hiển thị một biến đồng thời tự động escape HTML?
- **#73** (`Junior`) — Directive Blade nào tạo một cấu trúc điều kiện if?
- **#74** (`Junior`) — Làm thế nào để truyền dữ liệu từ controller sang view trong Laravel?
- **#75** (`Junior`) — Directive Blade nào lặp qua một collection bằng vòng lặp foreach?
- **#76** (`Junior`) — Sự khác biệt chính giữa các tệp web.php và api.php trong thư mục routes là gì?
- **#77** (`Junior`) — Làm thế nào để liên kết một route với một phương thức controller cụ thể trong Laravel?
- **#78** (`Junior`) — Directive Blade nào kế thừa một layout cha?
- **#79** (`Junior`) — Service Container trong Laravel là gì?
- **#80** (`Junior`) — Làm thế nào để định nghĩa một tham số route động trong Laravel?
- **#81** (`Junior`) — Lệnh Artisan nào xóa tất cả cache của ứng dụng Laravel?
- **#82** (`Junior`) — Làm thế nào để bao gồm một sub-template một phần trong một view Blade?
- **#83** (`Junior`) — Làm thế nào để nhóm nhiều routes với một tiền tố URL chung trong Laravel?

---

## Câu hỏi & Câu trả lời nhanh

### #64. Artisan trong Laravel là gì?
**Mức độ:** `Junior`

Artisan là giao diện dòng lệnh tích hợp sẵn của Laravel. Nó tự động hóa nhiều tác vụ lặp đi lặp lại như tạo controllers, models, migrations và các thành phần khác. Giao diện này giúp đơn giản hóa việc phát triển bằng cách cung cấp các lệnh sẵn dùng và khả năng tạo lệnh tùy chỉnh.

### #65. Thư mục nào chứa các tệp route trong ứng dụng Laravel?
**Mức độ:** `Junior`

Thư mục routes nằm ở thư mục gốc của dự án chứa tất cả các tệp định nghĩa route. Theo mặc định, Laravel bao gồm web.php cho các route web có sessions và CSRF, api.php cho các route API stateless, console.php cho các lệnh Artisan, và channels.php cho các kênh broadcast thời gian thực.

### #66. Lệnh Artisan nào liệt kê tất cả các routes đã định nghĩa?
**Mức độ:** `Junior`

Lệnh php artisan route:list hiển thị một bảng tóm tắt tất cả các routes đã đăng ký trong ứng dụng. Bảng này bao gồm các phương thức HTTP, URI, tên routes, các action liên quan và các middlewares được áp dụng. Lệnh này rất cần thiết để gỡ lỗi và kiểm tra cấu hình định tuyến.

### #67. Các views Blade nằm ở đâu theo mặc định trong một dự án Laravel?
**Mức độ:** `Junior`

Các views Blade được lưu trong thư mục resources/views theo quy ước của Laravel. Thư mục này tập trung tất cả các templates của ứng dụng và có thể được tổ chức thành các thư mục con để có cấu trúc tốt hơn. Laravel tự động tìm các tệp có phần mở rộng .blade.php trong thư mục này khi render views.

### #68. Phần mở rộng tệp nào được dùng cho các templates Blade?
**Mức độ:** `Junior`

Các templates Blade sử dụng phần mở rộng .blade.php, cho phép Laravel nhận diện và xử lý các tệp này bằng engine template Blade. Phần mở rộng kép này cho biết tệp chứa cả mã PHP lẫn các directive Blade riêng. Các tệp .php thông thường không được hưởng các tính năng của engine Blade.

### #69. Thư mục nào chứa các controllers trong một ứng dụng Laravel?
**Mức độ:** `Junior`

Các controllers được đặt trong thư mục app/Http/Controllers theo quy ước của Laravel. Thư mục này là một phần của namespace App\Http\Controllers và tổ chức logic xử lý các request HTTP. Có thể tạo các thư mục con để nhóm các controllers theo tính năng hoặc miền nghiệp vụ.

### #70. Lệnh Artisan nào tạo một controller mới?
**Mức độ:** `Junior`

Lệnh php artisan make:controller tạo một file controller mới trong thư mục app/Http/Controllers. Các tùy chọn bổ sung cho phép tạo resource controllers với --resource, API controllers với --api, hoặc controllers với một model được liên kết qua --model. Cách tiếp cận này chuẩn hóa việc tạo và đảm bảo cấu trúc nhất quán.

### #71. Làm thế nào để định nghĩa một route GET đơn giản trỏ tới một hàm ẩn danh trong Laravel?
**Mức độ:** `Junior`

Phương thức Route::get nhận hai tham số: URI của route và một closure định nghĩa logic cần thực thi. Cách tiếp cận này phù hợp cho các routes đơn giản không cần controller riêng. Đối với các ứng dụng phức tạp hơn, nên ủy thác logic cho một controller để duy trì tổ chức mã tốt hơn.

### #72. Directive Blade nào hiển thị một biến đồng thời tự động escape HTML?
**Mức độ:** `Junior`

Cú pháp dấu ngoặc nhọn kép {{ }} tự động escape các ký tự HTML đặc biệt để ngăn chặn các cuộc tấn công XSS. Cơ chế bảo vệ này chuyển các ký tự như < và > thành các thực thể HTML an toàn. Để hiển thị HTML thô mà không escape, cú pháp {!! !!} có sẵn nhưng chỉ nên dùng với dữ liệu đáng tin cậy.

### #73. Directive Blade nào tạo một cấu trúc điều kiện if?
**Mức độ:** `Junior`

Directive @if mở một khối điều kiện trong Blade, theo sau là @elseif và @else cho các nhánh thay thế, và đóng lại bằng @endif. Cú pháp này dễ đọc hơn các thẻ PHP truyền thống và tích hợp tự nhiên với HTML. Blade biên dịch các directive này thành mã PHP tiêu chuẩn khi render template.

### #74. Làm thế nào để truyền dữ liệu từ controller sang view trong Laravel?
**Mức độ:** `Junior`

Hàm view() chấp nhận tham số thứ hai dưới dạng mảng kết hợp để truyền dữ liệu sang view. Các khóa của mảng trở thành các biến có thể truy cập trong template Blade. Bạn cũng có thể sử dụng phương thức with() theo chuỗi hoặc hàm compact() cho các biến có cùng tên với khóa của chúng.

### #75. Directive Blade nào lặp qua một collection bằng vòng lặp foreach?
**Mức độ:** `Junior`

Directive @foreach lặp qua các mảng hoặc collection trong Blade. Nó hoạt động giống như vòng lặp foreach của PHP và phải được đóng bằng @endforeach. Blade cũng cung cấp biến $loop bên trong vòng lặp, mang lại thông tin hữu ích như chỉ số hiện tại, phần tử đầu tiên hoặc cuối cùng và độ sâu đối với các vòng lặp lồng nhau.

### #76. Sự khác biệt chính giữa các tệp web.php và api.php trong thư mục routes là gì?
**Mức độ:** `Junior`

Tệp web.php tự động áp dụng các middleware web bao gồm quản lý session, cookie và bảo vệ CSRF, phù hợp với giao diện người dùng. Tệp api.php sử dụng các middleware api được tối ưu hóa cho các yêu cầu stateless, với tiền tố /api tự động và giới hạn tốc độ. Sự phân tách này cho phép tối ưu hóa từng loại route theo mục đích sử dụng.

### #77. Làm thế nào để liên kết một route với một phương thức controller cụ thể trong Laravel?
**Mức độ:** `Junior`

Cú pháp mảng sử dụng tên lớp và phương thức làm phần tử thứ hai là dạng được khuyến nghị kể từ Laravel 8. Cách tiếp cận này tận dụng tính năng tự động hoàn thành của IDE và giúp việc tái cấu trúc dễ dàng hơn. Cú pháp chuỗi cũ vẫn hoạt động nhưng kém rõ ràng hơn và không cho phép kiểm tra mã tĩnh.

### #78. Directive Blade nào kế thừa một layout cha?
**Mức độ:** `Junior`

Directive @extends định nghĩa layout cha mà view con kế thừa. Nó phải được đặt ở dòng đầu tiên của tệp để chỉ ra mối quan hệ kế thừa. Layout cha chứa các phần @yield mà các view con điền vào bằng @section. Hệ thống này thúc đẩy việc tái sử dụng mã và duy trì cấu trúc nhất quán giữa các trang.

### #79. Service Container trong Laravel là gì?
**Mức độ:** `Junior`

Service Container là lõi của Laravel, chịu trách nhiệm quản lý các phụ thuộc và tự động tiêm phụ thuộc. Nó giải quyết các lớp và các phụ thuộc của chúng một cách đệ quy, cho phép sự kết nối lỏng lẻo giữa các thành phần. Các bindings có thể được đăng ký trong Service Providers để tùy chỉnh việc giải quyết các interface và lớp trừu tượng.

### #80. Làm thế nào để định nghĩa một tham số route động trong Laravel?
**Mức độ:** `Junior`

Các tham số route được định nghĩa trong dấu ngoặc nhọn trong URI và được tự động truyền vào hàm hoặc phương thức của controller. Để làm cho một tham số trở thành tùy chọn, thêm dấu chấm hỏi sau tên. Có thể áp dụng các ràng buộc bằng phương thức where để xác thực định dạng tham số thông qua một biểu thức chính quy.

### #81. Lệnh Artisan nào xóa tất cả cache của ứng dụng Laravel?
**Mức độ:** `Junior`

Lệnh php artisan optimize:clear xóa tất cả các tệp cache do Laravel tạo ra, bao gồm cache cấu hình, routes, views và ứng dụng. Lệnh này hữu ích khi triển khai hoặc gỡ lỗi. Các lệnh riêng lẻ như cache:clear, config:clear hoặc view:clear cho phép nhắm vào một loại cache cụ thể khi cần.

### #82. Làm thế nào để bao gồm một sub-template một phần trong một view Blade?
**Mức độ:** `Junior`

Directive @include chèn nội dung của một tệp Blade khác vào vị trí được chỉ định. Nó tự động kế thừa các biến có sẵn trong view cha và cho phép truyền dữ liệu bổ sung làm tham số thứ hai. Cách tiếp cận này thúc đẩy tính mô-đun bằng cách trích xuất các thành phần có thể tái sử dụng như header, footer hoặc các phần tử form.

### #83. Làm thế nào để nhóm nhiều routes với một tiền tố URL chung trong Laravel?
**Mức độ:** `Junior`

Phương thức Route::prefix định nghĩa một tiền tố URL được áp dụng cho tất cả routes trong nhóm. Khi kết hợp với group(), nó cấu trúc các routes theo tính năng hoặc module. Các phương thức khác như middleware(), name() hoặc namespace() có thể được nối chuỗi để áp dụng các hành vi chung cho toàn bộ nhóm route.
