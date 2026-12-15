# 10. Minimal APIs

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#188** (`Mid-level`) — Minimal API trong ASP.NET Core là gì?
- **#189** (`Mid-level`) — Phương thức nào cho phép định nghĩa một endpoint GET trong Minimal API?
- **#190** (`Mid-level`) — Làm thế nào để binding một route parameter trong endpoint Minimal API?
- **#191** (`Mid-level`) — Sự khác biệt giữa Results và TypedResults trong Minimal API là gì?
- **#192** (`Mid-level`) — Làm thế nào để inject một service vào handler của Minimal API?
- **#193** (`Mid-level`) — Phương thức nào cho phép tạo một route group với tiền tố chung?
- **#194** (`Mid-level`) — Trong Minimal API, lợi ích chính của việc sử dụng route group là gì?
- **#195** (`Mid-level`) — Làm thế nào để áp dụng validation bằng DataAnnotations trên một tham số body trong Minimal API?
- **#196** (`Mid-level`) — Làm thế nào để bật tạo tài liệu OpenAPI tự động cho Minimal API?
- **#197** (`Mid-level`) — Phương thức nào cho phép áp dụng một chính sách phân quyền cho endpoint Minimal API?
- **#198** (`Mid-level`) — Endpoint filter trong Minimal API là gì và nó dùng để làm gì?
- **#199** (`Mid-level`) — Làm thế nào để binding một tham số từ query string trong Minimal API?
- **#200** (`Mid-level`) — Lợi ích chính về hiệu năng của Minimal API so với các controller MVC là gì?
- **#201** (`Mid-level`) — Làm thế nào để triển khai custom parameter binding với TryParse trong Minimal API?
- **#202** (`Mid-level`) — Phương thức nào cho phép thêm metadata OpenAPI tùy chỉnh vào một endpoint Minimal API?
- **#203** (`Mid-level`) — Làm thế nào để triển khai custom parameter binding với BindAsync trong Minimal API?
- **#204** (`Mid-level`) — Trong những trường hợp nào nên ưu tiên Minimal API hơn các controller MVC?
- **#205** (`Mid-level`) — Thực hành tốt nhất để tổ chức các endpoint Minimal API trong một ứng dụng phức tạp là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #188. Minimal API trong ASP.NET Core là gì?
**Mức độ:** `Mid-level`

Minimal API là một cách tiếp cận đơn giản hóa để tạo HTTP API trong ASP.NET Core, được giới thiệu cùng với .NET 6. Chúng cho phép định nghĩa endpoint trực tiếp trong Program.cs mà không cần controller hay cấu hình phức tạp. Cách tiếp cận này giảm boilerplate code và cải thiện hiệu năng cho các API từ đơn giản đến phức tạp vừa phải, đồng thời mang lại trải nghiệm phát triển hiện đại và mang tính hàm hơn.

### #189. Phương thức nào cho phép định nghĩa một endpoint GET trong Minimal API?
**Mức độ:** `Mid-level`

MapGet là phương thức chuyên dụng để đăng ký một endpoint HTTP GET trong Minimal API. Nó nhận tham số là route pattern và một delegate định nghĩa logic xử lý. Phương thức này thuộc nhóm các phương thức Map* cũng bao gồm MapPost, MapPut, MapDelete và MapPatch cho các HTTP verb khác.

### #190. Làm thế nào để binding một route parameter trong endpoint Minimal API?
**Mức độ:** `Mid-level`

Parameter binding cho route parameter trong Minimal API được thực hiện tự động theo quy ước đặt tên. Chỉ cần định nghĩa một tham số trong route pattern giữa dấu ngoặc nhọn, sau đó khai báo một tham số cùng tên trong chữ ký của handler. ASP.NET Core tự động thực hiện binding và chuyển đổi kiểu. Ví dụ, với pattern /users/{id}, một tham số int id sẽ được tự động binding và chuyển đổi.

### #191. Sự khác biệt giữa Results và TypedResults trong Minimal API là gì?
**Mức độ:** `Mid-level`

TypedResults cung cấp kiểm tra kiểu tại thời điểm biên dịch cho các phản hồi HTTP, không giống Results vốn luôn trả về IResult theo cách không định kiểu. Sự khác biệt này cho phép TypedResults cải thiện độ an toàn của mã, tạo thuận lợi cho tích hợp OpenAPI tự động và giúp IDE cung cấp IntelliSense tốt hơn. Dùng TypedResults.Ok<T>() cho các API định kiểu mạnh và chỉ dùng Results.Ok() cho các prototype nhanh hoặc endpoint đơn giản.

### #192. Làm thế nào để inject một service vào handler của Minimal API?
**Mức độ:** `Mid-level`

Dependency injection trong Minimal API được thực hiện đơn giản bằng cách thêm service làm tham số của handler. Hệ thống dependency injection của ASP.NET Core tự động resolve các service đã đăng ký mà không cần thuộc tính đặc biệt. Cách tiếp cận này tuân theo nguyên tắc parameter binding thông minh, trong đó các kiểu phức tạp không thể binding từ request HTTP sẽ được tự động resolve từ container DI.

### #193. Phương thức nào cho phép tạo một route group với tiền tố chung?
**Mức độ:** `Mid-level`

MapGroup cho phép tạo một route group chia sẻ tiền tố chung và các cấu hình dùng chung. Phương thức này trả về một RouteGroupBuilder, trên đó có thể định nghĩa nhiều endpoint bằng Map*, áp dụng filter, chính sách phân quyền hoặc metadata chung. Dùng MapGroup giúp cải thiện tổ chức mã và tránh trùng lặp cấu hình cho các endpoint liên quan về mặt chức năng.

### #194. Trong Minimal API, lợi ích chính của việc sử dụng route group là gì?
**Mức độ:** `Mid-level`

Route group cho phép gom chung cấu hình chung cho nhiều endpoint, bao gồm tiền tố route, filter, chính sách phân quyền và metadata. Việc tập trung hóa này cải thiện khả năng bảo trì mã bằng cách tránh trùng lặp và làm cho cấu trúc API rõ ràng hơn. Ví dụ, một nhóm /api/products có thể chia sẻ một chính sách RequireAuthorization và một filter validation cho tất cả các endpoint của nó.

### #195. Làm thế nào để áp dụng validation bằng DataAnnotations trên một tham số body trong Minimal API?
**Mức độ:** `Mid-level`

Validation bằng DataAnnotations trong Minimal API yêu cầu cài đặt gói Microsoft.AspNetCore.Http.Extensions và thêm một endpoint filter gọi Validator.TryValidateObject. Không giống các controller MVC tự động validation bằng ModelState, Minimal API ủy thác việc validation cho các filter tùy chỉnh hoặc các thư viện như FluentValidation. Cách tiếp cận này cung cấp nhiều linh hoạt hơn nhưng yêu cầu cấu hình rõ ràng để bật validation tự động.

### #196. Làm thế nào để bật tạo tài liệu OpenAPI tự động cho Minimal API?
**Mức độ:** `Mid-level`

Việc tạo OpenAPI trong Minimal API được bật bằng cách thêm service AddEndpointsApiExplorer() vào container DI và UseSwaggerUI() vào pipeline middleware. Các service này tự động phân tích chữ ký của handler để tạo tài liệu OpenAPI. Để cải thiện chất lượng tài liệu, hãy dùng WithOpenApi(), WithTags(), WithDescription() và TypedResults để cung cấp metadata phong phú và các schema phản hồi có định kiểu.

### #197. Phương thức nào cho phép áp dụng một chính sách phân quyền cho endpoint Minimal API?
**Mức độ:** `Mid-level`

RequireAuthorization áp dụng một chính sách phân quyền cho endpoint Minimal API. Phương thức mở rộng này có thể nối chuỗi sau Map* và chấp nhận tên chính sách được định nghĩa trong AddAuthorization, hoặc role hay claim trực tiếp. Nó cho phép bảo mật endpoint một cách dễ dàng mà không cần thuộc tính, sử dụng hệ thống phân quyền của ASP.NET Core theo cách trôi chảy và có thể kết hợp.

### #198. Endpoint filter trong Minimal API là gì và nó dùng để làm gì?
**Mức độ:** `Mid-level`

Endpoint filter là một thành phần chặn việc thực thi endpoint để áp dụng logic xuyên suốt như validation, logging, xử lý lỗi hoặc biến đổi phản hồi. Các filter được áp dụng bằng AddEndpointFilter() và nhận một EndpointFilterInvocationContext cho phép truy cập các tham số và ngắt mạch việc thực thi. Không giống middleware áp dụng toàn cục, filter nhắm đến các endpoint cụ thể với quyền truy cập các tham số có định kiểu.

### #199. Làm thế nào để binding một tham số từ query string trong Minimal API?
**Mức độ:** `Mid-level`

Binding từ query string trong Minimal API được thực hiện tự động cho các kiểu đơn giản không khớp với route parameter. Ví dụ, một tham số string search trong handler sẽ được tự động binding với ?search=value. Để tránh nhập nhằng hoặc buộc binding từ query, hãy dùng thuộc tính [FromQuery]. Cách tiếp cận theo quy ước này giúp đơn giản hóa mã trong khi vẫn rõ ràng khi cần.

### #200. Lợi ích chính về hiệu năng của Minimal API so với các controller MVC là gì?
**Mức độ:** `Mid-level`

Minimal API giảm đáng kể overhead xử lý request bằng cách loại bỏ một số lớp trừu tượng có trong MVC như model binding phức tạp, action filter tự động và phản chiếu (reflection) chuyên sâu. Sự đơn giản hóa này dẫn đến độ trễ giảm và throughput được cải thiện, đặc biệt rõ ràng trong các kịch bản microservice hoặc API tần suất cao. Các benchmark cho thấy mức cải thiện từ 10 đến 30% tùy theo độ phức tạp của endpoint.

### #201. Làm thế nào để triển khai custom parameter binding với TryParse trong Minimal API?
**Mức độ:** `Mid-level`

Custom parameter binding với TryParse yêu cầu thêm một phương thức tĩnh TryParse vào kiểu tùy chỉnh, trả về bool và nhận một string cùng một tham số out. Minimal API tự động phát hiện phương thức này và dùng nó để chuyển đổi các tham số route hoặc query string. Cách tiếp cận này lý tưởng cho các value object hoặc kiểu nghiệp vụ cần logic parsing cụ thể, đồng thời vẫn hiệu năng cao và type-safe.

### #202. Phương thức nào cho phép thêm metadata OpenAPI tùy chỉnh vào một endpoint Minimal API?
**Mức độ:** `Mid-level`

WithOpenApi cho phép làm phong phú tài liệu OpenAPI được tạo tự động bằng cách cung cấp một delegate sửa đổi đối tượng OpenApiOperation. Phương thức này cho phép tùy chỉnh mô tả, các ví dụ request/response, tag, tham số và mọi khía cạnh của tài liệu OpenAPI. Kết hợp WithOpenApi với TypedResults và các DTO được chú thích đảm bảo tài liệu API đầy đủ và chính xác.

### #203. Làm thế nào để triển khai custom parameter binding với BindAsync trong Minimal API?
**Mức độ:** `Mid-level`

BindAsync cung cấp custom parameter binding mạnh hơn TryParse bằng cách cho phép các thao tác bất đồng bộ và truy cập HttpContext. Chỉ cần thêm một phương thức tĩnh async Task<T> BindAsync(HttpContext context, ParameterInfo parameter) vào kiểu tùy chỉnh. Cách tiếp cận này lý tưởng cho các binding phức tạp cần truy vấn cơ sở dữ liệu, validation bất đồng bộ hoặc truy cập header và cookie, đồng thời vẫn hiệu năng cao nhờ tính bất đồng bộ.

### #204. Trong những trường hợp nào nên ưu tiên Minimal API hơn các controller MVC?
**Mức độ:** `Mid-level`

Ưu tiên Minimal API cho các microservice nhẹ, các API từ đơn giản đến phức tạp vừa phải, các prototype nhanh hoặc khi hiệu năng là yếu tố quan trọng. Các controller MVC vẫn được ưu tiên cho các API phức tạp với nhiều logic nghiệp vụ dùng chung, action filter tinh vi, hoặc khi nhóm đã thành thạo các pattern MVC. Lựa chọn phụ thuộc vào sự đánh đổi giữa tính đơn giản, hiệu năng và khả năng bảo trì mã.

### #205. Thực hành tốt nhất để tổ chức các endpoint Minimal API trong một ứng dụng phức tạp là gì?
**Mức độ:** `Mid-level`

Thực hành tốt nhất là tạo các phương thức mở rộng tĩnh nhóm các endpoint theo miền chức năng trong các lớp riêng biệt. Ví dụ, một lớp ProductEndpoints.cs với phương thức MapProductEndpoints(this WebApplication app) chứa tất cả các endpoint liên quan đến sản phẩm. Cách tổ chức này cải thiện khả năng bảo trì, tạo thuận lợi cho kiểm thử đơn vị và tránh một Program.cs quá tải, đồng thời vẫn giữ được tính đơn giản của Minimal API.
