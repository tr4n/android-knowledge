# 16. Framework web Go

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#316** (`Mid-level`) — Điều gì chủ yếu phân biệt Gin với các framework web Go khác?
- **#317** (`Mid-level`) — Trong Gin, làm thế nào để trích xuất một tham số route động /users/:id?
- **#318** (`Mid-level`) — Ưu điểm chính của Fiber so với Gin và Echo là gì?
- **#319** (`Mid-level`) — Làm thế nào để triển khai middleware trong Gin chạy trước tất cả các handler?
- **#320** (`Mid-level`) — Trong Echo, sự khác biệt giữa echo.GET và echo.Group là gì?
- **#321** (`Mid-level`) — Làm thế nào để tự động validate JSON body của một request trong Gin?
- **#322** (`Mid-level`) — Điều gì đặc trưng cho Chi so với các framework web Go khác?
- **#323** (`Mid-level`) — Trong Gin, làm thế nào để trả về một phản hồi JSON với mã trạng thái tùy chỉnh?
- **#324** (`Mid-level`) — Làm thế nào để xử lý các query parameter tùy chọn trong Echo?
- **#325** (`Mid-level`) — Best practice để xử lý lỗi trong một handler Gin là gì?
- **#326** (`Mid-level`) — Trong Fiber, làm thế nào để lấy tất cả các HTTP header của request?
- **#327** (`Mid-level`) — Làm thế nào để triển khai một middleware logging trong Echo?
- **#328** (`Mid-level`) — Vai trò của c.Next() trong một middleware Gin là gì?
- **#329** (`Mid-level`) — Làm thế nào để xử lý việc tải file lên trong Fiber?
- **#330** (`Mid-level`) — Trong Gin, làm thế nào để định nghĩa một nhóm route có xác thực?
- **#331** (`Mid-level`) — Sự khác biệt giữa c.Bind() và c.ShouldBind() trong Gin là gì?
- **#332** (`Mid-level`) — Làm thế nào để triển khai rate limiting trong một framework web Go?
- **#333** (`Mid-level`) — Trong Echo, làm thế nào để xử lý đúng một context phải được dùng trong một goroutine?
- **#334** (`Mid-level`) — Best practice để xử lý CORS trong một REST API Go là gì?
- **#335** (`Mid-level`) — Làm thế nào để chọn giữa Gin, Echo, Fiber và Chi cho một dự án mới?

---

## Câu hỏi & Câu trả lời nhanh

### #316. Điều gì chủ yếu phân biệt Gin với các framework web Go khác?
**Mức độ:** `Mid-level`

Gin được biết đến với hiệu năng cao nhờ router dựa trên radix tree với zero allocation. Nó cung cấp API tương tự Martini nhưng với hiệu năng cao hơn đến 40 lần. Gin cũng bao gồm validation JSON tích hợp sẵn và xử lý middleware mạnh mẽ, khiến nó trở thành lựa chọn phổ biến cho các REST API hiệu năng cao.

### #317. Trong Gin, làm thế nào để trích xuất một tham số route động /users/:id?
**Mức độ:** `Mid-level`

Gin sử dụng c.Param để trích xuất các tham số route động được định nghĩa bằng dấu hai chấm. Cú pháp đơn giản và trực tiếp: tên tham số khớp chính xác với tên được định nghĩa trong route. Phương thức này trả về một chuỗi và sau đó cần được chuyển đổi nếu cần sang kiểu mong muốn.

### #318. Ưu điểm chính của Fiber so với Gin và Echo là gì?
**Mức độ:** `Mid-level`

Fiber được xây dựng trên Fasthttp thay vì net/http tiêu chuẩn, cho phép nó đạt được hiệu năng vượt trội với mức sử dụng bộ nhớ giảm. Nó cung cấp API lấy cảm hứng từ Express.js, quen thuộc với các nhà phát triển Node.js. Tuy nhiên, cách tiếp cận này có nghĩa là nó không tương thích với middleware net/http tiêu chuẩn và yêu cầu middleware riêng cụ thể của nó.

### #319. Làm thế nào để triển khai middleware trong Gin chạy trước tất cả các handler?
**Mức độ:** `Mid-level`

Gin sử dụng router.Use() để đăng ký middleware toàn cục chạy cho tất cả các request. Middleware phải gọi c.Next() để chuyển sang handler tiếp theo trong chuỗi, hoặc c.Abort() để dừng thực thi. Middleware cũng có thể đặt giá trị trong context bằng c.Set() để chia sẻ chúng với các handler tiếp theo.

### #320. Trong Echo, sự khác biệt giữa echo.GET và echo.Group là gì?
**Mức độ:** `Mid-level`

echo.GET đăng ký một handler cho một route GET cụ thể, trong khi echo.Group tạo một nhóm các route chia sẻ tiền tố chung và middleware. Các nhóm cho phép tổ chức route theo cấp bậc và áp dụng middleware cụ thể chỉ cho một số route nhất định, chẳng hạn như xác thực cho một nhóm /api/admin.

### #321. Làm thế nào để tự động validate JSON body của một request trong Gin?
**Mức độ:** `Mid-level`

Gin sử dụng c.ShouldBindJSON() với struct tags để tự động validate JSON. Các tag binding cho phép định nghĩa các quy tắc validation (required, min, max, email, v.v.) nhờ thư viện validator. Nếu validation thất bại, ShouldBindJSON trả về một lỗi chi tiết cần được xử lý một cách rõ ràng, khác với BindJSON tự động trả về lỗi 400.

### #322. Điều gì đặc trưng cho Chi so với các framework web Go khác?
**Mức độ:** `Mid-level`

Chi nổi bật bởi tính nhẹ và khả năng tương thích hoàn toàn với net/http tiêu chuẩn. Nó không giới thiệu các kiểu handler hoặc context mới, cho phép sử dụng trực tiếp http.HandlerFunc. Chi cung cấp routing mạnh mẽ với sub-router, đồng thời vẫn là một thư viện đơn giản thay vì một framework hoàn chỉnh, mang lại nhiều tính linh hoạt và quyền kiểm soát hơn cho nhà phát triển.

### #323. Trong Gin, làm thế nào để trả về một phản hồi JSON với mã trạng thái tùy chỉnh?
**Mức độ:** `Mid-level`

Gin cung cấp c.JSON() nhận mã trạng thái HTTP làm tham số đầu tiên và đối tượng cần serialize thành JSON làm tham số thứ hai. Phương thức này tự động đặt header Content-Type thành application/json và serialize đối tượng. Đối với lỗi, có thể dùng c.AbortWithStatusJSON() cũng dừng việc thực thi các middleware tiếp theo.

### #324. Làm thế nào để xử lý các query parameter tùy chọn trong Echo?
**Mức độ:** `Mid-level`

Echo sử dụng c.QueryParam("name") để lấy các query parameter. Phương thức này trả về một chuỗi rỗng nếu tham số không tồn tại, giúp dễ dàng xử lý các tham số tùy chọn. Đối với giá trị mặc định hoặc chuyển đổi kiểu, có thể dùng c.QueryParamDefault() hoặc c.QueryParams() trả về tất cả tham số trong một map.

### #325. Best practice để xử lý lỗi trong một handler Gin là gì?
**Mức độ:** `Mid-level`

Best practice là kiểm tra lỗi và trả về các phản hồi JSON có cấu trúc với mã trạng thái HTTP phù hợp. Sử dụng c.AbortWithStatusJSON() để dừng việc thực thi các middleware tiếp theo khi có lỗi. Nên tạo các kiểu lỗi chuẩn hóa với thông điệp rõ ràng và ghi log lỗi máy chủ trước khi trả về phản hồi chung cho client.

### #326. Trong Fiber, làm thế nào để lấy tất cả các HTTP header của request?
**Mức độ:** `Mid-level`

Fiber cung cấp c.GetReqHeaders() trả về một map chứa tất cả các header của request. Đối với một header cụ thể, sử dụng c.Get("Header-Name") sẽ hiệu quả hơn. Fiber dựa trên Fasthttp lưu trữ header khác với net/http tiêu chuẩn, với các tối ưu hóa để giảm cấp phát bộ nhớ và cải thiện hiệu năng.

### #327. Làm thế nào để triển khai một middleware logging trong Echo?
**Mức độ:** `Mid-level`

Echo cung cấp một middleware Logger tích hợp sẵn có thể được dùng với e.Use(middleware.Logger()). Đối với middleware tùy chỉnh, tạo một hàm trả về echo.MiddlewareFunc và gọi next(c) để chuyển sang handler tiếp theo. Middleware có thể ghi log trước và sau khi thực thi handler bằng cách đặt code xung quanh lệnh gọi next(c).

### #328. Vai trò của c.Next() trong một middleware Gin là gì?
**Mức độ:** `Mid-level`

c.Next() thực thi các handler tiếp theo trong chuỗi middleware, sau đó trở về điểm gọi. Điều này cho phép thực thi code trước và sau các handler tiếp theo, hữu ích để đo thời gian phản hồi hoặc ghi log. Nếu c.Next() không được gọi, các handler tiếp theo sẽ không được thực thi. c.Abort() có thể được dùng để dừng hoàn toàn chuỗi thực thi.

### #329. Làm thế nào để xử lý việc tải file lên trong Fiber?
**Mức độ:** `Mid-level`

Fiber sử dụng c.FormFile("fieldname") để lấy một file đã tải lên từ form multipart. Phương thức này trả về một con trỏ tới multipart.FileHeader. Để lưu file, dùng c.SaveFile(fileHeader, path). Fiber cũng hỗ trợ MultipartForm() để xử lý nhiều file cùng lúc và đặt giới hạn kích thước với app.Settings.BodyLimit.

### #330. Trong Gin, làm thế nào để định nghĩa một nhóm route có xác thực?
**Mức độ:** `Mid-level`

Gin cho phép tạo các nhóm route với router.Group() và áp dụng middleware cụ thể cho nhóm bằng .Use(). Middleware được định nghĩa trên một nhóm chỉ áp dụng cho các route trong nhóm đó và các nhóm con của nó. Điều này lý tưởng để áp dụng middleware xác thực cho tất cả các route /api/admin chẳng hạn, mà không ảnh hưởng đến các route công khai.

### #331. Sự khác biệt giữa c.Bind() và c.ShouldBind() trong Gin là gì?
**Mức độ:** `Mid-level`

c.Bind() tự động trả về lỗi 400 cho client nếu binding thất bại và dừng thực thi, trong khi c.ShouldBind() chỉ đơn giản trả về lỗi cho code gọi, cho phép xử lý tùy chỉnh. c.ShouldBind() cung cấp nhiều quyền kiểm soát hơn để tùy chỉnh thông điệp lỗi hoặc thực hiện các validation bổ sung trước khi phản hồi cho client.

### #332. Làm thế nào để triển khai rate limiting trong một framework web Go?
**Mức độ:** `Mid-level`

Hầu hết các framework Go hỗ trợ rate limiting thông qua middleware bên thứ ba. Đối với Gin và Echo, sử dụng golang.org/x/time/rate với một middleware tùy chỉnh kiểm tra limiter theo IP hoặc người dùng. Fiber bao gồm một middleware rate limiting tích hợp sẵn. Nên sử dụng một store phân tán như Redis cho rate limiting trong production với nhiều instance, thay vì một map trong bộ nhớ.

### #333. Trong Echo, làm thế nào để xử lý đúng một context phải được dùng trong một goroutine?
**Mức độ:** `Mid-level`

Khi một context Echo phải được dùng trong một goroutine, không bao giờ truyền trực tiếp context gốc vì nó sẽ được tái sử dụng sau khi handler kết thúc. Bắt buộc phải tạo một bản sao với c.Echo().AcquireContext() hoặc chỉ trích xuất dữ liệu cần thiết trước khi khởi chạy goroutine. Điều này tránh được race condition và các lỗi tinh vi liên quan đến việc tái sử dụng context.

### #334. Best practice để xử lý CORS trong một REST API Go là gì?
**Mức độ:** `Mid-level`

Best practice là sử dụng một middleware CORS chuyên dụng thay vì xử lý các header thủ công. Gin, Echo và Fiber đều có middleware CORS tích hợp sẵn hoặc có sẵn qua các package chính thức. Điều quan trọng là cấu hình chính xác các origin được phép trong production (tránh AllowOrigins: "*"), định nghĩa các phương thức HTTP được phép và xử lý credentials đúng cách với AllowCredentials.

### #335. Làm thế nào để chọn giữa Gin, Echo, Fiber và Chi cho một dự án mới?
**Mức độ:** `Mid-level`

Lựa chọn phụ thuộc vào các ưu tiên của dự án. Gin cung cấp sự cân bằng tốt nhất giữa hiệu năng/tính năng với một cộng đồng lớn. Echo tương tự Gin với API hơi khác. Fiber là hiệu năng cao nhất nhờ Fasthttp nhưng không tương thích với net/http. Chi là nhẹ nhất và tương thích với net/http tiêu chuẩn, lý tưởng cho những ai thích sự đơn giản và khả năng tương thích. Đối với một REST API cổ điển, Gin hoặc Echo được khuyến nghị.
