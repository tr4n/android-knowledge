# 14. HttpClient và lệnh gọi API

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#280** (`Mid-level`) — Module Angular nào cần import để sử dụng HttpClient trong ứng dụng?
- **#281** (`Mid-level`) — HttpClient.get() trả về kiểu gì theo mặc định?
- **#282** (`Mid-level`) — Làm thế nào để gán kiểu cho phản hồi của một yêu cầu GET trong Angular?
- **#283** (`Mid-level`) — Sử dụng phương thức HttpClient nào để gửi dữ liệu cần tạo trên server?
- **#284** (`Mid-level`) — Sự khác biệt giữa PUT và PATCH trong HTTP là gì?
- **#285** (`Mid-level`) — Làm thế nào để thêm header HTTP tùy chỉnh vào yêu cầu?
- **#286** (`Mid-level`) — Cách tốt nhất để xây dựng query parameter động là gì?
- **#287** (`Mid-level`) — Làm thế nào để gửi JWT token trong header Authorization?
- **#288** (`Mid-level`) — Tùy chọn nào để bao gồm cookie trong yêu cầu cross-origin?
- **#289** (`Mid-level`) — Làm thế nào để truy cập header phản hồi HTTP trong Angular?
- **#290** (`Mid-level`) — Tùy chọn responseType nào để tải xuống file nhị phân?
- **#291** (`Mid-level`) — Làm thế nào để theo dõi tiến trình tải lên file?
- **#292** (`Mid-level`) — HttpContext trong HttpClient dùng để làm gì?
- **#293** (`Mid-level`) — HTTP interceptor trong Angular dùng để làm gì?
- **#294** (`Mid-level`) — Làm thế nào để tạo functional interceptor trong Angular?
- **#295** (`Mid-level`) — Làm thế nào để sửa đổi header yêu cầu trong interceptor?
- **#296** (`Mid-level`) — Làm thế nào để xử lý lỗi HTTP toàn cục với interceptor?
- **#297** (`Mid-level`) — Sự khác biệt giữa HttpErrorResponse phía client và phía server là gì?
- **#298** (`Mid-level`) — Làm thế nào để tự động thử lại một yêu cầu thất bại với RxJS?
- **#299** (`Mid-level`) — Sử dụng chiến lược retry nào để tránh quá tải server đang lỗi?
- **#300** (`Mid-level`) — Làm thế nào để hủy một yêu cầu HTTP đang thực hiện trong Angular?
- **#301** (`Mid-level`) — Làm thế nào để triển khai một HTTP cache đơn giản với shareReplay?

---

## Câu hỏi & Câu trả lời nhanh

### #280. Module Angular nào cần import để sử dụng HttpClient trong ứng dụng?
**Mức độ:** `Mid-level`

HttpClientModule (hoặc provideHttpClient() với standalone) phải được import để kích hoạt HttpClient. Module này tự động cấu hình các provider cần thiết để inject HttpClient vào các service. Chỉ cần import một lần, thường là trong AppModule hoặc cấu hình standalone của ứng dụng.

### #281. HttpClient.get() trả về kiểu gì theo mặc định?
**Mức độ:** `Mid-level`

Tất cả các phương thức HttpClient trả về một Observable (cold observable) phát ra phản hồi khi nhận được. Observable chỉ khởi tạo yêu cầu khi subscribe. Điều này cho phép kết hợp dễ dàng với các operator RxJS và hủy yêu cầu qua unsubscribe.

### #282. Làm thế nào để gán kiểu cho phản hồi của một yêu cầu GET trong Angular?
**Mức độ:** `Mid-level`

Sử dụng tham số kiểu generic cho phép trình biên dịch TypeScript xác minh kiểu phản hồi. Ví dụ, http.get<User[]>(url) đảm bảo phản hồi là một mảng người dùng. Điều này ngăn ngừa lỗi runtime và kích hoạt tự động hoàn thành IDE để truy cập các thuộc tính phản hồi.

### #283. Sử dụng phương thức HttpClient nào để gửi dữ liệu cần tạo trên server?
**Mức độ:** `Mid-level`

POST là phương thức HTTP chuẩn để tạo tài nguyên mới. Body (tham số thứ hai) chứa dữ liệu cần gửi, được tự động tuần tự hóa thành JSON. PUT dùng cho cập nhật toàn bộ, PATCH cho cập nhật một phần, và GET không mang body.

### #284. Sự khác biệt giữa PUT và PATCH trong HTTP là gì?
**Mức độ:** `Mid-level`

PUT thay thế hoàn toàn tài nguyên bằng body được gửi (idempotent), trong khi PATCH áp dụng sửa đổi một phần. Ví dụ: PUT với { name: 'John' } ghi đè toàn bộ tài nguyên, PATCH chỉ cập nhật name. Trong thực tế, PATCH thường được ưa chuộng để tiết kiệm băng thông.

### #285. Làm thế nào để thêm header HTTP tùy chỉnh vào yêu cầu?
**Mức độ:** `Mid-level`

HttpHeaders là bất biến, mỗi phương thức set hoặc append trả về một instance mới phải được gán lại. Truyền đối tượng headers trong các tùy chọn yêu cầu với { headers: myHeaders }. Các header phổ biến bao gồm Authorization cho token JWT, Content-Type để chỉ định định dạng gửi, và Accept cho định dạng phản hồi mong đợi.

### #286. Cách tốt nhất để xây dựng query parameter động là gì?
**Mức độ:** `Mid-level`

HttpParams cung cấp API fluent và an toàn về kiểu để xây dựng query params. Nó tự động mã hóa các giá trị đặc biệt (khoảng trắng, ký tự UTF-8) và xử lý các trường hợp đặc biệt như giá trị null hoặc array. Ví dụ: new HttpParams().set('page', '1').set('size', '10') tạo ra ?page=1&size=10. Giống như HttpHeaders, HttpParams là bất biến nên phải nối chuỗi các lệnh gọi hoặc gán lại.

### #287. Làm thế nào để gửi JWT token trong header Authorization?
**Mức độ:** `Mid-level`

Định dạng Bearer chuẩn cho token JWT trong header Authorization. Tạo HttpHeaders với set('Authorization', 'Bearer ' + token). Trong môi trường production, sử dụng interceptor để tự động thêm header này vào tất cả các yêu cầu đã xác thực thay vì lặp lại thủ công.

### #288. Tùy chọn nào để bao gồm cookie trong yêu cầu cross-origin?
**Mức độ:** `Mid-level`

withCredentials: true gửi cookie và credentials trong các yêu cầu CORS. Server cũng phải cho phép điều này với Access-Control-Allow-Credentials: true. Hữu ích cho các session dựa trên cookie thay vì JWT. Theo mặc định, cookie không bao giờ được gửi cross-origin vì lý do bảo mật.

### #289. Làm thế nào để truy cập header phản hồi HTTP trong Angular?
**Mức độ:** `Mid-level`

observe: 'response' trả về một HttpResponse<T> đầy đủ với status, header và body. Header có thể truy cập qua response.headers.get('header-name'). Hữu ích để đọc các header như X-Total-Count cho phân trang hoặc ETag cho caching. Theo mặc định, observe: 'body' chỉ trả về body.

### #290. Tùy chọn responseType nào để tải xuống file nhị phân?
**Mức độ:** `Mid-level`

responseType: 'blob' trả về phản hồi dưới dạng Blob, phù hợp với file nhị phân (hình ảnh, PDF, v.v.). Các tùy chọn khác: 'json' (mặc định), 'text', 'arraybuffer'. Khi nhận được Blob, có thể tạo URL.createObjectURL() để tải xuống hoặc hiển thị file trong trình duyệt.

### #291. Làm thế nào để theo dõi tiến trình tải lên file?
**Mức độ:** `Mid-level`

reportProgress: true và observe: 'events' cho phép nhận HttpEvent bao gồm HttpProgressEvent. Các sự kiện này chứa loaded (byte đã gửi) và total (tổng kích thước) để tính phần trăm. Lọc với event.type === HttpEventType.UploadProgress để cô lập các sự kiện tiến trình. Hữu ích để hiển thị thanh tiến trình cho người dùng.

### #292. HttpContext trong HttpClient dùng để làm gì?
**Mức độ:** `Mid-level`

HttpContext cho phép truyền siêu dữ liệu an toàn về kiểu qua chuỗi interceptor mà không làm ô nhiễm header hoặc params. Định nghĩa một HttpContextToken<T> cho mỗi siêu dữ liệu (ví dụ: bỏ qua auth, bật cache). Interceptor đọc các token này với req.context.get(token). Hữu ích cho các hành vi có điều kiện trong interceptor.

### #293. HTTP interceptor trong Angular dùng để làm gì?
**Mức độ:** `Mid-level`

Interceptor cho phép chặn và sửa đổi tất cả các yêu cầu và phản hồi HTTP một cách tập trung. Các trường hợp sử dụng điển hình: thêm token xác thực, ghi log yêu cầu, xử lý lỗi toàn cục, biến đổi phản hồi, thêm trạng thái loading. Mỗi interceptor gọi next.handle() để chuyển đến cái tiếp theo trong chuỗi.

### #294. Làm thế nào để tạo functional interceptor trong Angular?
**Mức độ:** `Mid-level`

Từ Angular 15, functional interceptor là phương pháp được khuyến nghị. Tạo một hàm kiểu HttpInterceptorFn nhận (req, next) và trả về next(req). Đăng ký với provideHttpClient(withInterceptors([authInterceptor])). Đơn giản hơn class-based interceptor vì không cần @Injectable hay provider HTTP_INTERCEPTORS.

### #295. Làm thế nào để sửa đổi header yêu cầu trong interceptor?
**Mức độ:** `Mid-level`

HttpRequest là bất biến theo thiết kế, vì vậy bạn phải sao chép yêu cầu bằng req.clone({ headers: newHeaders }) hoặc lối tắt req.clone({ setHeaders: { 'Authorization': token } }). Sau đó truyền bản sao cho next.handle(). Tính bất biến đảm bảo rằng một interceptor không thể vô tình làm hỏng yêu cầu cho các interceptor khác trong chuỗi, đảm bảo tính dự đoán được của hệ thống.

### #296. Làm thế nào để xử lý lỗi HTTP toàn cục với interceptor?
**Mức độ:** `Mid-level`

Sử dụng pipe(catchError()) trên next.handle(req) để chặn lỗi. Kiểm tra error instanceof HttpErrorResponse để phân biệt lỗi mạng (error.status === 0) và lỗi server (4xx, 5xx). Có thể ghi log, hiển thị thông báo, chuyển hướng đến trang đăng nhập (401), hoặc thử lại với retry. Trả về throwError hoặc EMPTY tùy nhu cầu.

### #297. Sự khác biệt giữa HttpErrorResponse phía client và phía server là gì?
**Mức độ:** `Mid-level`

error.status === 0 cho biết lỗi mạng/client (không có kết nối, CORS bị chặn, yêu cầu bị hủy). error.status >= 400 cho biết lỗi server với status HTTP (404, 500, v.v.). Phía client: error.error là một ErrorEvent. Phía server: error.error chứa body phản hồi. Quan trọng để phân biệt cả hai để hiển thị thông báo đúng cho người dùng.

### #298. Làm thế nào để tự động thử lại một yêu cầu thất bại với RxJS?
**Mức độ:** `Mid-level`

Toán tử retry(n) tự động thử lại n lần khi có lỗi. Ví dụ: http.get(url).pipe(retry(3)) thử lại tối đa 3 lần. Đối với các chiến lược nâng cao (exponential backoff), sử dụng retryWhen() hoặc retry({ count: 3, delay: 1000 }). Cẩn thận chỉ thử lại các lỗi mạng/tạm thời, không phải 4xx (lỗi client).

### #299. Sử dụng chiến lược retry nào để tránh quá tải server đang lỗi?
**Mức độ:** `Mid-level`

Exponential backoff tăng dần độ trễ giữa mỗi lần retry (1s, 2s, 4s, 8s...). Triển khai với retryWhen() + delayWhen() hoặc cấu hình retry({ delay: (retryCount) => retryCount * 1000 }). Điều này cho server thời gian phục hồi và tránh hiệu ứng thundering herd. Thêm jitter ngẫu nhiên để phân tán các lần retry.

### #300. Làm thế nào để hủy một yêu cầu HTTP đang thực hiện trong Angular?
**Mức độ:** `Mid-level`

Hủy đăng ký Observable tự động hủy yêu cầu HTTP qua AbortController bên dưới. Mẫu phổ biến: takeUntil(destroy$) để hủy khi component bị hủy. Các yêu cầu bị hủy ném ra lỗi với error.status === 0. Hữu ích để tránh rò rỉ bộ nhớ và tiết kiệm băng thông trên các yêu cầu cũ.

### #301. Làm thế nào để triển khai một HTTP cache đơn giản với shareReplay?
**Mức độ:** `Mid-level`

shareReplay(1) chuyển đổi cold Observable thành hot và cache giá trị phát ra cuối cùng. Tất cả subscriber nhận giá trị đã cache mà không phát lại yêu cầu HTTP. Ví dụ: private cache$ = http.get(url).pipe(shareReplay(1)). Hạn chế: cache trong bộ nhớ (mất khi refresh), không có invalidation tự động. Đối với cache nâng cao, sử dụng interceptor hoặc thư viện như @ngneat/cashew.
