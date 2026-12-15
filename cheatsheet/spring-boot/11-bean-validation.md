# 11. Bean Validation

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#197** (`Mid-level`) — Vai trò của annotation @Valid trong Spring là gì?
- **#198** (`Mid-level`) — Sự khác biệt chính giữa @NotNull và @NotBlank đối với một String là gì?
- **#199** (`Mid-level`) — Annotation @Size(min=3, max=50) kiểm tra điều gì?
- **#200** (`Mid-level`) — Nên dùng annotation nào để xác thực một địa chỉ email?
- **#201** (`Mid-level`) — Nên dùng ràng buộc nào để xác thực rằng một số lớn hơn hoặc bằng 0?
- **#202** (`Mid-level`) — Những giá trị nào vượt qua @Pattern(regexp = "[0-9]{5}") trên một trường String?
- **#203** (`Mid-level`) — Nên dùng annotation nào để xác thực rằng một collection không rỗng?
- **#204** (`Mid-level`) — Đặt @Valid ở đâu để xác thực body của một request POST?
- **#205** (`Mid-level`) — Làm thế nào để lấy các lỗi xác thực mà không ném exception?
- **#206** (`Mid-level`) — Interface BindingResult chứa những gì?
- **#207** (`Mid-level`) — Sự khác biệt giữa @Valid và @Validated là gì?
- **#208** (`Mid-level`) — Làm thế nào để định nghĩa một nhóm xác thực tùy chỉnh?
- **#209** (`Mid-level`) — Làm thế nào để áp dụng @NotNull chỉ khi tạo mới (Create)?
- **#210** (`Mid-level`) — Exception nào được ném ra khi @Valid thất bại mà không có BindingResult?
- **#211** (`Mid-level`) — Làm thế nào để xử lý các lỗi kiểm tra một cách toàn cục trong REST API?
- **#212** (`Mid-level`) — ConstraintViolation đại diện cho điều gì trong Bean Validation?
- **#213** (`Mid-level`) — Làm thế nào để kiểm tra một đối tượng lồng nhau (nested object)?
- **#214** (`Mid-level`) — Kể từ Spring Framework 6.1, một controller không có @Validated ở cấp lớp khai báo @RequestParam @Min(1) int page. Điều gì xảy ra khi page=0?
- **#215** (`Mid-level`) — Làm thế nào để tạo một ràng buộc xác thực tùy chỉnh?
- **#216** (`Mid-level`) — Một annotation ràng buộc tùy chỉnh bắt buộc phải chứa những gì?
- **#217** (`Mid-level`) — Làm thế nào để bật xác thực ở cấp phương thức trên các phương thức service?
- **#218** (`Mid-level`) — Exception nào được ném ra khi một ràng buộc ở cấp method bị vi phạm?
- **#219** (`Mid-level`) — Làm thế nào để tùy chỉnh thông báo lỗi của một ràng buộc?
- **#220** (`Mid-level`) — @NotNull trên một trường int nguyên thủy của DTO request thực sự kiểm tra điều gì?
- **#221** (`Mid-level`) — Làm thế nào để kiểm thử validation trong một unit test?

---

## Câu hỏi & Câu trả lời nhanh

### #197. Vai trò của annotation @Valid trong Spring là gì?
**Mức độ:** `Mid-level`

@Valid là annotation chuẩn của Jakarta Bean Validation (jakarta.validation.Valid). Khi Spring MVC thấy nó trên một đối số của controller, Spring MVC xác thực đối tượng theo các ràng buộc của nhóm Default trước khi gọi phương thức. Annotation này không có thuộc tính nào, nên không thể giới hạn việc xác thực cho một số trường, cũng không thể khiến việc xác thực trở nên có điều kiện.

### #198. Sự khác biệt chính giữa @NotNull và @NotBlank đối với một String là gì?
**Mức độ:** `Mid-level`

@NotNull chỉ kiểm tra rằng giá trị không phải null, trong khi @NotBlank kiểm tra rằng String không null, không rỗng và không chỉ gồm các ký tự khoảng trắng. @NotBlank nghiêm ngặt hơn và phù hợp cho các trường văn bản không chấp nhận khoảng trắng. Hãy dùng @NotBlank cho các trường bắt buộc như username hoặc email.

### #199. Annotation @Size(min=3, max=50) kiểm tra điều gì?
**Mức độ:** `Mid-level`

@Size xác thực rằng kích thước (độ dài đối với String, số phần tử đối với collection) nằm trong khoảng từ min đến max bao gồm cả hai đầu. Ràng buộc này áp dụng cho String, Collection, Map và Array. Khi xác thực String, @Size kiểm tra số ký tự, không phải số byte.

### #200. Nên dùng annotation nào để xác thực một địa chỉ email?
**Mức độ:** `Mid-level`

@Email xác thực rằng String tuân theo định dạng địa chỉ email theo một biểu thức chính quy. Ràng buộc này kiểm tra cấu trúc tổng quát (local-part@domain) nhưng không đảm bảo rằng email thực sự tồn tại. Hãy kết hợp @Email với @NotBlank để đảm bảo trường không bị rỗng.

### #201. Nên dùng ràng buộc nào để xác thực rằng một số lớn hơn hoặc bằng 0?
**Mức độ:** `Mid-level`

@PositiveOrZero chấp nhận số 0 và các số dương, và @Min(0) cho kết quả tương tự vì cận của nó là bao gồm. @Positive từ chối số 0, @DecimalMin với inclusive đặt là false cũng vậy. @Min hoàn toàn không có tùy chọn inclusive, còn @DecimalMin mặc định là bao gồm trừ khi được chỉ định khác.

### #202. Những giá trị nào vượt qua @Pattern(regexp = "[0-9]{5}") trên một trường String?
**Mức độ:** `Mid-level`

Giống như hầu hết các ràng buộc có sẵn, @Pattern coi null là hợp lệ, vì vậy hãy kết hợp nó với @NotNull hoặc @NotBlank khi trường là bắt buộc. Chuỗi rỗng không phải là null: nó được kiểm tra theo regex và thất bại trong trường hợp này. Giá trị null không gây ra lỗi nào, nó đơn giản là được chấp nhận.

### #203. Nên dùng annotation nào để xác thực rằng một collection không rỗng?
**Mức độ:** `Mid-level`

@NotEmpty xác thực rằng một collection, map, array hoặc String không phải null và không rỗng (size > 0). Đối với các collection, @NotEmpty kiểm tra cả việc không null lẫn sự hiện diện của ít nhất một phần tử. Kết hợp với @Size(min=1) cho kết quả tương tự nhưng @NotEmpty rõ ràng hơn.

### #204. Đặt @Valid ở đâu để xác thực body của một request POST?
**Mức độ:** `Mid-level`

@Valid được đặt trên tham số @RequestBody trong chữ ký của phương thức controller. Spring MVC xác thực đối số sau khi chuyển đổi JSON và trước khi gọi phương thức. Chú thích chính lớp DTO thì không có tác dụng gì, vì Spring tìm @Valid hoặc @Validated trên đối số.

### #205. Làm thế nào để lấy các lỗi xác thực mà không ném exception?
**Mức độ:** `Mid-level`

BindingResult phải được khai báo ngay sau tham số được xác thực. Khi có BindingResult, Spring MVC ghi các lỗi vào đó và vẫn gọi phương thức, nên controller tự quyết định trả về phản hồi nào. try-catch không thể hoạt động vì việc xác thực chạy trước thân phương thức.

### #206. Interface BindingResult chứa những gì?
**Mức độ:** `Mid-level`

BindingResult chứa tất cả các lỗi xác thực (FieldError cho các trường, ObjectError cho đối tượng toàn cục) cùng với các phương thức tiện ích (hasErrors, getErrorCount, getFieldErrors). Mỗi lỗi chứa mã lỗi, thông báo mặc định và giá trị bị từ chối. Dùng getFieldError(fieldName) để lấy lỗi của một trường cụ thể.

### #207. Sự khác biệt giữa @Valid và @Validated là gì?
**Mức độ:** `Mid-level`

@Valid là một annotation chuẩn của Jakarta Bean Validation kích hoạt việc xác thực đầy đủ, trong khi @Validated là một annotation của Spring hỗ trợ các nhóm xác thực. @Validated cho phép xác thực khác nhau tùy theo ngữ cảnh (Create.class, Update.class). Dùng @Valid cho việc xác thực đơn giản và @Validated cho việc xác thực theo nhóm.

### #208. Làm thế nào để định nghĩa một nhóm xác thực tùy chỉnh?
**Mức độ:** `Mid-level`

Jakarta Validation biểu diễn các nhóm bằng interface, nên lựa chọn thông thường là một marker interface rỗng như Create hoặc Update. Không cần kiểu cơ sở hay annotation nào để khai báo một nhóm, và một ràng buộc không có nhóm tường minh thuộc về nhóm Default.

### #209. Làm thế nào để áp dụng @NotNull chỉ khi tạo mới (Create)?
**Mức độ:** `Mid-level`

Đặt groups = Create.class khiến @NotNull chỉ thuộc nhóm Create, và @Validated(Create.class) trên tham số của controller kích hoạt nhóm đó. @Valid không nhận đối số nhóm nào, còn payload mang metadata cho client, không dùng để chọn nhóm.

### #210. Exception nào được ném ra khi @Valid thất bại mà không có BindingResult?
**Mức độ:** `Mid-level`

Khi một đối số @Valid @RequestBody không vượt qua kiểm tra và không có BindingResult theo sau, Spring MVC ném ra MethodArgumentNotValidException, exception này mang BindingResult chứa mọi lỗi của các trường. Giống các exception khác của Spring MVC, nó triển khai ErrorResponse, nên có thể được trả về dưới dạng ProblemDetail.

### #211. Làm thế nào để xử lý các lỗi kiểm tra một cách toàn cục trong REST API?
**Mức độ:** `Mid-level`

Một lớp @RestControllerAdvice áp dụng các phương thức @ExceptionHandler của nó cho mọi controller, nên chỉ một handler cho lỗi kiểm tra là trả về cùng một body, chẳng hạn ProblemDetail, trên toàn bộ API. Một phương thức @ExceptionHandler chỉ áp dụng toàn cục khi nằm trong lớp @ControllerAdvice; nếu khai báo trong một @Controller, nó chỉ áp dụng cho riêng controller đó.

### #212. ConstraintViolation đại diện cho điều gì trong Bean Validation?
**Mức độ:** `Mid-level`

ConstraintViolation đại diện cho một vi phạm ràng buộc riêng lẻ được phát hiện trong quá trình kiểm tra. Mỗi vi phạm chứa thông báo lỗi, property path, giá trị không hợp lệ, ràng buộc bị vi phạm và metadata. Dùng getPropertyPath() để xác định trường bị lỗi và getMessage() để lấy thông báo lỗi.

### #213. Làm thế nào để kiểm tra một đối tượng lồng nhau (nested object)?
**Mức độ:** `Mid-level`

Annotation @Valid trên trường của đối tượng lồng nhau sẽ kích hoạt kiểm tra theo dạng cascade. Nếu không có @Valid, chỉ các ràng buộc trên chính trường đó (@NotNull) được kiểm tra, chứ không phải các ràng buộc bên trong của đối tượng. @Valid có thể được áp dụng trên các trường, tham số phương thức và phần tử của collection.

### #214. Kể từ Spring Framework 6.1, một controller không có @Validated ở cấp lớp khai báo @RequestParam @Min(1) int page. Điều gì xảy ra khi page=0?
**Mức độ:** `Mid-level`

Kể từ Spring Framework 6.1, Spring MVC tự áp dụng xác thực phương thức khi một tham số controller mang ràng buộc như @Min, và báo cáo thất bại bằng HandlerMethodValidationException. MethodArgumentNotValidException chỉ dành cho một đối tượng body hoặc model đơn lẻ có @Valid, còn @Validated ở cấp lớp sẽ chuyển về lại cơ chế proxy AOP.

### #215. Làm thế nào để tạo một ràng buộc xác thực tùy chỉnh?
**Mức độ:** `Mid-level`

Một ràng buộc tùy chỉnh là một annotation được meta-annotation bằng @Constraint(validatedBy = ...), trỏ tới một lớp triển khai ConstraintValidator và phương thức isValid() của nó. Khi đó Bean Validation áp dụng nó như một ràng buộc có sẵn, và Spring có thể inject các dependency vào validator.

### #216. Một annotation ràng buộc tùy chỉnh bắt buộc phải chứa những gì?
**Mức độ:** `Mid-level`

Một annotation ràng buộc phải chứa ba thuộc tính bắt buộc: message (thông báo lỗi), groups (nhóm xác thực) và payload (siêu dữ liệu). Các thuộc tính này được yêu cầu bởi đặc tả Bean Validation. Annotation cũng phải được chú thích bằng @Constraint(validatedBy = ...) để tham chiếu đến validator.

### #217. Làm thế nào để bật xác thực ở cấp phương thức trên các phương thức service?
**Mức độ:** `Mid-level`

Spring Boot đăng ký một MethodValidationPostProcessor, nhưng nó chỉ tạo proxy cho các bean có lớp mang @Validated. Proxy sau đó kiểm tra các ràng buộc trên tham số và giá trị trả về. Nếu không có annotation đó, các ràng buộc trên tham số phương thức service bị bỏ qua, và @Valid trên một lớp không tạo ra proxy nào.

### #218. Exception nào được ném ra khi một ràng buộc ở cấp method bị vi phạm?
**Mức độ:** `Mid-level`

ConstraintViolationException được ném ra khi một ràng buộc bị vi phạm ở cấp method (tham số hoặc giá trị trả về). Exception này chứa một Set<ConstraintViolation> với tất cả các vi phạm được phát hiện. Nó khác với MethodArgumentNotValidException vốn dành riêng cho việc kiểm tra @Valid/@Validated trong các controller.

### #219. Làm thế nào để tùy chỉnh thông báo lỗi của một ràng buộc?
**Mức độ:** `Mid-level`

Chỉ định thuộc tính message trong annotation ràng buộc, ví dụ @NotNull(message="Name is required"). Để quốc tế hóa, hãy dùng các khóa thông báo như @NotNull(message="{user.name.required}") và định nghĩa bản dịch trong messages.properties. Thông báo có thể dùng các placeholder như {value} hoặc {min}.

### #220. @NotNull trên một trường int nguyên thủy của DTO request thực sự kiểm tra điều gì?
**Mức độ:** `Mid-level`

Một kiểu nguyên thủy luôn chứa một giá trị, nên @NotNull trên nó luôn vượt qua. Nếu JSON thiếu trường của một lớp DTO có setter, trường đó giữ giá trị mặc định 0 và việc xác thực thành công. Hãy dùng một wrapper như Integer kèm @NotNull để phát hiện giá trị bị thiếu, và @Min hoặc @Max cho khoảng giá trị cho phép.

### #221. Làm thế nào để kiểm thử validation trong một unit test?
**Mức độ:** `Mid-level`

Tạo một Validator bằng Validation.buildDefaultValidatorFactory().getValidator() và gọi validate(object) để nhận một Set các ConstraintViolation. Kiểm tra rằng Set rỗng đối với một đối tượng hợp lệ, hoặc chứa các property path mong đợi trong trường hợp ngược lại. Các ràng buộc không bao giờ chạy trong setter, và không cần Spring context.
