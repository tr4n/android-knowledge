# 21. RestTemplate và WebClient

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#457** (`Mid-level`) — Trạng thái của RestTemplate tính đến Spring Framework 7 là gì?
- **#458** (`Mid-level`) — Phương thức nào của RestTemplate chỉ trả về phần thân của phản hồi?
- **#459** (`Mid-level`) — Làm thế nào để khai báo một REST client dưới dạng Java interface trong Spring Framework 7?
- **#460** (`Mid-level`) — Phương thức nào của RestTemplate cung cấp khả năng kiểm soát nhiều nhất đối với yêu cầu HTTP?
- **#461** (`Mid-level`) — Thành phần nào cho phép tùy chỉnh việc xử lý lỗi HTTP trong RestTemplate?
- **#462** (`Mid-level`) — Làm thế nào để tạo một RestClient đã được cấu hình trong một ứng dụng Spring Boot?
- **#463** (`Mid-level`) — Interface nào cho phép chặn và sửa đổi các yêu cầu và phản hồi HTTP trong RestTemplate?
- **#464** (`Mid-level`) — Phương thức RestTemplate nào gửi một yêu cầu POST và trả về URI của tài nguyên đã tạo?
- **#465** (`Mid-level`) — Đặc điểm chính của WebClient so với RestTemplate là gì?
- **#466** (`Mid-level`) — Làm thế nào để tạo một instance WebClient cơ bản?
- **#467** (`Mid-level`) — Phương thức WebClient nào được khuyến nghị để lấy thân phản hồi?
- **#468** (`Mid-level`) — Sự khác biệt giữa bodyToMono() và bodyToFlux() trong WebClient là gì?
- **#469** (`Mid-level`) — Làm thế nào để xử lý các lỗi HTTP cụ thể với WebClient?
- **#470** (`Mid-level`) — Phương thức nào cho phép chặn và chờ phản hồi của một Mono trong WebClient?
- **#471** (`Mid-level`) — Làm thế nào để thêm một HTTP header tùy chỉnh vào tất cả các yêu cầu của một WebClient?
- **#472** (`Mid-level`) — Làm thế nào để cấu hình timeout kết nối cho WebClient?
- **#473** (`Mid-level`) — Thành phần nào cho phép chặn và sửa đổi các yêu cầu trong WebClient?
- **#474** (`Mid-level`) — Làm thế nào để thêm xác thực Basic vào tất cả các yêu cầu của một WebClient?
- **#475** (`Mid-level`) — Làm thế nào để bắt đầu chuyển một cấu hình RestTemplate hiện có sang RestClient?
- **#476** (`Mid-level`) — Theo mặc định, retrieve() của RestClient làm gì với một phản hồi 4xx hoặc 5xx?
- **#477** (`Mid-level`) — Toán tử reactive nào cho phép thử lại một yêu cầu khi thất bại trong WebClient?
- **#478** (`Mid-level`) — Làm thế nào để cấu hình một connection pool tùy chỉnh cho WebClient?
- **#479** (`Mid-level`) — Phương thức nào cho phép tự động ghi log tất cả các yêu cầu và phản hồi trong WebClient?
- **#480** (`Mid-level`) — Làm thế nào để biến một phản hồi 404 thành kết quả rỗng với retrieve() của WebClient?

---

## Câu hỏi & Câu trả lời nhanh

### #457. Trạng thái của RestTemplate tính đến Spring Framework 7 là gì?
**Mức độ:** `Mid-level`

Spring Framework 7.0 đã đánh dấu RestTemplate là lỗi thời (deprecated) để thay bằng RestClient, vốn giữ nguyên mô hình đồng bộ với một API fluent và tái sử dụng cùng các request factory và interceptor. RestTemplate vẫn hoạt động nhưng sẽ bị loại bỏ trong một phiên bản tương lai. WebClient vẫn là lựa chọn cho mã reactive hoặc streaming, chứ không phải sự thay thế mặc định.

### #458. Phương thức nào của RestTemplate chỉ trả về phần thân của phản hồi?
**Mức độ:** `Mid-level`

getForObject trả về trực tiếp đối tượng đã được giải tuần tự từ phần thân phản hồi HTTP, không kèm metadata (trạng thái, header). Phương thức này tiện lợi cho các trường hợp đơn giản khi chỉ cần dữ liệu. Để truy cập header hoặc trạng thái HTTP, hãy dùng getForEntity vốn trả về một ResponseEntity đầy đủ.

### #459. Làm thế nào để khai báo một REST client dưới dạng Java interface trong Spring Framework 7?
**Mức độ:** `Mid-level`

Các HTTP interface client khai báo phương thức bằng @HttpExchange hoặc các annotation rút gọn như @GetExchange. HttpServiceProxyFactory, được xây dựng trên một RestClientAdapter hoặc WebClientAdapter, sinh ra phần triển khai lúc runtime. @GetMapping, @RequestMapping và @RestController mô tả các handler phía server, không phải các lệnh gọi đi ra.

### #460. Phương thức nào của RestTemplate cung cấp khả năng kiểm soát nhiều nhất đối với yêu cầu HTTP?
**Mức độ:** `Mid-level`

exchange là phương thức linh hoạt nhất của RestTemplate, cho phép chỉ định phương thức HTTP (GET, POST, PUT, DELETE, v.v.), các header tùy chỉnh và phần thân yêu cầu thông qua một HttpEntity. Nó trả về một ResponseEntity đầy đủ gồm phần thân, trạng thái và các header. Hãy dùng exchange cho các trường hợp cần kiểm soát chi tiết yêu cầu và phản hồi.

### #461. Thành phần nào cho phép tùy chỉnh việc xử lý lỗi HTTP trong RestTemplate?
**Mức độ:** `Mid-level`

ResponseErrorHandler là một interface cho phép định nghĩa logic tùy chỉnh để xử lý lỗi HTTP trong RestTemplate. Theo mặc định, RestTemplate ném ngoại lệ cho các mã 4xx và 5xx, nhưng một ResponseErrorHandler tùy chỉnh có thể triển khai cách xử lý chi tiết hơn, chẳng hạn như bỏ qua một số lỗi hoặc trích xuất các thông báo lỗi cụ thể từ phần thân phản hồi.

### #462. Làm thế nào để tạo một RestClient đã được cấu hình trong một ứng dụng Spring Boot?
**Mức độ:** `Mid-level`

Spring Boot tự động cấu hình một bean RestClient.Builder có scope prototype, được thiết lập sẵn bởi auto-configuration và mọi bean RestClientCustomizer, nhưng không tạo bean RestClient nào. Hãy inject builder này, thêm baseUrl(), interceptor hoặc header mặc định, rồi gọi build(). RestClient.create() bỏ qua cấu hình đó. RestTemplateBuilder đã lỗi thời (deprecated) kể từ Spring Boot 4.2.

### #463. Interface nào cho phép chặn và sửa đổi các yêu cầu và phản hồi HTTP trong RestTemplate?
**Mức độ:** `Mid-level`

ClientHttpRequestInterceptor cho phép chặn các yêu cầu HTTP đi ra và phản hồi đi vào trong RestTemplate. Interface này hữu ích để thêm các header xác thực, ghi log yêu cầu, sửa đổi yêu cầu hoặc xử lý các mối quan tâm xuyên suốt. Có thể xâu chuỗi nhiều interceptor để áp dụng các logic khác nhau theo cách có thể kết hợp.

### #464. Phương thức RestTemplate nào gửi một yêu cầu POST và trả về URI của tài nguyên đã tạo?
**Mức độ:** `Mid-level`

postForLocation gửi một yêu cầu POST và trích xuất URI của tài nguyên đã tạo từ header Location của phản hồi. Phương thức này hữu ích sau khi tạo tài nguyên khi REST API trả về URL của tài nguyên mới trong header Location (mẫu RESTful chuẩn). Để lấy thân phản hồi, hãy dùng postForObject hoặc postForEntity.

### #465. Đặc điểm chính của WebClient so với RestTemplate là gì?
**Mức độ:** `Mid-level`

WebClient là một API không chặn (non-blocking) dựa trên lập trình reactive, sử dụng Project Reactor (Mono và Flux). Khác với RestTemplate vốn chặn luồng trong khi chờ phản hồi, WebClient giải phóng luồng để xử lý các yêu cầu khác, mang lại khả năng mở rộng tốt hơn. WebClient đặc biệt phù hợp với các ứng dụng có lưu lượng cao cần nhiều cuộc gọi HTTP đồng thời.

### #466. Làm thế nào để tạo một instance WebClient cơ bản?
**Mức độ:** `Mid-level`

WebClient.create() dùng các thiết lập mặc định và WebClient.create(baseUrl) thêm một URL gốc, còn WebClient.builder() cung cấp nhiều tùy chọn hơn như header mặc định và filter. Trong một ứng dụng Spring Boot, thay vào đó hãy inject WebClient.Builder được auto-configure, vốn áp dụng auto-configuration và các bean WebClientCustomizer. Bản thân Spring Boot không tạo bean WebClient nào.

### #467. Phương thức WebClient nào được khuyến nghị để lấy thân phản hồi?
**Mức độ:** `Mid-level`

retrieve() là phương thức được khuyến nghị để lấy thân phản hồi trong WebClient. Nó đơn giản hóa việc trích xuất thân thông qua bodyToMono() hoặc bodyToFlux() và tự động xử lý lỗi 4xx và 5xx bằng cách chuyển chúng thành exception. Để kiểm soát chi tiết toàn bộ phản hồi (trạng thái, header), hãy dùng exchangeToMono() hoặc exchangeToFlux().

### #468. Sự khác biệt giữa bodyToMono() và bodyToFlux() trong WebClient là gì?
**Mức độ:** `Mid-level`

bodyToMono() trả về một Mono để giải tuần tự hóa một phản hồi đơn (0 hoặc 1 phần tử), thường dùng cho một đối tượng đơn lẻ. bodyToFlux() trả về một Flux để giải tuần tự hóa một luồng phần tử (từ 0 đến N), hữu ích cho danh sách hoặc luồng dữ liệu. Chọn bodyToMono cho các phản hồi đơn giản và bodyToFlux cho các tập hợp hoặc luồng liên tục.

### #469. Làm thế nào để xử lý các lỗi HTTP cụ thể với WebClient?
**Mức độ:** `Mid-level`

onStatus() cho phép định nghĩa cách xử lý lỗi HTTP tùy chỉnh dựa trên mã trạng thái. Phương thức này nhận một predicate để khớp các trạng thái (ví dụ: HttpStatus::is4xxClientError) và một hàm để chuyển lỗi thành một exception tùy chỉnh. Hãy dùng onStatus() để chuyển các lỗi nghiệp vụ của API thành các exception đặc thù của domain, giúp việc xử lý lỗi trong code gọi dễ dàng hơn.

### #470. Phương thức nào cho phép chặn và chờ phản hồi của một Mono trong WebClient?
**Mức độ:** `Mid-level`

block() chuyển đổi một Mono reactive thành lệnh gọi chặn, chờ phản hồi một cách đồng bộ. Phương thức này hữu ích trong các bài kiểm thử hoặc mã legacy không reactive, nhưng đi ngược lại với mô hình reactive và nên tránh trong mã reactive. Để có hành vi reactive hoàn chỉnh, hãy kết hợp các thao tác bằng các toán tử reactive (map, flatMap, v.v.) thay vì chặn.

### #471. Làm thế nào để thêm một HTTP header tùy chỉnh vào tất cả các yêu cầu của một WebClient?
**Mức độ:** `Mid-level`

defaultHeader() trong builder cho phép thêm một header mặc định sẽ được bao gồm trong tất cả các yêu cầu do instance WebClient này thực hiện. Cách tiếp cận này lý tưởng cho các header phổ biến như xác thực, khóa API hoặc Content-Type. Đối với các header riêng cho từng yêu cầu, hãy dùng header() trong chính chuỗi yêu cầu.

### #472. Làm thế nào để cấu hình timeout kết nối cho WebClient?
**Mức độ:** `Mid-level`

WebClient không có thiết lập timeout kết nối riêng: thiết lập này thuộc về HttpClient của Reactor Netty bên dưới, được đặt bằng option(ChannelOption.CONNECT_TIMEOUT_MILLIS, ...), cùng với responseTimeout(). HttpClient đó được bọc trong một ReactorClientHttpConnector rồi truyền cho clientConnector(). Mono.timeout() chỉ giới hạn thời gian của toàn bộ lệnh gọi.

### #473. Thành phần nào cho phép chặn và sửa đổi các yêu cầu trong WebClient?
**Mức độ:** `Mid-level`

ExchangeFilterFunction cho phép chặn và sửa đổi các yêu cầu và phản hồi trong WebClient. Filter này hoạt động như một middleware, cho phép thêm header, ghi log các yêu cầu, xử lý xác thực hoặc biến đổi các phản hồi. Có thể nối nhiều filter với nhau qua filter() trong builder để kết hợp các hành vi phức tạp theo cách mô-đun.

### #474. Làm thế nào để thêm xác thực Basic vào tất cả các yêu cầu của một WebClient?
**Mức độ:** `Mid-level`

defaultHeaders() với một Consumer cho phép thêm header Authorization với thông tin xác thực được mã hóa Base64 cho xác thực Basic. Một cách tiếp cận gọn gàng hơn là sử dụng một ExchangeFilterFunction chuyên dụng để đóng gói logic xác thực và có thể xử lý việc làm mới token hoặc các khía cạnh khác. Cách tiếp cận này tập trung hóa bảo mật và giúp việc kiểm thử cũng như bảo trì dễ dàng hơn.

### #475. Làm thế nào để bắt đầu chuyển một cấu hình RestTemplate hiện có sang RestClient?
**Mức độ:** `Mid-level`

RestClient.create(restTemplate) tạo một RestClient dựa trên cấu hình của RestTemplate hiện có, bao gồm request factory và các interceptor của nó, nhờ đó có thể chuyển từng thành phần một. RestTemplateAdapter chỉ dùng làm nền cho các HTTP interface client, còn việc chuyển sang WebClient với block() sẽ thêm cả một stack reactive mà không mang lại lợi ích gì.

### #476. Theo mặc định, retrieve() của RestClient làm gì với một phản hồi 4xx hoặc 5xx?
**Mức độ:** `Mid-level`

Theo mặc định, RestClient ném ra một RestClientResponseException, là lớp con của RestClientException, với mọi trạng thái 4xx hoặc 5xx, và phía gọi có thể đọc mã trạng thái từ exception này. onStatus() cho từng yêu cầu hoặc defaultStatusHandler() trên builder sẽ ghi đè hành vi này. WebClientResponseException thuộc về WebClient, không phải RestClient.

### #477. Toán tử reactive nào cho phép thử lại một yêu cầu khi thất bại trong WebClient?
**Mức độ:** `Mid-level`

retry(n) đăng ký lại (resubscribe) ngay khi xảy ra lỗi, không có độ trễ, điều này khiến yêu cầu WebClient được gửi lại vì Mono là lazy. Ngược lại, retryWhen(Retry.backoff(maxAttempts, minBackoff)) chờ giữa các lần thử với exponential backoff và jitter, an toàn hơn cho một service từ xa đang bị quá tải.

### #478. Làm thế nào để cấu hình một connection pool tùy chỉnh cho WebClient?
**Mức độ:** `Mid-level`

WebClient sử dụng Reactor Netty, vốn tự động quản lý một connection pool. Để tùy chỉnh pool này (kích thước tối đa, timeout kết nối, keep-alive), hãy tạo một HttpClient được cấu hình với ConnectionProvider rồi truyền nó cho WebClient qua clientConnector(). Cấu hình này cho phép tối ưu hiệu năng cho các tải cụ thể bằng cách điều chỉnh số lượng kết nối có thể tái sử dụng và thời gian tồn tại của chúng.

### #479. Phương thức nào cho phép tự động ghi log tất cả các yêu cầu và phản hồi trong WebClient?
**Mức độ:** `Mid-level`

Một ExchangeFilterFunction chuyên dụng cho việc ghi log là cách tiếp cận tốt nhất để chặn và ghi log tất cả các yêu cầu/phản hồi. filter này có thể được thêm qua filter() trong builder và sẽ tự động ghi log các chi tiết (URL, phương thức, header, body). Đối với Reactor Netty, hãy bật wire logging (mức transport) qua HttpClient.wiretap() để xem tất cả các chi tiết mạng cấp thấp, hữu ích cho việc gỡ lỗi nâng cao.

### #480. Làm thế nào để biến một phản hồi 404 thành kết quả rỗng với retrieve() của WebClient?
**Mức độ:** `Mid-level`

Theo mặc định, retrieve() biến một phản hồi 404 thành tín hiệu lỗi WebClientResponseException. onErrorResume() có thể bắt lỗi này và trả về Mono.empty(), để phía gọi dùng switchIfEmpty() hoặc defaultIfEmpty(). Trả về Mono.empty() từ onStatus() chỉ triệt tiêu lỗi: phản hồi 404 vẫn đi tiếp xuống downstream và phần thân của nó được giải mã như bình thường.
