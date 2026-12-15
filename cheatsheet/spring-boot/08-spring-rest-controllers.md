# 08. Spring REST Controllers

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#132** (`Mid-level`) — Sự khác biệt chính giữa @RestController và @Controller là gì?
- **#133** (`Mid-level`) — Vai trò của annotation @RequestBody trong một phương thức REST là gì?
- **#134** (`Mid-level`) — Một handler khai báo @RequestParam String status mà không có thuộc tính nào khác. Điều gì xảy ra khi yêu cầu không có tham số status?
- **#135** (`Mid-level`) — Làm thế nào để trích xuất một biến đường dẫn từ URL trong Spring REST?
- **#136** (`Mid-level`) — Lợi ích của việc dùng ResponseEntity<T> thay vì trả về trực tiếp một đối tượng là gì?
- **#137** (`Mid-level`) — Nên dùng phương thức HTTP nào để tạo một tài nguyên mới trong REST API?
- **#138** (`Mid-level`) — Nên trả về trạng thái HTTP nào khi một tài nguyên được tạo thành công?
- **#139** (`Mid-level`) — Nên dùng annotation nào để xử lý ngoại lệ một cách toàn cục trong REST API?
- **#140** (`Mid-level`) — Nên trả về trạng thái HTTP nào cho một tài nguyên không tìm thấy?
- **#141** (`Mid-level`) — Làm thế nào để tự động xác thực một @RequestBody với Spring?
- **#142** (`Mid-level`) — Sự khác biệt giữa PUT và PATCH trong REST là gì?
- **#143** (`Mid-level`) — Nên trả về trạng thái HTTP nào sau khi xóa thành công mà không có phần thân phản hồi?
- **#144** (`Mid-level`) — Làm thế nào để chỉ ra rằng một endpoint tiêu thụ JSON trong Spring REST?
- **#145** (`Mid-level`) — Một @GetMapping khai báo produces = MediaType.APPLICATION_JSON_VALUE. Spring xử lý thế nào với một yêu cầu gửi kèm Accept: application/xml?
- **#146** (`Mid-level`) — Lớp nào của Spring biểu diễn phần thân lỗi theo RFC 9457 cho một REST API?
- **#147** (`Mid-level`) — Thiết kế URI nào tuân theo thực tiễn REST phổ biến để liệt kê người dùng?
- **#148** (`Mid-level`) — Làm thế nào để bật CORS toàn cục trong Spring Boot để cho phép các yêu cầu từ frontend?
- **#149** (`Mid-level`) — Vai trò của annotation @CrossOrigin trên một REST controller là gì?
- **#150** (`Mid-level`) — HATEOAS là gì trong ngữ cảnh của Spring REST API?
- **#151** (`Mid-level`) — Sau khi một yêu cầu POST tạo ra một đơn hàng, lời gọi nào trả về 201 kèm header Location?

---

## Câu hỏi & Câu trả lời nhanh

### #132. Sự khác biệt chính giữa @RestController và @Controller là gì?
**Mức độ:** `Mid-level`

@RestController là một annotation tổng hợp kết hợp @Controller và @ResponseBody. Điều này có nghĩa là tất cả các phương thức trong @RestController tự động trả về dữ liệu được tuần tự hóa (JSON/XML) thay vì phân giải một view. @RestController lý tưởng để tạo REST API, trong khi @Controller được dùng cho các ứng dụng web truyền thống với view HTML.

### #133. Vai trò của annotation @RequestBody trong một phương thức REST là gì?
**Mức độ:** `Mid-level`

@RequestBody yêu cầu Spring giải tuần tự hóa phần thân của yêu cầu HTTP (thường là JSON hoặc XML) thành một đối tượng Java. Spring sử dụng một HttpMessageConverter (như Jackson cho JSON) để thực hiện chuyển đổi này tự động. Điều này rất cần thiết để nhận dữ liệu phức tạp trong các yêu cầu POST hoặc PUT.

### #134. Một handler khai báo @RequestParam String status mà không có thuộc tính nào khác. Điều gì xảy ra khi yêu cầu không có tham số status?
**Mức độ:** `Mid-level`

@RequestParam mặc định là bắt buộc. Khi thiếu tham số, Spring ném ra MissingServletRequestParameterException, và cơ chế xử lý ngoại lệ mặc định chuyển nó thành 400 Bad Request trước khi phương thức chạy. Để biến tham số thành tùy chọn, hãy đặt required = false, cung cấp defaultValue, hoặc khai báo tham số dưới dạng Optional.

### #135. Làm thế nào để trích xuất một biến đường dẫn từ URL trong Spring REST?
**Mức độ:** `Mid-level`

@PathVariable trích xuất các biến trực tiếp từ đường dẫn URL. Ví dụ, trong URL /users/123, số 123 có thể được trích xuất bằng cách định nghĩa một placeholder trong dấu ngoặc nhọn ở mapping và đánh annotation cho tham số phương thức. Điều này khác với @RequestParam vốn trích xuất các query parameter như /users?id=123. Biến đường dẫn lý tưởng để xác định rõ ràng các tài nguyên REST và tuân theo nguyên tắc URL dễ đọc.

### #136. Lợi ích của việc dùng ResponseEntity<T> thay vì trả về trực tiếp một đối tượng là gì?
**Mức độ:** `Mid-level`

ResponseEntity cho phép handler quyết định mã trạng thái, header và phần thân phản hồi lúc runtime, ví dụ một trạng thái khác nhau tùy theo tài nguyên có tồn tại hay không. Một giá trị trả về thông thường dùng 200 OK, trừ khi phương thức có @ResponseStatus, vốn là tĩnh. Trong cả hai trường hợp, việc tuần tự hóa đều đi qua cùng một HttpMessageConverter, nên không có lợi ích nào về hiệu suất hay xác thực.

### #137. Nên dùng phương thức HTTP nào để tạo một tài nguyên mới trong REST API?
**Mức độ:** `Mid-level`

POST là phương thức tiêu chuẩn để tạo một tài nguyên khi server gán định danh cho nó. Nó không idempotent: gửi cùng một yêu cầu POST hai lần sẽ tạo ra hai tài nguyên. PUT cũng có thể tạo một tài nguyên, nhưng chỉ khi client đã biết URI đầy đủ của nó, điều này ít phổ biến hơn. Vì vậy, POST là lựa chọn tự nhiên khi server sinh ra ID.

### #138. Nên trả về trạng thái HTTP nào khi một tài nguyên được tạo thành công?
**Mức độ:** `Mid-level`

201 Created là trạng thái HTTP phù hợp cho việc tạo thành công. Nó cho biết yêu cầu đã thành công và một tài nguyên mới đã được tạo. Thực hành tốt nhất là kèm theo header Location chứa URI của tài nguyên đã tạo, và tùy chọn trả về tài nguyên trong phần thân phản hồi. Trả về 200 OK vẫn hoạt động nhưng không truyền đạt rõ ràng rằng đã có một việc tạo mới xảy ra.

### #139. Nên dùng annotation nào để xử lý ngoại lệ một cách toàn cục trong REST API?
**Mức độ:** `Mid-level`

@RestControllerAdvice là một annotation chuyên dụng để xử lý ngoại lệ một cách toàn cục trong REST API. Đó là sự kết hợp của @ControllerAdvice và @ResponseBody. Nó cho phép tập trung hóa việc xử lý lỗi bằng các phương thức @ExceptionHandler, từ đó tránh việc trùng lặp mã trong mỗi controller. Nó tự động trả về các phản hồi JSON/XML.

### #140. Nên trả về trạng thái HTTP nào cho một tài nguyên không tìm thấy?
**Mức độ:** `Mid-level`

404 Not Found là trạng thái HTTP tiêu chuẩn để cho biết một tài nguyên được yêu cầu không tồn tại. Đó là lỗi phía client (4xx) vì URI hợp lệ nhưng tài nguyên không có. Trong Spring, người ta thường ném một ngoại lệ tùy chỉnh (như ResourceNotFoundException) trong service, sau đó ánh xạ nó thành 404 trong một @RestControllerAdvice với @ExceptionHandler.

### #141. Làm thế nào để tự động xác thực một @RequestBody với Spring?
**Mức độ:** `Mid-level`

Thêm @Valid trước @RequestBody kích hoạt việc xác thực tự động dựa trên các annotation Bean Validation (như @NotNull, @Size, @Email) có trong lớp DTO. Khi có lỗi, Spring ném ra một MethodArgumentNotValidException có thể được bắt trong @RestControllerAdvice để trả về một thông báo lỗi tùy chỉnh với trạng thái 400 Bad Request. Điều này tránh việc xác thực thủ công từng trường trong controller và tập trung hóa các quy tắc nghiệp vụ trong DTO, từ đó cải thiện khả năng bảo trì.

### #142. Sự khác biệt giữa PUT và PATCH trong REST là gì?
**Mức độ:** `Mid-level`

PUT gửi một biểu diễn đầy đủ để thay thế tài nguyên, nên các trường bị bỏ qua thường bị đặt lại. PATCH chỉ gửi các thay đổi. HTTP định nghĩa PUT là idempotent: lặp lại cùng một yêu cầu sẽ để lại cùng một trạng thái. PATCH không idempotent theo định nghĩa, dù một cách triển khai có thể làm cho nó như vậy. PATCH phù hợp với các client chỉ cập nhật một vài trường.

### #143. Nên trả về trạng thái HTTP nào sau khi xóa thành công mà không có phần thân phản hồi?
**Mức độ:** `Mid-level`

204 No Content là trạng thái phù hợp cho việc xóa thành công mà không có nội dung để trả về. Nó cho biết yêu cầu đã thành công nhưng không có biểu diễn nào để gửi trong phần thân phản hồi. Một cách khác, 200 OK có thể được dùng nếu một thông báo xác nhận được trả về trong phần thân. 204 được ưa chuộng để tuân thủ các quy ước REST và tiết kiệm băng thông.

### #144. Làm thế nào để chỉ ra rằng một endpoint tiêu thụ JSON trong Spring REST?
**Mức độ:** `Mid-level`

Thuộc tính consumes của @RequestMapping và các biến thể của nó thu hẹp mapping lại cho những yêu cầu có Content-Type khớp. Với consumes = MediaType.APPLICATION_JSON_VALUE, một yêu cầu gửi dưới dạng XML hoặc văn bản thuần sẽ nhận 415 Unsupported Media Type trước khi phương thức chạy, nên không có converter nào cố đọc một phần thân mà nó không thể phân tích.

### #145. Một @GetMapping khai báo produces = MediaType.APPLICATION_JSON_VALUE. Spring xử lý thế nào với một yêu cầu gửi kèm Accept: application/xml?
**Mức độ:** `Mid-level`

produces thu hẹp mapping lại cho những yêu cầu có header Accept tương thích với các media type được liệt kê. Khi không có kiểu nào có thể tạo ra khớp, Spring ném ra HttpMediaTypeNotAcceptableException, được ánh xạ thành 406 Not Acceptable, và handler không bao giờ chạy. 415 là mã trạng thái dành cho Content-Type không thỏa điều kiện consumes.

### #146. Lớp nào của Spring biểu diễn phần thân lỗi theo RFC 9457 cho một REST API?
**Mức độ:** `Mid-level`

ProblemDetail, được thêm vào trong Spring Framework 6.0, mô hình hóa định dạng RFC 9457, vốn đã thay thế RFC 7807. Bạn có thể trả về nó từ bất kỳ @ExceptionHandler nào. Đối với các ngoại lệ riêng của Spring MVC, hãy kế thừa ResponseEntityExceptionHandler hoặc đặt spring.mvc.problemdetails.enabled=true trong Spring Boot. ErrorAttributes chỉ cung cấp nội dung cho phản hồi /error mặc định của Boot.

### #147. Thiết kế URI nào tuân theo thực tiễn REST phổ biến để liệt kê người dùng?
**Mức độ:** `Mid-level`

Các URIs REST đặt tên cho tài nguyên, thường bằng danh từ số nhiều như /api/users, và để hành động cho phương thức HTTP. Động từ trong đường dẫn lặp lại điều mà phương thức đã nói, và việc đọc dữ liệu qua POST làm mất tính an toàn (safe) và khả năng cache của GET. Cách viết hoa thường, chẳng hạn kebab-case, là quy ước của nhóm chứ không phải quy tắc của REST.

### #148. Làm thế nào để bật CORS toàn cục trong Spring Boot để cho phép các yêu cầu từ frontend?
**Mức độ:** `Mid-level`

Tạo một lớp @Configuration với một bean WebMvcConfigurer ghi đè addCorsMappings() cho phép cấu hình CORS toàn cục. Bạn có thể chỉ định các origin được phép (allowedOrigins), các phương thức HTTP (allowedMethods), các header (allowedHeaders) và thông tin xác thực (allowCredentials). Điều này tránh việc lặp lại @CrossOrigin trên mỗi controller và tập trung hóa cấu hình bảo mật.

### #149. Vai trò của annotation @CrossOrigin trên một REST controller là gì?
**Mức độ:** `Mid-level`

@CrossOrigin cấu hình CORS (Cross-Origin Resource Sharing) ở cấp controller hoặc một phương thức cụ thể. Theo mặc định, trình duyệt chặn các yêu cầu AJAX khác nguồn gốc (cross-origin) vì lý do bảo mật. @CrossOrigin cho phép một cách rõ ràng một số origin (tên miền) truy cập API. Bạn có thể chỉ định các origin, phương thức HTTP và header được phép ngay trong annotation.

### #150. HATEOAS là gì trong ngữ cảnh của Spring REST API?
**Mức độ:** `Mid-level`

HATEOAS (Hypermedia As The Engine Of Application State) là một nguyên tắc REST trong đó các phản hồi bao gồm các liên kết siêu văn bản đến những hành động có thể thực hiện. Spring HATEOAS cung cấp các lớp như EntityModel và CollectionModel để thêm liên kết (_links) vào tài nguyên. Điều này cho phép client khám phá API một cách động mà không cần tài liệu bên ngoài, từ đó cải thiện khả năng phát triển và sự tách rời (decoupling).

### #151. Sau khi một yêu cầu POST tạo ra một đơn hàng, lời gọi nào trả về 201 kèm header Location?
**Mức độ:** `Mid-level`

ResponseEntity.created(uri) đặt 201 Created và header Location trong một lần gọi, đây là phản hồi đặc trưng (idiomatic) cho một thao tác tạo thành công. URI thường được tạo bằng ServletUriComponentsBuilder.fromCurrentRequest(). ok(), accepted() và noContent() cũng có thể mang header Location, nhưng chúng gửi lần lượt 200, 202 và 204.
