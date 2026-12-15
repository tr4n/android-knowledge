# 05. Vòng đời request trong ASP.NET Core

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#79** (`Junior`) — Vai trò chính của request pipeline trong ASP.NET Core là gì?
- **#80** (`Junior`) — Tầm quan trọng của thứ tự middleware trong pipeline ASP.NET Core là gì?
- **#81** (`Junior`) — Làm thế nào một middleware có thể short-circuit request pipeline?
- **#82** (`Junior`) — Các nguồn chính cho model binding trong ASP.NET Core là gì?
- **#83** (`Junior`) — Sự khác biệt giữa IActionResult và ActionResult<T> là gì?
- **#84** (`Junior`) — Nên dùng phương thức nào để thêm một middleware tùy chỉnh vào pipeline?
- **#85** (`Junior`) — Middleware xử lý exception nên được đặt ở đâu trong pipeline?
- **#86** (`Junior`) — Các filter OnActionExecuting và OnActionExecuted thực thi theo thứ tự nào?
- **#87** (`Junior`) — Sự khác biệt giữa Action Filter và Result Filter là gì?
- **#88** (`Junior`) — Làm thế nào để triển khai một model binder tùy chỉnh cho một kiểu phức tạp?
- **#89** (`Junior`) — Sự khác biệt giữa Response Caching và Output Caching trong ASP.NET Core 7+ là gì?
- **#90** (`Junior`) — Authorization Filter thực thi tại thời điểm nào trong pipeline?
- **#91** (`Junior`) — ASP.NET Core xác định định dạng response (JSON/XML) như thế nào?
- **#92** (`Junior`) — Middleware CORS nên được đặt ở đâu trong pipeline so với UseRouting?
- **#93** (`Junior`) — Sự khác biệt giữa UseRouting và MapControllers trong pipeline là gì?
- **#94** (`Junior`) — Trường hợp sử dụng chính của Resource Filter so với Action Filter là gì?
- **#95** (`Junior`) — Khi nào nên dùng Exception Filter thay vì middleware xử lý exception?
- **#96** (`Junior`) — Sự khác biệt giữa IActionFilter và IAsyncActionFilter là gì?
- **#97** (`Junior`) — Làm thế nào để vô hiệu hóa hành vi trả về 400 tự động cho ModelState không hợp lệ?
- **#98** (`Junior`) — Làm thế nào để triển khai một IActionResult tùy chỉnh cho một định dạng response cụ thể?

---

## Câu hỏi & Câu trả lời nhanh

### #79. Vai trò chính của request pipeline trong ASP.NET Core là gì?
**Mức độ:** `Junior`

Request pipeline xử lý tuần tự từng request HTTP qua các middleware được cấu hình trong Program.cs. Mỗi middleware có thể kiểm tra, sửa đổi hoặc short-circuit request trước khi chuyển cho middleware tiếp theo. Mẫu chain-of-responsibility này cho phép tách biệt các mối quan tâm (xác thực, logging, nén, v.v.) và kết hợp việc xử lý request một cách mô-đun.

### #80. Tầm quan trọng của thứ tự middleware trong pipeline ASP.NET Core là gì?
**Mức độ:** `Junior`

Thứ tự middleware rất quan trọng vì request được xử lý từ trên xuống dưới, sau đó response đi ngược lại từ dưới lên trên. Đặt middleware xác thực sau routing sẽ gây ra vấn đề bảo mật vì các endpoint sẽ bị lộ mà không được kiểm tra. Thứ tự điển hình là: Exception Handling → HTTPS Redirection → Static Files → Routing → CORS → Authentication → Authorization → Endpoints.

### #81. Làm thế nào một middleware có thể short-circuit request pipeline?
**Mức độ:** `Junior`

Một middleware có thể short-circuit bằng cách không chuyển request cho middleware tiếp theo qua next(). Điều này hữu ích cho các middleware xác thực trả về 401 Unauthorized, phục vụ các file tĩnh mà không gọi routing, hoặc triển khai caching trả về response từ cache mà không thực thi logic nghiệp vụ. Short-circuit cải thiện hiệu năng bằng cách tránh thực thi các middleware không cần thiết.

### #82. Các nguồn chính cho model binding trong ASP.NET Core là gì?
**Mức độ:** `Junior`

Model binding có thể trích xuất dữ liệu từ body JSON với [FromBody], query string với [FromQuery], route parameters với [FromRoute], headers với [FromHeader], và form data với [FromForm]. Binding tự động thử tất cả các nguồn ngoại trừ body (yêu cầu [FromBody] tường minh). Thứ tự ưu tiên mặc định là: Form → Route → Query. Sử dụng attribute tường minh giúp cải thiện độ rõ ràng của code.

### #83. Sự khác biệt giữa IActionResult và ActionResult<T> là gì?
**Mức độ:** `Junior`

ActionResult<T> cung cấp kiểu mạnh cho tài liệu OpenAPI và cho phép trả về trực tiếp T (chuyển đổi ngầm định) hoặc một IActionResult như NotFound() hay BadRequest(). IActionResult linh hoạt hơn nhưng mất thông tin kiểu cho việc tạo tài liệu Swagger tự động. Nên dùng ActionResult<T> cho các API hiện đại vì nó kết hợp type safety và tính linh hoạt.

### #84. Nên dùng phương thức nào để thêm một middleware tùy chỉnh vào pipeline?
**Mức độ:** `Junior`

UseMiddleware<T>() đăng ký một lớp middleware với dependency injection trong constructor. app.Use() cho phép thêm middleware inline với một delegate cho các trường hợp đơn giản. app.Run() là một terminal middleware luôn short-circuit. Cả ba đều được thêm vào Program.cs theo thứ tự mong muốn. Nên dùng UseMiddleware<T>() cho code có thể tái sử dụng và kiểm thử.

### #85. Middleware xử lý exception nên được đặt ở đâu trong pipeline?
**Mức độ:** `Junior`

app.UseExceptionHandler() phải được đặt ở đầu pipeline để bắt các exception từ tất cả middleware tiếp theo. Trong môi trường phát triển, app.UseDeveloperExceptionPage() cũng nên được đặt rất sớm để hiển thị chi tiết lỗi. Đặt trình xử lý exception sau các middleware khác đồng nghĩa exception của chúng sẽ không được bắt, gây ra các response 500 không được xử lý.

### #86. Các filter OnActionExecuting và OnActionExecuted thực thi theo thứ tự nào?
**Mức độ:** `Junior`

Action filter tuân theo mô hình lớp vỏ hành: OnActionExecuting thực thi trước phương thức action của controller, sau đó action thực thi, rồi OnActionExecuted thực thi sau. Điều này cho phép bọc logic nghiệp vụ bằng các mối quan tâm xuyên suốt như logging, xác thực hoặc monitoring. Thứ tự đầy đủ là: OnActionExecuting → Action → OnActionExecuted (theo thứ tự ngược nếu có nhiều filter).

### #87. Sự khác biệt giữa Action Filter và Result Filter là gì?
**Mức độ:** `Junior`

Action Filter (IActionFilter) thực thi trước và sau phương thức controller với OnActionExecuting/OnActionExecuted. Result Filter (IResultFilter) thực thi trước và sau việc thực thi IActionResult được trả về với OnResultExecuting/OnResultExecuted. Dùng Result Filter để sửa đổi response cuối cùng (headers, status code) hoặc triển khai caching response. Action Filter sửa đổi hành vi của chính action.

### #88. Làm thế nào để triển khai một model binder tùy chỉnh cho một kiểu phức tạp?
**Mức độ:** `Junior`

Tạo một lớp triển khai IModelBinder với phương thức BindModelAsync() đọc dữ liệu từ BindingContext và đặt Result = ModelBindingResult.Success(model). Đăng ký nó toàn cục qua options.ModelBinderProviders.Insert(0, new MyBinderProvider()), hoặc dùng [ModelBinder(typeof(MyBinder))] trên các tham số cụ thể. Hữu ích để binding các định dạng tùy chỉnh (CSV, headers tùy chỉnh) hoặc các kiểu phi tiêu chuẩn.

### #89. Sự khác biệt giữa Response Caching và Output Caching trong ASP.NET Core 7+ là gì?
**Mức độ:** `Junior`

Response Caching (app.UseResponseCaching()) sử dụng các header HTTP chuẩn như Cache-Control và Vary cho caching phía client và server. Output Caching (.NET 7+, app.UseOutputCache()) cung cấp các policy tùy chỉnh, tag để vô hiệu hóa có mục tiêu, và hiệu năng tốt hơn nhờ caching trong bộ nhớ. Output Caching được ưu tiên cho các ứng dụng mới vì cung cấp nhiều kiểm soát và linh hoạt hơn Response Caching.

### #90. Authorization Filter thực thi tại thời điểm nào trong pipeline?
**Mức độ:** `Junior`

Authorization Filter là các filter đầu tiên thực thi sau routing để xác thực quyền truy cập nhanh chóng và tránh thực thi logic tốn kém cho các request không được phép. Thứ tự filter đầy đủ là: Authorization → Resource → Action → Exception → Result. Điều này đảm bảo việc kiểm tra bảo mật diễn ra trước model binding và mọi logic nghiệp vụ, tối ưu cả hiệu năng lẫn bảo mật.

### #91. ASP.NET Core xác định định dạng response (JSON/XML) như thế nào?
**Mức độ:** `Junior`

Content negotiation kiểm tra header Accept của request HTTP và chọn formatter phù hợp trong số những cái đã được cấu hình. JsonOutputFormatter được cấu hình mặc định để tạo JSON. Cấu hình AddXmlSerializerFormatters() để hỗ trợ XML. Nếu header Accept không có hoặc chứa */*, định dạng mặc định (JSON) được sử dụng. Hệ thống cũng có thể dùng query parameters hoặc phần mở rộng file để xác định định dạng.

### #92. Middleware CORS nên được đặt ở đâu trong pipeline so với UseRouting?
**Mức độ:** `Junior`

Thứ tự khuyến nghị là UseRouting → UseCors → UseAuthentication → UseAuthorization → MapControllers. CORS phải được đặt sau UseRouting để truy cập thông tin endpoint (cần cho các policy CORS theo từng endpoint), nhưng trước UseAuthentication và UseAuthorization để nhanh chóng short-circuit các request preflight OPTIONS mà không thực thi xác thực. Điều này tối ưu hiệu năng và tránh các lỗi CORS phổ biến.

### #93. Sự khác biệt giữa UseRouting và MapControllers trong pipeline là gì?
**Mức độ:** `Junior`

Trong ASP.NET Core 3.0+, UseRouting() xác định và chọn endpoint khớp với request, sau đó MapControllers() hoặc MapGet() thực sự thực thi endpoint. Sự tách biệt này cho phép các middleware đặt giữa chúng (như CORS, Authentication, Authorization) truy cập thông tin endpoint qua HttpContext.GetEndpoint(). UseEndpoints() đã lỗi thời từ .NET 6 và được thay thế bằng Map* ở cấp gốc.

### #94. Trường hợp sử dụng chính của Resource Filter so với Action Filter là gì?
**Mức độ:** `Junior`

Resource Filter thực thi trước model binding và sau Authorization Filter, cho phép short-circuit trước khi model binding tốn kém diễn ra. Dùng chúng để triển khai caching hoặc rate limiting short-circuit trước khi dữ liệu được bind từ request. Action Filter thực thi sau model binding, nên dữ liệu đã được giải tuần tự hóa. Resource Filter tối ưu hiệu năng cho các short-circuit sớm.

### #95. Khi nào nên dùng Exception Filter thay vì middleware xử lý exception?
**Mức độ:** `Junior`

Exception Filter (áp dụng qua [TypeFilter(typeof(MyExceptionFilter))]) hữu ích để xử lý các exception đặc thù theo ngữ cảnh của một controller với quyền truy cập ModelState và ActionContext. Middleware app.UseExceptionHandler() xử lý các exception toàn cục từ toàn bộ pipeline. Kết hợp cả hai: middleware cho các lỗi toàn cục (500, logging tập trung) và Exception Filter cho các lỗi nghiệp vụ cụ thể (ValidationException → 400).

### #96. Sự khác biệt giữa IActionFilter và IAsyncActionFilter là gì?
**Mức độ:** `Junior`

IAsyncActionFilter có một phương thức duy nhất OnActionExecutionAsync kiểm soát thời điểm gọi await next() một cách bất đồng bộ, cung cấp khả năng kiểm soát chi tiết việc thực thi. IActionFilter có hai phương thức đồng bộ OnActionExecuting/OnActionExecuted thực thi trước và sau action. Nên dùng IAsyncActionFilter cho code async/await hiện đại và để tránh các deadlock tiềm ẩn với code đồng bộ trong ngữ cảnh async.

### #97. Làm thế nào để vô hiệu hóa hành vi trả về 400 tự động cho ModelState không hợp lệ?
**Mức độ:** `Junior`

Theo mặc định từ ASP.NET Core 2.1, attribute [ApiController] kích hoạt một filter tự động trả về 400 BadRequest nếu ModelState.IsValid là false. Vô hiệu hóa hành vi này với options.SuppressModelStateInvalidFilter = true trong AddControllers() để xử lý xác thực thủ công trong các action. Hữu ích để tùy chỉnh thông báo lỗi, logging các lỗi xác thực, hoặc trả về các status code khác nhau dựa trên ngữ cảnh nghiệp vụ.

### #98. Làm thế nào để triển khai một IActionResult tùy chỉnh cho một định dạng response cụ thể?
**Mức độ:** `Junior`

Tạo một lớp triển khai IActionResult với phương thức ExecuteResultAsync(ActionContext context). Truy cập context.HttpContext.Response để đặt ContentType (ví dụ: "text/csv"), StatusCode, và ghi body qua await response.WriteAsync(). Dùng cho các định dạng không phải JSON như CSV, PDF, Excel, hoặc XML tùy chỉnh. Triển khai tùy chỉnh cung cấp toàn quyền kiểm soát việc tuần tự hóa và các header của response.
