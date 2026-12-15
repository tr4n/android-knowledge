# 14. HttpClient & Networking

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#266** (`Mid-level`) — Tại sao nên dùng IHttpClientFactory thay vì khởi tạo HttpClient trực tiếp?
- **#267** (`Mid-level`) — Sự khác biệt chính giữa Named Client và Typed Client là gì?
- **#268** (`Mid-level`) — Làm thế nào để cấu hình timeout toàn cục cho tất cả các instance HttpClient trong một ứng dụng?
- **#269** (`Mid-level`) — Phương thức nào cho phép đọc body của phản hồi HTTP dưới dạng chuỗi?
- **#270** (`Mid-level`) — Vai trò của DelegatingHandler trong pipeline HttpClient là gì?
- **#271** (`Mid-level`) — Làm thế nào để cấu hình địa chỉ cơ sở (BaseAddress) cho một HttpClient có tên?
- **#272** (`Mid-level`) — Sử dụng loại nội dung nào để gửi dữ liệu JSON trong một yêu cầu POST?
- **#273** (`Mid-level`) — Làm thế nào để xử lý đúng một HttpRequestException trong khi gọi HTTP?
- **#274** (`Mid-level`) — Phương pháp tốt nhất để triển khai một chính sách retry với Polly là gì?
- **#275** (`Mid-level`) — Mục đích của CancellationToken trong các lệnh gọi HttpClient là gì?
- **#276** (`Mid-level`) — Làm thế nào để thêm header xác thực Bearer vào tất cả các yêu cầu của một HttpClient?
- **#277** (`Mid-level`) — Sự khác biệt giữa SendAsync và các phương thức tiện lợi như GetAsync là gì?
- **#278** (`Mid-level`) — Làm thế nào để tự động giải tuần tự hóa phản hồi JSON thành đối tượng có kiểu mạnh?
- **#279** (`Mid-level`) — Lợi thế của FormUrlEncodedContent so với StringContent đối với biểu mẫu là gì?
- **#280** (`Mid-level`) — Làm thế nào để tùy chỉnh HttpClientHandler để bỏ qua lỗi chứng chỉ SSL trong môi trường phát triển?
- **#281** (`Mid-level`) — Tại sao nên dùng SocketsHttpHandler với PooledConnectionLifetime thay vì HttpClientHandler mặc định?
- **#282** (`Mid-level`) — Sự khác biệt giữa HttpCompletionOption.ResponseContentRead và ResponseHeadersRead là gì?
- **#283** (`Mid-level`) — Cách tiếp cận tốt nhất để kiểm thử mã sử dụng HttpClient là gì?
- **#284** (`Mid-level`) — Tác động đến hiệu suất khi tạo một HttpClient trong khối using cho mỗi yêu cầu là gì?
- **#285** (`Mid-level`) — Làm thế nào để triển khai một circuit breaker với Polly để bảo vệ khỏi một API bên ngoài bị lỗi?

---

## Câu hỏi & Câu trả lời nhanh

### #266. Tại sao nên dùng IHttpClientFactory thay vì khởi tạo HttpClient trực tiếp?
**Mức độ:** `Mid-level`

IHttpClientFactory tự động quản lý vòng đời của các instance HttpClient và ngăn chặn socket exhaustion. Việc khởi tạo HttpClient trực tiếp trong một câu lệnh using có thể gây ra vấn đề kết nối ở trạng thái TIME_WAIT vẫn mở ngay cả sau khi disposal. Sử dụng IHttpClientFactory cũng cho phép cấu hình các chính sách phục hồi với Polly và quản lý connection pooling hiệu quả.

### #267. Sự khác biệt chính giữa Named Client và Typed Client là gì?
**Mức độ:** `Mid-level`

Typed Client đóng gói logic gọi HTTP trong một lớp chuyên dụng với dependency injection, trong khi Named Client được lấy qua IHttpClientFactory.CreateClient(name). Typed Client cung cấp sự phân tách trách nhiệm tốt hơn và tạo điều kiện cho unit testing bằng cách đóng gói cấu hình và logic nghiệp vụ. Named Client hữu ích cho các trường hợp đơn giản cần nhiều cấu hình khác nhau mà không có logic nghiệp vụ phức tạp.

### #268. Làm thế nào để cấu hình timeout toàn cục cho tất cả các instance HttpClient trong một ứng dụng?
**Mức độ:** `Mid-level`

Cấu hình timeout qua ConfigurePrimaryHttpMessageHandler cho phép định nghĩa timeout ở cấp độ handler áp dụng cho tất cả các client được tạo bởi factory. Cách tiếp cận này tập trung hóa cấu hình và tránh lặp lại mã. Cũng có thể cấu hình timeout riêng lẻ trên từng HttpClient, nhưng điều này trở nên khó bảo trì trong một ứng dụng lớn với nhiều client được cấu hình.

### #269. Phương thức nào cho phép đọc body của phản hồi HTTP dưới dạng chuỗi?
**Mức độ:** `Mid-level`

Phương thức ReadAsStringAsync là phương thức tiêu chuẩn để đọc nội dung của HttpResponseMessage dưới dạng chuỗi. Nó bất đồng bộ và đọc toàn bộ nội dung vào bộ nhớ. Đối với phản hồi JSON, nên dùng ReadFromJsonAsync để giải tuần tự hóa trực tiếp. Đối với các tệp lớn, nên dùng ReadAsStreamAsync để tránh nạp toàn bộ nội dung vào bộ nhớ.

### #270. Vai trò của DelegatingHandler trong pipeline HttpClient là gì?
**Mức độ:** `Mid-level`

DelegatingHandler cho phép chặn và sửa đổi các yêu cầu gửi đi và phản hồi đến trong pipeline HttpClient. Nó hoạt động như một middleware theo chuỗi, trong đó mỗi handler có thể thực hiện các thao tác trước và sau lệnh gọi tiếp theo trong chuỗi. Các trường hợp sử dụng phổ biến bao gồm thêm header xác thực, logging, xử lý retry, hoặc sửa đổi yêu cầu trước khi gửi.

### #271. Làm thế nào để cấu hình địa chỉ cơ sở (BaseAddress) cho một HttpClient có tên?
**Mức độ:** `Mid-level`

Phương thức ConfigureHttpClient trên IHttpClientBuilder cho phép cấu hình các thuộc tính của HttpClient khi đăng ký, bao gồm BaseAddress. Cấu hình này áp dụng cho mỗi instance được factory tạo cho client có tên này. Cấu hình BaseAddress tránh lặp lại URL cơ sở trong mỗi lệnh gọi và tạo điều kiện bảo trì bằng cách tập trung thông tin này trong cấu hình container DI.

### #272. Sử dụng loại nội dung nào để gửi dữ liệu JSON trong một yêu cầu POST?
**Mức độ:** `Mid-level`

StringContent với content-type application/json là cách tiếp cận truyền thống, nhưng từ .NET 5, JsonContent.Create cung cấp một giải pháp an toàn hơn tự động tuần tự hóa đối tượng và đặt content-type chính xác. JsonContent cũng xử lý các tùy chọn tuần tự hóa một cách tập trung. Đối với các tình huống đơn giản, PostAsJsonAsync là một phương thức mở rộng đóng gói logic này và đơn giản hóa mã hơn nữa.

### #273. Làm thế nào để xử lý đúng một HttpRequestException trong khi gọi HTTP?
**Mức độ:** `Mid-level`

HttpRequestException được ném ra cho các lỗi mạng, timeout hoặc DNS, nhưng mặc định không ném ra cho các mã HTTP 4xx/5xx. Bạn cần kết hợp một khối try-catch cho HttpRequestException với việc kiểm tra response.IsSuccessStatusCode hoặc dùng EnsureSuccessStatusCode. Để xử lý mạnh mẽ, nên dùng Polly để triển khai các chính sách retry với exponential backoff trên các lỗi tạm thời.

### #274. Phương pháp tốt nhất để triển khai một chính sách retry với Polly là gì?
**Mức độ:** `Mid-level`

AddPolicyHandler cho phép gắn một chính sách Polly vào pipeline HttpClient khi đăng ký trong container DI. Nên dùng WaitAndRetryAsync với exponential backoff và jitter để tránh hiệu ứng thundering herd. Chính sách nên nhắm vào các lỗi tạm thời (5xx, timeout, network errors) và không thử lại các lỗi client (4xx). Cũng cần định nghĩa một số lần thử tối đa hợp lý để tránh chặn ứng dụng vô thời hạn.

### #275. Mục đích của CancellationToken trong các lệnh gọi HttpClient là gì?
**Mức độ:** `Mid-level`

CancellationToken cho phép hủy một yêu cầu HTTP đang diễn ra nếu người dùng rời trang, đạt đến timeout, hoặc ứng dụng kết thúc. Truyền token vào các phương thức SendAsync, GetAsync, hoặc PostAsync ngay lập tức giải phóng tài nguyên mạng và tránh tiêu thụ băng thông không cần thiết. Trong ASP.NET Core, nên truyền HttpContext.RequestAborted để tự động hủy các lệnh gọi bên ngoài khi client HTTP ngắt kết nối.

### #276. Làm thế nào để thêm header xác thực Bearer vào tất cả các yêu cầu của một HttpClient?
**Mức độ:** `Mid-level`

Sử dụng DefaultRequestHeaders.Authorization cho phép đặt header xác thực một lần khi cấu hình client. Tuy nhiên, đối với các token hết hạn, nên tạo một DelegatingHandler tùy chỉnh lấy token hợp lệ một cách động trước mỗi yêu cầu. Cách tiếp cận này cho phép xử lý việc làm mới token một cách minh bạch mà không cần cấu hình lại HttpClient mỗi khi hết hạn.

### #277. Sự khác biệt giữa SendAsync và các phương thức tiện lợi như GetAsync là gì?
**Mức độ:** `Mid-level`

SendAsync là phương thức cấp thấp chấp nhận một HttpRequestMessage hoàn chỉnh, cho phép kiểm soát hoàn toàn yêu cầu (phương thức HTTP, header, nội dung, phiên bản HTTP). Các phương thức như GetAsync, PostAsync là các wrapper tạo HttpRequestMessage bên trong và gọi SendAsync. SendAsync cần thiết cho các trường hợp nâng cao như gửi yêu cầu PATCH, cấu hình HTTP/2, hoặc thêm thuộc tính tùy chỉnh vào thông điệp.

### #278. Làm thế nào để tự động giải tuần tự hóa phản hồi JSON thành đối tượng có kiểu mạnh?
**Mức độ:** `Mid-level`

ReadFromJsonAsync là một phương thức mở rộng có sẵn từ .NET 5 giải tuần tự hóa trực tiếp nội dung JSON thành đối tượng có kiểu trong một bước duy nhất. Nó sử dụng System.Text.Json theo mặc định và cho phép truyền JsonSerializerOptions để tùy chỉnh việc giải tuần tự hóa. Giải pháp thủ công là gọi ReadAsStringAsync rồi JsonSerializer.Deserialize, nhưng ReadFromJsonAsync tối ưu quy trình này và xử lý lỗi giải tuần tự hóa tốt hơn.

### #279. Lợi thế của FormUrlEncodedContent so với StringContent đối với biểu mẫu là gì?
**Mức độ:** `Mid-level`

FormUrlEncodedContent tự động mã hóa các cặp khóa-giá trị theo định dạng application/x-www-form-urlencoded và xử lý việc escape ký tự đặc biệt một cách chính xác. Sử dụng StringContent yêu cầu mã hóa thủ công các giá trị với Uri.EscapeDataString và xây dựng query string, điều này dễ gây lỗi. FormUrlEncodedContent chấp nhận một IEnumerable<KeyValuePair> và tạo ra định dạng mà các API REST truyền thống và biểu mẫu HTML mong đợi.

### #280. Làm thế nào để tùy chỉnh HttpClientHandler để bỏ qua lỗi chứng chỉ SSL trong môi trường phát triển?
**Mức độ:** `Mid-level`

ConfigurePrimaryHttpMessageHandler với ServerCertificateCustomValidationCallback cho phép định nghĩa logic xác thực chứng chỉ tùy chỉnh. Đặt callback thành HttpClientHandler.DangerousAcceptAnyServerCertificateValidator sẽ bỏ qua tất cả các lỗi SSL. Cách tiếp cận này chỉ nên dùng trong môi trường phát triển vì nó dễ bị tấn công man-in-the-middle. Trong môi trường production, luôn phải xác thực chứng chỉ đúng cách hoặc cài đặt chứng chỉ tự ký vào trust store.

### #281. Tại sao nên dùng SocketsHttpHandler với PooledConnectionLifetime thay vì HttpClientHandler mặc định?
**Mức độ:** `Mid-level`

SocketsHttpHandler với PooledConnectionLifetime giải quyết vấn đề DNS refresh khi các kết nối lâu dài không phát hiện được thay đổi địa chỉ IP. Đặt PooledConnectionLifetime buộc tạo lại kết nối sau một khoảng thời gian nhất định, cho phép phân giải lại DNS. Điều này quan trọng trong môi trường cloud nơi IP thay đổi thường xuyên. Theo mặc định, kết nối có thể vẫn mở vô thời hạn và trỏ đến các máy chủ lỗi thời sau khi thay đổi hạ tầng.

### #282. Sự khác biệt giữa HttpCompletionOption.ResponseContentRead và ResponseHeadersRead là gì?
**Mức độ:** `Mid-level`

ResponseContentRead (mặc định) chờ toàn bộ nội dung được tải xuống bộ nhớ trước khi trả về phản hồi, trong khi ResponseHeadersRead trả về ngay khi nhận được header. ResponseHeadersRead cho phép stream các tệp lớn mà không nạp toàn bộ nội dung vào bộ nhớ, cải thiện hiệu suất và giảm tiêu thụ bộ nhớ. Nó hữu ích để tải các tệp lớn, xử lý stream JSON, hoặc đọc các API streaming.

### #283. Cách tiếp cận tốt nhất để kiểm thử mã sử dụng HttpClient là gì?
**Mức độ:** `Mid-level`

Sử dụng một mock của IHttpClientFactory hoặc tiêm một HttpMessageHandler tùy chỉnh trả về các phản hồi định sẵn cho phép kiểm thử mà không cần lệnh gọi mạng thực. Các thư viện như MockHttp của RichardSzalay.MockHttp đơn giản hóa việc tạo các handler giả lập. Đối với Typed Client, giả lập interface của client thậm chí còn đơn giản hơn. Tránh giả lập HttpClient trực tiếp vì các phương thức của nó không phải virtual; nên giả lập ở cấp độ handler hoặc factory.

### #284. Tác động đến hiệu suất khi tạo một HttpClient trong khối using cho mỗi yêu cầu là gì?
**Mức độ:** `Mid-level`

Tạo một HttpClient trong khối using làm cạn kiệt các socket khả dụng vì các kết nối vẫn ở trạng thái TIME_WAIT sau khi disposal trong vài phút. Dưới tải cao, điều này có thể gây ra SocketException với thông báo 'Address already in use'. HttpClient nên được tái sử dụng hoặc tạo qua IHttpClientFactory quản lý việc pooling handler. Ngay cả khi using dispose đối tượng, socket mạng bên dưới vẫn mở, gây cạn kiệt tài nguyên hệ thống.

### #285. Làm thế nào để triển khai một circuit breaker với Polly để bảo vệ khỏi một API bên ngoài bị lỗi?
**Mức độ:** `Mid-level`

AddPolicyHandler với một chính sách CircuitBreakerAsync tạm thời ngắt các lệnh gọi đến một API liên tục thất bại, tránh làm quá tải một dịch vụ vốn đã gặp khó khăn. Circuit breaker mở sau một số lần thất bại liên tiếp được định nghĩa, ngay lập tức từ chối các yêu cầu trong một khoảng thời gian nhất định, rồi chuyển sang trạng thái half-open để kiểm tra một yêu cầu. Nếu thành công, mạch đóng lại, ngược lại nó vẫn mở. Cách tiếp cận này cải thiện khả năng phục hồi tổng thể và ngăn các chuỗi lỗi lan truyền.
