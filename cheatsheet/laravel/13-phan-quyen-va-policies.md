# 13. Phân quyền và Policies

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#251** (`Mid-level`) — Gate trong Laravel là gì?
- **#252** (`Mid-level`) — Policy trong Laravel là gì?
- **#253** (`Mid-level`) — Làm thế nào để định nghĩa một Gate trong AuthServiceProvider?
- **#254** (`Mid-level`) — Lệnh Artisan nào tạo ra một Policy?
- **#255** (`Mid-level`) — Chỉ thị @can trong các view Blade dùng để làm gì?
- **#256** (`Mid-level`) — Làm thế nào để kiểm tra phân quyền trong controller bằng phương thức authorize?
- **#257** (`Mid-level`) — Sự khác biệt chính giữa Gate::allows và Gate::denies là gì?
- **#258** (`Mid-level`) — Làm thế nào để tự động đăng ký một Policy cho một model trong Laravel?
- **#259** (`Mid-level`) — Lợi ích của việc dùng Policy thay vì Gate cho một model Eloquent là gì?
- **#260** (`Mid-level`) — Làm thế nào để dùng middleware can để bảo vệ một route?
- **#261** (`Mid-level`) — Phương thức Policy nào được gọi tự động cho hành động create?
- **#262** (`Mid-level`) — Làm thế nào để cho phép quản trị viên bỏ qua tất cả các kiểm tra phân quyền?
- **#263** (`Mid-level`) — Làm thế nào để kiểm tra xem một người dùng có thể thực hiện nhiều hành động trong một lần kiểm tra?
- **#264** (`Mid-level`) — Làm thế nào để truyền các tham số bổ sung cho một Gate ngoài model?
- **#265** (`Mid-level`) — Sự khác biệt giữa phương thức viewAny và view trong một Policy là gì?
- **#266** (`Mid-level`) — Làm thế nào để trả về một phản hồi phân quyền tùy chỉnh với thông báo lỗi cụ thể?
- **#267** (`Mid-level`) — Làm thế nào để xử lý phân quyền cho người dùng chưa xác thực bằng Gate?
- **#268** (`Mid-level`) — Làm thế nào để kiểm thử một Policy một cách độc lập trong unit test của Laravel?

---

## Câu hỏi & Câu trả lời nhanh

### #251. Gate trong Laravel là gì?
**Mức độ:** `Mid-level`

Gate là một closure đơn giản xác định xem người dùng có được phép thực hiện một hành động nhất định hay không. Gate được định nghĩa trong AuthServiceProvider và cho phép tập trung hóa logic phân quyền một cách ngắn gọn. Chúng đặc biệt phù hợp cho các kiểm tra đơn lẻ không gắn với một model cụ thể.

### #252. Policy trong Laravel là gì?
**Mức độ:** `Mid-level`

Policy là một class tổ chức logic phân quyền xoay quanh một model Eloquent hoặc tài nguyên cụ thể. Nó nhóm tất cả các phương thức phân quyền liên quan đến model đó (viewAny, view, create, update, delete) vào một file duy nhất, giúp cải thiện tính tổ chức và khả năng bảo trì của mã phân quyền.

### #253. Làm thế nào để định nghĩa một Gate trong AuthServiceProvider?
**Mức độ:** `Mid-level`

Gate được định nghĩa trong phương thức boot của AuthServiceProvider bằng cách dùng facade Gate với phương thức define. Phương thức này nhận hai đối số: tên gate và một closure nhận người dùng đã xác thực và trả về một giá trị boolean cho biết hành động có được phép hay không.

### #254. Lệnh Artisan nào tạo ra một Policy?
**Mức độ:** `Mid-level`

Lệnh php artisan make:policy tạo ra một class Policy mới trong thư mục app/Policies. Có thể thêm tùy chọn --model để tạo một Policy với các phương thức CRUD được định nghĩa sẵn tương ứng với các hành động chuẩn của một model Eloquent.

### #255. Chỉ thị @can trong các view Blade dùng để làm gì?
**Mức độ:** `Mid-level`

Chỉ thị @can cho phép hiển thị nội dung HTML có điều kiện dựa trên quyền của người dùng. Nó kiểm tra xem người dùng hiện tại có được phép thực hiện một hành động cụ thể hay không, qua đó tránh hiển thị các nút hoặc liên kết đến những hành động không được phép.

### #256. Làm thế nào để kiểm tra phân quyền trong controller bằng phương thức authorize?
**Mức độ:** `Mid-level`

Phương thức authorize có sẵn trong các controller sử dụng trait AuthorizesRequests. Nó nhận tên ability và tùy chọn model liên quan, sau đó tự động ném ra một AuthorizationException nếu người dùng không được phép, giúp đơn giản hóa việc xử lý từ chối truy cập.

### #257. Sự khác biệt chính giữa Gate::allows và Gate::denies là gì?
**Mức độ:** `Mid-level`

Gate::allows trả về true nếu người dùng được phép thực hiện hành động, trong khi Gate::denies trả về true nếu người dùng không được phép. Hai phương thức này là nghịch đảo logic của nhau và cho phép viết mã dễ đọc hơn tùy theo ngữ cảnh kiểm tra.

### #258. Làm thế nào để tự động đăng ký một Policy cho một model trong Laravel?
**Mức độ:** `Mid-level`

Laravel tự động phát hiện các Policy nếu chúng tuân theo quy ước đặt tên chuẩn: Policy phải nằm trong app/Policies và được đặt tên theo model rồi thêm Policy (ví dụ: PostPolicy cho model Post). Cũng có thể định nghĩa rõ ràng các liên kết trong mảng policies của AuthServiceProvider.

### #259. Lợi ích của việc dùng Policy thay vì Gate cho một model Eloquent là gì?
**Mức độ:** `Mid-level`

Policy nhóm tất cả các quyền của một model vào một class duy nhất, giúp việc bảo trì và kiểm thử dễ dàng hơn. Chúng được Laravel tự động phát hiện và cung cấp một cấu trúc có tổ chức với các phương thức chuẩn hóa cho mỗi hành động CRUD, khác với Gate vốn nằm rải rác trong AuthServiceProvider.

### #260. Làm thế nào để dùng middleware can để bảo vệ một route?
**Mức độ:** `Mid-level`

Middleware can được dùng trong định nghĩa route với cú pháp can:ability,model. Nó kiểm tra phân quyền trước khi thực thi controller và tự động trả về phản hồi 403 nếu người dùng không được phép. Đây là một giải pháp thay thế thực tế cho việc gọi authorize thủ công trong mỗi phương thức controller.

### #261. Phương thức Policy nào được gọi tự động cho hành động create?
**Mức độ:** `Mid-level`

Phương thức create được Laravel tự động gọi trong quá trình kiểm tra phân quyền khi tạo một model mới. Nó chỉ nhận người dùng đã xác thực làm đối số, khác với các phương thức update hoặc delete vốn cũng nhận instance của model liên quan.

### #262. Làm thế nào để cho phép quản trị viên bỏ qua tất cả các kiểm tra phân quyền?
**Mức độ:** `Mid-level`

Phương thức before trong một Policy hoặc Gate::before cho phép chặn tất cả các kiểm tra phân quyền. Bằng cách trả về true cho quản trị viên, quyền truy cập được cấp tự động mà không cần đánh giá các phương thức khác. Trả về null cho phép tiếp tục đến kiểm tra thông thường đối với những người không phải quản trị viên.

### #263. Làm thế nào để kiểm tra xem một người dùng có thể thực hiện nhiều hành động trong một lần kiểm tra?
**Mức độ:** `Mid-level`

Phương thức Gate::any cho phép kiểm tra xem người dùng có được phép thực hiện ít nhất một trong các hành động đã chỉ định hay không, trong khi Gate::none kiểm tra rằng họ không được phép thực hiện hành động nào. Các phương thức này nhận một mảng abilities và hữu ích cho các giao diện điều kiện phức tạp.

### #264. Làm thế nào để truyền các tham số bổ sung cho một Gate ngoài model?
**Mức độ:** `Mid-level`

Các tham số bổ sung có thể được truyền dưới dạng đối số phụ khi gọi Gate. Closure của Gate nhận chúng sau người dùng theo thứ tự được truyền. Tính năng này cho phép đặt các kiểm tra phân quyền vào ngữ cảnh tùy theo các điều kiện động.

### #265. Sự khác biệt giữa phương thức viewAny và view trong một Policy là gì?
**Mức độ:** `Mid-level`

Phương thức viewAny cho phép truy cập danh sách tài nguyên (index) và chỉ nhận người dùng vì không có model cụ thể nào liên quan. Phương thức view cho phép truy cập một tài nguyên cụ thể và do đó nhận người dùng cùng instance của model cần xem. Sự phân biệt này cho phép kiểm soát chi tiết các thao tác đọc khác nhau.

### #266. Làm thế nào để trả về một phản hồi phân quyền tùy chỉnh với thông báo lỗi cụ thể?
**Mức độ:** `Mid-level`

Các lớp Response::allow và Response::deny từ Illuminate\Auth\Access cho phép trả về các phản hồi phân quyền với thông báo tùy chỉnh. Response::deny chấp nhận một thông báo sẽ hiển thị cho người dùng, cho phép giải thích theo ngữ cảnh lý do quyền truy cập bị từ chối.

### #267. Làm thế nào để xử lý phân quyền cho người dùng chưa xác thực bằng Gate?
**Mức độ:** `Mid-level`

Theo mặc định, Gate trả về false cho người dùng chưa xác thực. Để cho phép khách (guest) truy cập, tham số người dùng phải được khai báo là nullable trong closure của Gate. Điều này cho phép viết logic có điều kiện tùy theo người dùng đã đăng nhập hay chưa.

### #268. Làm thế nào để kiểm thử một Policy một cách độc lập trong unit test của Laravel?
**Mức độ:** `Mid-level`

Có thể kiểm thử Policy bằng cách khởi tạo trực tiếp class Policy và gọi các phương thức của nó với các instance User và Model được mock hoặc tạo bằng factory. Cũng có thể dùng phương thức actingAs kết hợp với các assertion trên Gate::allows hoặc phương thức can của model User cho các bài kiểm thử tích hợp thực tế hơn.
