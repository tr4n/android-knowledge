# 10. Xử lý ngoại lệ

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#172** (`Mid-level`) — @ControllerAdvice trong Spring MVC là gì?
- **#173** (`Mid-level`) — Làm thế nào để xử lý một ngoại lệ cụ thể trong một controller?
- **#174** (`Mid-level`) — @ResponseStatus trên một lớp ngoại lệ có mục đích gì?
- **#175** (`Mid-level`) — Spring MVC ném ra ngoại lệ nào khi một tham số @RequestBody được gắn annotation @Valid không vượt qua xác thực?
- **#176** (`Mid-level`) — ProblemDetail trong Spring 6+ là gì?
- **#177** (`Mid-level`) — Làm thế nào để báo lỗi 404 từ một controller mà không cần tạo lớp exception tùy chỉnh?
- **#178** (`Mid-level`) — Sự khác biệt giữa @ControllerAdvice và @RestControllerAdvice là gì?
- **#179** (`Mid-level`) — Việc kế thừa ResponseEntityExceptionHandler trong một @ControllerAdvice mang lại gì?
- **#180** (`Mid-level`) — Nên xử lý exception nào cho lỗi giải tuần tự hóa JSON?
- **#181** (`Mid-level`) — Làm thế nào để trả về một mã trạng thái HTTP và body JSON tùy chỉnh từ một @ExceptionHandler?
- **#182** (`Mid-level`) — Từ Spring Framework 6 trở đi, MethodArgumentNotValidException có quan hệ thế nào với BindException?
- **#183** (`Mid-level`) — Làm thế nào để giới hạn một @ControllerAdvice cho các package cụ thể?
- **#184** (`Mid-level`) — Một controller và một @ControllerAdvice đều khai báo @ExceptionHandler cho cùng một exception. Handler nào sẽ chạy?
- **#185** (`Mid-level`) — Làm thế nào để phân biệt lỗi máy khách với lỗi máy chủ?
- **#186** (`Mid-level`) — Cách thông thường để xây dựng một hệ thống phân cấp exception tùy chỉnh cho một Spring REST API là gì?
- **#187** (`Mid-level`) — Làm thế nào để xử lý nhiều exception tương tự trong một @ExceptionHandler?
- **#188** (`Mid-level`) — Một DTO lỗi được thiết kế tốt cho REST API nên chứa những gì?
- **#189** (`Mid-level`) — Làm thế nào để tạo một ProblemDetail tùy chỉnh trong Spring 6+?
- **#190** (`Mid-level`) — Cách thực hành tốt nhất để xử lý NullPointerException là gì?
- **#191** (`Mid-level`) — Làm thế nào để kiểm thử một @ExceptionHandler với @WebMvcTest?
- **#192** (`Mid-level`) — Phải làm gì khi một exception chứa thông tin nhạy cảm?
- **#193** (`Mid-level`) — Làm thế nào để xử lý exception trong một ứng dụng đa ngôn ngữ?
- **#194** (`Mid-level`) — Trong một lớp @ControllerAdvice duy nhất, @ExceptionHandler nào sẽ xử lý một exception khớp với nhiều handler?
- **#195** (`Mid-level`) — Làm thế nào để xử lý ConstraintViolationException từ việc kiểm tra ở cấp service?
- **#196** (`Mid-level`) — Trong một ứng dụng web Spring Boot, điều gì xảy ra với một exception không được @ExceptionHandler nào xử lý?

---

## Câu hỏi & Câu trả lời nhanh

### #172. @ControllerAdvice trong Spring MVC là gì?
**Mức độ:** `Mid-level`

@ControllerAdvice cho phép tập trung hóa việc xử lý ngoại lệ cho tất cả các controller của ứng dụng. Annotation này tạo ra một thành phần toàn cục chặn các ngoại lệ được ném ra bởi bất kỳ @Controller hoặc @RestController nào. Điều này tránh việc lặp lại logic xử lý lỗi trong từng controller và thúc đẩy tính nhất quán của các phản hồi lỗi.

### #173. Làm thế nào để xử lý một ngoại lệ cụ thể trong một controller?
**Mức độ:** `Mid-level`

@ExceptionHandler cho phép định nghĩa một phương thức xử lý một hoặc nhiều ngoại lệ cụ thể trong một controller hoặc @ControllerAdvice. Phương thức được gắn annotation sẽ được gọi tự động khi ngoại lệ được chỉ định bị ném ra. Có thể trả về một ResponseEntity để kiểm soát trạng thái HTTP và phần thân của phản hồi.

### #174. @ResponseStatus trên một lớp ngoại lệ có mục đích gì?
**Mức độ:** `Mid-level`

@ResponseStatus trên một ngoại lệ tùy chỉnh cho phép tự động ánh xạ ngoại lệ này sang một mã trạng thái HTTP cụ thể. Khi ngoại lệ bị ném ra, Spring tự động trả về trạng thái HTTP đã chỉ định mà không cần @ExceptionHandler. Cách tiếp cận này đơn giản hóa mã cho các ngoại lệ đơn giản tương ứng trực tiếp với một trạng thái HTTP.

### #175. Spring MVC ném ra ngoại lệ nào khi một tham số @RequestBody được gắn annotation @Valid không vượt qua xác thực?
**Mức độ:** `Mid-level`

Với một đối số @RequestBody hoặc @ModelAttribute được đánh dấu @Valid, Spring MVC ném ra MethodArgumentNotValidException, với BindingResult liệt kê các lỗi trường và lỗi toàn cục. ConstraintViolationException đến từ việc xác thực phương thức trên các bean Spring khác, còn HttpMessageNotReadableException có nghĩa là phần thân hoàn toàn không thể phân tích được.

### #176. ProblemDetail trong Spring 6+ là gì?
**Mức độ:** `Mid-level`

ProblemDetail, được thêm vào trong Spring Framework 6, mô hình hóa định dạng Problem Details for HTTP APIs do RFC 9457 định nghĩa, chuẩn đã thay thế RFC 7807. Nó chứa các trường chuẩn type, title, status, detail và instance cùng với các thuộc tính tùy chỉnh, và được trả về dưới dạng application/problem+json, nhờ đó client luôn nhận được một cấu trúc lỗi duy nhất, dễ dự đoán.

### #177. Làm thế nào để báo lỗi 404 từ một controller mà không cần tạo lớp exception tùy chỉnh?
**Mức độ:** `Mid-level`

ResponseStatusException mang theo một mã trạng thái và một reason, và Spring MVC ánh xạ nó tới mã trạng thái đó thông qua cơ chế xử lý exception tích hợp sẵn, nên các lỗi chỉ xảy ra một lần không cần lớp tùy chỉnh. HttpClientErrorException báo hiệu một lỗi 4xx mà HTTP client nhận được, trả về null không đặt bất kỳ mã trạng thái lỗi nào, còn @ResponseStatus trên phương thức áp dụng cho mọi lần gọi thành công.

### #178. Sự khác biệt giữa @ControllerAdvice và @RestControllerAdvice là gì?
**Mức độ:** `Mid-level`

@RestControllerAdvice kết hợp @ControllerAdvice và @ResponseBody, giúp tránh phải thêm @ResponseBody trên mỗi phương thức @ExceptionHandler. Các giá trị trả về được tự động tuần tự hóa thành JSON, điều này tiện lợi cho các REST API. @ControllerAdvice đơn thuần yêu cầu @ResponseBody rõ ràng trên mỗi handler để trả về JSON.

### #179. Việc kế thừa ResponseEntityExceptionHandler trong một @ControllerAdvice mang lại gì?
**Mức độ:** `Mid-level`

ResponseEntityExceptionHandler là một lớp cơ sở cho @ControllerAdvice, có sẵn một @ExceptionHandler cho mọi ErrorResponse, bao gồm tất cả các exception có sẵn của Spring MVC như MethodArgumentNotValidException. Nó trả về body theo RFC 9457 và có thể ghi đè các phương thức protected của nó để tùy chỉnh. Các exception của ứng dụng không phải là ErrorResponse vẫn cần handler riêng.

### #180. Nên xử lý exception nào cho lỗi giải tuần tự hóa JSON?
**Mức độ:** `Mid-level`

HttpMessageNotReadableException được ném ra khi HttpMessageConverter không thể đọc phần thân của request, ví dụ JSON sai định dạng hoặc một giá trị không thể chuyển đổi sang kiểu của trường đích. Lỗi phân tích cú pháp của Jackson được bọc lại làm nguyên nhân (cause) của exception này. Việc xử lý nó cho phép trả về một thông báo 400 BAD_REQUEST rõ ràng thay vì một lỗi kỹ thuật thô.

### #181. Làm thế nào để trả về một mã trạng thái HTTP và body JSON tùy chỉnh từ một @ExceptionHandler?
**Mức độ:** `Mid-level`

ResponseEntity.status(HttpStatus.XXX).body(errorDto) cho phép kiểm soát chính xác mã trạng thái HTTP và phần thân của phản hồi lỗi. Nên tạo một DTO lỗi tùy chỉnh với timestamp, status, message và path để cung cấp thông tin ngữ cảnh. Sử dụng ResponseEntity.badRequest().body() hoặc ResponseEntity.notFound().build() cho các trường hợp phổ biến.

### #182. Từ Spring Framework 6 trở đi, MethodArgumentNotValidException có quan hệ thế nào với BindException?
**Mức độ:** `Mid-level`

MethodArgumentNotValidException là một lớp con của BindException, nên nó cung cấp cùng một BindingResult và một handler cho BindException cũng bắt được nó. Spring MVC ném ra exception này khi một đối số @RequestBody, @RequestPart hoặc @ModelAttribute có @Valid hoặc @Validated không vượt qua xác thực. Các ràng buộc khai báo trực tiếp trên tham số phương thức thì ném ra HandlerMethodValidationException.

### #183. Làm thế nào để giới hạn một @ControllerAdvice cho các package cụ thể?
**Mức độ:** `Mid-level`

@ControllerAdvice(basePackages = "com.example.api") cho phép giới hạn phạm vi của trình xử lý lỗi cho một package cụ thể. Điều này hữu ích khi có nhiều API với các quy ước lỗi khác nhau trong cùng một ứng dụng. Cũng có thể sử dụng assignableTypes để nhắm đến các controller cụ thể hoặc annotations để lọc theo một annotation tùy chỉnh.

### #184. Một controller và một @ControllerAdvice đều khai báo @ExceptionHandler cho cùng một exception. Handler nào sẽ chạy?
**Mức độ:** `Mid-level`

Spring MVC trước tiên tìm @ExceptionHandler trong controller đã ném ra exception, rồi mới tìm trong các bean @ControllerAdvice, vì các exception handler toàn cục được áp dụng sau các handler cục bộ. Chỉ một handler được chạy, nên một handler cục bộ cho phép một controller riêng lẻ ghi đè định dạng lỗi chung của toàn ứng dụng.

### #185. Làm thế nào để phân biệt lỗi máy khách với lỗi máy chủ?
**Mức độ:** `Mid-level`

Lỗi 4xx cho biết lỗi phía máy khách (yêu cầu không hợp lệ, không tìm thấy tài nguyên, xác thực thất bại) trong khi 5xx cho biết lỗi máy chủ (exception không mong muốn, dịch vụ không khả dụng, timeout). Trong @ExceptionHandler, ánh xạ các exception nghiệp vụ sang 4xx (BAD_REQUEST, NOT_FOUND, CONFLICT) và các exception kỹ thuật sang 5xx (INTERNAL_SERVER_ERROR). Không bao giờ để lộ chi tiết kỹ thuật (stack trace) trong các phản hồi 5xx.

### #186. Cách thông thường để xây dựng một hệ thống phân cấp exception tùy chỉnh cho một Spring REST API là gì?
**Mức độ:** `Mid-level`

Một lớp cơ sở unchecked như ApplicationException extends RuntimeException, với các lớp con như ResourceNotFoundException, giúp chữ ký phương thức của service gọn gàng và mặc định kích hoạt rollback transaction. Khi đó handler có thể nhắm đến một lớp con cụ thể hoặc toàn bộ kiểu cơ sở. Lớp cơ sở checked khiến các mệnh đề throws lan rộng khắp nơi, còn Error được dành cho các vấn đề nghiêm trọng mà ứng dụng không nên bắt.

### #187. Làm thế nào để xử lý nhiều exception tương tự trong một @ExceptionHandler?
**Mức độ:** `Mid-level`

@ExceptionHandler({Exception1.class, Exception2.class}) cho phép xử lý nhiều exception trong một phương thức duy nhất. Điều này tránh trùng lặp mã khi nhiều exception cần được xử lý theo cùng một cách. Tham số của phương thức phải có kiểu là lớp cha chung của chúng hoặc Exception để tương thích với tất cả các exception được liệt kê.

### #188. Một DTO lỗi được thiết kế tốt cho REST API nên chứa những gì?
**Mức độ:** `Mid-level`

Một phần thân lỗi hữu ích cung cấp cho client timestamp, status, một thông báo dễ đọc, đường dẫn request và, đối với lỗi xác thực, các lỗi theo từng trường. Như vậy là đủ để client xử lý và để đối chiếu với log, mà không để lộ tên lớp, SQL hay dữ liệu phiên. ProblemDetail (RFC 9457) cung cấp một cấu trúc chuẩn cho cùng loại thông tin này.

### #189. Làm thế nào để tạo một ProblemDetail tùy chỉnh trong Spring 6+?
**Mức độ:** `Mid-level`

ProblemDetail.forStatusAndDetail(status, detail) tạo ra instance, sau đó setTitle, setType, setInstance và setProperty bổ sung các trường chuẩn và tùy chỉnh. Một @ExceptionHandler có thể trả về trực tiếp ProblemDetail, được xuất ra dưới dạng application/problem+json theo RFC 9457. Thuộc tính của Spring Boot chỉ bật ProblemDetail cho các exception có sẵn.

### #190. Cách thực hành tốt nhất để xử lý NullPointerException là gì?
**Mức độ:** `Mid-level`

Tránh NullPointerException bằng cách sử dụng Optional, xác thực (@NotNull) và kiểm tra rõ ràng thay vì xử lý chúng bằng @ExceptionHandler. Nếu NPE xảy ra, nó thường cho thấy một lỗi cần được sửa. Trong môi trường production, hãy tạo một @ExceptionHandler(Exception.class) tổng quát trả về 500 INTERNAL_SERVER_ERROR mà không để lộ chi tiết kỹ thuật.

### #191. Làm thế nào để kiểm thử một @ExceptionHandler với @WebMvcTest?
**Mức độ:** `Mid-level`

Trong một @WebMvcTest, mock service bằng @MockitoBean (thay thế cho @MockBean, đã bị loại bỏ trong Spring Boot 4) để nó ném ra exception, sau đó thực hiện request bằng MockMvc và kiểm tra trạng thái cùng body bằng andExpect(). Các bean @ControllerAdvice là một phần của slice, nên handler sẽ chuyển exception thành phản hồi thay vì để nó lan đến test.

### #192. Phải làm gì khi một exception chứa thông tin nhạy cảm?
**Mức độ:** `Mid-level`

Không bao giờ để lộ trực tiếp thông báo exception kỹ thuật cho client. Tạo một @ExceptionHandler ghi log exception đầy đủ (kèm stack trace) ở phía server nhưng trả về một thông báo chung cho client. Đối với exception SQL hoặc bảo mật, chỉ trả về 'An error occurred' mà không có chi tiết kỹ thuật. Sử dụng correlation ID để liên kết log server với lỗi của client.

### #193. Làm thế nào để xử lý exception trong một ứng dụng đa ngôn ngữ?
**Mức độ:** `Mid-level`

Sử dụng MessageSource để đưa các thông báo lỗi ra ngoài vào các file messages_fr.properties, messages_en.properties. Tiêm MessageSource vào @ControllerAdvice và phân giải thông báo bằng messageSource.getMessage(code, args, locale). LocaleContextHolder cung cấp locale hiện tại. Cách tiếp cận này cho phép trả về thông báo lỗi bằng ngôn ngữ của người dùng.

### #194. Trong một lớp @ControllerAdvice duy nhất, @ExceptionHandler nào sẽ xử lý một exception khớp với nhiều handler?
**Mức độ:** `Mid-level`

Trong một controller hoặc advice, Spring sắp xếp các handler khớp theo khoảng cách của chúng so với kiểu exception bị ném ra, nên handler cho IllegalArgumentException thắng handler cho RuntimeException hoặc Exception, và việc khớp với exception gốc (root) thắng việc khớp với cause. Khi có nhiều bean advice, thứ tự của advice được áp dụng trước, vì vậy hãy khai báo các ánh xạ cho exception gốc trên một advice có độ ưu tiên cao.

### #195. Làm thế nào để xử lý ConstraintViolationException từ việc kiểm tra ở cấp service?
**Mức độ:** `Mid-level`

ConstraintViolationException được ném ra bởi cơ chế kiểm tra phương thức của Bean Validation trên một bean Spring được gắn @Validated, chẳng hạn một service có các tham số mang ràng buộc. Nó không phải là BindException và Spring MVC không tự ánh xạ nó sang 400, vì vậy cần một handler riêng đọc getConstraintViolations() và trả về 400 BAD_REQUEST.

### #196. Trong một ứng dụng web Spring Boot, điều gì xảy ra với một exception không được @ExceptionHandler nào xử lý?
**Mức độ:** `Mid-level`

Khi không có @ExceptionHandler hay resolver nào khác xử lý một exception, nó thoát ra khỏi DispatcherServlet và container chuyển tiếp đến trang /error mà Spring Boot đã đăng ký. ErrorController của trang này trả về body JSON cho các client là máy hoặc view HTML whitelabel cho trình duyệt, và một bean ErrorAttributes có thể thay đổi nội dung đó.
