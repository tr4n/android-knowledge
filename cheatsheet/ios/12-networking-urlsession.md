# 12. Networking & URLSession

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#226** (`Mid-level`) — Sự khác biệt chính giữa URLSession.shared và một instance URLSession tùy chỉnh là gì?
- **#227** (`Mid-level`) — Vai trò chính của lớp URLRequest là gì?
- **#228** (`Mid-level`) — Khi nào nên dùng phương thức HTTP POST thay vì GET trong một URLRequest?
- **#229** (`Mid-level`) — Mục đích chính của việc thêm header tùy chỉnh vào một URLRequest là gì?
- **#230** (`Mid-level`) — Làm thế nào để xây dựng một URL phức tạp với nhiều tham số query bằng URLComponents?
- **#231** (`Mid-level`) — Sự khác biệt giữa một data task và một download task trong URLSession là gì?
- **#232** (`Mid-level`) — Làm thế nào để xử lý một phản hồi HTTP với mã lỗi (4xx hoặc 5xx) trong một data task?
- **#233** (`Mid-level`) — async/await mang lại lợi thế gì cho các data task của URLSession so với completion handler?
- **#234** (`Mid-level`) — Làm thế nào để giải mã đúng dữ liệu JSON nhận được từ một API trong một data task?
- **#235** (`Mid-level`) — Làm thế nào để xử lý lỗi mạng và timeout trong một request URLSession?
- **#236** (`Mid-level`) — Trường hợp sử dụng chính của delegate trong URLSession là gì?
- **#237** (`Mid-level`) — Làm thế nào để gửi dữ liệu trong body của một request POST với URLRequest?
- **#238** (`Mid-level`) — Khi nào và làm thế nào để sử dụng URLSessionConfiguration để cấu hình một URLSession?
- **#239** (`Mid-level`) — Làm thế nào để triển khai một chiến lược cache hiệu quả với URLSessionConfiguration?
- **#240** (`Mid-level`) — Làm thế nào để xử lý xác thực SSL/TLS tùy chỉnh với URLSessionDelegate?
- **#241** (`Mid-level`) — Làm thế nào để triển khai xử lý lỗi nâng cao với retry và exponential backoff?
- **#242** (`Mid-level`) — Những cạm bẫy phổ biến cần tránh với URLSession là gì và làm thế nào để phòng tránh chúng?
- **#243** (`Mid-level`) — Làm thế nào để tối ưu hiệu năng của các request URLSession trong một ứng dụng iOS?
- **#244** (`Mid-level`) — Làm thế nào để xử lý các request URLSession ở chế độ nền với URLSessionConfiguration?
- **#245** (`Mid-level`) — Các phương pháp tốt nhất để kiểm thử các request URLSession trong một ứng dụng iOS là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #226. Sự khác biệt chính giữa URLSession.shared và một instance URLSession tùy chỉnh là gì?
**Mức độ:** `Mid-level`

URLSession.shared là một singleton toàn cục với cấu hình mặc định, lý tưởng cho các request đơn giản. Một instance tùy chỉnh cho phép cấu hình hành vi (timeout, caching, delegate) cho các nhu cầu cụ thể. Sử dụng instance tùy chỉnh mang lại khả năng kiểm soát chi tiết các chính sách cache, chứng chỉ SSL và chuyển hướng.

### #227. Vai trò chính của lớp URLRequest là gì?
**Mức độ:** `Mid-level`

URLRequest đóng gói các tham số của một HTTP request: URL, phương thức HTTP (GET, POST, v.v.), header tùy chỉnh, timeout, body của request và chính sách cache. Nó cho phép cấu hình chính xác cách một request được gửi trước khi chuyển nó cho URLSession.

### #228. Khi nào nên dùng phương thức HTTP POST thay vì GET trong một URLRequest?
**Mức độ:** `Mid-level`

Sử dụng POST để gửi dữ liệu nhạy cảm (mật khẩu, token), khối lượng dữ liệu lớn, hoặc các thao tác thay đổi trạng thái server. GET phù hợp để lấy dữ liệu mà không gây tác dụng phụ. POST đóng gói dữ liệu trong body của request, an toàn hơn và không giới hạn kích thước.

### #229. Mục đích chính của việc thêm header tùy chỉnh vào một URLRequest là gì?
**Mức độ:** `Mid-level`

Header tùy chỉnh truyền đạt metadata thiết yếu đến server: xác thực với Authorization (bearer token, API key), kiểu nội dung với Content-Type (application/json, multipart/form-data), nhận dạng client với User-Agent. Chúng cũng cấu hình hành vi mong đợi: Accept-Language cho ngôn ngữ ưu tiên, Cache-Control cho chiến lược cache. Những metadata này rất quan trọng đối với các REST API hiện đại.

### #230. Làm thế nào để xây dựng một URL phức tạp với nhiều tham số query bằng URLComponents?
**Mức độ:** `Mid-level`

URLComponents cho phép xây dựng URL theo cách có cấu trúc: thiết lập scheme (https), host, path, rồi thêm các tham số query thông qua thuộc tính queryItems. Cách tiếp cận này tránh lỗi mã hóa và đảm bảo URL hợp lệ. Nó được ưu tiên hơn việc nối chuỗi thủ công.

### #231. Sự khác biệt giữa một data task và một download task trong URLSession là gì?
**Mức độ:** `Mid-level`

Một data task tải dữ liệu vào bộ nhớ, lý tưởng cho các file nhỏ (JSON, hình ảnh). Một download task tải trực tiếp vào một file tạm, hiệu quả hơn cho các file lớn (video, ứng dụng). Download task cũng cung cấp khả năng theo dõi tiến trình và tiếp tục khi bị gián đoạn.

### #232. Làm thế nào để xử lý một phản hồi HTTP với mã lỗi (4xx hoặc 5xx) trong một data task?
**Mức độ:** `Mid-level`

URLSession không ném lỗi cho các mã lỗi HTTP. Bạn phải kiểm tra rõ ràng thuộc tính statusCode của HTTPURLResponse. Một request có thể thành công (không có lỗi) nhưng trả về mã 404 hoặc 500. Luôn xác thực trạng thái trước khi xử lý dữ liệu.

### #233. async/await mang lại lợi thế gì cho các data task của URLSession so với completion handler?
**Mức độ:** `Mid-level`

Async/await (iOS 15+) cải thiện đáng kể khả năng đọc code bằng cách viết tuần tự thay vì lồng các closure (callback hell). Nó tự động xử lý ngữ cảnh thực thi (không cần DispatchQueue.main), tránh các lỗi capture bộ nhớ phổ biến với completion handler (không cần [weak self]), và tích hợp tự nhiên việc xử lý lỗi với try-catch. Code async cũng dễ bảo trì và debug hơn.

### #234. Làm thế nào để giải mã đúng dữ liệu JSON nhận được từ một API trong một data task?
**Mức độ:** `Mid-level`

Sử dụng JSONDecoder() để chuyển đổi Data nhận được thành các đối tượng Swift tuân theo Codable. Luôn xác minh dữ liệu không nil trước khi giải mã. Xử lý lỗi giải mã bằng try-catch để bắt các vấn đề định dạng JSON không hợp lệ hoặc cấu trúc dữ liệu không mong đợi (thiếu trường, kiểu không tương thích). Cấu hình bộ giải mã bằng các chiến lược khóa nếu cần (keyDecodingStrategy).

### #235. Làm thế nào để xử lý lỗi mạng và timeout trong một request URLSession?
**Mức độ:** `Mid-level`

Kiểm tra tham số error của completion handler hoặc dùng try-catch với async/await. Lỗi mạng (mất kết nối, không thể truy cập server, lỗi DNS) khác với lỗi HTTP (mã 4xx/5xx cần kiểm tra statusCode). Cấu hình timeout trên URLRequest.timeoutInterval để kiểm soát thời gian chờ tối đa (mặc định 60 giây). Triển khai chiến lược retry cho các lỗi tạm thời (timeout, 5xx) nhưng không cho các lỗi vĩnh viễn (4xx).

### #236. Trường hợp sử dụng chính của delegate trong URLSession là gì?
**Mức độ:** `Mid-level`

Delegate cho phép theo dõi tiến trình của request (thanh tiến trình, tải xuống), xử lý các thử thách xác thực (chứng chỉ SSL), và nhận callback tại mỗi bước của request. Cần thiết cho các download/upload task dài hoặc để triển khai xác thực tùy chỉnh.

### #237. Làm thế nào để gửi dữ liệu trong body của một request POST với URLRequest?
**Mức độ:** `Mid-level`

Thiết lập thuộc tính httpBody của URLRequest với dữ liệu đã mã hóa (thường là JSON qua JSONEncoder cho các đối tượng Codable). Sau đó thiết lập header Content-Type phù hợp (application/json, application/x-www-form-urlencoded, multipart/form-data tùy định dạng). Cũng thiết lập httpMethod thành POST. Quan trọng: httpBody không được gửi với các request GET. Lưu ý mã hóa đúng các ký tự đặc biệt.

### #238. Khi nào và làm thế nào để sử dụng URLSessionConfiguration để cấu hình một URLSession?
**Mức độ:** `Mid-level`

Sử dụng URLSessionConfiguration để tùy chỉnh hành vi toàn cục của request: thiết lập timeout (timeoutIntervalForRequest, timeoutIntervalForResource), chính sách cache (requestCachePolicy), header HTTP mặc định (httpAdditionalHeaders), chấp nhận chứng chỉ tự ký qua delegate, hoặc tạo cấu hình cho lưu lượng nền (backgroundSessionConfiguration). Tạo một instance URLSession với cấu hình này để áp dụng các thiết lập cho tất cả request trong session đó.

### #239. Làm thế nào để triển khai một chiến lược cache hiệu quả với URLSessionConfiguration?
**Mức độ:** `Mid-level`

Cấu hình requestCachePolicy và urlCache trên URLSessionConfiguration. Dùng .returnCacheDataElseLoad để phục vụ cache nếu request thất bại, .returnCacheDataDontLoad cho chế độ ngoại tuyến, hoặc .reloadIgnoringLocalCacheData để buộc làm mới. Tùy chỉnh kích thước cache bộ nhớ và đĩa với URLCache (memoryCapacity, diskCapacity). Điều chỉnh chiến lược theo loại dữ liệu: nội dung tĩnh (hình ảnh, CSS) hưởng lợi từ cache mạnh, nội dung động (feed, hồ sơ) cần xác thực thường xuyên.

### #240. Làm thế nào để xử lý xác thực SSL/TLS tùy chỉnh với URLSessionDelegate?
**Mức độ:** `Mid-level`

Triển khai delegate URLSessionDelegate và phương thức urlSession(_:didReceive:completionHandler:) để chặn các thử thách xác thực (authentication challenge). Xác thực thủ công chứng chỉ của server (server trust) bằng cách kiểm tra chuỗi chứng chỉ của nó trước khi chấp nhận hoặc từ chối kết nối. Hữu ích cho chứng chỉ tự ký trong quá trình phát triển hoặc certificate pinning để tăng cường bảo mật trong sản xuất. Pinning bảo vệ chống lại các cuộc tấn công man-in-the-middle.

### #241. Làm thế nào để triển khai xử lý lỗi nâng cao với retry và exponential backoff?
**Mức độ:** `Mid-level`

Phân biệt lỗi tạm thời (timeout, lỗi mạng, 5xx server) với lỗi vĩnh viễn (4xx client như 404, 401, 403). Triển khai một hàm retry với độ trễ tăng theo cấp số nhân (1 giây, 2 giây, 4 giây, 8 giây, v.v.) và số lần thử tối đa (thường là 3-5). Dùng Task.sleep() với async/await hoặc DispatchQueue.asyncAfter để quản lý độ trễ. Quan trọng: không bao giờ thử lại các lỗi vĩnh viễn để tránh vòng lặp vô hạn và làm quá tải server.

### #242. Những cạm bẫy phổ biến cần tránh với URLSession là gì và làm thế nào để phòng tránh chúng?
**Mức độ:** `Mid-level`

Cạm bẫy phổ biến: quên kiểm tra statusCode HTTP (URLSession không ném lỗi cho 4xx/5xx), capture self mà không có [weak self] gây ra retain cycle và rò rỉ bộ nhớ, không cấu hình timeout (mặc định 60 giây có thể quá dài), bỏ qua lỗi giải mã JSON, không xác thực URL trước khi dùng. Phòng tránh: luôn kiểm tra statusCode thủ công, dùng [weak self] trong closure, cấu hình timeoutInterval phù hợp với ngữ cảnh, triển khai xử lý lỗi mạnh mẽ với log chi tiết.

### #243. Làm thế nào để tối ưu hiệu năng của các request URLSession trong một ứng dụng iOS?
**Mức độ:** `Mid-level`

Sử dụng một URLSession tùy chỉnh với cấu hình phù hợp (timeout tối ưu, connection pooling), triển khai cache thông minh để tránh các request thừa, gộp các request thay vì gửi riêng lẻ (request batching), nén dữ liệu bằng gzip hoặc Brotli, dùng HTTP/2 (multiplexing) hoặc HTTP/3 (QUIC) để giảm độ trễ, giảm thiểu kích thước payload JSON, và profile bằng Network Instruments trong Xcode để xác định các điểm nghẽn.

### #244. Làm thế nào để xử lý các request URLSession ở chế độ nền với URLSessionConfiguration?
**Mức độ:** `Mid-level`

Sử dụng backgroundSessionConfiguration(withIdentifier:) để tạo một URLSession có khả năng tiếp tục upload/download ngay cả khi ứng dụng bị tạm dừng hoặc đóng. Triển khai URLSessionDownloadDelegate hoặc URLSessionDataDelegate để nhận callback khi các task hoàn thành. Hệ thống iOS đánh thức ứng dụng để xử lý phản hồi. Lưu ý: thời lượng request nền bị iOS giới hạn, không có async/await (chỉ delegate), và identifier phải là duy nhất.

### #245. Các phương pháp tốt nhất để kiểm thử các request URLSession trong một ứng dụng iOS là gì?
**Mức độ:** `Mid-level`

Sử dụng URLProtocol để tạo các mock chặn request mà không cần gọi mạng thật. Kiểm thử tất cả các tình huống: success path với dữ liệu hợp lệ, lỗi mạng (NSError), timeout, phản hồi HTTP với mã lỗi (4xx, 5xx), và phản hồi JSON không hợp lệ. Tránh các request thật trong kiểm thử để đảm bảo tốc độ, độ tin cậy và sự cô lập. Xác minh header (Authorization, Content-Type), body của request và phương thức HTTP là đúng. Dùng XCTest hoặc các thư viện như OHHTTPStubs.
