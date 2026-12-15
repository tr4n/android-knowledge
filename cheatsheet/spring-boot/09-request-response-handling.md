# 09. Request & Response Handling

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#152** (`Mid-level`) — Annotation nào cho phép trích xuất một giá trị từ HTTP header trong controller Spring MVC?
- **#153** (`Mid-level`) — Làm thế nào để lấy giá trị của một cookie tên 'sessionId' trong một phương thức controller?
- **#154** (`Mid-level`) — Tại sao việc inject trực tiếp HttpServletRequest vào một phương thức controller lại kém tối ưu hơn so với sử dụng các annotation Spring MVC?
- **#155** (`Mid-level`) — Interface nào cho phép chặn các request HTTP trước khi chúng đến controller trong Spring MVC?
- **#156** (`Mid-level`) — Làm thế nào để đăng ký một interceptor tùy chỉnh trong ứng dụng Spring MVC?
- **#157** (`Mid-level`) — Sự khác biệt chính giữa Filter (Servlet API) và HandlerInterceptor (Spring MVC) là gì?
- **#158** (`Mid-level`) — Điều gì xảy ra nếu phương thức preHandle của một HandlerInterceptor trả về false?
- **#159** (`Mid-level`) — Vai trò của HttpMessageConverter trong Spring MVC là gì?
- **#160** (`Mid-level`) — Spring MVC xác định định dạng phản hồi phù hợp (JSON, XML, v.v.) cho một request như thế nào?
- **#161** (`Mid-level`) — Interface Spring nào cho phép xử lý việc upload file trong controller?
- **#162** (`Mid-level`) — Những thuộc tính Spring Boot nào cho phép giới hạn kích thước tối đa của các file được upload?
- **#163** (`Mid-level`) — Lợi ích chính của việc gọi một phương thức service @Async từ controller cho một tác vụ phụ chậm như gửi email là gì?
- **#164** (`Mid-level`) — Kiểu trả về nào cho phép controller Spring MVC xử lý một request một cách bất đồng bộ trong khi vẫn giữ quyền kiểm soát phản hồi?
- **#165** (`Mid-level`) — Spring MVC tự động xử lý một controller trả về CompletableFuture<ResponseEntity<T>> như thế nào?
- **#166** (`Mid-level`) — Vòng đời của một bean được chú thích @Scope("request") trong ứng dụng Spring MVC là gì?
- **#167** (`Mid-level`) — Interface nào cho phép tạo một resolver tùy chỉnh để inject các đối tượng custom vào tham số phương thức controller?
- **#168** (`Mid-level`) — Sự khác biệt giữa postHandle và afterCompletion trong một HandlerInterceptor là gì?
- **#169** (`Mid-level`) — Làm thế nào để tùy chỉnh toàn cục tất cả các phản hồi HTTP trước khi chúng được tuần tự hóa trong REST API Spring?
- **#170** (`Mid-level`) — Khi nào nên dùng RequestBodyAdvice thay vì HandlerInterceptor để xử lý dữ liệu đến?
- **#171** (`Mid-level`) — Làm thế nào để thiết lập timeout mặc định cho tất cả các request bất đồng bộ (DeferredResult, Callable, CompletableFuture) trong một ứng dụng Spring Boot MVC?

---

## Câu hỏi & Câu trả lời nhanh

### #152. Annotation nào cho phép trích xuất một giá trị từ HTTP header trong controller Spring MVC?
**Mức độ:** `Mid-level`

@RequestHeader cho phép trích xuất các giá trị từ HTTP header của request đến. Annotation này tự động bind giá trị của một header cụ thể vào một tham số phương thức. Nó hỗ trợ chuyển đổi kiểu và có thể được làm tùy chọn với required=false. Hữu ích để trích xuất token xác thực, thông tin tracking hoặc tùy chọn của client như Accept-Language.

### #153. Làm thế nào để lấy giá trị của một cookie tên 'sessionId' trong một phương thức controller?
**Mức độ:** `Mid-level`

@CookieValue cho phép trích xuất giá trị của một cookie HTTP cụ thể và bind nó vào một tham số phương thức. Annotation chấp nhận tên cookie làm tham số và hỗ trợ chuyển đổi kiểu tự động. Nó cũng có thể được đánh dấu là tùy chọn với required=false. Thường được dùng cho định danh phiên, tùy chọn người dùng hoặc token tracking analytics.

### #154. Tại sao việc inject trực tiếp HttpServletRequest vào một phương thức controller lại kém tối ưu hơn so với sử dụng các annotation Spring MVC?
**Mức độ:** `Mid-level`

Các annotation như @RequestParam, @RequestHeader hoặc @PathVariable khai báo những gì phương thức cần và để Spring chuyển đổi giá trị sang kiểu đích, đồng thời báo lỗi khi thiếu giá trị. Đọc HttpServletRequest thủ công đồng nghĩa với việc parsing và chuyển đổi thủ công, và các bài kiểm thử phải dựng một request giả thay vì truyền các giá trị thông thường.

### #155. Interface nào cho phép chặn các request HTTP trước khi chúng đến controller trong Spring MVC?
**Mức độ:** `Mid-level`

HandlerInterceptor cho phép chặn các request tại ba thời điểm quan trọng: trước khi controller xử lý (preHandle), sau khi xử lý nhưng trước khi render view (postHandle), và sau khi render hoàn tất (afterCompletion). Interface này dành riêng cho Spring MVC và tích hợp với DispatcherServlet.

### #156. Làm thế nào để đăng ký một interceptor tùy chỉnh trong ứng dụng Spring MVC?
**Mức độ:** `Mid-level`

Triển khai WebMvcConfigurer và override addInterceptors cho phép đăng ký các interceptor tùy chỉnh. Cách tiếp cận này tránh việc kế thừa WebMvcConfigurationSupport, vốn sẽ vô hiệu hóa auto-configuration của Spring Boot. Có thể chỉ định các path pattern để giới hạn việc chặn ở một số URL nhất định.

### #157. Sự khác biệt chính giữa Filter (Servlet API) và HandlerInterceptor (Spring MVC) là gì?
**Mức độ:** `Mid-level`

Filter thuộc Servlet API và chạy bao quanh DispatcherServlet, trước khi bất kỳ handler nào được chọn, nên nó có thể bọc hoặc thay thế request nhưng không biết controller đích. HandlerInterceptor chạy bên trong Spring MVC sau khi mapping handler và nhận được handler. Filter phù hợp với bảo mật và encoding, interceptor phù hợp với logic cần biết đến handler.

### #158. Điều gì xảy ra nếu phương thức preHandle của một HandlerInterceptor trả về false?
**Mức độ:** `Mid-level`

Trả về false trong preHandle sẽ làm gián đoạn chuỗi thực thi: controller sẽ không được gọi và các interceptor khác sẽ không được thực thi. Điều này cho phép triển khai kiểm soát truy cập hoặc xác thực sơ bộ. Quan trọng là phải thiết lập một phản hồi HTTP phù hợp trước khi trả về false để thông báo cho client.

### #159. Vai trò của HttpMessageConverter trong Spring MVC là gì?
**Mức độ:** `Mid-level`

HttpMessageConverter chuyển đổi nội dung của request HTTP thành đối tượng Java (@RequestBody) và đối tượng Java thành nội dung của response HTTP (@ResponseBody). Spring cung cấp các converter mặc định cho JSON (Jackson), XML, văn bản và form. Có thể tạo các converter tùy chỉnh cho các định dạng cụ thể hoặc để tùy chỉnh việc tuần tự hóa.

### #160. Spring MVC xác định định dạng phản hồi phù hợp (JSON, XML, v.v.) cho một request như thế nào?
**Mức độ:** `Mid-level`

Spring MVC chọn định dạng thông qua thương lượng nội dung: mặc định ContentNegotiationManager đọc header Accept, sau đó chọn một HttpMessageConverter có khả năng ghi giá trị trả về theo media type đó. Có thể bật chiến lược dựa trên tham số query; thương lượng theo phần mở rộng đường dẫn đã bị loại bỏ trong Spring Framework 7. Các chiến lược được cấu hình thông qua WebMvcConfigurer.

### #161. Interface Spring nào cho phép xử lý việc upload file trong controller?
**Mức độ:** `Mid-level`

MultipartFile là interface của Spring để xử lý các file được upload qua request multipart/form-data. Nó cung cấp các phương thức để truy cập tên file, kiểu MIME, kích thước và nội dung qua getBytes hoặc getInputStream. Nên xác thực kích thước và loại file để ngăn các cuộc tấn công từ chối dịch vụ hoặc việc chèn nội dung độc hại. Sử dụng transferTo để lưu file một cách hiệu quả vào hệ thống tập tin.

### #162. Những thuộc tính Spring Boot nào cho phép giới hạn kích thước tối đa của các file được upload?
**Mức độ:** `Mid-level`

spring.servlet.multipart.max-file-size giới hạn kích thước của một file riêng lẻ, trong khi spring.servlet.multipart.max-request-size giới hạn tổng kích thước của request multipart bao gồm tất cả các file và dữ liệu form. Những giới hạn này bảo vệ chống lại các cuộc tấn công từ chối dịch vụ và tình trạng đầy ổ đĩa. Giá trị mặc định lần lượt là 1MB và 10MB.

### #163. Lợi ích chính của việc gọi một phương thức service @Async từ controller cho một tác vụ phụ chậm như gửi email là gì?
**Mức độ:** `Mid-level`

@Async chuyển lời gọi cho một task executor, nhờ đó controller trả về ngay thay vì phải chờ công việc chậm. Bản thân công việc không nhanh hơn, nó vẫn chiếm một thread từ một pool khác, và cả transaction của bên gọi lẫn cơ chế thử lại đều không được chuyển sang nó. Cần có @EnableAsync để annotation có hiệu lực.

### #164. Kiểu trả về nào cho phép controller Spring MVC xử lý một request một cách bất đồng bộ trong khi vẫn giữ quyền kiểm soát phản hồi?
**Mức độ:** `Mid-level`

DeferredResult cho phép controller trả về ngay lập tức và giải phóng thread HTTP, đồng thời hoãn việc tạo phản hồi đến một thời điểm sau thông qua setResult. Điều này hữu ích cho các kiến trúc hướng sự kiện như push notification, tích hợp với các hệ thống messaging bất đồng bộ như Kafka hoặc RabbitMQ. DeferredResult cũng hỗ trợ timeout và callback lỗi thông qua onTimeout và onCompletion. Không giống @Async, controller giữ toàn quyền kiểm soát về thời điểm và cách thức phản hồi được tạo ra.

### #165. Spring MVC tự động xử lý một controller trả về CompletableFuture<ResponseEntity<T>> như thế nào?
**Mức độ:** `Mid-level`

Spring MVC nhận diện CompletableFuture là một giá trị trả về bất đồng bộ: nó khởi động xử lý bất đồng bộ, giải phóng thread servlet và ghi ResponseEntity thông qua luồng xử lý thông thường khi future hoàn tất. Bên trong, nó được chuyển đổi gần giống như một DeferredResult, nên không cần cấu hình bổ sung.

### #166. Vòng đời của một bean được chú thích @Scope("request") trong ứng dụng Spring MVC là gì?
**Mức độ:** `Mid-level`

Một bean request-scoped được tạo ra ở đầu mỗi request HTTP và bị hủy ở cuối request đó. Mỗi request nhận được instance bean riêng của nó, cho phép lưu trữ dữ liệu riêng của request một cách thread-safe. Điều này hữu ích cho dữ liệu ngữ cảnh như người dùng đã xác thực hoặc các tham số tracing.

### #167. Interface nào cho phép tạo một resolver tùy chỉnh để inject các đối tượng custom vào tham số phương thức controller?
**Mức độ:** `Mid-level`

HandlerMethodArgumentResolver cho phép tạo logic tùy chỉnh để giải quyết và inject các đối số vào các phương thức controller. Cần triển khai supportsParameter để khai báo các kiểu được hỗ trợ và resolveArgument để tạo instance. Điều này tránh code lặp lại và tập trung hóa logic trích xuất dữ liệu phức tạp. Các trường hợp sử dụng điển hình: trích xuất người dùng đã xác thực từ token JWT, tạo các đối tượng ngữ cảnh từ nhiều nguồn, hoặc triển khai các pattern phân trang tùy chỉnh.

### #168. Sự khác biệt giữa postHandle và afterCompletion trong một HandlerInterceptor là gì?
**Mức độ:** `Mid-level`

postHandle được gọi sau khi controller thực thi nhưng trước khi render view, cho phép chỉnh sửa ModelAndView. afterCompletion được gọi sau khi view được render hoàn tất, kể cả khi có exception, khiến nó lý tưởng cho việc dọn dẹp tài nguyên hoặc logging. afterCompletion luôn được thực thi nếu preHandle trả về true.

### #169. Làm thế nào để tùy chỉnh toàn cục tất cả các phản hồi HTTP trước khi chúng được tuần tự hóa trong REST API Spring?
**Mức độ:** `Mid-level`

ResponseBodyAdvice cho phép chặn và chỉnh sửa tất cả các phản hồi trước khi HttpMessageConverter tuần tự hóa chúng. Điều này cho phép triển khai các wrapper phản hồi chuẩn hóa với timestamp và status code, thêm metadata phân trang hoặc versioning, hoặc mã hóa dữ liệu nhạy cảm. Cần triển khai supports để lọc các kiểu liên quan và beforeBodyWrite để biến đổi. Kết hợp với @ControllerAdvice, logic này được áp dụng toàn cục cho tất cả controller.

### #170. Khi nào nên dùng RequestBodyAdvice thay vì HandlerInterceptor để xử lý dữ liệu đến?
**Mức độ:** `Mid-level`

RequestBodyAdvice can thiệp vào quá trình đọc @RequestBody và HttpEntity: beforeBodyRead có thể bọc dữ liệu đầu vào thô, chẳng hạn để giải mã nó, và afterBodyRead có thể điều chỉnh đối tượng đã được chuyển đổi trước khi nó đến controller. HandlerInterceptor chạy trước khi body được đọc và chỉ thấy stream thô, mà nếu đọc thì nó sẽ tiêu thụ mất stream đó.

### #171. Làm thế nào để thiết lập timeout mặc định cho tất cả các request bất đồng bộ (DeferredResult, Callable, CompletableFuture) trong một ứng dụng Spring Boot MVC?
**Mức độ:** `Mid-level`

Spring Boot cung cấp timeout mặc định của xử lý bất đồng bộ trong Spring MVC qua thuộc tính spring.mvc.async.request-timeout, và một WebMvcConfigurer có thể thiết lập cùng giá trị mặc định đó trong configureAsyncSupport. Nếu không dùng cách nào, giá trị mặc định của servlet container sẽ được áp dụng. Timeout kết nối, keep-alive của task pool và timeout của transaction đều không giới hạn một request bất đồng bộ.
