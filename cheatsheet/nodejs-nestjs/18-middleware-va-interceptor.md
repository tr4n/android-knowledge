# 18. Middleware và Interceptor

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#369** (`Mid-level`) — Middleware trong NestJS là gì?
- **#370** (`Mid-level`) — Interceptor trong NestJS là gì?
- **#371** (`Mid-level`) — Sự khác biệt chính giữa middleware và interceptor là gì?
- **#372** (`Mid-level`) — Các thành phần trong NestJS thực thi theo thứ tự nào?
- **#373** (`Mid-level`) — Làm thế nào để áp dụng middleware toàn cục trong NestJS?
- **#374** (`Mid-level`) — Phương thức intercept() của một interceptor trả về gì?
- **#375** (`Mid-level`) — Dùng toán tử RxJS nào để biến đổi response trong interceptor?
- **#376** (`Mid-level`) — Vai trò của toán tử tap() trong một interceptor là gì?
- **#377** (`Mid-level`) — Làm thế nào để xử lý lỗi trong interceptor với RxJS?
- **#378** (`Mid-level`) — Làm thế nào để truy cập metadata của route trong interceptor?
- **#379** (`Mid-level`) — Trường hợp sử dụng chính của một interceptor logging là gì?
- **#380** (`Mid-level`) — Làm thế nào để triển khai hệ thống caching bằng interceptor?
- **#381** (`Mid-level`) — Sự khác biệt giữa @UseInterceptors() cục bộ và APP_INTERCEPTOR toàn cục là gì?
- **#382** (`Mid-level`) — Làm thế nào để thêm timeout toàn cục cho request bằng interceptor?
- **#383** (`Mid-level`) — Dùng toán tử RxJS nào để thử lại request khi thất bại?
- **#384** (`Mid-level`) — Làm thế nào để biến đổi tất cả response để thêm timestamp?
- **#385** (`Mid-level`) — Khi nào nên dùng middleware thay vì interceptor?
- **#386** (`Mid-level`) — Làm thế nào để loại trừ một số route khỏi middleware toàn cục?
- **#387** (`Mid-level`) — Làm thế nào để kết hợp nhiều toán tử RxJS trong một interceptor?
- **#388** (`Mid-level`) — Thực hành tốt nhất cho một interceptor giám sát hiệu năng là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #369. Middleware trong NestJS là gì?
**Mức độ:** `Mid-level`

Middleware là một hàm được thực thi trước route handler. Nó có quyền truy cập vào các đối tượng request và response, và có thể thay đổi request, response, kết thúc chu trình request-response, hoặc chuyển sang middleware tiếp theo bằng next(). Middleware lý tưởng cho việc logging, xác thực cơ bản, hoặc thay đổi header. Chúng được thực thi theo thứ tự khai báo.

### #370. Interceptor trong NestJS là gì?
**Mức độ:** `Mid-level`

Interceptor là một class với decorator @Injectable() triển khai NestInterceptor. Nó cho phép chặn các request trước và sau khi route handler được thực thi. Nhờ RxJS, nó có thể biến đổi kết quả, xử lý lỗi, thêm caching, đo lường hiệu năng, hoặc ghi log response. Interceptor cung cấp nhiều quyền kiểm soát hơn middleware đối với toàn bộ vòng đời.

### #371. Sự khác biệt chính giữa middleware và interceptor là gì?
**Mức độ:** `Mid-level`

Middleware thực thi trước handler và không có quyền truy cập vào response cuối cùng. Interceptor sử dụng RxJS và có thể hoạt động trước VÀ sau khi thực thi, cho phép biến đổi response. Middleware đơn giản hơn cho các tác vụ cơ bản như ghi log request, trong khi interceptor mạnh mẽ hơn cho việc biến đổi dữ liệu, xử lý lỗi, hoặc triển khai caching.

### #372. Các thành phần trong NestJS thực thi theo thứ tự nào?
**Mức độ:** `Mid-level`

Thứ tự thực thi trong NestJS là: Middlewares → Guards → Interceptors (before) → Pipes → Route Handler → Interceptors (after) → Exception Filters. Middleware thực thi đầu tiên cho các tác vụ cơ bản, guard kiểm tra phân quyền, interceptor bao quanh việc thực thi, pipe xác thực và biến đổi dữ liệu, sau đó đến route handler. Exception filter bắt tất cả các lỗi.

### #373. Làm thế nào để áp dụng middleware toàn cục trong NestJS?
**Mức độ:** `Mid-level`

Để áp dụng middleware toàn cục, hãy dùng phương thức configure() trong một module và gọi apply().forRoutes('*') cho tất cả các route, hoặc chỉ định các route cụ thể. Middleware toàn cục cũng có thể được cấu hình bằng app.use() trong main.ts cho các middleware Express cổ điển như cors() hoặc helmet(). Cấu hình trong module mang lại nhiều linh hoạt hơn và tích hợp với dependency injection.

### #374. Phương thức intercept() của một interceptor trả về gì?
**Mức độ:** `Mid-level`

Phương thức intercept() trả về một Observable của RxJS. Nó nhận execution context và một CallHandler, và phải trả về một Observable có thể được biến đổi bằng các toán tử RxJS như map(), tap(), catchError(), hoặc timeout(). CallHandler.handle() trả về một Observable phát ra giá trị trả về của route handler. Kiến trúc này cho phép thao tác mạnh mẽ với luồng dữ liệu.

### #375. Dùng toán tử RxJS nào để biến đổi response trong interceptor?
**Mức độ:** `Mid-level`

Toán tử map() được dùng để biến đổi response trong interceptor. Nó nhận giá trị do Observable phát ra và biến đổi nó thành một giá trị mới. Ví dụ, nó có thể thêm metadata, định dạng dữ liệu, hoặc bọc response trong một đối tượng chuẩn. map() là đồng bộ và phải trả về một giá trị đã biến đổi. Đối với các tác dụng phụ mà không biến đổi, hãy dùng tap().

### #376. Vai trò của toán tử tap() trong một interceptor là gì?
**Mức độ:** `Mid-level`

Toán tử tap() cho phép thực thi các tác dụng phụ mà không sửa đổi giá trị do Observable phát ra. Nó lý tưởng cho logging, metric, hoặc thông báo. Khác với map(), tap() không biến đổi dữ liệu và trả về cùng một giá trị. Nó thường được dùng để ghi log request và response, gửi metric đến hệ thống giám sát, hoặc kích hoạt sự kiện.

### #377. Làm thế nào để xử lý lỗi trong interceptor với RxJS?
**Mức độ:** `Mid-level`

Toán tử catchError() xử lý lỗi trong interceptor. Nó chặn các lỗi do Observable phát ra và có thể biến đổi, ghi log, hoặc trả về giá trị mặc định bằng of(). Điều quan trọng là phải trả về một Observable trong catchError(). Để truyền lỗi sau khi ghi log, hãy dùng throwError(). catchError() chỉ thực thi nếu có lỗi xảy ra trong route handler hoặc các toán tử trước đó.

### #378. Làm thế nào để truy cập metadata của route trong interceptor?
**Mức độ:** `Mid-level`

Trong một interceptor, hãy dùng Reflector để truy cập metadata được định nghĩa bằng SetMetadata() hoặc các decorator tùy chỉnh. ExecutionContext cho phép lấy handler và class controller thông qua getHandler() và getClass(). Sau đó Reflector.get() hoặc getAllAndOverride() lấy metadata. Cách tiếp cận này hữu ích để triển khai caching có chọn lọc, biến đổi có điều kiện, hoặc các quy tắc nghiệp vụ dựa trên annotation.

### #379. Trường hợp sử dụng chính của một interceptor logging là gì?
**Mức độ:** `Mid-level`

Một interceptor logging tự động ghi lại thông tin request và response cho tất cả các route. Nó có thể ghi log URL, phương thức HTTP, thời gian thực thi, status code, và dữ liệu response. Dùng tap() trước và sau handler cho phép đo lường hiệu năng. Việc ghi log tập trung trong một interceptor tránh trùng lặp mã và đảm bảo tính nhất quán. Nó cũng có thể bao gồm correlation ID cho distributed tracing.

### #380. Làm thế nào để triển khai hệ thống caching bằng interceptor?
**Mức độ:** `Mid-level`

Một interceptor cache trước tiên kiểm tra xem response có tồn tại trong cache (Redis, bộ nhớ) bằng cách dùng khóa route. Nếu dữ liệu đã được cache, nó trả về of(cachedData) mà không gọi handler. Nếu không, nó gọi next.handle() và dùng tap() để lưu response vào cache với một TTL. Interceptor có thể đọc metadata để xác định thời lượng cache hoặc tắt caching trên một số route. Cách tiếp cận này tập trung hóa logic caching.

### #381. Sự khác biệt giữa @UseInterceptors() cục bộ và APP_INTERCEPTOR toàn cục là gì?
**Mức độ:** `Mid-level`

Decorator @UseInterceptors() áp dụng một interceptor cho một controller hoặc phương thức cụ thể, cho phép cấu hình có mục tiêu. APP_INTERCEPTOR được đăng ký trong providers áp dụng interceptor toàn cục cho tất cả các route của ứng dụng. Interceptor toàn cục thực thi trước, theo sau là interceptor cục bộ. Interceptor cục bộ cho phép truyền tham số động, trong khi interceptor toàn cục dùng chung một instance cho toàn bộ ứng dụng.

### #382. Làm thế nào để thêm timeout toàn cục cho request bằng interceptor?
**Mức độ:** `Mid-level`

Toán tử timeout() của RxJS cho phép xác định độ trễ thực thi tối đa. Nếu Observable không hoàn thành trong thời gian đó, timeout() phát ra một TimeoutError. Nó phải được áp dụng sau next.handle() và trước các toán tử biến đổi khác. timeout() có thể được kết hợp với catchError() để trả về response tùy chỉnh khi timeout. Metadata tùy chỉnh có thể xác định các timeout khác nhau cho mỗi route.

### #383. Dùng toán tử RxJS nào để thử lại request khi thất bại?
**Mức độ:** `Mid-level`

Toán tử retry() tự động thử lại một request khi có lỗi. Nó nhận một số lần thử hoặc cấu hình nâng cao với retryWhen(). Để retry thông minh với exponential backoff, hãy kết hợp retryWhen() với delay() và take(). retry() phải được đặt trước catchError() để cho phép các lần thử trước khi xử lý lỗi cuối cùng. Cách tiếp cận này hữu ích cho các lệnh gọi API bên ngoài không ổn định hoặc các vấn đề mạng tạm thời.

### #384. Làm thế nào để biến đổi tất cả response để thêm timestamp?
**Mức độ:** `Mid-level`

Cần tạo một interceptor toàn cục sử dụng map() để biến đổi mỗi response. Toán tử map() nhận dữ liệu từ route handler và trả về một đối tượng mới chứa dữ liệu gốc cộng với một timestamp. Ví dụ: map(data => ({ data, timestamp: Date.now() })). Interceptor này phải được đăng ký là APP_INTERCEPTOR để áp dụng cho tất cả các route. Kỹ thuật này chuẩn hóa định dạng response API.

### #385. Khi nào nên dùng middleware thay vì interceptor?
**Mức độ:** `Mid-level`

Dùng middleware cho các tác vụ đơn giản trước route handler mà không cần truy cập response: parsing cookie, CORS, nén, parsing body, xác thực cơ bản, ghi log request. Middleware nhẹ hơn và dễ tích hợp với hệ sinh thái Express. Dùng interceptor khi bạn cần biến đổi response, xử lý các lỗi cụ thể, triển khai caching, hoặc đo lường hiệu năng bằng RxJS.

### #386. Làm thế nào để loại trừ một số route khỏi middleware toàn cục?
**Mức độ:** `Mid-level`

Trong phương thức configure() của module, hãy dùng apply().exclude() để chỉ định các route cần loại trừ, sau đó forRoutes() để xác định các route mục tiêu. exclude() chấp nhận đường dẫn dạng chuỗi, mẫu với wildcard, hoặc các đối tượng có path và method. Ví dụ: exclude('/health', '/metrics').forRoutes('*'). Cách tiếp cận này cho phép tắt middleware trên các endpoint công khai hoặc healthcheck trong khi vẫn giữ nó hoạt động ở nơi khác.

### #387. Làm thế nào để kết hợp nhiều toán tử RxJS trong một interceptor?
**Mức độ:** `Mid-level`

Các toán tử RxJS được nối chuỗi bằng phương thức pipe() sau next.handle(). Thứ tự toán tử quan trọng: timeout() trước cho độ trễ, retry() cho các lần thử, map() cho biến đổi, tap() cho logging, catchError() cuối cùng cho xử lý lỗi. Ví dụ: next.handle().pipe(timeout(5000), retry(3), map(data => transform(data)), tap(data => log(data)), catchError(err => handleError(err))). Cách kết hợp này cho phép quản lý hoàn chỉnh luồng dữ liệu.

### #388. Thực hành tốt nhất cho một interceptor giám sát hiệu năng là gì?
**Mức độ:** `Mid-level`

Một interceptor hiệu năng phải ghi lại timestamp trước next.handle(), dùng tap() để ghi lại timestamp kết thúc và tính toán thời lượng, sau đó ghi log hoặc gửi metric. Nó có thể đọc metadata của route để xác định các endpoint chậm. Để có độ chính xác cao hơn, hãy dùng performance.now() thay vì Date.now(). Interceptor cũng có thể tích hợp các ngưỡng hiệu năng và kích hoạt cảnh báo nếu thời gian vượt quá giới hạn. Kết hợp với correlation ID cho distributed tracing.
