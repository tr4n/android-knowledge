# 05. Routing trong Laravel

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#84** (`Junior`) — Làm thế nào để định nghĩa một route GET cơ bản trong Laravel?
- **#85** (`Junior`) — Sử dụng phương thức nào để tạo một route phản hồi nhiều HTTP verb?
- **#86** (`Junior`) — Làm thế nào để lấy một tham số trong URL của route?
- **#87** (`Junior`) — Làm thế nào để thêm ràng buộc regex cho một tham số route?
- **#88** (`Junior`) — Làm thế nào để đặt tên cho một route để dễ dàng tái sử dụng?
- **#89** (`Junior`) — Làm thế nào để tạo URL từ một named route?
- **#90** (`Junior`) — Route group là gì và lợi ích của nó là gì?
- **#91** (`Junior`) — Làm thế nào để áp dụng middleware cho một route?
- **#92** (`Junior`) — Phương thức nào tự động tạo 7 route RESTful cho một resource?
- **#93** (`Junior`) — Implicit Route Model Binding là gì?
- **#94** (`Junior`) — Làm thế nào để tạo một route redirect đơn giản?
- **#95** (`Junior`) — Lệnh Artisan nào liệt kê tất cả các route của ứng dụng?
- **#96** (`Junior`) — Làm thế nào để thêm tiền tố URI cho một nhóm route?
- **#97** (`Junior`) — Làm thế nào để giới hạn các route resource chỉ với những action cụ thể?
- **#98** (`Junior`) — Làm thế nào để lấy tên route hiện tại trong một controller?
- **#99** (`Junior`) — Sự khác biệt giữa Route::get() và Route::post() là gì?
- **#100** (`Junior`) — Làm thế nào để định nghĩa một tham số route tùy chọn?
- **#101** (`Junior`) — Làm thế nào để tối ưu hiệu năng route trong môi trường production?
- **#102** (`Junior`) — Làm thế nào để áp dụng nhiều middleware cho một route duy nhất?
- **#103** (`Junior`) — Phương thức nào tạo các route API mà không có route create và edit?

---

## Câu hỏi & Câu trả lời nhanh

### #84. Làm thế nào để định nghĩa một route GET cơ bản trong Laravel?
**Mức độ:** `Junior`

Phương thức Route::get() định nghĩa một route phản hồi các request HTTP GET. Tham số đầu tiên là URI, tham số thứ hai là một closure hoặc một mảng [Controller::class, 'method']. Cách tiếp cận này được định nghĩa trong routes/web.php hoặc routes/api.php tùy theo loại route.

### #85. Sử dụng phương thức nào để tạo một route phản hồi nhiều HTTP verb?
**Mức độ:** `Junior`

Route::match() nhận một mảng các HTTP verb làm tham số đầu tiên, sau đó là URI và action. Điều này cho phép phản hồi cả GET và POST trên cùng một route, ví dụ vậy. Cũng có Route::any() để phản hồi tất cả các HTTP verb, nhưng match() cho phép kiểm soát chính xác hơn.

### #86. Làm thế nào để lấy một tham số trong URL của route?
**Mức độ:** `Junior`

Tham số route được định nghĩa bằng dấu ngoặc nhọn {param} trong URI. Chúng được tự động inject vào closure hoặc phương thức của controller. Tham số có thể được đặt tùy chọn với {param?} và nhận ràng buộc với ->where().

### #87. Làm thế nào để thêm ràng buộc regex cho một tham số route?
**Mức độ:** `Junior`

Phương thức ->where() thêm các ràng buộc regex cho tham số route. Nó nhận tên tham số và một biểu thức chính quy. Nếu ràng buộc thất bại, Laravel trả về lỗi 404. Route::pattern() cũng có thể định nghĩa các ràng buộc toàn cục trong một service provider.

### #88. Làm thế nào để đặt tên cho một route để dễ dàng tái sử dụng?
**Mức độ:** `Junior`

Phương thức ->name() gán một tên duy nhất cho một route. Tên này sau đó có thể được dùng với route(), redirect()->route() hoặc to_route() để tạo URL hoặc redirect mà không cần hardcode URI. Điều này giúp việc bảo trì dễ dàng hơn khi URL thay đổi.

### #89. Làm thế nào để tạo URL từ một named route?
**Mức độ:** `Junior`

Hàm helper route() tạo ra một URL đầy đủ từ tên route. Nó nhận tên route và tùy chọn một mảng tham số. Các tham số không được dùng trong URI sẽ tự động được thêm vào dưới dạng query string. Đối với redirect, hãy dùng redirect()->route() hoặc to_route().

### #90. Route group là gì và lợi ích của nó là gì?
**Mức độ:** `Junior`

Route::group() nhóm các route chia sẻ các thuộc tính chung (middleware, prefix, namespace, name). Điều này tránh trùng lặp code và giúp dễ dàng áp dụng middleware hoặc prefix cho nhiều route trong một khai báo duy nhất. Các thuộc tính được tự động áp dụng cho tất cả các route trong nhóm.

### #91. Làm thế nào để áp dụng middleware cho một route?
**Mức độ:** `Junior`

Phương thức ->middleware() gắn một hoặc nhiều middleware vào một route. Middleware được thực thi trước khi route được xử lý. Bạn có thể truyền một chuỗi (tên middleware) hoặc một mảng cho nhiều middleware. Middleware cũng có thể được áp dụng thông qua Route::group().

### #92. Phương thức nào tự động tạo 7 route RESTful cho một resource?
**Mức độ:** `Junior`

Route::resource() tự động tạo 7 route chuẩn (index, create, store, show, edit, update, destroy) cho một resource controller. Điều này tuân theo các quy ước REST và tránh phải định nghĩa từng route thủ công. Các route có thể được giới hạn bằng ->only() hoặc ->except().

### #93. Implicit Route Model Binding là gì?
**Mức độ:** `Junior`

Implicit Route Model Binding cho phép Laravel tự động resolve một model Eloquent từ một tham số route. Nếu tên tham số trùng với tên biến được type-hint (ví dụ {user} với User $user), Laravel tự động lấy bản ghi theo khóa chính của nó. Nếu bản ghi không tồn tại, lỗi 404 được trả về.

### #94. Làm thế nào để tạo một route redirect đơn giản?
**Mức độ:** `Junior`

Route::redirect() tạo một route chuyển hướng đến một URI khác. Mặc định, nó trả về mã HTTP 302 (chuyển hướng tạm thời). Đối với chuyển hướng vĩnh viễn (301), hãy dùng Route::permanentRedirect() hoặc truyền 301 làm tham số thứ ba. Điều này tránh phải tạo controller cho một chuyển hướng đơn giản.

### #95. Lệnh Artisan nào liệt kê tất cả các route của ứng dụng?
**Mức độ:** `Junior`

Lệnh php artisan route:list hiển thị một bảng tất cả các route đã định nghĩa cùng với phương thức HTTP, URI, tên, action và middleware của chúng. Tùy chọn -v hoặc -vv hiển thị thêm chi tiết về middleware. Lệnh này rất cần thiết để debug và khám phá các route của ứng dụng.

### #96. Làm thế nào để thêm tiền tố URI cho một nhóm route?
**Mức độ:** `Junior`

Phương thức Route::prefix() trong một nhóm tự động thêm tiền tố vào tất cả các URI của các route trong nhóm. Ví dụ, prefix('admin') biến '/users' thành '/admin/users'. Điều này tránh việc lặp lại tiền tố cho mỗi route và giúp việc tổ chức lại URL dễ dàng hơn.

### #97. Làm thế nào để giới hạn các route resource chỉ với những action cụ thể?
**Mức độ:** `Junior`

Phương thức ->only() chỉ định những route RESTful nào sẽ được tạo cho một resource. Ví dụ, ->only(['index', 'show']) chỉ tạo các route để liệt kê và hiển thị. Ngược lại, ->except() loại trừ một số route nhất định. Điều này tránh phơi bày các route không cần thiết và cải thiện bảo mật.

### #98. Làm thế nào để lấy tên route hiện tại trong một controller?
**Mức độ:** `Junior`

Route::currentRouteName() trả về tên của route đang được thực thi dưới dạng một chuỗi. Route::current() trả về đối tượng Route đầy đủ, và Route::currentRouteAction() trả về action của controller. Các phương thức này hữu ích cho logic điều kiện dựa trên route đang hoạt động.

### #99. Sự khác biệt giữa Route::get() và Route::post() là gì?
**Mức độ:** `Junior`

Route::get() định nghĩa một route chỉ phản hồi các request HTTP GET (lấy dữ liệu), trong khi Route::post() phản hồi các request POST (gửi dữ liệu). GET được dùng để hiển thị trang, POST để xử lý form. Laravel tự động kiểm tra phương thức HTTP của request đến.

### #100. Làm thế nào để định nghĩa một tham số route tùy chọn?
**Mức độ:** `Junior`

Một tham số tùy chọn được định nghĩa bằng cách thêm dấu hỏi sau tên trong dấu ngoặc nhọn {param?}. Tham số của closure hoặc phương thức phải có giá trị mặc định. Nếu tham số không được cung cấp trong URL, giá trị mặc định sẽ được dùng. Điều này cho phép một route linh hoạt mà không cần trùng lặp các định nghĩa.

### #101. Làm thế nào để tối ưu hiệu năng route trong môi trường production?
**Mức độ:** `Junior`

Lệnh php artisan route:cache tạo ra một file cache route giúp tăng tốc đáng kể việc đăng ký route trong môi trường production. Sau đó Laravel tải cache thay vì phân tích tất cả các file route. Dùng php artisan route:clear để xóa cache khi thực hiện thay đổi. Việc cache route rất cần thiết cho các ứng dụng có nhiều route.

### #102. Làm thế nào để áp dụng nhiều middleware cho một route duy nhất?
**Mức độ:** `Junior`

Phương thức ->middleware() chấp nhận một mảng tên middleware để áp dụng nhiều middleware cho một route. Chúng được thực thi theo thứ tự đã định nghĩa trong mảng. Cách tiếp cận này cho phép kết hợp xác thực, phân quyền, rate limiting, v.v. trên cùng một route mà không cần gọi nhiều phương thức.

### #103. Phương thức nào tạo các route API mà không có route create và edit?
**Mức độ:** `Junior`

Route::apiResource() tự động tạo các route RESTful phù hợp cho API (index, store, show, update, destroy), loại trừ create và edit vốn dùng để hiển thị form HTML. Phương thức này lý tưởng cho các REST API trả về JSON. Nó tránh phơi bày các route không cần thiết cho một API.
