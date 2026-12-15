# 04. Xử lý lỗi

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#68** (`Junior`) — Kiểu Rust nào biểu diễn một giá trị có thể có hoặc không có?
- **#69** (`Junior`) — Kiểu Rust nào biểu diễn một thao tác có thể thành công hoặc thất bại với một lỗi?
- **#70** (`Junior`) — Phương thức unwrap() làm gì trên một Option<T>?
- **#71** (`Junior`) — Sự khác biệt giữa unwrap() và expect() là gì?
- **#72** (`Junior`) — Toán tử ? làm gì trong một hàm trả về Result<T, E>?
- **#73** (`Junior`) — Nên dùng phương thức nào để cung cấp một giá trị mặc định khi một Option là None?
- **#74** (`Junior`) — Làm thế nào để tạo một kiểu lỗi tùy chỉnh trong Rust?
- **#75** (`Junior`) — Chữ ký giá trị trả về đúng cho một hàm main() có thể thất bại là gì?
- **#76** (`Junior`) — Phương thức map() làm gì trên một Option<T>?
- **#77** (`Junior`) — Nên dùng phương thức nào để chuyển một Option<T> thành Result<T, E>?
- **#78** (`Junior`) — Toán tử ? xử lý việc chuyển đổi giữa các kiểu lỗi khác nhau như thế nào?
- **#79** (`Junior`) — Sự khác biệt giữa and_then() và map() trên Option là gì?
- **#80** (`Junior`) — Điều gì xảy ra nếu dùng toán tử ? trên một Result trong một hàm trả về Option?
- **#81** (`Junior`) — Phương thức nào cho phép thực thi mã chỉ khi một Result là Err?
- **#82** (`Junior`) — Tại sao Rust không sử dụng exception để xử lý lỗi?
- **#83** (`Junior`) — Sự khác biệt giữa panic! và trả về lỗi bằng Result là gì?
- **#84** (`Junior`) — Làm thế nào để lấy giá trị của một Result đồng thời cung cấp một hàm khôi phục khi xảy ra lỗi?
- **#85** (`Junior`) — Làm thế nào để kết hợp nhiều Result để chỉ tiếp tục khi tất cả đều thành công?

---

## Câu hỏi & Câu trả lời nhanh

### #68. Kiểu Rust nào biểu diễn một giá trị có thể có hoặc không có?
**Mức độ:** `Junior`

Option<T> là một enum có thể là Some(T) chứa một giá trị, hoặc None biểu thị sự vắng mặt của giá trị. Kiểu này thay thế các giá trị null có trong các ngôn ngữ khác và buộc lập trình viên phải xử lý rõ ràng trường hợp giá trị vắng mặt, từ đó tránh được các lỗi con trỏ null lúc chạy.

### #69. Kiểu Rust nào biểu diễn một thao tác có thể thành công hoặc thất bại với một lỗi?
**Mức độ:** `Junior`

Result<T, E> là một enum với hai biến thể: Ok(T) cho trường hợp thành công, chứa giá trị trả về, và Err(E) cho trường hợp thất bại, chứa lỗi. Kiểu này buộc phải xử lý lỗi một cách rõ ràng thay vì dùng exception, giúp mã dễ dự đoán hơn và lỗi dễ thấy hơn.

### #70. Phương thức unwrap() làm gì trên một Option<T>?
**Mức độ:** `Junior`

unwrap() trả về giá trị chứa trong Some(T) nếu nó tồn tại. Nếu Option là None, chương trình sẽ panic (panic!) và dừng ngay lập tức. Phương thức này tiện cho việc dựng nguyên mẫu nhưng nên tránh trong môi trường production vì nó không xử lý trường hợp None một cách nhẹ nhàng.

### #71. Sự khác biệt giữa unwrap() và expect() là gì?
**Mức độ:** `Junior`

expect() hoạt động giống unwrap() nhưng cho phép chỉ định một thông báo lỗi tùy chỉnh sẽ được hiển thị khi xảy ra panic. Điều này giúp việc gỡ lỗi dễ hơn bằng cách chỉ rõ lý do chương trình panic. expect() được ưu tiên hơn unwrap() vì nó cung cấp thêm ngữ cảnh khi lỗi xảy ra.

### #72. Toán tử ? làm gì trong một hàm trả về Result<T, E>?
**Mức độ:** `Junior`

Toán tử ? áp dụng cho một Result sẽ trích xuất giá trị Ok(T) nếu thành công, hoặc tự động lan truyền lỗi Err(E) lên hàm gọi nếu thất bại. Điều này tránh việc viết các khối match lặp đi lặp lại và làm cho mã dễ đọc hơn, đồng thời đảm bảo lỗi được lan truyền đúng cách.

### #73. Nên dùng phương thức nào để cung cấp một giá trị mặc định khi một Option là None?
**Mức độ:** `Junior`

unwrap_or() trả về giá trị chứa trong Some nếu có, ngược lại trả về giá trị mặc định được truyền vào làm đối số. unwrap_or_default() sử dụng trait Default để lấy giá trị mặc định. Các phương thức này an toàn hơn unwrap() vì chúng không bao giờ gây panic.

### #74. Làm thế nào để tạo một kiểu lỗi tùy chỉnh trong Rust?
**Mức độ:** `Junior`

Để tạo một kiểu lỗi tùy chỉnh, hãy định nghĩa một enum hoặc struct và implement các trait std::fmt::Display (để hiển thị) và std::error::Error (để tương tác). Thuộc tính derive có thể tự động hóa Debug. Cách tiếp cận này cho phép tạo ra các lỗi có kiểu rõ ràng và giàu thông tin.

### #75. Chữ ký giá trị trả về đúng cho một hàm main() có thể thất bại là gì?
**Mức độ:** `Junior`

main() có thể trả về Result<(), E> trong đó E implement std::error::Error. Nếu main trả về Err, chương trình sẽ hiển thị lỗi và kết thúc với mã thoát khác không. Điều này cho phép dùng toán tử ? trực tiếp trong main để lan truyền lỗi một cách gọn gàng.

### #76. Phương thức map() làm gì trên một Option<T>?
**Mức độ:** `Junior`

map() áp dụng một hàm lên giá trị chứa trong Some và trả về một Option với kết quả. Nếu Option là None, map() trả về None mà không gọi hàm đó. Đây là một mẫu lập trình hàm cho phép biến đổi các giá trị tùy chọn mà không cần viết điều kiện rõ ràng.

### #77. Nên dùng phương thức nào để chuyển một Option<T> thành Result<T, E>?
**Mức độ:** `Junior`

ok_or() chuyển Some(T) thành Ok(T) và None thành Err(E) với lỗi được cung cấp. ok_or_else() làm điều tương tự nhưng nhận một closure để tạo lỗi một cách lười biếng, tránh việc dựng lỗi nếu Option chứa Some.

### #78. Toán tử ? xử lý việc chuyển đổi giữa các kiểu lỗi khác nhau như thế nào?
**Mức độ:** `Junior`

Toán tử ? sử dụng From trait để tự động chuyển kiểu lỗi nguồn sang kiểu lỗi của hàm. Nếu impl From<SourceError> for TargetError tồn tại, việc chuyển đổi diễn ra tự động. Điều này cho phép lan truyền các lỗi thuộc nhiều kiểu khác nhau về một kiểu lỗi thống nhất.

### #79. Sự khác biệt giữa and_then() và map() trên Option là gì?
**Mức độ:** `Junior`

map() áp dụng một hàm trả về T và bọc kết quả trong Some. and_then() (còn gọi là flat_map) áp dụng một hàm vốn đã trả về Option<T>, qua đó tránh việc bọc hai lần Option<Option<T>>. and_then() hữu ích để nối chuỗi các thao tác mà bản thân chúng có thể thất bại.

### #80. Điều gì xảy ra nếu dùng toán tử ? trên một Result trong một hàm trả về Option?
**Mức độ:** `Junior`

Mã sẽ không biên dịch được vì toán tử ? yêu cầu kiểu trả về của hàm phải tương thích với kiểu mà nó được áp dụng. Một hàm trả về Option không thể dùng ? trực tiếp trên một Result. Bạn phải chuyển Result thành Option trước bằng ok() hoặc err().

### #81. Phương thức nào cho phép thực thi mã chỉ khi một Result là Err?
**Mức độ:** `Junior`

map_err() áp dụng một hàm chỉ trên biến thể Err, cho phép biến đổi hoặc làm giàu thông tin lỗi. Nếu Result là Ok, giá trị được trả về không thay đổi. Điều này hữu ích để bổ sung ngữ cảnh cho lỗi hoặc chuyển nó sang một kiểu khác.

### #82. Tại sao Rust không sử dụng exception để xử lý lỗi?
**Mức độ:** `Junior`

Rust tránh dùng exception vì chúng có chi phí ẩn (stack unwinding), khiến luồng điều khiển trở nên ngầm định và có thể bị bỏ qua một cách vô tình. Result buộc phải xử lý lỗi tường minh tại thời điểm biên dịch, giúp mã dễ đoán hơn và không tốn thêm chi phí nếu lỗi không xảy ra.

### #83. Sự khác biệt giữa panic! và trả về lỗi bằng Result là gì?
**Mức độ:** `Junior`

panic! dừng việc thực thi thread ngay lập tức (lỗi không thể khôi phục), trong khi Result cho phép bên gọi xử lý lỗi (lỗi có thể khôi phục). panic! dành cho các bug và trạng thái bất khả thi, còn Result dành cho các lỗi được dự kiến như không tìm thấy tệp hoặc đầu vào không hợp lệ.

### #84. Làm thế nào để lấy giá trị của một Result đồng thời cung cấp một hàm khôi phục khi xảy ra lỗi?
**Mức độ:** `Junior`

unwrap_or_else() nhận một closure tiếp nhận lỗi và trả về một giá trị thay thế. Khác với unwrap_or() vốn luôn đánh giá giá trị mặc định, unwrap_or_else() chỉ thực thi closure khi cần, cho phép khôi phục theo kiểu lười và tùy biến.

### #85. Làm thế nào để kết hợp nhiều Result để chỉ tiếp tục khi tất cả đều thành công?
**Mức độ:** `Junior`

Sử dụng toán tử ? liên tiếp cho phép xâu chuỗi các thao tác: nếu một thao tác thất bại, lỗi sẽ được lan truyền ngay lập tức. Bạn cũng có thể dùng and_then() để xâu chuỗi các thao tác phụ thuộc nhau. Để thu thập nhiều Result, phương thức collect() trên một iterator chứa Result sẽ trả về Result<Vec<T>, E>.
