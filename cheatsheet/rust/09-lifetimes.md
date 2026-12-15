# 09. Lifetimes

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#166** (`Mid-level`) — Mục đích chính của lifetime trong Rust là gì?
- **#167** (`Mid-level`) — Cú pháp nào được dùng để chú thích lifetime trên một reference?
- **#168** (`Mid-level`) — Lifetime 'static có nghĩa là gì trong Rust?
- **#169** (`Mid-level`) — Compiler Rust tự động áp dụng bao nhiêu quy tắc elision lifetime?
- **#170** (`Mid-level`) — Tại sao hàm fn longest(x: &str, y: &str) -> &str không biên dịch được?
- **#171** (`Mid-level`) — Làm thế nào để khai báo một struct chứa reference đến dữ liệu bên ngoài?
- **#172** (`Mid-level`) — Quy tắc elision lifetime đầu tiên mà compiler áp dụng là gì?
- **#173** (`Mid-level`) — Tại sao quy tắc elision thứ ba ưu tiên lifetime của &self?
- **#174** (`Mid-level`) — fn print<'a, 'b: 'a>(x: &'a str, y: &'b str) biểu thị ràng buộc gì?
- **#175** (`Mid-level`) — Dangling reference là gì và lifetime ngăn chặn nó như thế nào?
- **#176** (`Mid-level`) — Khi nào bắt buộc phải chú thích lifetime một cách rõ ràng trong signature của hàm?
- **#177** (`Mid-level`) — Làm thế nào để khai báo một trait bound yêu cầu kiểu generic tồn tại ít nhất bằng 'a?
- **#178** (`Mid-level`) — Sự khác biệt giữa &'a str và &'static str trong một tham số hàm là gì?
- **#179** (`Mid-level`) — Làm thế nào để sử dụng nhiều lifetime khác nhau trong cùng một struct?
- **#180** (`Mid-level`) — Tại sao fn first_word(s: &str) -> &str biên dịch được mà không cần chú thích lifetime tường minh?
- **#181** (`Mid-level`) — Làm thế nào để có được lifetime 'static cho một giá trị được tạo tại runtime?
- **#182** (`Mid-level`) — Compiler tạo ra lỗi gì khi một reference sống lâu hơn dữ liệu mà nó tham chiếu?
- **#183** (`Mid-level`) — Trong impl<'a> Parser<'a>, tại sao phải khai báo lifetime trên khối impl?
- **#184** (`Mid-level`) — Ý nghĩa của 'a: 'b trong một khai báo hàm generic là gì?
- **#185** (`Mid-level`) — Nên áp dụng cách tiếp cận nào để tránh các chú thích lifetime phức tạp trong một struct?

---

## Câu hỏi & Câu trả lời nhanh

### #166. Mục đích chính của lifetime trong Rust là gì?
**Mức độ:** `Mid-level`

Lifetime cho phép compiler kiểm tra rằng tất cả các reference đều hợp lệ trong suốt quá trình sử dụng. Chúng đảm bảo một reference không bao giờ tồn tại lâu hơn dữ liệu mà nó tham chiếu, ngăn chặn dangling reference. Borrow checker sử dụng lifetime để xác thực an toàn bộ nhớ tại thời điểm biên dịch, không có overhead khi chạy.

### #167. Cú pháp nào được dùng để chú thích lifetime trên một reference?
**Mức độ:** `Mid-level`

Lifetime được chú thích bằng một dấu nháy đơn theo sau là một tên, thường là chữ thường như 'a. Cú pháp &'a T nghĩa là một reference tới T với lifetime 'a. Theo quy ước, 'a, 'b, 'c được dùng cho các lifetime generic, nhưng bất kỳ định danh hợp lệ nào cũng có thể dùng sau dấu nháy đơn.

### #168. Lifetime 'static có nghĩa là gì trong Rust?
**Mức độ:** `Mid-level`

Lifetime 'static cho biết một reference có thể tồn tại trong suốt thời gian chạy của chương trình. Các string literal như "hello" tự động có lifetime 'static vì chúng được nhúng vào binary. Hằng số toàn cục và các giá trị được tạo bằng Box::leak cũng có lifetime này. Lưu ý: 'static không có nghĩa là giá trị tồn tại từ đầu chương trình, mà là nó có thể tồn tại đến cuối.

### #169. Compiler Rust tự động áp dụng bao nhiêu quy tắc elision lifetime?
**Mức độ:** `Mid-level`

Compiler áp dụng ba quy tắc elision lifetime. Quy tắc 1: mỗi tham số reference nhận lifetime riêng của nó. Quy tắc 2: nếu có đúng một lifetime đầu vào, nó được gán cho tất cả các reference đầu ra. Quy tắc 3: nếu một trong các tham số là &self hoặc &mut self, lifetime của nó được gán cho các reference đầu ra. Các quy tắc này cho phép bỏ qua chú thích trong hầu hết các trường hợp phổ biến.

### #170. Tại sao hàm fn longest(x: &str, y: &str) -> &str không biên dịch được?
**Mức độ:** `Mid-level`

Compiler không thể xác định lifetime đầu vào nào sẽ dùng cho giá trị trả về. Với hai references đầu vào, quy tắc elision 2 không áp dụng vì nó yêu cầu đúng một lifetime đầu vào. Compiler không biết giá trị trả về sẽ sống lâu bằng x hay y. Cần phải chú thích lifetime một cách rõ ràng để chỉ ra mối quan hệ giữa đầu vào và đầu ra.

### #171. Làm thế nào để khai báo một struct chứa reference đến dữ liệu bên ngoài?
**Mức độ:** `Mid-level`

Một struct chứa reference phải khai báo một tham số lifetime generic và dùng nó để chú thích trường reference. Cú pháp struct Excerpt<'a> { part: &'a str } cho biết rằng instance của Excerpt không thể sống lâu hơn dữ liệu được tham chiếu bởi part. Nếu không có chú thích này, compiler sẽ không thể kiểm tra tính hợp lệ của reference được lưu trữ.

### #172. Quy tắc elision lifetime đầu tiên mà compiler áp dụng là gì?
**Mức độ:** `Mid-level`

Quy tắc đầu tiên gán một lifetime riêng biệt cho mỗi tham số reference. Đối với fn foo(x: &str, y: &str), compiler ngầm gán fn foo<'a, 'b>(x: &'a str, y: &'b str). Quy tắc này áp dụng trước tiên cho các tham số đầu vào, trước khi quy tắc 2 và 3 xác định các lifetime đầu ra. Mỗi reference đầu vào được coi là có khả năng độc lập.

### #173. Tại sao quy tắc elision thứ ba ưu tiên lifetime của &self?
**Mức độ:** `Mid-level`

Trong các method, giá trị trả về thường gắn với instance mà method được gọi trên đó. Bằng cách tự động gán lifetime của &self cho các references đầu ra, compiler phản ánh mẫu thường gặp này. Điều này đơn giản hóa việc viết các method trả về references đến các trường của struct. Nếu không có quy tắc này, sẽ phải chú thích lifetime của self một cách rõ ràng cho mọi method trả về một reference.

### #174. fn print<'a, 'b: 'a>(x: &'a str, y: &'b str) biểu thị ràng buộc gì?
**Mức độ:** `Mid-level`

Cú pháp 'b: 'a là một lifetime bound, nghĩa là 'b phải sống ít nhất bằng 'a. Nói cách khác, 'b outlives 'a. Ràng buộc này đảm bảo rằng reference y vẫn hợp lệ trong toàn bộ lifetime của x. Lifetime bounds hữu ích khi một hàm phải đảm bảo các mối quan hệ về thời gian giữa nhiều references, đặc biệt để tránh dangling references.

### #175. Dangling reference là gì và lifetime ngăn chặn nó như thế nào?
**Mức độ:** `Mid-level`

Một dangling reference là một reference trỏ đến vùng nhớ đã được giải phóng hoặc dữ liệu của nó không còn tồn tại. Lifetime cho phép borrow checker kiểm tra tại thời điểm biên dịch rằng mọi reference vẫn hợp lệ trong suốt quá trình sử dụng. Nếu một reference cố gắng tồn tại lâu hơn dữ liệu mà nó tham chiếu, compiler sẽ tạo ra một lỗi. Điều này loại bỏ cả một loại bug bộ nhớ mà không có runtime overhead.

### #176. Khi nào bắt buộc phải chú thích lifetime một cách rõ ràng trong signature của hàm?
**Mức độ:** `Mid-level`

Các chú thích rõ ràng được yêu cầu khi các quy tắc elision không cho phép compiler xác định lifetime đầu ra. Điều này xảy ra đặc biệt khi một hàm có nhiều reference đầu vào và trả về một reference, vì compiler không thể đoán được đầu vào nào quyết định lifetime của đầu ra. Các hàm không có reference đầu ra thường không cần chú thích.

### #177. Làm thế nào để khai báo một trait bound yêu cầu kiểu generic tồn tại ít nhất bằng 'a?
**Mức độ:** `Mid-level`

Cú pháp T: 'a là một lifetime bound trên một kiểu generic. Nó đảm bảo rằng tất cả các reference chứa trong T có lifetime ít nhất bằng 'a. Điều này thiết yếu khi một struct generic lưu trữ dữ liệu mà tính hợp lệ của nó phải được đảm bảo trong một khoảng thời gian nhất định. Ví dụ, fn store<'a, T: 'a>(data: T) -> Container<'a, T> đảm bảo rằng data sẽ tồn tại ít nhất bằng Container.

### #178. Sự khác biệt giữa &'a str và &'static str trong một tham số hàm là gì?
**Mức độ:** `Mid-level`

Tham số &'a str chấp nhận một reference với bất kỳ lifetime nào, được xác định bởi bên gọi. Ngược lại, &'static str yêu cầu một reference tồn tại trong suốt toàn bộ thời gian chạy của chương trình, như các string literals. Sử dụng 'static làm tham số sẽ hạn chế mạnh các giá trị có thể chấp nhận, vì chỉ dữ liệu với lifetime cụ thể này mới có thể được truyền vào. Hãy ưu tiên 'a để có tính linh hoạt hơn.

### #179. Làm thế nào để sử dụng nhiều lifetime khác nhau trong cùng một struct?
**Mức độ:** `Mid-level`

Một struct có thể khai báo nhiều tham số lifetime cách nhau bằng dấu phẩy. Cú pháp struct Context<'a, 'b> { name: &'a str, data: &'b [u8] } cho phép lưu trữ các reference với lifetime độc lập. Điều này mang lại tính linh hoạt hơn vì hai reference không cần tồn tại chính xác bằng nhau. compiler kiểm tra từng lifetime một cách riêng biệt.

### #180. Tại sao fn first_word(s: &str) -> &str biên dịch được mà không cần chú thích lifetime tường minh?
**Mức độ:** `Mid-level`

Hàm này được hưởng lợi từ quy tắc elision thứ hai: khi chỉ có đúng một lifetime đầu vào, nó được tự động gán cho tất cả các reference đầu ra. Compiler xử lý chữ ký này như fn first_word<'a>(s: &'a str) -> &'a str. Điều này có nghĩa là reference được trả về sẽ sống lâu bằng tham số s, đây là hành vi mong đợi đối với một hàm trả về một phần con của đầu vào của nó.

### #181. Làm thế nào để có được lifetime 'static cho một giá trị được tạo tại runtime?
**Mức độ:** `Mid-level`

Hàm Box::leak biến một giá trị đã được box thành reference 'static bằng cách cố ý từ bỏ việc giải phóng bộ nhớ. Giá trị bị rò rỉ một cách có chủ đích và sẽ sống cho đến khi chương trình kết thúc. Kỹ thuật này hữu ích cho dữ liệu cấu hình toàn cục hoặc cache vĩnh viễn. Lưu ý: dùng tiết kiệm vì bộ nhớ không bao giờ được thu hồi.

### #182. Compiler tạo ra lỗi gì khi một reference sống lâu hơn dữ liệu mà nó tham chiếu?
**Mức độ:** `Mid-level`

Compiler tạo ra lỗi cho biết giá trị được mượn không sống đủ lâu (borrowed value does not live long enough). Lỗi này thường chỉ rõ phạm vi nơi giá trị được tạo và phạm vi nơi reference được sử dụng. Borrow checker so sánh các lifetime và từ chối biên dịch nếu một reference có thể trở nên không hợp lệ. Đây là sự bảo đảm cơ bản chống lại dangling reference.

### #183. Trong impl<'a> Parser<'a>, tại sao phải khai báo lifetime trên khối impl?
**Mức độ:** `Mid-level`

Lifetime 'a trong impl<'a> Parser<'a> liên kết khối triển khai với cùng lifetime của struct. Điều này cho phép các method truy cập các reference được lưu trữ trong struct và trả về các reference có cùng lifetime. Nếu không có khai báo này, các method không thể biểu đạt rằng giá trị trả về của chúng gắn với dữ liệu được struct mượn (borrow). Lifetime trở nên khả dụng cho tất cả các method trong khối impl.

### #184. Ý nghĩa của 'a: 'b trong một khai báo hàm generic là gì?
**Mức độ:** `Mid-level`

Cú pháp 'a: 'b có nghĩa là lifetime 'a phải sống ít nhất là bằng 'b. Nói cách khác, 'a ít nhất lớn bằng 'b, hay 'a outlives 'b. Ràng buộc này là nghịch đảo của 'b: 'a. Nó được dùng khi mã yêu cầu rằng một reference với lifetime 'a vẫn hợp lệ trong toàn bộ khoảng thời gian mà 'b được sử dụng. Dấu hai chấm (colon) được đọc là contains hoặc outlives.

### #185. Nên áp dụng cách tiếp cận nào để tránh các chú thích lifetime phức tạp trong một struct?
**Mức độ:** `Mid-level`

Dùng các kiểu owned như String thay cho &str hoặc Vec<T> thay cho &[T] loại bỏ nhu cầu về lifetime vì struct sở hữu dữ liệu của nó. Điều này đơn giản hóa mã với cái giá là phải cấp phát bộ nhớ bổ sung. Cow (Clone on Write) đưa ra một sự thỏa hiệp bằng cách cho phép hoặc một reference hoặc một giá trị owned. Việc chọn giữa reference và ownership phụ thuộc vào các ràng buộc về hiệu năng và sự đơn giản của mã.
