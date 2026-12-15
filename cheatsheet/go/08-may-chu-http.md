# 08. Máy chủ HTTP

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#144** (`Mid-level`) — Package net/http trong Go là gì?
- **#145** (`Mid-level`) — Làm thế nào để tạo một server HTTP đơn giản trong Go?
- **#146** (`Mid-level`) — http.Handler trong Go là gì?
- **#147** (`Mid-level`) — Sự khác biệt giữa http.Handler và http.HandlerFunc là gì?
- **#148** (`Mid-level`) — http.ServeMux được dùng để làm gì?
- **#149** (`Mid-level`) — Làm thế nào để lấy các tham số query string trong Go?
- **#150** (`Mid-level`) — Làm thế nào để đọc body của một request POST trong Go?
- **#151** (`Mid-level`) — Middleware trong Go là gì?
- **#152** (`Mid-level`) — Làm thế nào để triển khai một middleware logging trong Go?
- **#153** (`Mid-level`) — Làm thế nào để xử lý các route có tham số động trong net/http?
- **#154** (`Mid-level`) — Sự khác biệt giữa http.ListenAndServe và http.Server là gì?
- **#155** (`Mid-level`) — Làm thế nào để thiết lập timeout cho một server HTTP trong Go?
- **#156** (`Mid-level`) — Làm thế nào để phục vụ các file tĩnh trong Go?
- **#157** (`Mid-level`) — Làm thế nào để xử lý các phương thức HTTP khác nhau (GET, POST, PUT, DELETE)?
- **#158** (`Mid-level`) — Vai trò của http.ResponseWriter là gì?
- **#159** (`Mid-level`) — Làm thế nào để thiết lập header response trong Go?
- **#160** (`Mid-level`) — Làm thế nào để trả về JSON trong một response HTTP?
- **#161** (`Mid-level`) — context.Context trong các handler HTTP là gì?
- **#162** (`Mid-level`) — Làm thế nào để xử lý graceful shutdown của một server HTTP?
- **#163** (`Mid-level`) — Làm thế nào để test một handler HTTP trong Go?
- **#164** (`Mid-level`) — Đâu là cách thực hành tốt nhất để cấu trúc các route trong một ứng dụng Go?
- **#165** (`Mid-level`) — Làm thế nào để xử lý CORS (Cross-Origin Resource Sharing) trong Go?
- **#166** (`Mid-level`) — Làm thế nào để triển khai xác thực bằng middleware trong Go?
- **#167** (`Mid-level`) — Sự khác biệt giữa http.Error và việc ghi trực tiếp vào ResponseWriter là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #144. Package net/http trong Go là gì?
**Mức độ:** `Mid-level`

Package net/http cung cấp các tính năng để tạo server và client HTTP. Nó bao gồm các kiểu như http.Server, http.Handler, http.Request, http.ResponseWriter và các hàm như ListenAndServe. Đây là thư viện chuẩn của Go cho HTTP, được sử dụng trong hầu hết các ứng dụng web mà không cần dependencies bên ngoài.

### #145. Làm thế nào để tạo một server HTTP đơn giản trong Go?
**Mức độ:** `Mid-level`

Hàm http.ListenAndServe khởi động một server HTTP trên một port nhất định với một handler. Nó nhận hai tham số: địa chỉ (ví dụ: ':8080') và một handler (có thể là nil để dùng DefaultServeMux). Đây là cách đơn giản nhất để khởi động server, nó chặn (block) cho đến khi xảy ra lỗi.

### #146. http.Handler trong Go là gì?
**Mức độ:** `Mid-level`

http.Handler là một interface với một phương thức duy nhất ServeHTTP(ResponseWriter, *Request). Bất kỳ kiểu nào triển khai phương thức này đều có thể xử lý các request HTTP. Đây là hợp đồng cơ bản để tạo các handler tùy chỉnh, middleware và router. Tất cả các web framework của Go đều dùng interface này làm nền tảng.

### #147. Sự khác biệt giữa http.Handler và http.HandlerFunc là gì?
**Mức độ:** `Mid-level`

http.Handler là một interface, trong khi http.HandlerFunc là một kiểu hàm triển khai interface này. HandlerFunc cho phép chuyển một hàm đơn giản thành Handler mà không cần tạo struct. Đây là một adapter tiện lợi để biến đổi func(ResponseWriter, *Request) thành http.Handler thông qua việc triển khai ServeHTTP của nó.

### #148. http.ServeMux được dùng để làm gì?
**Mức độ:** `Mid-level`

http.ServeMux là một router HTTP liên kết các pattern URL với các handler. Nó cho phép đăng ký các handler khác nhau cho các route khác nhau bằng phương thức Handle hoặc HandleFunc. ServeMux triển khai http.Handler, nên có thể truyền trực tiếp vào ListenAndServe. Đây là router mặc định của thư viện chuẩn, đơn giản nhưng hạn chế về tính năng.

### #149. Làm thế nào để lấy các tham số query string trong Go?
**Mức độ:** `Mid-level`

Các tham số query string có thể truy cập qua r.URL.Query(), hàm này trả về url.Values (map[string][]string). Sau đó bạn có thể dùng Get() cho một tham số đơn hoặc truy cập trực tiếp vào map cho nhiều tham số. Query() tự động phân tích query string và xử lý việc giải mã URL (URL decoding).

### #150. Làm thế nào để đọc body của một request POST trong Go?
**Mức độ:** `Mid-level`

Body của request có thể truy cập qua r.Body, một io.ReadCloser. Để đọc nội dung, dùng io.ReadAll(r.Body) hoặc json.NewDecoder(r.Body).Decode() cho JSON. Điều quan trọng là phải đóng r.Body sau khi đọc, mặc dù server HTTP làm điều đó tự động. Với JSON, nên dùng Decoder thay vì ReadAll + Unmarshal để có hiệu năng tốt hơn.

### #151. Middleware trong Go là gì?
**Mức độ:** `Mid-level`

Middleware là một hàm bao bọc một http.Handler để thêm chức năng (logging, auth, CORS, v.v.). Nó tuân theo mẫu func(http.Handler) http.Handler, cho phép nối chuỗi nhiều middleware. Middleware thực thi mã trước và/hoặc sau handler chính, rồi gọi handler.ServeHTTP() để tiếp tục chuỗi.

### #152. Làm thế nào để triển khai một middleware logging trong Go?
**Mức độ:** `Mid-level`

Một middleware logging bao bọc handler, ghi log thông tin request (phương thức, URL, timestamp), gọi handler gốc qua ServeHTTP, rồi ghi log thời gian thực thi. Nó tuân theo mẫu func(next http.Handler) http.Handler. Bạn có thể dùng ResponseRecorder để ghi lại status code và kích thước response.

### #153. Làm thế nào để xử lý các route có tham số động trong net/http?
**Mức độ:** `Mid-level`

net/http không hỗ trợ tham số URL động một cách tự nhiên. Bạn phải tự phân tích r.URL.Path thủ công, hoặc dùng một router bên thứ ba như gorilla/mux, chi hay httprouter có cung cấp tính năng này. Từ Go 1.22, ServeMux hỗ trợ các pattern nâng cao hơn với wildcard, nhưng vẫn hạn chế so với các router bên thứ ba.

### #154. Sự khác biệt giữa http.ListenAndServe và http.Server là gì?
**Mức độ:** `Mid-level`

http.ListenAndServe là một hàm trợ giúp tạo một http.Server mặc định và khởi động nó ngay lập tức. http.Server là một struct cho phép cấu hình các tham số nâng cao (timeout, TLS, ErrorLog, ConnState). Dùng http.Server trực tiếp cho phép kiểm soát nhiều hơn về hành vi của server, điều cốt yếu trong môi trường production.

### #155. Làm thế nào để thiết lập timeout cho một server HTTP trong Go?
**Mức độ:** `Mid-level`

Cấu hình ReadTimeout, WriteTimeout và IdleTimeout trong http.Server. ReadTimeout giới hạn thời gian đọc toàn bộ request, WriteTimeout giới hạn thời gian ghi response, IdleTimeout giới hạn thời gian keep-alive. Các timeout này rất quan trọng trong production để ngăn các cuộc tấn công slow loris và giải phóng tài nguyên. Giá trị điển hình: ReadTimeout 5s, WriteTimeout 10s, IdleTimeout 120s.

### #156. Làm thế nào để phục vụ các file tĩnh trong Go?
**Mức độ:** `Mid-level`

Dùng http.FileServer() với http.Dir() để phục vụ toàn bộ một thư mục, hoặc http.ServeFile() cho một file đơn. FileServer tự động xử lý việc liệt kê thư mục (có thể tắt), HTTP range và Content-Type. Để thêm tiền tố cho URL, dùng http.StripPrefix() để loại bỏ tiền tố trước khi truyền vào FileServer.

### #157. Làm thế nào để xử lý các phương thức HTTP khác nhau (GET, POST, PUT, DELETE)?
**Mức độ:** `Mid-level`

Kiểm tra r.Method trong handler và trả về 405 Method Not Allowed nếu phương thức không khớp. Bạn có thể dùng câu lệnh switch trên r.Method để định tuyến đến các hàm khác nhau. Từ Go 1.22, ServeMux hỗ trợ các phương thức trong pattern (ví dụ: 'GET /users'). Các router bên thứ ba cung cấp các phương thức chuyên dụng (.Get(), .Post(), v.v.).

### #158. Vai trò của http.ResponseWriter là gì?
**Mức độ:** `Mid-level`

http.ResponseWriter là một interface để xây dựng response HTTP. Nó cho phép ghi body của response (Write), thiết lập header (Header) và status code (WriteHeader). WriteHeader phải được gọi trước Write, nếu không 200 sẽ được dùng mặc định. Đây là cách duy nhất để gửi dữ liệu đến client trong một handler HTTP.

### #159. Làm thế nào để thiết lập header response trong Go?
**Mức độ:** `Mid-level`

Dùng w.Header().Set() hoặc w.Header().Add() trước khi gọi w.Write() hoặc w.WriteHeader(). Set thay thế giá trị hiện có, Add thêm một giá trị mới. Các header phải được thiết lập trước khi ghi body của response, vì một khi Write() được gọi, các header đã được gửi đi và không thể chỉnh sửa nữa.

### #160. Làm thế nào để trả về JSON trong một response HTTP?
**Mức độ:** `Mid-level`

Thiết lập header Content-Type thành application/json, rồi dùng json.NewEncoder(w).Encode(data) hoặc json.Marshal() theo sau bởi w.Write(). Encoder được ưu tiên vì nó ghi trực tiếp vào ResponseWriter mà không cần cấp phát trung gian. Luôn xử lý lỗi marshaling để tránh gửi các response không hoàn chỉnh.

### #161. context.Context trong các handler HTTP là gì?
**Mức độ:** `Mid-level`

context.Context cho phép truyền các giá trị, deadline và tín hiệu hủy (cancellation) qua các lời gọi hàm. Trong HTTP, r.Context() trả về context của request, tự động bị hủy nếu kết nối client bị đóng. Dùng context cho timeout, hủy bỏ và truyền dữ liệu (user ID, trace ID) mà không làm rối các chữ ký hàm.

### #162. Làm thế nào để xử lý graceful shutdown của một server HTTP?
**Mức độ:** `Mid-level`

Dùng server.Shutdown(ctx), hàm này chờ tất cả các kết nối đang hoạt động kết thúc trước khi dừng server. Lắng nghe các tín hiệu OS (SIGINT, SIGTERM) qua signal.Notify(), gọi Shutdown() với một context có timeout, và chờ hoàn tất. Điều này cho phép hoàn thành các request đang xử lý mà không bị gián đoạn đột ngột, cốt yếu để tránh mất dữ liệu.

### #163. Làm thế nào để test một handler HTTP trong Go?
**Mức độ:** `Mid-level`

Dùng httptest.NewRecorder() làm ResponseWriter và httptest.NewRequest() để tạo một request test. Gọi handler trực tiếp với các đối tượng này, rồi kiểm tra status code, header và body của recorder. httptest cho phép test các handler mà không cần khởi động server thật, giúp các test nhanh và độc lập.

### #164. Đâu là cách thực hành tốt nhất để cấu trúc các route trong một ứng dụng Go?
**Mức độ:** `Mid-level`

Tập trung các route trong một hàm chuyên dụng trả về một http.Handler, tách các handler theo miền chức năng (users, posts, auth), dùng các nhóm route với tiền tố chung, và áp dụng middleware theo từng nhóm. Tránh định nghĩa các route trực tiếp trong main(), ưu tiên kiến trúc mô-đun với các sub-router cho mỗi module.

### #165. Làm thế nào để xử lý CORS (Cross-Origin Resource Sharing) trong Go?
**Mức độ:** `Mid-level`

Triển khai một middleware CORS thêm các header Access-Control-Allow-Origin, Access-Control-Allow-Methods và Access-Control-Allow-Headers. Xử lý các request OPTIONS preflight bằng cách trả về 204. Dùng package rs/cors cho giải pháp đầy đủ, hoặc tạo một middleware đơn giản cho nhu cầu cơ bản. Lưu ý không dùng * trong production, hãy chỉ định các origin được phép.

### #166. Làm thế nào để triển khai xác thực bằng middleware trong Go?
**Mức độ:** `Mid-level`

Tạo một middleware trích xuất token (header Authorization, cookie, v.v.), xác thực nó (JWT, session DB), rồi thêm thông tin người dùng vào context qua context.WithValue(). Handler tiếp theo có thể lấy người dùng từ context. Đối với các route được bảo vệ, áp dụng middleware auth trước handler. Trả về 401 Unauthorized nếu token không hợp lệ hoặc thiếu.

### #167. Sự khác biệt giữa http.Error và việc ghi trực tiếp vào ResponseWriter là gì?
**Mức độ:** `Mid-level`

http.Error() là một hàm trợ giúp thiết lập Content-Type thành text/plain, ghi status code và thông báo lỗi trong một thao tác. Việc ghi thủ công yêu cầu thiết lập header, gọi WriteHeader(), rồi Write(). http.Error đơn giản hóa các lỗi đơn giản nhưng hạn chế khả năng kiểm soát (không JSON, không header tùy chỉnh). Đối với các response lỗi phức tạp, hãy ghi thủ công.
