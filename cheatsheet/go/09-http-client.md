# 09. HTTP Client

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#168** (`Mid-level`) — Sự khác biệt chính giữa http.Get và http.Client.Get là gì?
- **#169** (`Mid-level`) — Điều gì xảy ra nếu http.Client.Timeout không được thiết lập?
- **#170** (`Mid-level`) — Làm thế nào để thêm custom header vào một request HTTP?
- **#171** (`Mid-level`) — Tại sao việc gọi response.Body.Close() lại quan trọng?
- **#172** (`Mid-level`) — Phương thức HTTP nào cho phép gửi dữ liệu JSON đến server?
- **#173** (`Mid-level`) — http.Client.Timeout chính xác bao gồm những gì?
- **#174** (`Mid-level`) — Tại sao tạo một http.Transport tùy chỉnh?
- **#175** (`Mid-level`) — Làm thế nào để xử lý cookie qua nhiều request với http.Client?
- **#176** (`Mid-level`) — http.Client.CheckRedirect làm gì?
- **#177** (`Mid-level`) — Làm thế nào để tạo một request POST với một JSON body?
- **#178** (`Mid-level`) — Tại sao phải đọc hết response.Body ngay cả khi dữ liệu không được sử dụng?
- **#179** (`Mid-level`) — Làm thế nào để hủy một request HTTP đang thực thi?
- **#180** (`Mid-level`) — Sự khác biệt giữa http.Client.Timeout và context.Context có timeout là gì?
- **#181** (`Mid-level`) — Làm thế nào để tái sử dụng một http.Request để gửi nhiều request?
- **#182** (`Mid-level`) — Làm thế nào để cấu hình http.Transport nhằm tối ưu hiệu năng cho một API tần suất cao?
- **#183** (`Mid-level`) — Làm thế nào để triển khai tự động retry với exponential backoff cho các request HTTP?
- **#184** (`Mid-level`) — Làm thế nào để cấu hình TLS chỉ chấp nhận TLS 1.3 với các cipher suite cụ thể?
- **#185** (`Mid-level`) — Tác động của DisableKeepAlives đến hiệu năng là gì và khi nào nên dùng nó?

---

## Câu hỏi & Câu trả lời nhanh

### #168. Sự khác biệt chính giữa http.Get và http.Client.Get là gì?
**Mức độ:** `Mid-level`

http.Get sử dụng một HTTP client mặc định (http.DefaultClient) không cung cấp khả năng tùy chỉnh, trong khi http.Client.Get cho phép cấu hình các tham số như timeout, chính sách redirect hoặc transport tùy chỉnh. Trong môi trường production, nên tạo một HTTP client tùy chỉnh để kiểm soát hành vi của request và tránh bị chặn vô thời hạn.

### #169. Điều gì xảy ra nếu http.Client.Timeout không được thiết lập?
**Mức độ:** `Mid-level`

Nếu không có timeout rõ ràng, HTTP client sẽ chờ phản hồi của server vô thời hạn, điều này có thể chặn ứng dụng nếu server không phản hồi. Timeout mặc định là 0, nghĩa là không giới hạn thời gian. Luôn thiết lập một timeout hợp lý trong production để tránh các goroutine bị chặn và rò rỉ tài nguyên.

### #170. Làm thế nào để thêm custom header vào một request HTTP?
**Mức độ:** `Mid-level`

Custom header được thêm thông qua http.Request.Header.Set() hoặc Header.Add() sau khi tạo request bằng http.NewRequest. Phương thức Set thay thế các giá trị hiện có trong khi Add thêm một giá trị mới cho cùng một key. Cách tiếp cận này cần thiết cho việc xác thực, đàm phán nội dung hoặc theo dõi request với các định danh tùy chỉnh.

### #171. Tại sao việc gọi response.Body.Close() lại quan trọng?
**Mức độ:** `Mid-level`

Đóng response body sẽ giải phóng tài nguyên mạng và cho phép tái sử dụng các kết nối từ pool HTTP. Nếu không đóng rõ ràng, các kết nối vẫn mở và làm bão hòa pool, hạn chế các request mới. Luôn dùng defer response.Body.Close() ngay sau khi kiểm tra lỗi để đảm bảo giải phóng ngay cả khi xảy ra panic hoặc return sớm.

### #172. Phương thức HTTP nào cho phép gửi dữ liệu JSON đến server?
**Mức độ:** `Mid-level`

POST là phương thức tiêu chuẩn để tạo tài nguyên và gửi dữ liệu đến server, bao gồm cả JSON. PUT được dùng để cập nhật toàn bộ một tài nguyên hiện có. Cả hai đều chấp nhận một request body, nhưng POST phù hợp về mặt ngữ nghĩa cho việc tạo mới. Thiết lập header Content-Type: application/json và tuần tự hóa dữ liệu bằng json.Marshal trước khi gửi.

### #173. http.Client.Timeout chính xác bao gồm những gì?
**Mức độ:** `Mid-level`

http.Client.Timeout đặt một giới hạn toàn cục cho toàn bộ thời lượng của request, bao gồm kết nối TCP, gửi, chờ và đọc hoàn toàn response body. Timeout toàn cục này khác với các timeout riêng của Transport như DialTimeout hoặc ResponseHeaderTimeout vốn chỉ bao gồm các giai đoạn cụ thể. Sử dụng timeout này để đảm bảo không có request nào chặn ứng dụng vô thời hạn.

### #174. Tại sao tạo một http.Transport tùy chỉnh?
**Mức độ:** `Mid-level`

Một Transport tùy chỉnh cho phép cấu hình hành vi mạng cấp thấp như kích thước connection pool, các timeout riêng theo giai đoạn, cấu hình TLS hoặc proxy. Transport mặc định phù hợp cho các trường hợp đơn giản nhưng thiếu khả năng kiểm soát trong production. Cấu hình MaxIdleConnsPerHost để tối ưu việc tái sử dụng kết nối đến các server được truy cập thường xuyên.

### #175. Làm thế nào để xử lý cookie qua nhiều request với http.Client?
**Mức độ:** `Mid-level`

Thiết lập một http.CookieJar trên HTTP client cho phép tự động lưu trữ và gửi lại các cookie nhận từ server. Sử dụng cookiejar.New() từ package net/http/cookiejar để tạo một jar tuân thủ tiêu chuẩn. Nếu không có jar, mỗi request là độc lập và không giữ cookie phiên, ngăn cản việc xác thực liên tục.

### #176. http.Client.CheckRedirect làm gì?
**Mức độ:** `Mid-level`

CheckRedirect là một hàm tùy chỉnh kiểm soát hành vi trong quá trình redirect HTTP (mã 3xx). Nó cho phép giới hạn số lần redirect, kiểm tra hoặc sửa đổi các request redirect, hoặc chặn một số redirect dựa trên tiêu chí nghiệp vụ. Theo mặc định, client tự động theo tối đa 10 lần redirect. Trả về http.ErrUseLastResponse để dừng lại và dùng phản hồi cuối cùng.

### #177. Làm thế nào để tạo một request POST với một JSON body?
**Mức độ:** `Mid-level`

Tuần tự hóa dữ liệu bằng json.Marshal, tạo một bytes.Buffer hoặc bytes.NewReader với JSON, sau đó dùng http.NewRequest với phương thức POST và reader làm body. Thiết lập header Content-Type thành application/json để cho server biết định dạng. Cách tiếp cận này cung cấp khả năng kiểm soát request hoàn toàn, không như các hàm rút gọn như http.Post.

### #178. Tại sao phải đọc hết response.Body ngay cả khi dữ liệu không được sử dụng?
**Mức độ:** `Mid-level`

Đọc body cho đến EOF (bằng io.ReadAll hoặc io.Copy đến ioutil.Discard) trước khi đóng cho phép HTTP client đánh dấu kết nối là có thể tái sử dụng trong pool. Nếu không đọc hết, kết nối sẽ bị đóng và không thể tái chế, làm giảm hiệu năng. Cách làm này tối ưu việc tái sử dụng kết nối Keep-Alive, đặc biệt với các API lưu lượng lớn.

### #179. Làm thế nào để hủy một request HTTP đang thực thi?
**Mức độ:** `Mid-level`

Tạo một context.Context với timeout hoặc cancellation, sau đó liên kết nó với request thông qua http.NewRequestWithContext. Hủy context (qua cancel()) hoặc chờ nó hết hạn sẽ khiến request kết thúc ngay lập tức và trả về context.Canceled hoặc context.DeadlineExceeded. Cách tiếp cận này rất cần thiết để quản lý các timeout chi tiết hoặc việc người dùng hủy trong giao diện.

### #180. Sự khác biệt giữa http.Client.Timeout và context.Context có timeout là gì?
**Mức độ:** `Mid-level`

http.Client.Timeout áp dụng toàn cục cho tất cả các request của client và bao gồm toàn bộ request. Một context.Context có timeout là riêng cho một request cụ thể và cho phép các timeout khác nhau theo loại thao tác. Sử dụng context cho các timeout chi tiết theo từng request và Client.Timeout làm lưới an toàn toàn cục để tránh việc hệ thống bị chặn.

### #181. Làm thế nào để tái sử dụng một http.Request để gửi nhiều request?
**Mức độ:** `Mid-level`

Không bao giờ tái sử dụng trực tiếp một http.Request vì body bị tiêu thụ sau lần đọc đầu tiên. Sao chép request bằng Request.Clone() để tạo một bản sao độc lập với body mới nếu cần. Cách tiếp cận này tránh lỗi body rỗng và data race trong các request đồng thời. Tạo lại hoàn toàn request cũng là một lựa chọn hợp lệ nhưng kém hiệu quả hơn.

### #182. Làm thế nào để cấu hình http.Transport nhằm tối ưu hiệu năng cho một API tần suất cao?
**Mức độ:** `Mid-level`

Tăng MaxIdleConnsPerHost cho phép duy trì nhiều kết nối bền vững hơn đến cùng một server, giảm độ trễ kết nối TCP/TLS. Tăng MaxIdleConns kiểm soát tổng số toàn cục của pool. Đối với một API được truy cập thường xuyên, các giá trị như MaxIdleConnsPerHost=100 và MaxIdleConns=200 cải thiện đáng kể thông lượng bằng cách tái sử dụng các kết nối Keep-Alive thay vì tạo mới cho mỗi request.

### #183. Làm thế nào để triển khai tự động retry với exponential backoff cho các request HTTP?
**Mức độ:** `Mid-level`

Tạo một Transport tùy chỉnh với phương thức RoundTrip để bắt lỗi và triển khai logic retry. Sử dụng time.Sleep với các khoảng thời gian tăng theo cấp số nhân giữa các lần thử. Kiểm tra các mã lỗi phù hợp để retry (500, 502, 503, 504, timeout) và giới hạn số lần thử. Cách tiếp cận này xử lý các lỗi tạm thời mà không cần can thiệp thủ công đồng thời tránh làm quá tải server.

### #184. Làm thế nào để cấu hình TLS chỉ chấp nhận TLS 1.3 với các cipher suite cụ thể?
**Mức độ:** `Mid-level`

Tạo một tls.Config tùy chỉnh với MinVersion được đặt thành tls.VersionTLS13 và CipherSuites liệt kê các bộ mã hóa được phép. Gán cấu hình này cho Transport.TLSClientConfig của HTTP client. Cách tiếp cận này tăng cường bảo mật bằng cách cấm các giao thức lỗi thời và các mã hóa yếu, tuân thủ các tiêu chuẩn bảo mật hiện đại cho các giao tiếp nhạy cảm.

### #185. Tác động của DisableKeepAlives đến hiệu năng là gì và khi nào nên dùng nó?
**Mức độ:** `Mid-level`

DisableKeepAlives buộc đóng kết nối sau mỗi request, ngăn việc tái sử dụng và tăng đáng kể độ trễ do chi phí TCP/TLS. Chỉ dùng trong các tình huống cụ thể như script chạy một lần, kiểm thử, hoặc khi server từ xa không hỗ trợ Keep-Alive đúng cách. Trong production, luôn ưu tiên Keep-Alive để giảm thiểu các lần handshake mạng lặp lại và cải thiện thông lượng tổng thể.
