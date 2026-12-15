# 04. Cơ bản về Express.js

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#71** (`Junior`) — Express.js là gì?
- **#72** (`Junior`) — Làm thế nào để tạo một ứng dụng Express cơ bản?
- **#73** (`Junior`) — Phương thức nào định nghĩa một route GET trong Express?
- **#74** (`Junior`) — Middleware trong Express là gì?
- **#75** (`Junior`) — Làm thế nào để thêm một middleware toàn cục trong Express?
- **#76** (`Junior`) — Làm thế nào để truy cập các tham số route trong Express?
- **#77** (`Junior`) — Làm thế nào để truy cập query parameters trong Express?
- **#78** (`Junior`) — Middleware nào cần thiết để parse body JSON của request?
- **#79** (`Junior`) — Làm thế nào để gửi một response JSON trong Express?
- **#80** (`Junior`) — Làm thế nào để đặt một mã trạng thái HTTP tùy chỉnh?
- **#81** (`Junior`) — Sự khác biệt giữa app.use() và app.get() là gì?
- **#82** (`Junior`) — Làm thế nào để phục vụ file tĩnh trong Express?
- **#83** (`Junior`) — Vai trò của hàm next() trong một middleware là gì?
- **#84** (`Junior`) — Làm thế nào để xử lý lỗi trong Express?
- **#85** (`Junior`) — Làm thế nào để tổ chức các route trong các file riêng biệt?
- **#86** (`Junior`) — Phương thức nào cho phép parse dữ liệu form URL-encoded?
- **#87** (`Junior`) — Làm thế nào để định nghĩa nhiều phương thức HTTP trên cùng một route?
- **#88** (`Junior`) — Phương thức nào cho phép chuyển hướng một request đến URL khác?
- **#89** (`Junior`) — Làm thế nào để khởi động một server Express trên một port cụ thể?
- **#90** (`Junior`) — Trong MVVM với Express, trách nhiệm chính của controller là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #71. Express.js là gì?
**Mức độ:** `Junior`

Express.js là một web framework tối giản và linh hoạt dành cho Node.js, cung cấp các tính năng mạnh mẽ để xây dựng ứng dụng web và API. Nó đơn giản hóa việc routing, middleware và xử lý request/response HTTP so với Node.js thuần. Express đã trở thành tiêu chuẩn thực tế cho các ứng dụng web Node.js nhờ sự đơn giản và hiệu năng của nó.

### #72. Làm thế nào để tạo một ứng dụng Express cơ bản?
**Mức độ:** `Junior`

Tạo một ứng dụng Express yêu cầu import module express rồi gọi hàm express() để khởi tạo ứng dụng. Instance này cung cấp tất cả các phương thức cần thiết để định nghĩa route, middleware và khởi động server. Đây là bước đầu tiên của bất kỳ ứng dụng Express nào.

### #73. Phương thức nào định nghĩa một route GET trong Express?
**Mức độ:** `Junior`

Phương thức app.get() được dùng để định nghĩa một route phản hồi các request HTTP GET. Nó nhận hai tham số: đường dẫn route và một hàm callback xử lý request và gửi response. Phương thức này là nền tảng để tạo các endpoint REST.

### #74. Middleware trong Express là gì?
**Mức độ:** `Junior`

Middleware là một hàm có quyền truy cập vào đối tượng request (req), response (res) và hàm next() trong chu trình request-response. Middleware có thể thực thi mã, sửa đổi đối tượng req/res, kết thúc chu trình request-response hoặc gọi middleware tiếp theo. Chúng rất cần thiết để bổ sung các tính năng như xác thực, logging hoặc parsing.

### #75. Làm thế nào để thêm một middleware toàn cục trong Express?
**Mức độ:** `Junior`

Phương thức app.use() cho phép đăng ký một middleware sẽ được thực thi cho mọi request đến, bất kể đường dẫn hay phương thức HTTP. Điều này lý tưởng cho các mối quan tâm xuyên suốt như logging, parsing JSON hoặc xử lý CORS. Thứ tự đăng ký middleware rất quan trọng vì chúng được thực thi tuần tự.

### #76. Làm thế nào để truy cập các tham số route trong Express?
**Mức độ:** `Junior`

Các tham số route được định nghĩa bằng dấu hai chấm (như /users/:id) có thể truy cập qua đối tượng req.params. Express tự động trích xuất các giá trị này từ URL và cung cấp dưới dạng đối tượng. Ví dụ, với /users/123, req.params.id sẽ chứa giá trị 123. Điều này rất cần thiết để tạo các route động.

### #77. Làm thế nào để truy cập query parameters trong Express?
**Mức độ:** `Junior`

Query parameters (như ?name=John&age=30) có thể truy cập qua đối tượng req.query. Express tự động parse query string của URL và tạo một đối tượng JavaScript với các cặp key-value. Ví dụ, với /search?term=express, req.query.term sẽ chứa giá trị express. Điều này thường được dùng cho phân trang, bộ lọc và tìm kiếm.

### #78. Middleware nào cần thiết để parse body JSON của request?
**Mức độ:** `Junior`

Middleware express.json() được tích hợp sẵn trong Express và cho phép parse tự động các request có Content-Type application/json. Nó chuyển body JSON thành một đối tượng JavaScript truy cập được qua req.body. Middleware này rất cần thiết để tạo các REST API nhận dữ liệu JSON. Nó phải được đăng ký trước các route sử dụng nó.

### #79. Làm thế nào để gửi một response JSON trong Express?
**Mức độ:** `Junior`

Phương thức res.json() gửi một response JSON đến client. Nó tự động chuyển đổi đối tượng JavaScript thành JSON, đặt header Content-Type thành application/json và gửi response. Đây là phương thức tiêu chuẩn cho các REST API. Nó kết thúc chu trình request-response, vì vậy không nên thực thi mã nào sau đó.

### #80. Làm thế nào để đặt một mã trạng thái HTTP tùy chỉnh?
**Mức độ:** `Junior`

Phương thức res.status() cho phép đặt mã trạng thái HTTP của response. Nó có thể nối chuỗi, cho phép dùng cùng các phương thức khác như json() hoặc send(). Ví dụ, res.status(201).json() gửi một response JSON với mã 201 Created. Việc sử dụng các mã HTTP phù hợp là một best practice của REST.

### #81. Sự khác biệt giữa app.use() và app.get() là gì?
**Mức độ:** `Junior`

app.use() đăng ký một middleware thực thi cho tất cả các phương thức HTTP (GET, POST, PUT, v.v.) trên đường dẫn được chỉ định, trong khi app.get() định nghĩa một route chỉ phản hồi các request GET. app.use() thường được dùng cho các middleware xuyên suốt như parsing hoặc xác thực, còn app.get() định nghĩa các endpoint REST cụ thể.

### #82. Làm thế nào để phục vụ file tĩnh trong Express?
**Mức độ:** `Junior`

Middleware express.static() cho phép phục vụ các file tĩnh (HTML, CSS, JavaScript, hình ảnh) từ một thư mục được chỉ định. Express sẽ tự động xử lý các request đến những file này mà không cần route thủ công. Ví dụ, express.static('public') sẽ phục vụ tất cả file trong thư mục public. Điều này rất cần thiết để tạo các ứng dụng web hoàn chỉnh.

### #83. Vai trò của hàm next() trong một middleware là gì?
**Mức độ:** `Junior`

Hàm next() chuyển quyền điều khiển sang middleware tiếp theo trong stack. Nếu next() không được gọi, chuỗi middleware dừng lại và request bị treo. Gọi next(error) với một tham số sẽ chuyển trực tiếp đến trình xử lý lỗi. Điều này rất quan trọng cho luồng ứng dụng và cho phép kết hợp các middleware mô-đun.

### #84. Làm thế nào để xử lý lỗi trong Express?
**Mức độ:** `Junior`

Express sử dụng các middleware xử lý lỗi đặc biệt nhận 4 tham số (err, req, res, next). Các middleware này phải được định nghĩa sau tất cả các route và middleware thông thường. Khi next(error) được gọi hoặc một lỗi được ném ra, Express bỏ qua tất cả middleware thông thường và chuyển trực tiếp đến middleware lỗi. Đây là cơ chế xử lý lỗi tập trung.

### #85. Làm thế nào để tổ chức các route trong các file riêng biệt?
**Mức độ:** `Junior`

Express Router cho phép tạo các route handler mô-đun. Tạo một router với express.Router(), định nghĩa các route trên đó, rồi gắn nó vào ứng dụng chính bằng app.use(). Ví dụ, tạo một file users.routes.js với một Router, sau đó import và gắn nó bằng app.use('/users', usersRouter). Điều này cho phép kiến trúc mô-đun và dễ bảo trì.

### #86. Phương thức nào cho phép parse dữ liệu form URL-encoded?
**Mức độ:** `Junior`

Middleware express.urlencoded() parse các request có Content-Type application/x-www-form-urlencoded, thường được gửi bởi các form HTML. Tùy chọn extended: true sử dụng thư viện qs để parse các đối tượng phức tạp, trong khi false sử dụng querystring. Dữ liệu đã parse có sẵn trong req.body. Điều này rất cần thiết để xử lý việc gửi form truyền thống.

### #87. Làm thế nào để định nghĩa nhiều phương thức HTTP trên cùng một route?
**Mức độ:** `Junior`

Phương thức app.route() cho phép nối chuỗi nhiều phương thức HTTP trên cùng một đường dẫn. Ví dụ, app.route('/users').get(handler1).post(handler2).put(handler3). Điều này tránh lặp lại đường dẫn và cải thiện khả năng đọc của mã. Đây là một best practice để tổ chức các endpoint REST chia sẻ cùng đường dẫn nhưng khác nhau về phương thức HTTP.

### #88. Phương thức nào cho phép chuyển hướng một request đến URL khác?
**Mức độ:** `Junior`

Phương thức res.redirect() gửi một response chuyển hướng HTTP (mặc định là 302 Found) đến URL được chỉ định. Bạn cũng có thể chỉ định mã trạng thái: res.redirect(301, '/new-url') cho một chuyển hướng vĩnh viễn. Trình duyệt sẽ tự động tạo một request mới đến URL đích. Điều này hữu ích sau một thao tác POST hoặc để xử lý các URL cũ.

### #89. Làm thế nào để khởi động một server Express trên một port cụ thể?
**Mức độ:** `Junior`

Phương thức app.listen() khởi động server HTTP và lắng nghe các kết nối trên port được chỉ định. Nó nhận một callback tùy chọn được thực thi khi server khởi động. Ví dụ, app.listen(3000, () => console.log('Server started')). Phương thức này trả về một đối tượng http.Server có thể được dùng để quản lý các kết nối hoặc dừng server.

### #90. Trong MVVM với Express, trách nhiệm chính của controller là gì?
**Mức độ:** `Junior`

Trong kiến trúc MVVM/MVC với Express, controller là các wrapper mỏng nhận các request HTTP, trích xuất dữ liệu (params, query, body), gọi các service nghiệp vụ phù hợp và định dạng các response HTTP. Chúng KHÔNG nên chứa logic nghiệp vụ hoặc truy cập trực tiếp vào cơ sở dữ liệu. Điều này thúc đẩy việc tách biệt các mối quan tâm và khả năng kiểm thử.
