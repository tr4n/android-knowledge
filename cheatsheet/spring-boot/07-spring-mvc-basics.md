# 07. Spring MVC Basics

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#112** (`Mid-level`) — Annotation nào biến một lớp Java thành một controller Spring MVC?
- **#113** (`Mid-level`) — Sự khác biệt chính giữa @Controller và @RestController là gì?
- **#114** (`Mid-level`) — Làm thế nào để ánh xạ một phương thức controller tới một yêu cầu HTTP POST trên URL /users?
- **#115** (`Mid-level`) — Làm thế nào để lấy một biến path từ một URL như /users/{id}?
- **#116** (`Mid-level`) — Annotation nào được dùng để tự động giải tuần tự hóa JSON từ phần thân yêu cầu HTTP?
- **#117** (`Mid-level`) — Làm thế nào để làm cho một tham số yêu cầu trở thành tùy chọn với @RequestParam?
- **#118** (`Mid-level`) — Vai trò của ModelAndView trong Spring MVC là gì?
- **#119** (`Mid-level`) — Làm thế nào để thêm một thuộc tính vào model trong một phương thức controller?
- **#120** (`Mid-level`) — Annotation nào đặt trên tham số của phương thức controller sẽ kích hoạt Bean Validation cho các ràng buộc được khai báo trên các trường của đối tượng nhận được?
- **#121** (`Mid-level`) — Làm thế nào để lấy các lỗi xác thực sau khi sử dụng @Valid?
- **#122** (`Mid-level`) — Annotation nào đánh dấu một phương thức controller là nơi xử lý các exception được ném ra bởi các phương thức xử lý yêu cầu của chính controller đó?
- **#123** (`Mid-level`) — Mục đích của @ControllerAdvice trong Spring MVC là gì?
- **#124** (`Mid-level`) — Sự khác biệt giữa redirect: và forward: trong Spring MVC là gì?
- **#125** (`Mid-level`) — ViewResolver nào chuyển một tên view như "home" thành JSP /WEB-INF/views/home.jsp bằng cách thêm prefix và suffix đã được cấu hình?
- **#126** (`Mid-level`) — Annotation nào định nghĩa một thuộc tính model được chia sẻ bởi tất cả các phương thức của một controller?
- **#127** (`Mid-level`) — Làm thế nào để tùy chỉnh data binding cho một kiểu cụ thể trong một controller với @InitBinder?
- **#128** (`Mid-level`) — Lợi ích chính của mẫu Post-Redirect-Get (PRG) trong Spring MVC là gì?
- **#129** (`Mid-level`) — Làm thế nào để truyền một thông điệp flash trong quá trình chuyển hướng trong Spring MVC?
- **#130** (`Mid-level`) — Interface Spring MVC nào phân giải locale (ngôn ngữ) của người dùng một cách động?
- **#131** (`Mid-level`) — Mục đích của HandlerInterceptor trong Spring MVC là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #112. Annotation nào biến một lớp Java thành một controller Spring MVC?
**Mức độ:** `Mid-level`

@Controller đánh dấu một lớp là controller Spring MVC xử lý các yêu cầu HTTP. Đây là một chuyên biệt hóa của @Component và cho phép component scanning tự động phát hiện controller. @RestController kết hợp @Controller và @ResponseBody cho các REST API, trong khi @RequestMapping định nghĩa các ánh xạ URL nhưng tự nó không khai báo một controller.

### #113. Sự khác biệt chính giữa @Controller và @RestController là gì?
**Mức độ:** `Mid-level`

@RestController kết hợp @Controller và @ResponseBody, nghĩa là tất cả các phương thức tự động trả về dữ liệu được tuần tự hóa (JSON/XML) thay vì tên view. Với @Controller, bạn phải thêm @ResponseBody vào mỗi phương thức để trả về dữ liệu. @RestController được thiết kế cho các REST API, trong khi @Controller được dùng cho các ứng dụng web truyền thống với việc render view.

### #114. Làm thế nào để ánh xạ một phương thức controller tới một yêu cầu HTTP POST trên URL /users?
**Mức độ:** `Mid-level`

@PostMapping là annotation chuyên biệt để ánh xạ một phương thức tới các yêu cầu POST trên một URL cụ thể. Đây là cách viết tắt của @RequestMapping(method = RequestMethod.POST). Các annotation chuyên biệt khác bao gồm @GetMapping, @PutMapping, @DeleteMapping và @PatchMapping. Cách tiếp cận này dễ đọc và súc tích hơn so với @RequestMapping kèm thuộc tính method.

### #115. Làm thế nào để lấy một biến path từ một URL như /users/{id}?
**Mức độ:** `Mid-level`

@PathVariable trích xuất các biến path được định nghĩa trong dấu ngoặc nhọn trong URL. Theo mặc định, tên tham số phải khớp với tên trong URL, nhưng bạn có thể chỉ định một tên khác bằng @PathVariable("id"). @RequestParam trích xuất các tham số query string, @RequestBody giải tuần tự hóa phần thân yêu cầu, và @RequestHeader lấy các header HTTP.

### #116. Annotation nào được dùng để tự động giải tuần tự hóa JSON từ phần thân yêu cầu HTTP?
**Mức độ:** `Mid-level`

@RequestBody tự động giải tuần tự hóa phần thân yêu cầu (JSON, XML) thành một đối tượng Java thông qua một HttpMessageConverter (mặc định là Jackson cho JSON). Spring MVC sử dụng header Content-Type để xác định định dạng và áp dụng việc chuyển đổi phù hợp. @PathVariable trích xuất các biến URL, @RequestParam đọc các tham số query string, và @ModelAttribute liên kết dữ liệu biểu mẫu.

### #117. Làm thế nào để làm cho một tham số yêu cầu trở thành tùy chọn với @RequestParam?
**Mức độ:** `Mid-level`

Thuộc tính required của @RequestParam mặc định là true, nên khi thiếu tham số, Spring sẽ từ chối yêu cầu. Đặt required = false cho phép đối số nhận giá trị null, vì vậy hãy dùng kiểu wrapper hoặc String thay vì kiểu nguyên thủy. Cung cấp defaultValue cũng làm cho tham số trở thành tùy chọn, và giá trị mặc định đó được dùng khi tham số bị thiếu hoặc rỗng.

### #118. Vai trò của ModelAndView trong Spring MVC là gì?
**Mức độ:** `Mid-level`

ModelAndView kết hợp model (dữ liệu) và view (tên trang) vào một đối tượng duy nhất được trả về bởi một phương thức controller. Model chứa các thuộc tính để hiển thị trong view, và tên view cho phép ViewResolver định vị template (JSP, Thymeleaf, v.v.). Mặc dù tiện lợi, các cách tiếp cận hiện đại ưu tiên trả về một String (tên view) và sử dụng Model làm tham số phương thức.

### #119. Làm thế nào để thêm một thuộc tính vào model trong một phương thức controller?
**Mức độ:** `Mid-level`

Model cung cấp addAttribute(name, value), và các thuộc tính của nó được đưa vào view khi view được render, ví dụ dưới dạng biến Thymeleaf hoặc request attribute của JSP. Spring tự tạo và tiêm Model khi bạn khai báo nó làm tham số của phương thức handler, nên không cần thiết lập gì thêm.

### #120. Annotation nào đặt trên tham số của phương thức controller sẽ kích hoạt Bean Validation cho các ràng buộc được khai báo trên các trường của đối tượng nhận được?
**Mức độ:** `Mid-level`

@Valid yêu cầu Spring MVC xác thực đối số sau khi binding, kiểm tra các ràng buộc như @NotNull hoặc @Size được khai báo trên các trường của nó. @RequestBody và @ModelAttribute chỉ bind dữ liệu yêu cầu và tự chúng không xác thực gì cả, còn @Constraint dùng để khai báo một annotation ràng buộc tùy chỉnh, không phải để kích hoạt việc xác thực.

### #121. Làm thế nào để lấy các lỗi xác thực sau khi sử dụng @Valid?
**Mức độ:** `Mid-level`

Một đối số BindingResult (hoặc Errors) phải đứng ngay sau đối số @Valid. Khi đó Spring lưu các lỗi vào đó và vẫn gọi phương thức, nên bạn có thể kiểm tra hasErrors() và getFieldErrors(). Nếu không có nó, Spring sẽ ném ra MethodArgumentNotValidException trước khi phương thức chạy. Bản thân đối tượng được xác thực không chứa các lỗi của nó.

### #122. Annotation nào đánh dấu một phương thức controller là nơi xử lý các exception được ném ra bởi các phương thức xử lý yêu cầu của chính controller đó?
**Mức độ:** `Mid-level`

@ExceptionHandler khai báo những kiểu exception mà một phương thức xử lý, và Spring gọi phương thức đó khi một phương thức handler của cùng controller ném ra một exception thuộc các kiểu này. @ControllerAdvice chỉ giúp các phương thức như vậy áp dụng cho nhiều controller, @ResponseStatus ánh xạ một exception hoặc một phương thức tới một mã trạng thái, còn @InitBinder tùy chỉnh data binding.

### #123. Mục đích của @ControllerAdvice trong Spring MVC là gì?
**Mức độ:** `Mid-level`

@ControllerAdvice cho phép tập trung hóa việc xử lý exception, data binding và việc thêm thuộc tính model cho tất cả các controller trong ứng dụng. Nó hoạt động với @ExceptionHandler để xử lý lỗi toàn cục, @InitBinder để cấu hình data binding, và @ModelAttribute để thêm các thuộc tính chung. Điều này tránh lặp lại mã trong mỗi controller và cải thiện khả năng bảo trì.

### #124. Sự khác biệt giữa redirect: và forward: trong Spring MVC là gì?
**Mức độ:** `Mid-level`

redirect: khiến Spring gửi một phản hồi chuyển hướng (mặc định là HTTP 302), nên trình duyệt gửi một yêu cầu mới và URL của nó thay đổi. forward: chuyển chính yêu cầu đó sang một tài nguyên khác trên server, nên URL trên trình duyệt giữ nguyên và các thuộc tính của yêu cầu vẫn còn dùng được. Sau một redirect, các thuộc tính được lưu trên yêu cầu đầu tiên sẽ mất, vì một yêu cầu mới bắt đầu.

### #125. ViewResolver nào chuyển một tên view như "home" thành JSP /WEB-INF/views/home.jsp bằng cách thêm prefix và suffix đã được cấu hình?
**Mức độ:** `Mid-level`

InternalResourceViewResolver, một UrlBasedViewResolver, xây dựng đường dẫn tài nguyên từ prefix, tên view và suffix, rồi forward tới JSP. ContentNegotiatingViewResolver chỉ ủy quyền cho các resolver khác, GroovyMarkupViewResolver render các template Groovy, còn ResourceBundleViewResolver, vốn đọc view từ một properties bundle, đã bị deprecated từ 5.3 và sau đó bị loại bỏ.

### #126. Annotation nào định nghĩa một thuộc tính model được chia sẻ bởi tất cả các phương thức của một controller?
**Mức độ:** `Mid-level`

Khi @ModelAttribute chú thích một phương thức thay vì một tham số, Spring gọi phương thức đó trước mọi phương thức handler của controller và thêm giá trị trả về của nó vào model. Trên một tham số, nó chỉ bind dữ liệu yêu cầu cho lần gọi đó, @RequestAttribute đọc một thuộc tính yêu cầu đã tồn tại, còn @InitBinder chỉ cấu hình data binding.

### #127. Làm thế nào để tùy chỉnh data binding cho một kiểu cụ thể trong một controller với @InitBinder?
**Mức độ:** `Mid-level`

Một phương thức @InitBinder nhận WebDataBinder, thành phần bind các tham số yêu cầu và các trường biểu mẫu vào đối tượng. registerCustomEditor() thêm một PropertyEditor và addCustomFormatter() thêm một Formatter cho một kiểu. Cơ chế này không áp dụng cho @RequestBody, vốn đi qua HttpMessageConverter và các annotation của Jackson.

### #128. Lợi ích chính của mẫu Post-Redirect-Get (PRG) trong Spring MVC là gì?
**Mức độ:** `Mid-level`

Sau một POST, controller trả về redirect: tới một URL GET, nên trang mà người dùng thấy đến từ một yêu cầu GET. Làm mới trang chỉ lặp lại yêu cầu GET đó thay vì gửi lại biểu mẫu, nhờ vậy tránh được các tác động trùng lặp như tạo đơn hàng thứ hai. Mẫu này tốn thêm một vòng round-trip chứ không tiết kiệm được vòng nào.

### #129. Làm thế nào để truyền một thông điệp flash trong quá trình chuyển hướng trong Spring MVC?
**Mức độ:** `Mid-level`

RedirectAttributes cho phép truyền các thuộc tính trong quá trình chuyển hướng thông qua addFlashAttribute(). Các thuộc tính này được lưu trữ tạm thời trong session và tự động bị xóa sau khi hiển thị trang đích (flash scope). Điều này cho phép truyền các thông điệp thành công/lỗi sau một POST mà không để lộ chúng trong URL. addAttribute() thêm các tham số vào URL chuyển hướng (query string).

### #130. Interface Spring MVC nào phân giải locale (ngôn ngữ) của người dùng một cách động?
**Mức độ:** `Mid-level`

LocaleResolver xác định locale hiện tại của người dùng cho việc quốc tế hóa (i18n). Các triển khai phổ biến bao gồm AcceptHeaderLocaleResolver (từ header HTTP), SessionLocaleResolver (lưu trong session), CookieLocaleResolver (lưu trong cookie). Kết hợp với LocaleChangeInterceptor để cho phép chuyển đổi ngôn ngữ qua tham số URL (?lang=fr). Locale được MessageSource sử dụng cho việc dịch thuật.

### #131. Mục đích của HandlerInterceptor trong Spring MVC là gì?
**Mức độ:** `Mid-level`

HandlerInterceptor chạy bên trong DispatcherServlet: preHandle trước handler (trả về false sẽ dừng yêu cầu), postHandle sau handler nhưng trước khi render view, và afterCompletion khi yêu cầu đã xong, kể cả sau một exception. Các servlet filter chạy trước DispatcherServlet. Các interceptor được đăng ký thông qua WebMvcConfigurer.addInterceptors().
