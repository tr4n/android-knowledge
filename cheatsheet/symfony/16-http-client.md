# 16. HTTP Client

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#327** (`Mid-level`) — Component Symfony nào cho phép thực hiện request HTTP đến các dịch vụ bên ngoài?
- **#328** (`Mid-level`) — Interface nào nên được inject để sử dụng HTTP client trong một service Symfony?
- **#329** (`Mid-level`) — Method nào của HttpClient thực hiện một request HTTP và trả về một đối tượng ResponseInterface?
- **#330** (`Mid-level`) — Làm thế nào để lấy nội dung JSON của một response HTTP dưới dạng mảng PHP?
- **#331** (`Mid-level`) — Tùy chọn nào cho phép gửi body JSON trong một request POST với HttpClient?
- **#332** (`Mid-level`) — Scoped client là gì trong ngữ cảnh của Symfony HttpClient?
- **#333** (`Mid-level`) — Làm thế nào để cấu hình một scoped client trong framework.yaml cho một API bên ngoài?
- **#334** (`Mid-level`) — Tùy chọn nào cho phép thêm Bearer token để xác thực một request HTTP?
- **#335** (`Mid-level`) — Làm thế nào để cấu hình xác thực Basic (user/password) cho một request HTTP?
- **#336** (`Mid-level`) — Method nào trả về mã trạng thái HTTP của một response?
- **#337** (`Mid-level`) — Làm thế nào để lấy các header của một response HTTP dưới dạng mảng?
- **#338** (`Mid-level`) — Exception nào được ném ra theo mặc định khi một request HTTP thất bại với mã 4xx hoặc 5xx?
- **#339** (`Mid-level`) — Làm thế nào để cấu hình một chiến lược retry cho các request HTTP thất bại?
- **#340** (`Mid-level`) — Tùy chọn nào cho phép đặt timeout cho một request HTTP?
- **#341** (`Mid-level`) — Làm thế nào để thực hiện nhiều request HTTP song song với HttpClient?
- **#342** (`Mid-level`) — Lợi thế chính của bản chất lazy của Symfony HttpClient là gì?
- **#343** (`Mid-level`) — Làm thế nào để gửi dữ liệu form (application/x-www-form-urlencoded) với HttpClient?
- **#344** (`Mid-level`) — Làm thế nào để mock HttpClient trong các unit test của Symfony?

---

## Câu hỏi & Câu trả lời nhanh

### #327. Component Symfony nào cho phép thực hiện request HTTP đến các dịch vụ bên ngoài?
**Mức độ:** `Mid-level`

Component HttpClient của Symfony cung cấp một giao diện hiện đại và hiệu năng cao để thực hiện các request HTTP. Nó hỗ trợ HTTP/2, request bất đồng bộ, streaming và tích hợp liền mạch với hệ thống service của Symfony qua autowiring.

### #328. Interface nào nên được inject để sử dụng HTTP client trong một service Symfony?
**Mức độ:** `Mid-level`

HttpClientInterface là contract chuẩn để inject HTTP client qua autowiring. Cách tiếp cận này tách rời code khỏi triển khai cụ thể và giúp việc kiểm thử dễ dàng hơn bằng cách cho phép mock client một cách dễ dàng.

### #329. Method nào của HttpClient thực hiện một request HTTP và trả về một đối tượng ResponseInterface?
**Mức độ:** `Mid-level`

Method request() là method chính của HttpClient. Nó nhận method HTTP, URL và một mảng tùy chọn. Nó trả về một đối tượng ResponseInterface biểu diễn response theo kiểu lazy, nghĩa là request chỉ được thực thi khi truy cập nội dung.

### #330. Làm thế nào để lấy nội dung JSON của một response HTTP dưới dạng mảng PHP?
**Mức độ:** `Mid-level`

Method toArray() của ResponseInterface tự động phân tích nội dung JSON của response và chuyển nó thành mảng kết hợp PHP. Method này cũng xử lý giải nén nếu cần và ném ra exception nếu JSON không hợp lệ.

### #331. Tùy chọn nào cho phép gửi body JSON trong một request POST với HttpClient?
**Mức độ:** `Mid-level`

Tùy chọn 'json' cho phép gửi dữ liệu ở định dạng JSON. Client tự động serialize mảng PHP thành JSON và thêm header Content-Type: application/json. Đây là cách tiếp cận được khuyến nghị cho các REST API hiện đại.

### #332. Scoped client là gì trong ngữ cảnh của Symfony HttpClient?
**Mức độ:** `Mid-level`

Scoped client là một instance HttpClient được cấu hình sẵn với base_uri, các header mặc định và các tùy chọn dành riêng cho một dịch vụ bên ngoài. Điều này tránh việc lặp lại cấu hình ở mỗi request và tập trung hóa các tham số kết nối đến một API bên thứ ba.

### #333. Làm thế nào để cấu hình một scoped client trong framework.yaml cho một API bên ngoài?
**Mức độ:** `Mid-level`

Scoped client được cấu hình dưới framework.http_client.scoped_clients với một tên service. Mỗi client có thể có base_uri, các header mặc định và các tùy chọn riêng. Sau đó service có thể được inject qua autowiring bằng tên client.

### #334. Tùy chọn nào cho phép thêm Bearer token để xác thực một request HTTP?
**Mức độ:** `Mid-level`

Tùy chọn auth_bearer cho phép chỉ định trực tiếp token xác thực Bearer. Client tự động thêm header Authorization: Bearer {token}. Đây là cách tiếp cận gọn gàng nhất cho xác thực JWT hoặc OAuth2.

### #335. Làm thế nào để cấu hình xác thực Basic (user/password) cho một request HTTP?
**Mức độ:** `Mid-level`

Tùy chọn auth_basic nhận một chuỗi theo định dạng 'username:password'. Client tự động mã hóa thông tin đăng nhập bằng base64 và thêm header Authorization: Basic. Phương pháp này được dùng cho các API cũ (legacy) hoặc nội bộ.

### #336. Method nào trả về mã trạng thái HTTP của một response?
**Mức độ:** `Mid-level`

Method getStatusCode() trả về mã trạng thái HTTP (200, 404, 500, v.v.). Không giống các client khác, nó kích hoạt request nếu chưa được thực thi. Đây là một method cơ bản để kiểm tra sự thành công của một request.

### #337. Làm thế nào để lấy các header của một response HTTP dưới dạng mảng?
**Mức độ:** `Mid-level`

Method getHeaders() trả về một mảng kết hợp trong đó các key là tên header viết thường và các giá trị là mảng (vì một header có thể có nhiều giá trị). Tham số throw kiểm soát việc có ném ra exception khi gặp lỗi HTTP hay không.

### #338. Exception nào được ném ra theo mặc định khi một request HTTP thất bại với mã 4xx hoặc 5xx?
**Mức độ:** `Mid-level`

HttpExceptionInterface là interface chung cho các exception HTTP. Trên thực tế, ClientException (4xx) hoặc ServerException (5xx) được ném ra. Các exception này chỉ được ném ra khi truy cập nội dung, không phải khi gọi request().

### #339. Làm thế nào để cấu hình một chiến lược retry cho các request HTTP thất bại?
**Mức độ:** `Mid-level`

Wrapper RetryableHttpClient cho phép cấu hình các lần retry tự động với exponential backoff. Nó được cấu hình qua framework.http_client.retry_failed hoặc bằng cách bọc client thủ công. Các chiến lược xác định mã HTTP và exception nào kích hoạt một lần retry.

### #340. Tùy chọn nào cho phép đặt timeout cho một request HTTP?
**Mức độ:** `Mid-level`

Tùy chọn timeout xác định thời lượng tối đa tính bằng giây cho toàn bộ request. Cũng có max_duration cho tổng thời gian bao gồm cả các lần redirect. Các tùy chọn này rất quan trọng để ngăn các request chặn ứng dụng vô thời hạn.

### #341. Làm thế nào để thực hiện nhiều request HTTP song song với HttpClient?
**Mức độ:** `Mid-level`

HttpClient của Symfony vốn dĩ là bất đồng bộ. Các request chỉ được thực thi khi truy cập nội dung (lazy). Chỉ cần gọi request() nhiều lần, rồi truy cập các response. Method stream() cho phép xử lý các response khi chúng đến.

### #342. Lợi thế chính của bản chất lazy của Symfony HttpClient là gì?
**Mức độ:** `Mid-level`

Bản chất lazy nghĩa là request chỉ được thực thi khi truy cập nội dung response. Điều này cho phép khởi tạo nhiều request song song mà không cần chờ từng response. Nhờ vậy code có thể khởi chạy N request rồi xử lý các response khi chúng đến.

### #343. Làm thế nào để gửi dữ liệu form (application/x-www-form-urlencoded) với HttpClient?
**Mức độ:** `Mid-level`

Tùy chọn body với một mảng PHP tự động mã hóa dữ liệu ở định dạng application/x-www-form-urlencoded. Đây là định dạng chuẩn cho các form HTML. Đối với multipart/form-data (tải lên tệp), hãy sử dụng cùng tùy chọn đó với các đối tượng DataPart.

### #344. Làm thế nào để mock HttpClient trong các unit test của Symfony?
**Mức độ:** `Mid-level`

MockHttpClient là class chuyên dụng để kiểm thử. Nó nhận các đối tượng MockResponse hoặc một callable để mô phỏng các response. Cách tiếp cận này cho phép kiểm thử code mà không cần thực hiện các request HTTP thật, giúp các test nhanh và mang tính xác định.
