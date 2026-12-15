# 12. Networking & HTTP

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#230** (`Mid-level`) — Package Flutter nào được khuyến nghị cho các request HTTP đơn giản và được duy trì bởi nhóm Dart?
- **#231** (`Mid-level`) — Kiểu trả về của phương thức http.get() trong package http là gì?
- **#232** (`Mid-level`) — Làm thế nào để truy cập phần body của response dưới dạng String với package http?
- **#233** (`Mid-level`) — Mã trạng thái HTTP nào cho biết một request đã thành công?
- **#234** (`Mid-level`) — Package dio mang lại lợi thế chính nào so với package http?
- **#235** (`Mid-level`) — Làm thế nào để gửi một request POST với body JSON bằng package http?
- **#236** (`Mid-level`) — Cách đúng để parse một response JSON trong Dart là gì?
- **#237** (`Mid-level`) — Làm thế nào để cấu hình timeout cho một request HTTP với dio?
- **#238** (`Mid-level`) — Vai trò của một interceptor trong dio là gì?
- **#239** (`Mid-level`) — Làm thế nào để hủy một request HTTP đang diễn ra với dio?
- **#240** (`Mid-level`) — Exception nào được ném ra bởi package http khi kết nối thất bại?
- **#241** (`Mid-level`) — dio xử lý các lỗi HTTP (mã 4xx và 5xx) theo mặc định như thế nào?
- **#242** (`Mid-level`) — Thực hành tốt nhất để xử lý lỗi mạng trong một ứng dụng Flutter là gì?
- **#243** (`Mid-level`) — Làm thế nào để thêm header xác thực Bearer token vào tất cả các request với dio?
- **#244** (`Mid-level`) — Lợi ích của việc sử dụng async/await thay vì .then() cho các request HTTP là gì?
- **#245** (`Mid-level`) — Làm thế nào để gửi tệp (multipart/form-data) với dio?
- **#246** (`Mid-level`) — Vai trò của thuộc tính validateStatus trong các tùy chọn dio là gì?
- **#247** (`Mid-level`) — Làm thế nào để triển khai cơ chế retry tự động cho các request thất bại với dio?
- **#248** (`Mid-level`) — Sự khác biệt giữa connectTimeout và receiveTimeout trong dio là gì?
- **#249** (`Mid-level`) — Làm thế nào để theo dõi tiến trình tải xuống tệp với dio?

---

## Câu hỏi & Câu trả lời nhanh

### #230. Package Flutter nào được khuyến nghị cho các request HTTP đơn giản và được duy trì bởi nhóm Dart?
**Mức độ:** `Mid-level`

Package http là package chính thức được duy trì bởi nhóm Dart để thực hiện các request HTTP đơn giản. Nó cung cấp API dễ sử dụng cho các thao tác GET, POST, PUT và DELETE, và hoàn toàn phù hợp cho các trường hợp sử dụng cơ bản mà không cần cấu hình phức tạp.

### #231. Kiểu trả về của phương thức http.get() trong package http là gì?
**Mức độ:** `Mid-level`

Phương thức http.get() trả về một Future<Response>. Vì các request HTTP là bất đồng bộ, chúng trả về một Future được resolve thành một đối tượng Response chứa status code, header và body của phản hồi sau khi request hoàn tất.

### #232. Làm thế nào để truy cập phần body của response dưới dạng String với package http?
**Mức độ:** `Mid-level`

Thuộc tính response.body trả về trực tiếp phần body của response dưới dạng String. Thuộc tính này có sẵn trên đối tượng Response và chứa dữ liệu thô do server trả về, sẵn sàng để parse nếu cần.

### #233. Mã trạng thái HTTP nào cho biết một request đã thành công?
**Mức độ:** `Mid-level`

Mã trạng thái 200 (OK) cho biết request đã thành công và server đã trả về dữ liệu được yêu cầu. Mã 2xx biểu thị thành công, 4xx là lỗi client và 5xx là lỗi server. Kiểm tra response.statusCode == 200 là cách phổ biến để xác thực một response.

### #234. Package dio mang lại lợi thế chính nào so với package http?
**Mức độ:** `Mid-level`

Dio cung cấp các tính năng nâng cao tích hợp sẵn như interceptor, quản lý timeout tự động, hỗ trợ FormData, hủy request và tự động chuyển đổi response. Những tính năng này sẽ đòi hỏi thêm mã với package http cơ bản.

### #235. Làm thế nào để gửi một request POST với body JSON bằng package http?
**Mức độ:** `Mid-level`

Để gửi một request POST với JSON, hãy dùng http.post() với tham số body chứa dữ liệu đã được mã hóa qua jsonEncode(), và chỉ định header Content-Type: application/json. Điều này cho server biết định dạng của dữ liệu được gửi.

### #236. Cách đúng để parse một response JSON trong Dart là gì?
**Mức độ:** `Mid-level`

Hàm jsonDecode() từ package dart:convert parse một String JSON thành Map<String, dynamic> hoặc List. Hàm này phân tích chuỗi JSON và chuyển nó thành các cấu trúc dữ liệu Dart có thể thao tác, cho phép truy cập các giá trị thông qua khóa của chúng.

### #237. Làm thế nào để cấu hình timeout cho một request HTTP với dio?
**Mức độ:** `Mid-level`

Dio cho phép cấu hình timeout thông qua BaseOptions với connectTimeout, receiveTimeout và sendTimeout. Các tùy chọn này xác định thời gian chờ tối đa tương ứng cho việc thiết lập kết nối, nhận dữ liệu và gửi dữ liệu.

### #238. Vai trò của một interceptor trong dio là gì?
**Mức độ:** `Mid-level`

Interceptor của dio cho phép thực thi mã trước khi gửi một request (onRequest), sau khi nhận một response (onResponse) hoặc khi xảy ra lỗi (onError). Chúng hữu ích cho việc thêm header xác thực, ghi log các request hoặc xử lý lỗi một cách tập trung.

### #239. Làm thế nào để hủy một request HTTP đang diễn ra với dio?
**Mức độ:** `Mid-level`

Dio sử dụng CancelToken để hủy các request. Tạo một CancelToken, truyền nó vào request, sau đó gọi cancelToken.cancel() để hủy nó. Điều này cho phép dừng các request đang diễn ra trong khi điều hướng hoặc khi unmount một widget.

### #240. Exception nào được ném ra bởi package http khi kết nối thất bại?
**Mức độ:** `Mid-level`

Package http ném ra một SocketException khi kết nối mạng thất bại, ví dụ khi không có kết nối internet hoặc server không thể truy cập được. Exception này đến từ dart:io và phải được xử lý trong một try-catch để cung cấp trải nghiệm người dùng phù hợp.

### #241. dio xử lý các lỗi HTTP (mã 4xx và 5xx) theo mặc định như thế nào?
**Mức độ:** `Mid-level`

Theo mặc định, dio ném ra một DioException cho các mã trạng thái HTTP biểu thị lỗi (4xx, 5xx). Điều này cho phép xử lý các lỗi server trong một khối catch thay vì kiểm tra statusCode thủ công. Hành vi này có thể được sửa đổi thông qua validateStatus trong options.

### #242. Thực hành tốt nhất để xử lý lỗi mạng trong một ứng dụng Flutter là gì?
**Mức độ:** `Mid-level`

Thực hành tốt nhất là sử dụng try-catch với các loại exception cụ thể (SocketException, TimeoutException, DioException) để xử lý từng trường hợp khác nhau. Điều này cho phép hiển thị thông báo lỗi phù hợp và đề xuất các hành động liên quan như thử lại hoặc kiểm tra kết nối.

### #243. Làm thế nào để thêm header xác thực Bearer token vào tất cả các request với dio?
**Mức độ:** `Mid-level`

Một dio interceptor là giải pháp lý tưởng để tự động thêm Bearer token vào tất cả các request. Trong onRequest, chúng ta sửa đổi options.headers để bao gồm header Authorization. Điều này tập trung hóa logic xác thực và tránh lặp lại code cho mỗi request.

### #244. Lợi ích của việc sử dụng async/await thay vì .then() cho các request HTTP là gì?
**Mức độ:** `Mid-level`

async/await làm cho code bất đồng bộ dễ đọc hơn bằng cách khiến nó trông giống như code đồng bộ tuần tự. Việc xử lý lỗi được đơn giản hóa với try-catch thay vì .catchError(), và việc nối nhiều thao tác bất đồng bộ rõ ràng hơn so với các callback lồng nhau.

### #245. Làm thế nào để gửi tệp (multipart/form-data) với dio?
**Mức độ:** `Mid-level`

Dio sử dụng FormData để gửi tệp dưới dạng multipart/form-data. Tạo một FormData.fromMap() hoặc thêm tệp qua MultipartFile.fromFile(). Dio tự động xử lý Content-Type và mã hóa, đơn giản hóa việc tải tệp lên server.

### #246. Vai trò của thuộc tính validateStatus trong các tùy chọn dio là gì?
**Mức độ:** `Mid-level`

validateStatus cho phép xác định những status code HTTP nào được coi là thành công. Theo mặc định, chỉ các mã 2xx là hợp lệ. Nó có thể được tùy chỉnh để chấp nhận một số mã 4xx mà không ném ra exception, hữu ích cho các API trả về 404 như một kết quả hợp lệ.

### #247. Làm thế nào để triển khai cơ chế retry tự động cho các request thất bại với dio?
**Mức độ:** `Mid-level`

Một interceptor onError có thể triển khai logic retry bằng cách kiểm tra loại lỗi và khởi chạy lại request thông qua dio.fetch(). Bạn cũng có thể sử dụng package dio_smart_retry, cung cấp một interceptor retry có thể cấu hình với exponential backoff và số lần thử tối đa.

### #248. Sự khác biệt giữa connectTimeout và receiveTimeout trong dio là gì?
**Mức độ:** `Mid-level`

connectTimeout xác định thời gian tối đa để thiết lập kết nối TCP với máy chủ. receiveTimeout xác định thời gian tối đa giữa hai gói dữ liệu nhận được sau khi kết nối được thiết lập. Cả hai đều quan trọng để ngăn ứng dụng bị kẹt trên các request chậm.

### #249. Làm thế nào để theo dõi tiến trình tải xuống tệp với dio?
**Mức độ:** `Mid-level`

Dio cung cấp một callback onReceiveProgress để theo dõi tiến trình tải xuống. Callback này nhận số byte đã nhận và tổng số dự kiến, cho phép tính toán phần trăm và cập nhật UI với thanh tiến trình theo thời gian thực.
