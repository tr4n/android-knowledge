# 21. API và Webhook

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#406** (`Mid-level`) — Từ viết tắt API có nghĩa là gì trong ngữ cảnh phát triển web?
- **#407** (`Mid-level`) — REST API là gì?
- **#408** (`Mid-level`) — Phương thức HTTP nào nên được sử dụng để lấy dữ liệu từ một API?
- **#409** (`Mid-level`) — Định dạng dữ liệu nào được sử dụng phổ biến nhất bởi các REST API hiện đại?
- **#410** (`Mid-level`) — Endpoint là gì trong ngữ cảnh của một API?
- **#411** (`Mid-level`) — Mã trạng thái HTTP nào cho biết một yêu cầu API đã thành công?
- **#412** (`Mid-level`) — Sự khác biệt giữa các phương thức HTTP POST và PUT là gì?
- **#413** (`Mid-level`) — API key là gì và được sử dụng để làm gì?
- **#414** (`Mid-level`) — Xác thực OAuth 2.0 hoạt động như thế nào để truy cập một API?
- **#415** (`Mid-level`) — Phân trang trong một API là gì và tại sao nó cần thiết?
- **#416** (`Mid-level`) — Sự khác biệt giữa phân trang dựa trên offset và phân trang dựa trên cursor là gì?
- **#417** (`Mid-level`) — Webhook là gì và nó khác với một lệnh gọi API tiêu chuẩn như thế nào?
- **#418** (`Mid-level`) — Rate limiting là gì và xử lý nó như thế nào khi trích xuất dữ liệu qua API?
- **#419** (`Mid-level`) — Mã trạng thái HTTP nào cho biết giới hạn tốc độ yêu cầu (rate limit) đã bị vượt quá?
- **#420** (`Mid-level`) — Lợi thế chính của việc sử dụng query parameters trong một yêu cầu GET là gì?
- **#421** (`Mid-level`) — Phương pháp tốt nhất để xử lý lỗi khi trích xuất dữ liệu qua một API là gì?
- **#422** (`Mid-level`) — Versioning API là gì và tại sao nó quan trọng đối với việc trích xuất dữ liệu?
- **#423** (`Mid-level`) — Phương pháp nào nên được áp dụng để trích xuất một khối lượng lớn dữ liệu lịch sử qua một API được phân trang?
- **#424** (`Mid-level`) — Làm thế nào để bảo mật một endpoint nhận webhook?
- **#425** (`Mid-level`) — Trong ngữ cảnh data analytics, lợi thế chính của việc kết hợp API và webhook trong một pipeline dữ liệu là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #406. Từ viết tắt API có nghĩa là gì trong ngữ cảnh phát triển web?
**Mức độ:** `Mid-level`

API là viết tắt của Application Programming Interface (Giao diện Lập trình Ứng dụng). Một API định nghĩa một tập hợp các quy tắc và giao thức cho phép hai ứng dụng giao tiếp với nhau. Trong bối cảnh data analytics, API cho phép trích xuất dữ liệu một cách lập trình và tự động từ các dịch vụ bên thứ ba (CRM, công cụ marketing, cơ sở dữ liệu).

### #407. REST API là gì?
**Mức độ:** `Mid-level`

REST (Representational State Transfer) là một kiểu kiến trúc cho Web API được xây dựng trên giao thức HTTP. Một REST API sử dụng URL để xác định tài nguyên và các phương thức HTTP (GET, POST, PUT, DELETE) để thực hiện các thao tác trên các tài nguyên đó. REST là tiêu chuẩn chủ đạo cho các API hiện đại vì nó đơn giản, không trạng thái và dễ dàng tích hợp với bất kỳ ngôn ngữ lập trình nào.

### #408. Phương thức HTTP nào nên được sử dụng để lấy dữ liệu từ một API?
**Mức độ:** `Mid-level`

Phương thức GET được sử dụng để lấy (đọc) dữ liệu từ một server thông qua một API. Đây là phương thức phổ biến nhất trong data analytics vì mục tiêu chính là trích xuất dữ liệu. GET có tính idempotent, nghĩa là gọi nó nhiều lần sẽ tạo ra cùng một kết quả mà không sửa đổi dữ liệu phía server. Các tham số query được truyền trong URL dưới dạng query string.

### #409. Định dạng dữ liệu nào được sử dụng phổ biến nhất bởi các REST API hiện đại?
**Mức độ:** `Mid-level`

JSON (JavaScript Object Notation) là định dạng chuẩn cho các REST API hiện đại. Nó nhẹ, dễ đọc cho con người và dễ dàng được máy phân tích cú pháp. JSON sử dụng cấu trúc cặp khóa-giá trị và hỗ trợ các đối tượng và mảng lồng nhau. So với XML, JSON gọn hơn và đơn giản hơn để làm việc, khiến nó trở thành lựa chọn ưa thích để trao đổi dữ liệu giữa các dịch vụ web.

### #410. Endpoint là gì trong ngữ cảnh của một API?
**Mức độ:** `Mid-level`

Một endpoint là một URL cụ thể đại diện cho một tài nguyên hoặc hành động khả dụng thông qua API. Mỗi endpoint tương ứng với một đường dẫn duy nhất (ví dụ: /api/v1/users hoặc /api/v1/orders) và chấp nhận một hoặc nhiều phương thức HTTP. Trong data analytics, việc xác định đúng endpoint là cần thiết để trích xuất dữ liệu liên quan. Tài liệu API liệt kê tất cả các endpoint khả dụng cùng với các tham số của chúng.

### #411. Mã trạng thái HTTP nào cho biết một yêu cầu API đã thành công?
**Mức độ:** `Mid-level`

Mã trạng thái 200 OK là phản hồi HTTP tiêu chuẩn cho biết một yêu cầu đã được xử lý thành công. Mã 2xx đại diện cho sự thành công (200 OK, 201 Created, 204 No Content). Mã 4xx cho biết lỗi phía client (400 Bad Request, 401 Unauthorized, 404 Not Found) và mã 5xx cho biết lỗi phía server (500 Internal Server Error). Hiểu các mã này là điều cần thiết để xử lý đúng các phản hồi API trong quá trình trích xuất dữ liệu.

### #412. Sự khác biệt giữa các phương thức HTTP POST và PUT là gì?
**Mức độ:** `Mid-level`

POST được sử dụng để tạo một tài nguyên mới trên server, trong khi PUT được sử dụng để cập nhật một tài nguyên hiện có bằng cách thay thế hoàn toàn nó. PUT có tính idempotent: gọi PUT nhiều lần với cùng một dữ liệu luôn tạo ra cùng một kết quả. POST không idempotent: mỗi lần gọi có thể tạo một tài nguyên mới. Trong data analytics, POST thường được sử dụng để gửi các sự kiện tracking hoặc dữ liệu đến một API, trong khi PUT được sử dụng để cập nhật các bản ghi hiện có.

### #413. API key là gì và được sử dụng để làm gì?
**Mức độ:** `Mid-level`

API key là một định danh duy nhất (thường là một chuỗi chữ và số) do nhà cung cấp API cung cấp để xác thực và định danh ứng dụng hoặc người dùng thực hiện yêu cầu. Nó cho phép server xác minh rằng người gọi được phép truy cập dữ liệu, theo dõi việc sử dụng theo từng client và thực thi các hạn ngạch hoặc rate limit. API key phải được giữ bí mật và không bao giờ được tiết lộ trong mã phía client.

### #414. Xác thực OAuth 2.0 hoạt động như thế nào để truy cập một API?
**Mức độ:** `Mid-level`

OAuth 2.0 là một giao thức ủy quyền cho phép một ứng dụng bên thứ ba truy cập các tài nguyên của người dùng mà không cần biết thông tin xác thực của họ. Luồng chuẩn bao gồm: người dùng ủy quyền cho ứng dụng, ứng dụng nhận mã ủy quyền, sau đó đổi nó lấy một access token từ máy chủ ủy quyền. Token này sau đó được bao gồm trong mọi yêu cầu API. OAuth 2.0 được hầu hết các nền tảng lớn (Google, Facebook, Salesforce) sử dụng cho API của họ.

### #415. Phân trang trong một API là gì và tại sao nó cần thiết?
**Mức độ:** `Mid-level`

Phân trang là một cơ chế chia kết quả truy vấn API thành các trang có kích thước cố định thay vì trả về tất cả kết quả trong một phản hồi duy nhất. Nó cần thiết để tránh quá tải máy chủ và mạng khi tập dữ liệu lớn. Các tham số phổ biến bao gồm page/per_page hoặc offset/limit. Trong data analytics, thường cần phải lặp qua tất cả các trang để trích xuất tập dữ liệu hoàn chỉnh, đòi hỏi các script phân trang tự động.

### #416. Sự khác biệt giữa phân trang dựa trên offset và phân trang dựa trên cursor là gì?
**Mức độ:** `Mid-level`

Phân trang dựa trên offset sử dụng số trang hoặc offset để chỉ ra điểm bắt đầu của kết quả. Nó đơn giản nhưng có thể trở nên không nhất quán nếu dữ liệu được thêm hoặc xóa giữa các yêu cầu. Phân trang dựa trên cursor sử dụng một định danh mờ (cursor) trỏ đến mục được truy xuất gần nhất, đảm bảo tính nhất quán ngay cả khi dữ liệu thay đổi. Các API mạng xã hội (Facebook, Twitter) thường sử dụng phân trang dựa trên cursor cho các luồng dữ liệu thời gian thực.

### #417. Webhook là gì và nó khác với một lệnh gọi API tiêu chuẩn như thế nào?
**Mức độ:** `Mid-level`

Webhook là một cơ chế thông báo thời gian thực trong đó server tự động gửi dữ liệu đến một URL được xác định trước khi xảy ra sự kiện (push). Không giống như một lệnh gọi API tiêu chuẩn (pull) trong đó client thường xuyên truy vấn server để kiểm tra thay đổi, webhook đảo ngược luồng: server liên hệ với client. Điều này giảm độ trễ và tránh các yêu cầu không cần thiết. Webhook được sử dụng rộng rãi cho các thông báo thanh toán (Stripe), cập nhật CRM và cảnh báo giám sát.

### #418. Rate limiting là gì và xử lý nó như thế nào khi trích xuất dữ liệu qua API?
**Mức độ:** `Mid-level`

Rate limiting là một hạn chế do nhà cung cấp API áp đặt về số lượng yêu cầu mà một client có thể thực hiện trong một khoảng thời gian nhất định (ví dụ: 100 yêu cầu mỗi phút). Khi đạt giới hạn, API trả về mã 429 Too Many Requests. Để xử lý điều này, nên triển khai exponential backoff (chờ ngày càng lâu hơn giữa các lần thử lại), tôn trọng các header rate limit (X-RateLimit-Remaining) và lập lịch các trích xuất để phân tán tải.

### #419. Mã trạng thái HTTP nào cho biết giới hạn tốc độ yêu cầu (rate limit) đã bị vượt quá?
**Mức độ:** `Mid-level`

Mã 429 Too Many Requests cho biết client đã gửi quá nhiều yêu cầu trong một khung thời gian nhất định. Mã này được thiết kế đặc biệt cho rate limiting. Phản hồi thường bao gồm một header Retry-After cho biết số giây cần đợi trước khi thử lại. Các mã 401 (Unauthorized) và 403 (Forbidden) liên quan đến xác thực và ủy quyền, trong khi 503 (Service Unavailable) cho biết server tạm thời không khả dụng vì lý do khác.

### #420. Lợi thế chính của việc sử dụng query parameters trong một yêu cầu GET là gì?
**Mức độ:** `Mid-level`

Các query parameters cho phép lọc, sắp xếp và giới hạn dữ liệu trả về từ API trực tiếp ở phía server. Chúng được thêm vào URL sau dấu chấm hỏi (ví dụ: /api/orders?status=completed&limit=50). Điều này giảm lượng dữ liệu được truyền và thời gian xử lý phía client. Trong data analytics, sử dụng đúng các tham số lọc cho phép trích xuất chỉ dữ liệu liên quan mà không làm quá tải mạng hoặc ứng dụng xử lý.

### #421. Phương pháp tốt nhất để xử lý lỗi khi trích xuất dữ liệu qua một API là gì?
**Mức độ:** `Mid-level`

Phương pháp tốt nhất là triển khai một cơ chế retry với exponential backoff kết hợp với xử lý mã trạng thái HTTP. Đối với các lỗi tạm thời (429, 500, 502, 503), việc thử lại yêu cầu sau một khoảng thời gian trễ tăng dần là phù hợp. Đối với các lỗi vĩnh viễn (400, 401, 404), lỗi nên được ghi nhật ký và dừng việc thử lại. Một hệ thống logging giúp theo dõi lỗi để gỡ lỗi. Việc lặng lẽ bỏ qua các lỗi có nguy cơ tạo ra các tập dữ liệu không đầy đủ mà nhà phân tích không nhận biết.

### #422. Versioning API là gì và tại sao nó quan trọng đối với việc trích xuất dữ liệu?
**Mức độ:** `Mid-level`

Versioning API liên quan đến việc xác định phiên bản API trong URL (ví dụ: /api/v1/ hoặc /api/v2/) hoặc qua một header. Nó cho phép nhà cung cấp phát triển API (thêm trường, thay đổi định dạng) mà không làm hỏng các tích hợp hiện có. Đối với một data analyst, việc chỉ định phiên bản API đảm bảo tính ổn định của các script trích xuất. Việc di chuyển sang phiên bản mới phải được lên kế hoạch vì định dạng phản hồi hoặc các endpoint có thể thay đổi.

### #423. Phương pháp nào nên được áp dụng để trích xuất một khối lượng lớn dữ liệu lịch sử qua một API được phân trang?
**Mức độ:** `Mid-level`

Để trích xuất một khối lượng lớn dữ liệu lịch sử, nên sử dụng một script lặp đi qua tất cả các trang kết quả trong khi tôn trọng rate limiting. Chiến lược tối ưu kết hợp: lọc theo ngày để phân đoạn các yêu cầu (ví dụ: từng tháng), tôn trọng thời gian trễ giữa các yêu cầu để tránh rate limiting, lưu dữ liệu dần dần khi việc trích xuất tiến triển (để tiếp tục khi có lỗi) và xác minh tổng số kết quả mong đợi so với kết quả đã trích xuất.

### #424. Làm thế nào để bảo mật một endpoint nhận webhook?
**Mức độ:** `Mid-level`

Để bảo mật một endpoint nhận webhook, điều cần thiết là phải xác minh chữ ký của payload được gửi bởi máy chủ nguồn. Hầu hết các dịch vụ (Stripe, GitHub, Slack) ký webhook của họ bằng một secret được chia sẻ (HMAC-SHA256) và bao gồm chữ ký trong một header. Bên nhận tính toán lại chữ ký với cùng secret và so sánh kết quả. Việc xác thực định dạng dữ liệu, sử dụng HTTPS và phản hồi nhanh (dưới 5 giây) cũng cần thiết để tránh các lần thử lại tự động.

### #425. Trong ngữ cảnh data analytics, lợi thế chính của việc kết hợp API và webhook trong một pipeline dữ liệu là gì?
**Mức độ:** `Mid-level`

Việc kết hợp API và webhook tận dụng cả hai phương pháp: webhook nắm bắt các sự kiện thời gian thực (đơn hàng mới, thay đổi trạng thái, thanh toán) để cung cấp dữ liệu mới cho pipeline, trong khi các lệnh gọi API theo lịch trình trích xuất dữ liệu lịch sử hoặc đối chiếu dữ liệu theo batch. Kiến trúc lai này đảm bảo cả khả năng phản hồi (thời gian thực qua webhook) và tính đầy đủ (trích xuất toàn diện qua API), điều cần thiết cho phân tích đáng tin cậy.
