# 10. Mã hóa JSON

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#186** (`Mid-level`) — Hàm nào cho phép mã hóa một struct Go thành JSON?
- **#187** (`Mid-level`) — Hàm nào cho phép giải mã JSON thành một struct Go?
- **#188** (`Mid-level`) — JSON struct tag nào cho phép đổi tên một field khi tuần tự hóa?
- **#189** (`Mid-level`) — JSON struct tag nào loại trừ hoàn toàn một field khỏi việc tuần tự hóa?
- **#190** (`Mid-level`) — JSON struct tag nào cho phép bỏ qua một field nếu giá trị của nó rỗng?
- **#191** (`Mid-level`) — Điều gì xảy ra nếu một field của struct không được export (bắt đầu bằng chữ thường) khi json.Marshal?
- **#192** (`Mid-level`) — Sự khác biệt chính giữa json.Marshal và json.NewEncoder là gì?
- **#193** (`Mid-level`) — Làm thế nào để triển khai JSON marshaling tùy chỉnh cho một kiểu custom?
- **#194** (`Mid-level`) — Làm thế nào để triển khai JSON unmarshaling tùy chỉnh cho một kiểu custom?
- **#195** (`Mid-level`) — Nên dùng kiểu nào để trì hoãn việc phân tích một phần của JSON?
- **#196** (`Mid-level`) — Phương thức json.Decoder nào cho phép từ chối các field JSON không xác định?
- **#197** (`Mid-level`) — Làm thế nào để xử lý các số nguyên lớn vượt quá int64 trong JSON?
- **#198** (`Mid-level`) — Phương thức json.Encoder nào cho phép thụt lề JSON được tạo ra?
- **#199** (`Mid-level`) — Làm thế nào để mã hóa một struct thành JSON có thụt lề mà không dùng json.NewEncoder?
- **#200** (`Mid-level`) — Điều gì xảy ra khi marshaling một con trỏ nil vào một field của struct?
- **#201** (`Mid-level`) — Làm thế nào để unmarshal JSON vào một map[string]interface{} cho dữ liệu động?
- **#202** (`Mid-level`) — Cách tiếp cận tốt nhất để stream một mảng JSON rất lớn là gì?
- **#203** (`Mid-level`) — Làm thế nào để xác thực JSON đúng định dạng mà không phân tích đầy đủ nó?
- **#204** (`Mid-level`) — Tác động về hiệu năng của omitempty đối với JSON marshaling là gì?
- **#205** (`Mid-level`) — Làm thế nào để xử lý các timestamp với những định dạng JSON khác nhau trong cùng một struct?

---

## Câu hỏi & Câu trả lời nhanh

### #186. Hàm nào cho phép mã hóa một struct Go thành JSON?
**Mức độ:** `Mid-level`

json.Marshal mã hóa một struct Go thành các byte JSON. Hàm này đọc các struct tags để tùy chỉnh việc tuần tự hóa (đổi tên, bỏ qua field). Để streaming tới io.Writer, dùng json.NewEncoder giúp tránh tạo một buffer trung gian trong bộ nhớ.

### #187. Hàm nào cho phép giải mã JSON thành một struct Go?
**Mức độ:** `Mid-level`

json.Unmarshal giải mã các byte JSON thành một struct Go. Phải truyền một con trỏ tới struct đích để dữ liệu được ghi đúng. Để streaming từ io.Reader, json.NewDecoder hiệu quả hơn vì nó tránh nạp toàn bộ JSON vào bộ nhớ.

### #188. JSON struct tag nào cho phép đổi tên một field khi tuần tự hóa?
**Mức độ:** `Mid-level`

Tag json:"custom_name" cho phép đổi tên một field khi tuần tự hóa JSON. Ví dụ, field UserID có thể trở thành user_id trong JSON. Điều này hữu ích để tuân theo quy ước đặt tên (snake_case trong JSON vs CamelCase trong Go).

### #189. JSON struct tag nào loại trừ hoàn toàn một field khỏi việc tuần tự hóa?
**Mức độ:** `Mid-level`

Tag json:"-" loại trừ hoàn toàn một field khỏi việc tuần tự hóa JSON, bất kể giá trị của nó. Điều này hữu ích cho dữ liệu nhạy cảm (mật khẩu, token) hoặc các field nội bộ không bao giờ được xuất hiện trong JSON. Đừng nhầm lẫn với omitempty vốn chỉ bỏ qua các giá trị rỗng.

### #190. JSON struct tag nào cho phép bỏ qua một field nếu giá trị của nó rỗng?
**Mức độ:** `Mid-level`

Tag json:"name,omitempty" bỏ qua một field khỏi JSON nếu giá trị của nó rỗng (0, false, nil, "", slice/map rỗng). Điều này hữu ích để giảm kích thước JSON và tránh gửi các giá trị null không cần thiết. Với một field Email tùy chọn, dùng json:"email,omitempty" sẽ loại trừ field nếu email rỗng.

### #191. Điều gì xảy ra nếu một field của struct không được export (bắt đầu bằng chữ thường) khi json.Marshal?
**Mức độ:** `Mid-level`

Các field không được export (chữ thường) bị json.Marshal bỏ qua và không xuất hiện trong JSON. Chỉ các field được export (chữ hoa) mới được tuần tự hóa. Đây là một đặc điểm của hệ thống tầm nhìn (visibility) của Go: package encoding/json chỉ có thể truy cập các field được export thông qua reflection.

### #192. Sự khác biệt chính giữa json.Marshal và json.NewEncoder là gì?
**Mức độ:** `Mid-level`

json.Marshal trả về các byte trong bộ nhớ trong khi json.NewEncoder ghi trực tiếp vào một io.Writer ở chế độ streaming. NewEncoder hiệu quả hơn với dữ liệu lớn hoặc khi ghi vào file/phản hồi HTTP vì nó tránh cấp phát một buffer trung gian. Marshal đơn giản hơn cho các đối tượng nhỏ.

### #193. Làm thế nào để triển khai JSON marshaling tùy chỉnh cho một kiểu custom?
**Mức độ:** `Mid-level`

Triển khai phương thức MarshalJSON() ([]byte, error) trên kiểu đó. Phương thức này sẽ tự động được json.Marshal gọi. Điều này hữu ích cho các kiểu custom như timestamp, enum, hoặc để định dạng dữ liệu theo cách cụ thể. Phương thức phải trả về JSON hợp lệ dưới dạng byte.

### #194. Làm thế nào để triển khai JSON unmarshaling tùy chỉnh cho một kiểu custom?
**Mức độ:** `Mid-level`

Triển khai phương thức UnmarshalJSON([]byte) error trên kiểu đó. Phương thức này sẽ tự động được json.Unmarshal gọi. Điều này hữu ích để phân tích các định dạng custom, xác thực dữ liệu, hoặc chuyển đổi biểu diễn JSON thành các kiểu Go phức tạp. Phương thức nhận các byte JSON thô.

### #195. Nên dùng kiểu nào để trì hoãn việc phân tích một phần của JSON?
**Mức độ:** `Mid-level`

json.RawMessage cho phép trì hoãn việc phân tích một phần của JSON. Đó là một []byte giữ nguyên JSON thô mà không phân tích. Hữu ích cho JSON đa hình nơi kiểu cuối cùng phụ thuộc vào một field phân biệt, hoặc để xác thực/định tuyến trước khi phân tích đầy đủ dữ liệu.

### #196. Phương thức json.Decoder nào cho phép từ chối các field JSON không xác định?
**Mức độ:** `Mid-level`

decoder.DisallowUnknownFields() cấu hình decoder để trả về một lỗi nếu JSON chứa các field không được ánh xạ trong struct. Điều này hữu ích cho việc xác thực API nghiêm ngặt, nơi các field bất ngờ có thể chỉ ra lỗi từ phía client hoặc sự không tương thích phiên bản.

### #197. Làm thế nào để xử lý các số nguyên lớn vượt quá int64 trong JSON?
**Mức độ:** `Mid-level`

Dùng json.Number với decoder.UseNumber() để phân tích các số dưới dạng chuỗi. Điều này tránh mất độ chính xác cho các số vượt quá int64 hoặc float64. json.Number sau đó có thể được chuyển đổi thành int64, float64, hoặc string tùy nhu cầu. Hữu ích cho các ID số rất lớn.

### #198. Phương thức json.Encoder nào cho phép thụt lề JSON được tạo ra?
**Mức độ:** `Mid-level`

encoder.SetIndent(prefix, indent) cấu hình việc thụt lề JSON. Ví dụ, SetIndent("", " ") tạo ra JSON được thụt lề 2 khoảng trắng. Điều này hữu ích cho việc debug, log, hoặc file cấu hình. Với các API production, hãy tránh thụt lề để giảm kích thước JSON.

### #199. Làm thế nào để mã hóa một struct thành JSON có thụt lề mà không dùng json.NewEncoder?
**Mức độ:** `Mid-level`

json.MarshalIndent(v, prefix, indent) mã hóa một struct thành JSON có thụt lề. Ví dụ, MarshalIndent(user, "", " ") tạo ra JSON dễ đọc với thụt lề 2 khoảng trắng. Cách này đơn giản hơn NewEncoder cho các đối tượng nhỏ nhưng kém hiệu quả hơn khi streaming hoặc với dữ liệu lớn.

### #200. Điều gì xảy ra khi marshaling một con trỏ nil vào một field của struct?
**Mức độ:** `Mid-level`

Một con trỏ nil được marshal thành null JSON. Điều này khác với một con trỏ trỏ tới giá trị zero (0, false, "") vốn sẽ được tuần tự hóa bình thường. Dùng con trỏ cho phép phân biệt giữa "không có giá trị" (nil -> null) và "giá trị mặc định" (0 -> 0). Hữu ích cho các field API tùy chọn.

### #201. Làm thế nào để unmarshal JSON vào một map[string]interface{} cho dữ liệu động?
**Mức độ:** `Mid-level`

Khai báo var data map[string]interface{} rồi json.Unmarshal(jsonBytes, &data). Các số trở thành float64, boolean thành bool, đối tượng thành map[string]interface{}, và mảng thành []interface{}. Điều này hữu ích cho JSON có cấu trúc không biết trước, nhưng cần type assertion để truy cập các giá trị.

### #202. Cách tiếp cận tốt nhất để stream một mảng JSON rất lớn là gì?
**Mức độ:** `Mid-level`

Dùng json.Decoder với decoder.Token() để đọc các token JSON từng cái một. Điều này cho phép xử lý các mảng rất lớn mà không nạp toàn bộ JSON vào bộ nhớ. Bạn cũng có thể dùng decoder.More() để kiểm tra còn phần tử nào không. Hiệu quả hơn json.Unmarshal vốn nạp mọi thứ vào bộ nhớ.

### #203. Làm thế nào để xác thực JSON đúng định dạng mà không phân tích đầy đủ nó?
**Mức độ:** `Mid-level`

Dùng json.Valid(data []byte) trả về true nếu JSON đúng cú pháp. Hàm này nhanh hơn Unmarshal đầy đủ vì nó không xây dựng các cấu trúc dữ liệu. Hữu ích để nhanh chóng xác thực đầu vào trước khi xử lý hoặc để từ chối JSON sai định dạng trước khi phân tích.

### #204. Tác động về hiệu năng của omitempty đối với JSON marshaling là gì?
**Mức độ:** `Mid-level`

omitempty thêm một chút overhead vì mỗi field phải được kiểm tra xem có rỗng không trước khi tuần tự hóa. Tuy nhiên, lợi ích về kích thước JSON (ít field hơn) thường bù đắp cho chi phí này, đặc biệt với truyền qua mạng. Để đạt hiệu năng tối đa mà không bị ràng buộc về kích thước, hãy tránh dùng omitempty trên các field luôn hiện diện.

### #205. Làm thế nào để xử lý các timestamp với những định dạng JSON khác nhau trong cùng một struct?
**Mức độ:** `Mid-level`

Tạo một kiểu custom (type CustomTime time.Time) và triển khai MarshalJSON/UnmarshalJSON để xử lý nhiều định dạng. Trong UnmarshalJSON, thử phân tích bằng time.Parse với các layout khác nhau cho đến khi thành công. Cho phép xử lý RFC3339, Unix timestamp, hoặc các định dạng custom trong cùng một API trong khi vẫn giữ kiểu time.Time bên trong.
