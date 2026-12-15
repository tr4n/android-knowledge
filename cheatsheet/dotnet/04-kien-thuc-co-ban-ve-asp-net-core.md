# 04. Kiến thức cơ bản về ASP.NET Core

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#61** (`Junior`) — Controller trong ASP.NET Core là gì?
- **#62** (`Junior`) — Một Action đại diện cho điều gì trong Controller ASP.NET Core?
- **#63** (`Junior`) — Sự khác biệt giữa ControllerBase và Controller trong ASP.NET Core là gì?
- **#64** (`Junior`) — Làm thế nào để định nghĩa một route bằng attribute routing trong ASP.NET Core?
- **#65** (`Junior`) — Mẫu route "{controller=Home}/{action=Index}/{id?}" làm gì?
- **#66** (`Junior`) — Làm thế nào để lấy một tham số route trong một Action ASP.NET Core?
- **#67** (`Junior`) — Middleware trong ASP.NET Core là gì?
- **#68** (`Junior`) — Trong pipeline middleware, hậu quả của việc không gọi next() là gì?
- **#69** (`Junior`) — Tại sao thứ tự middleware lại quan trọng trong ASP.NET Core?
- **#70** (`Junior`) — Dependency Injection trong ASP.NET Core là gì?
- **#71** (`Junior`) — Làm thế nào để đăng ký một dịch vụ trong DI container của ASP.NET Core?
- **#72** (`Junior`) — Sự khác biệt giữa AddScoped và AddSingleton khi đăng ký một dịch vụ là gì?
- **#73** (`Junior`) — Làm thế nào để đọc một giá trị cấu hình từ appsettings.json trong ASP.NET Core?
- **#74** (`Junior`) — Làm thế nào để quản lý các cấu hình khác nhau cho Development và Production trong ASP.NET Core?
- **#75** (`Junior`) — Sự khác biệt giữa IActionResult và ActionResult<T> với vai trò là kiểu trả về của một Action là gì?
- **#76** (`Junior`) — Khi nào dùng [FromBody], [FromQuery] và [FromRoute] trong một Action ASP.NET Core?
- **#77** (`Junior`) — Lợi ích của việc dùng thuộc tính [ApiController] trên một Controller ASP.NET Core là gì?
- **#78** (`Junior`) — Khi nào nên ưu tiên Minimal APIs hơn Controllers truyền thống trong ASP.NET Core?

---

## Câu hỏi & Câu trả lời nhanh

### #61. Controller trong ASP.NET Core là gì?
**Mức độ:** `Junior`

Controller là một lớp xử lý các yêu cầu HTTP đến và trả về phản hồi. Nó chứa các phương thức action (Actions) xử lý các yêu cầu cụ thể và tạo nội dung (HTML, JSON, v.v.). Controller kế thừa từ ControllerBase cho các API hoặc từ Controller cho các ứng dụng MVC có view.

### #62. Một Action đại diện cho điều gì trong Controller ASP.NET Core?
**Mức độ:** `Junior`

Action là một phương thức public trong Controller xử lý một yêu cầu HTTP cụ thể. Nó có thể trả về nhiều loại kết quả khác nhau (IActionResult, ActionResult<T>, đối tượng có kiểu). Action được ánh xạ tới các route thông qua routing thông thường hoặc các thuộc tính route.

### #63. Sự khác biệt giữa ControllerBase và Controller trong ASP.NET Core là gì?
**Mức độ:** `Junior`

ControllerBase là lớp cơ sở tối thiểu cho Web API, cung cấp các chức năng thiết yếu (ModelState, Request, Response). Controller kế thừa từ ControllerBase và bổ sung các chức năng cho view (ViewBag, ViewData, View()). Sử dụng ControllerBase cho API cải thiện hiệu suất bằng cách tránh mã liên quan đến view không cần thiết.

### #64. Làm thế nào để định nghĩa một route bằng attribute routing trong ASP.NET Core?
**Mức độ:** `Junior`

Attribute routing sử dụng các thuộc tính như [Route], [HttpGet], [HttpPost] trực tiếp trên Controller và Action. Ví dụ, [HttpGet("api/users/{id}")] định nghĩa một route GET với tham số id. Cách tiếp cận này cung cấp nhiều quyền kiểm soát và linh hoạt hơn routing thông thường, và được khuyến nghị cho Web API.

### #65. Mẫu route "{controller=Home}/{action=Index}/{id?}" làm gì?
**Mức độ:** `Junior`

Mẫu này định nghĩa một route thông thường trong đó controller và action có giá trị mặc định (Home và Index), và id là tùy chọn (đánh dấu bằng ?). Do đó, URL "/" sẽ gọi HomeController.Index(), "/Products" sẽ gọi ProductsController.Index(), và "/Products/Details/5" sẽ gọi ProductsController.Details(5).

### #66. Làm thế nào để lấy một tham số route trong một Action ASP.NET Core?
**Mức độ:** `Junior`

Các tham số route được tự động bind vào các tham số phương thức bởi model binding. Ví dụ, đối với route [HttpGet("{id}")], phương thức public IActionResult Get(int id) sẽ tự động nhận giá trị. Tên tham số phải khớp với tên trong route, hoặc dùng [FromRoute(Name = "...")].

### #67. Middleware trong ASP.NET Core là gì?
**Mức độ:** `Junior`

Middleware là một thành phần phần mềm xử lý các yêu cầu HTTP trong một pipeline. Mỗi middleware có thể xử lý yêu cầu, gọi middleware tiếp theo bằng next(), hoặc làm ngắn mạch pipeline. Middleware được thực thi theo thứ tự cấu hình và cho phép thêm các chức năng cross-cutting (logging, auth, exception handling).

### #68. Trong pipeline middleware, hậu quả của việc không gọi next() là gì?
**Mức độ:** `Junior`

Không gọi next() sẽ làm ngắn mạch pipeline: các middleware tiếp theo không được thực thi và yêu cầu không đến được Controller. Điều này hữu ích cho một số tình huống (trả về phản hồi đã lưu trong cache, chặn yêu cầu trái phép), nhưng có thể gây ra lỗi nếu bị quên. Phản hồi phải được tạo trực tiếp trong middleware hiện tại.

### #69. Tại sao thứ tự middleware lại quan trọng trong ASP.NET Core?
**Mức độ:** `Junior`

Thứ tự middleware quyết định cách yêu cầu được xử lý. Ví dụ, UseAuthentication phải đứng trước UseAuthorization để xác minh danh tính trước khi kiểm tra quyền. Tương tự, UseExceptionHandler phải đặt ở đầu để bắt tất cả các ngoại lệ. Một trình tự sai có thể gây ra lỗi bảo mật hoặc các ngoại lệ không được xử lý.

### #70. Dependency Injection trong ASP.NET Core là gì?
**Mức độ:** `Junior`

Dependency Injection (DI) là một mẫu thiết kế cung cấp các phụ thuộc của một lớp thông qua constructor thay vì tạo chúng trực tiếp. ASP.NET Core có một DI container tích hợp tự động quản lý việc khởi tạo và vòng đời của các dịch vụ. Điều này cải thiện khả năng kiểm thử, tách rời mã và tạo điều kiện thay thế các triển khai.

### #71. Làm thế nào để đăng ký một dịch vụ trong DI container của ASP.NET Core?
**Mức độ:** `Junior`

Các dịch vụ được đăng ký trong Program.cs thông qua builder.Services bằng các phương thức AddSingleton, AddScoped hoặc AddTransient. Ví dụ, builder.Services.AddScoped<IUserService, UserService>() đăng ký UserService với scope theo từng request. Việc lựa chọn lifetime (Singleton/Scoped/Transient) phụ thuộc vào hành vi mong muốn.

### #72. Sự khác biệt giữa AddScoped và AddSingleton khi đăng ký một dịch vụ là gì?
**Mức độ:** `Junior`

AddScoped tạo một instance cho mỗi request HTTP (scope), lý tưởng cho các dịch vụ xử lý dữ liệu liên quan đến request (DbContext). AddSingleton tạo một instance chia sẻ duy nhất cho toàn bộ vòng đời của ứng dụng, phù hợp với các dịch vụ stateless hoặc cache. Dùng Scoped để tránh các vấn đề về tương tranh với dữ liệu có thể thay đổi.

### #73. Làm thế nào để đọc một giá trị cấu hình từ appsettings.json trong ASP.NET Core?
**Mức độ:** `Junior`

Cấu hình có thể truy cập qua IConfiguration được tiêm vào constructor. Ví dụ, _configuration["ConnectionStrings:Default"] cho một giá trị đơn giản, hoặc _configuration.GetSection("Logging").Get<LoggingOptions>() cho một đối tượng có kiểu. Mẫu Options (IOptions<T>) được khuyến nghị để cấu trúc hóa cấu hình và tận dụng việc tiêm mạnh kiểu.

### #74. Làm thế nào để quản lý các cấu hình khác nhau cho Development và Production trong ASP.NET Core?
**Mức độ:** `Junior`

ASP.NET Core tự động tải appsettings.{Environment}.json bên cạnh appsettings.json. Các giá trị riêng cho môi trường sẽ ghi đè các giá trị mặc định. Môi trường được định nghĩa qua biến ASPNETCORE_ENVIRONMENT (Development, Staging, Production). Bạn cũng có thể dùng env.IsDevelopment() trong Program.cs cho logic có điều kiện.

### #75. Sự khác biệt giữa IActionResult và ActionResult<T> với vai trò là kiểu trả về của một Action là gì?
**Mức độ:** `Junior`

IActionResult cho phép trả về nhiều loại kết quả khác nhau (Ok, NotFound, BadRequest) nhưng mất đi tính định kiểu mạnh. ActionResult<T> kết hợp ưu điểm của cả hai: cho phép trả về một đối tượng có kiểu T hoặc một IActionResult, đồng thời tự động tạo tài liệu OpenAPI với kiểu trả về. Ưu tiên ActionResult<T> cho các Web API hiện đại.

### #76. Khi nào dùng [FromBody], [FromQuery] và [FromRoute] trong một Action ASP.NET Core?
**Mức độ:** `Junior`

[FromBody] bind dữ liệu từ body của request (JSON cho POST/PUT), [FromQuery] bind các tham số URL (?name=value), và [FromRoute] bind các tham số route (/users/{id}). Model binding dùng [FromBody] theo mặc định cho các kiểu phức tạp và suy luận [FromRoute]/[FromQuery] cho các kiểu đơn giản, nhưng chỉ định rõ ràng giúp tăng tính rõ ràng và tránh nhập nhằng.

### #77. Lợi ích của việc dùng thuộc tính [ApiController] trên một Controller ASP.NET Core là gì?
**Mức độ:** `Junior`

Thuộc tính [ApiController] kích hoạt các quy ước API: tự động xác thực ModelState (tự động trả về 400 BadRequest nếu không hợp lệ), suy luận nguồn binding ([FromBody] cho kiểu phức tạp), tự động xử lý lỗi 400, và tích hợp OpenAPI/Swagger tốt hơn. Các quy ước này giảm mã boilerplate và cải thiện tính nhất quán của API.

### #78. Khi nào nên ưu tiên Minimal APIs hơn Controllers truyền thống trong ASP.NET Core?
**Mức độ:** `Junior`

Minimal APIs lý tưởng cho các microservice đơn giản, prototype nhanh và các dự án có ít endpoint. Chúng giảm mã boilerplate và cải thiện hiệu suất một chút. Controllers vẫn được ưu tiên cho các ứng dụng phức tạp với nhiều logic, vì chúng cung cấp tổ chức tốt hơn (lớp, kế thừa, filter) và tạo điều kiện cho việc kiểm thử đơn vị.
