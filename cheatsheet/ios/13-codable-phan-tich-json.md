# 13. Codable & Phân tích JSON

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#246** (`Mid-level`) — Giao thức Codable trong Swift là gì?
- **#247** (`Mid-level`) — Sự khác biệt giữa Encodable và Decodable là gì?
- **#248** (`Mid-level`) — Enum CodingKeys dùng để làm gì khi giải mã JSON?
- **#249** (`Mid-level`) — Làm thế nào để tạo một instance JSONDecoder để giải mã JSON?
- **#250** (`Mid-level`) — JSONEncoder.encode() trả về gì sau khi tuần tự hóa thành công?
- **#251** (`Mid-level`) — Khi nào một struct tuân thủ Codable có thể dùng tổng hợp tự động?
- **#252** (`Mid-level`) — Làm thế nào để giải mã JSON lồng nhau (nested JSON) trong Swift?
- **#253** (`Mid-level`) — Tại sao nên đánh dấu một thuộc tính là optional khi giải mã JSON?
- **#254** (`Mid-level`) — Làm thế nào để cấu hình chiến lược giải mã ngày tùy chỉnh trong JSONDecoder?
- **#255** (`Mid-level`) — Khi nào nên dùng init(from:) tùy chỉnh thay vì tổng hợp tự động?
- **#256** (`Mid-level`) — Làm thế nào để giải mã một mảng các đối tượng JSON trong Swift?
- **#257** (`Mid-level`) — Làm thế nào để xử lý một Dictionary với các khóa động khi giải mã JSON?
- **#258** (`Mid-level`) — Nên dùng loại container nào trong init(from:) để giải mã một đối tượng JSON?
- **#259** (`Mid-level`) — Làm thế nào để mã hóa một struct mà bỏ qua các thuộc tính null?
- **#260** (`Mid-level`) — Làm thế nào để xử lý các khóa JSON xung đột với từ khóa Swift?
- **#261** (`Mid-level`) — Làm thế nào để bắt và xử lý các loại DecodingError cụ thể?
- **#262** (`Mid-level`) — Làm thế nào để giải mã JSON với giá trị mặc định nếu khóa bị thiếu?
- **#263** (`Mid-level`) — Có thể mã hóa và giải mã các kiểu generic bằng Codable không?
- **#264** (`Mid-level`) — Làm thế nào để xử lý hiệu quả khả năng tương tác giữa JSON snake_case và Swift camelCase?
- **#265** (`Mid-level`) — Lợi thế của Codable so với JSONSerialization khi xử lý JSON trong môi trường production là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #246. Giao thức Codable trong Swift là gì?
**Mức độ:** `Mid-level`

Codable là một typealias kết hợp Encodable và Decodable. Nó cho phép tuần tự hóa và giải tuần tự hóa các cấu trúc Swift sang/từ JSON hoặc các định dạng khác. Đây là cơ chế tiêu chuẩn để xử lý JSON trên iOS mà không cần framework bên ngoài.

### #247. Sự khác biệt giữa Encodable và Decodable là gì?
**Mức độ:** `Mid-level`

Encodable tuần tự hóa một instance Swift thành dữ liệu JSON (đối tượng sang JSON). Decodable thực hiện thao tác ngược lại, chuyển đổi JSON thành một instance Swift. Các giao thức này độc lập với nhau: một struct có thể triển khai một, cái còn lại, hoặc cả hai tùy nhu cầu.

### #248. Enum CodingKeys dùng để làm gì khi giải mã JSON?
**Mức độ:** `Mid-level`

CodingKeys ánh xạ các thuộc tính Swift tới các khóa JSON thực tế. Nó xử lý sự không khớp về cách đặt tên giữa mã Swift (camelCase) và JSON (snake_case). Nếu không có CodingKeys, tên thuộc tính phải khớp chính xác với khóa JSON.

### #249. Làm thế nào để tạo một instance JSONDecoder để giải mã JSON?
**Mức độ:** `Mid-level`

JSONDecoder là một lớp tiêu chuẩn của Foundation, giải mã JSON thành các kiểu Swift. Việc tạo một instance rất đơn giản: JSONDecoder(). Sau đó gọi decode(Type.self, from: jsonData) với kiểu mong đợi và dữ liệu JSON. JSONDecoder tự động xử lý việc chuyển đổi theo các quy tắc Codable. API này an toàn về kiểu, không như JSONSerialization vốn trả về Any.

### #250. JSONEncoder.encode() trả về gì sau khi tuần tự hóa thành công?
**Mức độ:** `Mid-level`

JSONEncoder.encode() trả về một instance Data chứa biểu diễn JSON đã được tuần tự hóa. Sau đó Data có thể được chuyển thành String bằng String(data: encoding:) để hiển thị, hoặc ghi trực tiếp ra đĩa. Phương thức ném ra lỗi mã hóa nếu việc tuần tự hóa thất bại. Kiểu Data này là định dạng thô được các API mạng sử dụng.

### #251. Khi nào một struct tuân thủ Codable có thể dùng tổng hợp tự động?
**Mức độ:** `Mid-level`

Tổng hợp tự động hoạt động khi tất cả các thuộc tính lưu trữ đều là Codable. Swift tự động tạo ra encode(to:) và init(from:). Nếu một thuộc tính không phải Codable hoặc cần logic tùy chỉnh, việc triển khai thủ công các phương thức này trở nên bắt buộc.

### #252. Làm thế nào để giải mã JSON lồng nhau (nested JSON) trong Swift?
**Mức độ:** `Mid-level`

Đối với JSON lồng nhau, hãy tạo các cấu trúc lồng nhau tuân thủ Codable. Mỗi cấp độ lồng trở thành một struct riêng biệt. Bộ giải mã tự động duyệt qua cấu trúc phân cấp. CodingKeys được áp dụng ở mỗi cấp nếu cách đặt tên khác nhau. Cách tiếp cận này bền vững hơn so với JSON thô.

### #253. Tại sao nên đánh dấu một thuộc tính là optional khi giải mã JSON?
**Mức độ:** `Mid-level`

Một thuộc tính optional chấp nhận sự vắng mặt của khóa JSON tương ứng. Nếu khóa bị thiếu, thuộc tính nhận giá trị nil mà không ném ra lỗi. Điều này ngăn ngừa crash với JSON không đầy đủ hoặc thay đổi theo thời gian. Nó thiết yếu cho các API có cấu trúc thay đổi hoặc để xử lý các trường tùy chọn.

### #254. Làm thế nào để cấu hình chiến lược giải mã ngày tùy chỉnh trong JSONDecoder?
**Mức độ:** `Mid-level`

JSONDecoder có thuộc tính dateDecodingStrategy để tùy chỉnh việc giải mã ngày. Các chiến lược chuẩn bao gồm secondsSince1970, millisecondsSince1970, iso8601. Đối với định dạng tùy chỉnh, dùng .formatted(DateFormatter) với pattern mong muốn, hoặc .custom với một closure cho logic phức tạp. Nếu không cấu hình, việc giải mã sẽ thất bại nếu định dạng không khớp. Thiết yếu cho các API dùng nhiều định dạng ngày khác nhau.

### #255. Khi nào nên dùng init(from:) tùy chỉnh thay vì tổng hợp tự động?
**Mức độ:** `Mid-level`

Một init(from:) tùy chỉnh là cần thiết cho việc xác thực, biến đổi, hoặc logic điều kiện phức tạp. Ví dụ, hợp nhất nhiều trường JSON, xác thực ràng buộc, hoặc xử lý các cấu trúc JSON rất khác với mô hình Swift. Tổng hợp tự động không thể bao quát các trường hợp này.

### #256. Làm thế nào để giải mã một mảng các đối tượng JSON trong Swift?
**Mức độ:** `Mid-level`

Nếu JSON là một mảng, hãy đặt kiểu giải mã là Array của kiểu Codable. Ví dụ, decoder.decode([User].self, from: jsonData) giải mã trực tiếp một mảng JSON thành [User]. Swift tự động suy ra rằng mỗi phần tử JSON nên được giải mã theo mô hình User. Không cần wrapper hay truy cập thủ công vào gốc. Điều này hoạt động tự nhiên với Codable.

### #257. Làm thế nào để xử lý một Dictionary với các khóa động khi giải mã JSON?
**Mức độ:** `Mid-level`

Đối với các khóa động, hãy dùng Dictionary làm kiểu thuộc tính. JSONDecoder tự động giải mã các đối tượng JSON thành Dictionary[String: Value]. Ví dụ, một thuộc tính metadata: [String: String] thu nạp tất cả các khóa JSON chưa biết. Cách này hoạt động mà không cần CodingKeys. Lựa chọn thay thế: triển khai một init(from:) tùy chỉnh để kiểm soát khóa chi tiết hơn.

### #258. Nên dùng loại container nào trong init(from:) để giải mã một đối tượng JSON?
**Mức độ:** `Mid-level`

Dùng KeyedDecodingContainer cho một đối tượng JSON có khóa được đặt tên (trường hợp phổ biến nhất). Đối với mảng JSON, dùng UnkeyedDecodingContainer cho phép lặp. Đối với giá trị đơn (String, Int, v.v.), dùng SingleValueDecodingContainer. Ba container này bao quát mọi trường hợp: đối tượng, mảng, giá trị vô hướng. Lấy container phù hợp bằng try decoder.container(keyedBy:) hoặc decoder.unkeyedContainer().

### #259. Làm thế nào để mã hóa một struct mà bỏ qua các thuộc tính null?
**Mức độ:** `Mid-level`

Triển khai một encode(to:) tùy chỉnh kiểm tra từng thuộc tính bằng encodeIfPresent(). Phương thức này chỉ mã hóa các thuộc tính không null. Ví dụ, container.encodeIfPresent(name, forKey: .name) tự động bỏ qua nếu name là nil. Cách tiếp cận này giảm kích thước JSON và cải thiện khả năng đọc. Hữu ích cho các API nghiêm ngặt từ chối các khóa null.

### #260. Làm thế nào để xử lý các khóa JSON xung đột với từ khóa Swift?
**Mức độ:** `Mid-level`

Dùng CodingKeys để đổi tên các khóa gây vấn đề. Ví dụ, nếu JSON chứa 'class', hãy tạo một CodingKey có tên khác trong Swift (ví dụ: 'classValue'). Dấu backtick cũng cho phép dùng trực tiếp từ khóa:

### #261. Làm thế nào để bắt và xử lý các loại DecodingError cụ thể?
**Mức độ:** `Mid-level`

Dùng do-catch để bắt DecodingError. Các trường hợp cụ thể bao gồm keyNotFound (thiếu khóa), valueNotFound (có khóa nhưng giá trị nil cho kiểu không optional), typeMismatch (sai kiểu, ví dụ String thay vì Int), dataCorrupted (dữ liệu JSON không hợp lệ). Mỗi trường hợp cung cấp codingPath để xác định vị trí lỗi. Xử lý các lỗi này một cách cụ thể cho phép hiển thị thông báo rõ ràng cho người dùng.

### #262. Làm thế nào để giải mã JSON với giá trị mặc định nếu khóa bị thiếu?
**Mức độ:** `Mid-level`

Triển khai một init(from:) tùy chỉnh giải mã các khóa một cách optional bằng decodeIfPresent(). Nếu khóa bị thiếu, hãy gán một giá trị mặc định. Ví dụ, isActive = try container.decodeIfPresent(Bool.self, forKey: .isActive) ?? true. Cách tiếp cận này đảm bảo mọi thuộc tính luôn có giá trị hợp lệ ngay cả khi JSON không đầy đủ. Bền vững hơn so với chỉ đơn thuần đánh dấu thuộc tính là optional.

### #263. Có thể mã hóa và giải mã các kiểu generic bằng Codable không?
**Mức độ:** `Mid-level`

Có, các kiểu generic có thể tuân thủ Codable nếu tham số generic bản thân nó là Codable. Ví dụ, struct Box<T: Codable> {} hoạt động. Các ràng buộc kiểu đảm bảo chỉ các kiểu Codable được sử dụng. Điều này mang lại khả năng tái sử dụng tối đa cho các container generic.

### #264. Làm thế nào để xử lý hiệu quả khả năng tương tác giữa JSON snake_case và Swift camelCase?
**Mức độ:** `Mid-level`

Định nghĩa một enum CodingKeys trong struct để ánh xạ mỗi thuộc tính Swift (camelCase) tới khóa JSON của nó (snake_case). Ví dụ, firstName trong Swift tương ứng với first_name trong JSON. Cách tiếp cận tường minh này đảm bảo sự rõ ràng và dễ bảo trì. Để tự động hóa trên các cấu trúc lớn, các công cụ tạo mã như Sourcery có thể tự động tạo CodingKeys.

### #265. Lợi thế của Codable so với JSONSerialization khi xử lý JSON trong môi trường production là gì?
**Mức độ:** `Mid-level`

Codable mang lại an toàn kiểu (tại thời điểm biên dịch), tránh ép kiểu rủi ro, xác thực tự động và tạo ra mã bền vững. JSONSerialization trả về [String: Any], đòi hỏi ép kiểu thủ công và kiểm tra lúc chạy. Codable giảm lỗi, cải thiện khả năng bảo trì và tích hợp tốt hơn với Swift hiện đại. Hiệu năng: tương đương, nhưng Codable an toàn hơn.
