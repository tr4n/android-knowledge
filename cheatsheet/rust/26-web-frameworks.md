# 26. Web Frameworks

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#510** (`Senior`) — Web framework Rust nào được xây dựng trực tiếp trên tokio và tower, ưu tiên cách tiếp cận mô-đun dựa trên trait?
- **#511** (`Senior`) — Làm thế nào để định nghĩa một route GET với path parameter trong Axum?
- **#512** (`Senior`) — Đặc điểm nổi bật của mô hình thực thi của Actix-web so với các framework Rust khác là gì?
- **#513** (`Senior`) — Làm thế nào để chia sẻ application state giữa các handler trong Axum?
- **#514** (`Senior`) — Cú pháp của Rocket để định nghĩa một route với việc xác thực body JSON tự động là gì?
- **#515** (`Senior`) — Làm thế nào để triển khai một middleware logging trong Axum bằng cách sử dụng tower?
- **#516** (`Senior`) — Sự khác biệt chính giữa Extractor và FromRequest trong Axum là gì?
- **#517** (`Senior`) — Actix-web xử lý việc chia sẻ trạng thái có thể thay đổi giữa các request đồng thời như thế nào?
- **#518** (`Senior`) — Ưu điểm chính của Rocket liên quan đến việc xử lý lỗi request là gì?
- **#519** (`Senior`) — Làm thế nào để định nghĩa một nhóm route với tiền tố chung trong Axum?
- **#520** (`Senior`) — Actix-web sử dụng cách tiếp cận nào để cấu hình route thông qua macro?
- **#521** (`Senior`) — Làm thế nào để trả về một phản hồi JSON với mã trạng thái tùy chỉnh trong Axum?
- **#522** (`Senior`) — Rocket xử lý fairings (middleware) như thế nào so với tower trong Axum?
- **#523** (`Senior`) — Cách đúng để trích xuất query parameter trong Actix-web là gì?
- **#524** (`Senior`) — Làm thế nào để triển khai middleware xác thực trong Axum với rejection tùy chỉnh?
- **#525** (`Senior`) — Sự khác biệt giữa web::Path và web::Data trong Actix-web là gì?
- **#526** (`Senior`) — Axum xử lý các route có nhiều phương thức HTTP trên cùng một path như thế nào?
- **#527** (`Senior`) — Làm thế nào để xử lý các request multipart/form-data cho việc upload file trong Actix-web?
- **#528** (`Senior`) — Phương pháp tốt nhất để cấu hình CORS trong Axum là gì?
- **#529** (`Senior`) — Làm thế nào để định nghĩa một handler Axum trả về các kiểu response khác nhau dựa trên điều kiện?
- **#530** (`Senior`) — Phương pháp nào nên dùng cho WebSocket trong Axum?
- **#531** (`Senior`) — Làm thế nào để cấu trúc một ứng dụng Axum production với sự phân tách mối quan tâm?

---

## Câu hỏi & Câu trả lời nhanh

### #510. Web framework Rust nào được xây dựng trực tiếp trên tokio và tower, ưu tiên cách tiếp cận mô-đun dựa trên trait?
**Mức độ:** `Senior`

Axum được xây dựng trên tokio và tower, sử dụng hệ thống Service và Layer của tower cho middleware. Kiến trúc này mang lại khả năng kết hợp (composability) cao và tích hợp tự nhiên với hệ sinh thái tower (timeout, rate limiting, tracing). Axum tận dụng các trait của Rust để trích xuất dữ liệu và quản lý handler một cách type-safe.

### #511. Làm thế nào để định nghĩa một route GET với path parameter trong Axum?
**Mức độ:** `Senior`

Trong Axum, path parameter sử dụng cú pháp :param trong định nghĩa route và được trích xuất qua extractor Path<T>. Kiểu T phải triển khai Deserialize, cho phép trích xuất type-safe. Thứ tự của các extractor trong signature của handler quyết định cách dữ liệu được trích xuất từ request.

### #512. Đặc điểm nổi bật của mô hình thực thi của Actix-web so với các framework Rust khác là gì?
**Mức độ:** `Senior`

Actix-web sử dụng actor model trong đó mỗi worker là một actor độc lập với state riêng. Các request được xử lý bởi các actor giao tiếp qua các message bất đồng bộ. Mô hình này mang lại sự cô lập tuyệt vời và khả năng mở rộng theo chiều ngang một cách tự nhiên, mặc dù actor model không còn bắt buộc trong các phiên bản gần đây.

### #513. Làm thế nào để chia sẻ application state giữa các handler trong Axum?
**Mức độ:** `Senior`

Trong Axum, application state được chia sẻ qua Extension<T> hoặc State<T>. State<T> được ưa chuộng vì nó có kiểu rõ ràng và được trích xuất trực tiếp từ Router. Kiểu phải là Clone vì state được clone cho mỗi request. Đối với shared mutable state, dùng Arc<Mutex<T>> hoặc Arc<RwLock<T>> cho phép truy cập đồng thời an toàn.

### #514. Cú pháp của Rocket để định nghĩa một route với việc xác thực body JSON tự động là gì?
**Mức độ:** `Senior`

Rocket sử dụng các thuộc tính thủ tục như #[post] với kiểu Json<T> để tự động deserialize. Kiểu T phải derive Deserialize. Rocket thực hiện việc xác thực và trả về lỗi 400 nếu việc deserialize thất bại. Cách tiếp cận khai báo này làm cho mã rất dễ đọc và giảm boilerplate.

### #515. Làm thế nào để triển khai một middleware logging trong Axum bằng cách sử dụng tower?
**Mức độ:** `Senior`

Axum sử dụng hệ thống Layer của tower cho middleware. TraceLayer từ tower-http cung cấp logging HTTP toàn diện với các tracing span. Các layer được áp dụng thông qua phương thức layer() của Router và thực thi theo thứ tự ngược lại với thứ tự thêm vào (cái được thêm sau cùng sẽ thực thi đầu tiên đối với request đến).

### #516. Sự khác biệt chính giữa Extractor và FromRequest trong Axum là gì?
**Mức độ:** `Senior`

FromRequest và FromRequestParts là các trait định nghĩa extractor trong Axum. FromRequestParts trích xuất dữ liệu mà không tiêu thụ body (headers, path params), trong khi FromRequest có thể tiêu thụ toàn bộ body. Các extractor tiêu thụ body phải là các đối số cuối cùng của handler vì body chỉ có thể được đọc một lần.

### #517. Actix-web xử lý việc chia sẻ trạng thái có thể thay đổi giữa các request đồng thời như thế nào?
**Mức độ:** `Senior`

Actix-web sử dụng web::Data<T> để chia sẻ trạng thái. Đối với trạng thái có thể thay đổi, T thường là Arc<Mutex<State>> hoặc Arc<RwLock<State>>. web::Data được clone cho mỗi request, nhưng Arc bên dưới trỏ đến cùng một dữ liệu. RwLock được ưu tiên cho việc đọc thường xuyên vì nó cho phép nhiều reader đồng thời.

### #518. Ưu điểm chính của Rocket liên quan đến việc xử lý lỗi request là gì?
**Mức độ:** `Senior`

Rocket sử dụng Catcher để xử lý lỗi HTTP một cách tập trung. Catcher được định nghĩa với #[catch(code)] và cho phép tùy chỉnh phản hồi cho mỗi mã lỗi. Rocket cũng cung cấp các kiểu lỗi phong phú tích hợp với hệ thống kiểu của Rust để xử lý lỗi tại thời điểm biên dịch.

### #519. Làm thế nào để định nghĩa một nhóm route với tiền tố chung trong Axum?
**Mức độ:** `Senior`

Axum sử dụng phương thức nest() để tạo các sub-router với một tiền tố. Router lồng nhau kế thừa state của parent nếu tương thích. Cách tiếp cận này cho phép tổ chức mã theo mô-đun và giúp dễ dàng áp dụng middleware cụ thể cho một nhóm route thông qua layer() trên sub-router.

### #520. Actix-web sử dụng cách tiếp cận nào để cấu hình route thông qua macro?
**Mức độ:** `Senior`

Actix-web cung cấp các macro thuộc tính như #[get], #[post], v.v. để chú thích các handler. Các macro này tạo ra mã routing tại thời điểm biên dịch. Các route được trang trí sau đó được đăng ký thông qua App::new().service(handler). Cách tiếp cận này kết hợp khả năng đọc khai báo với hiệu năng của mã được tạo ra.

### #521. Làm thế nào để trả về một phản hồi JSON với mã trạng thái tùy chỉnh trong Axum?
**Mức độ:** `Senior`

Axum cho phép kết hợp StatusCode với Json<T> trong một tuple để tùy chỉnh phản hồi. Các tuple (StatusCode, Json<T>) triển khai IntoResponse. Cách tiếp cận này có thể kết hợp được: có thể thêm các header thông qua (StatusCode, [(HeaderName, HeaderValue)], Json<T>) để kiểm soát hoàn toàn phản hồi.

### #522. Rocket xử lý fairings (middleware) như thế nào so với tower trong Axum?
**Mức độ:** `Senior`

Rocket sử dụng Fairings là các callback cho các giai đoạn lifecycle khác nhau (launch, request, response). Khác với các layer tower bao bọc các service, fairings là các event hook. Fairings có thể sửa đổi request/response hoặc thực hiện hành động tại những thời điểm cụ thể như khi khởi động server.

### #523. Cách đúng để trích xuất query parameter trong Actix-web là gì?
**Mức độ:** `Senior`

Actix-web sử dụng web::Query<T> để trích xuất query parameter. Kiểu T phải triển khai Deserialize của serde. Các tham số được tự động giải mã từ query string. Nếu các tham số là tùy chọn, hãy dùng Option<T> cho các trường hoặc Query<Option<T>> cho toàn bộ extractor.

### #524. Làm thế nào để triển khai middleware xác thực trong Axum với rejection tùy chỉnh?
**Mức độ:** `Senior`

Cách tiếp cận được khuyến nghị là tạo một extractor tùy chỉnh triển khai FromRequestParts. Extractor này kiểm tra token trong headers và trả về user đã xác thực hoặc một kiểu lỗi tùy chỉnh triển khai IntoResponse. Cách tiếp cận type-safe này đảm bảo các route được bảo vệ luôn nhận được một user hợp lệ.

### #525. Sự khác biệt giữa web::Path và web::Data trong Actix-web là gì?
**Mức độ:** `Senior`

web::Path trích xuất các tham số URL (ví dụ: /users/{id}), trong khi web::Data trích xuất trạng thái ứng dụng dùng chung được cấu hình khi thiết lập ứng dụng. Path đặc thù cho mỗi request dựa trên URL, còn Data mang tính toàn cục cho ứng dụng và được chia sẻ trên tất cả các request.

### #526. Axum xử lý các route có nhiều phương thức HTTP trên cùng một path như thế nào?
**Mức độ:** `Senior`

Axum sử dụng MethodRouter để kết hợp nhiều phương thức trên cùng một path. Các phương thức có thể được nối chuỗi với .get(handler1).post(handler2) hoặc dùng method_router::on() cho các phương thức tùy chỉnh. Cách tiếp cận này tránh trùng lặp path và nhóm các handler của cùng một resource một cách logic.

### #527. Làm thế nào để xử lý các request multipart/form-data cho việc upload file trong Actix-web?
**Mức độ:** `Senior`

Actix-web sử dụng actix-multipart để xử lý upload. Multipart là một stream của các Field đại diện cho từng phần của form. Các file được đọc dần dần để tránh tải toàn bộ vào bộ nhớ. Việc cấu hình giới hạn kích thước rất quan trọng để ngăn chặn các cuộc tấn công từ chối dịch vụ.

### #528. Phương pháp tốt nhất để cấu hình CORS trong Axum là gì?
**Mức độ:** `Senior`

Axum sử dụng tower-http::cors::CorsLayer cho cấu hình CORS. Tower layer này được thêm vào qua .layer() và cho phép cấu hình các origin được phép, method, header và credentials. CorsLayer thường nên được thêm vào cuối cùng để được thực thi đầu tiên trên các request đến.

### #529. Làm thế nào để định nghĩa một handler Axum trả về các kiểu response khác nhau dựa trên điều kiện?
**Mức độ:** `Senior`

Axum cung cấp nhiều tùy chọn: sử dụng impl IntoResponse làm kiểu trả về cho phép trả về bất kỳ kiểu nào triển khai trait này. Đối với các kiểu khác nhau rõ ràng, Response<Body> hoặc axum::response::Response hợp nhất các response. Các enum tùy chỉnh triển khai IntoResponse cung cấp kiểu hóa tốt nhất.

### #530. Phương pháp nào nên dùng cho WebSocket trong Axum?
**Mức độ:** `Senior`

Axum cung cấp WebSocketUpgrade như một extractor cho phép nâng cấp kết nối HTTP lên WebSocket. Phương thức on_upgrade() nhận một closure async nhận WebSocket và xử lý giao tiếp hai chiều. tokio-tungstenite được sử dụng bên dưới cho giao thức WebSocket.

### #531. Làm thế nào để cấu trúc một ứng dụng Axum production với sự phân tách mối quan tâm?
**Mức độ:** `Senior`

Một kiến trúc được khuyến nghị tách routes (định nghĩa endpoint), handlers (logic HTTP), services (logic nghiệp vụ) và repositories (truy cập dữ liệu). Handler giữ gọn nhẹ và ủy thác cho services. State ứng dụng (DB pool, config) được inject qua State<AppState>. Các module tổ chức code theo domain chức năng.
