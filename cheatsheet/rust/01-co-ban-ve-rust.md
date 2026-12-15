# 01. Cơ bản về Rust

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Theo mặc định, các biến được khai báo như thế nào trong Rust?
- **#2** (`Junior`) — Sự khác biệt giữa let và const trong Rust là gì?
- **#3** (`Junior`) — Shadowing trong Rust là gì?
- **#4** (`Junior`) — Kiểu số nguyên có dấu mặc định trong Rust là gì?
- **#5** (`Junior`) — Sự khác biệt giữa isize và i64 trong Rust là gì?
- **#6** (`Junior`) — Làm thế nào để khai báo một tuple trong Rust và truy cập các phần tử của nó?
- **#7** (`Junior`) — Cú pháp để khai báo một array có kích thước cố định trong Rust là gì?
- **#8** (`Junior`) — Điều gì đặc trưng cho một expression trong Rust so với một statement?
- **#9** (`Junior`) — Làm thế nào để trả về một giá trị từ một hàm trong Rust?
- **#10** (`Junior`) — Làm thế nào để chỉ định kiểu trả về của một hàm trong Rust?
- **#11** (`Junior`) — Đặc điểm của biểu thức if trong Rust là gì?
- **#12** (`Junior`) — Sự khác biệt giữa loop, while và for trong Rust là gì?
- **#13** (`Junior`) — Làm thế nào để trả về một giá trị từ một loop trong Rust?
- **#14** (`Junior`) — Pattern matching với match trong Rust là gì?
- **#15** (`Junior`) — Vai trò của pattern _ (underscore) trong một biểu thức match là gì?
- **#16** (`Junior`) — Làm thế nào để tạo một dải giá trị (range) trong Rust?
- **#17** (`Junior`) — Kiểu boolean trong Rust là gì và các giá trị có thể có của nó là gì?
- **#18** (`Junior`) — Kiểu ký tự trong Rust là gì và kích thước của nó là bao nhiêu?
- **#19** (`Junior`) — Kiểu unit () trong Rust là gì?
- **#20** (`Junior`) — Làm thế nào để dùng nhãn vòng lặp trong Rust để điều khiển các vòng lặp lồng nhau?
- **#21** (`Junior`) — Làm thế nào để khai báo một hàm có nhiều tham số trong Rust?
- **#22** (`Junior`) — Guard trong một biểu thức match của Rust là gì?
- **#23** (`Junior`) — Suy luận kiểu hoạt động như thế nào trong Rust?
- **#24** (`Junior`) — Quy ước đặt tên cho hàm và biến trong Rust là gì?
- **#25** (`Junior`) — Kiểu never (!) trong Rust là gì và khi nào nó được sử dụng?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Theo mặc định, các biến được khai báo như thế nào trong Rust?
**Mức độ:** `Junior`

Trong Rust, tất cả các biến đều bất biến (immutable) theo mặc định khi được khai báo bằng let. Thiết kế này thúc đẩy tính an toàn và khả năng đồng thời bằng cách ngăn chặn các thay đổi ngoài ý muốn. Để biến một biến thành khả biến (mutable), hãy sử dụng rõ ràng từ khóa mut sau let.

### #2. Sự khác biệt giữa let và const trong Rust là gì?
**Mức độ:** `Junior`

const khai báo một hằng số được đánh giá tại thời điểm biên dịch với chú thích kiểu bắt buộc, trong khi let khai báo một biến tại thời điểm chạy với khả năng suy luận kiểu. Các hằng số phải có giá trị được biết tại thời điểm biên dịch và có thể được sử dụng trong các ngữ cảnh biên dịch như kích thước mảng.

### #3. Shadowing trong Rust là gì?
**Mức độ:** `Junior`

Shadowing cho phép khai báo lại một biến với cùng tên bằng let, tạo ra một biến mới che giấu biến trước đó. Khác với mut, shadowing cho phép thay đổi kiểu của biến. Điều này hữu ích để biến đổi một giá trị trong khi vẫn giữ nguyên tên logic.

### #4. Kiểu số nguyên có dấu mặc định trong Rust là gì?
**Mức độ:** `Junior`

Trong Rust, kiểu số nguyên có dấu mặc định là i32. Lựa chọn này mang lại sự cân bằng tốt giữa hiệu suất và dung lượng lưu trữ cho hầu hết các trường hợp sử dụng. Trên các bộ xử lý 64 bit hiện đại, i32 nhìn chung vẫn là nhanh nhất nhờ tối ưu hóa cache.

### #5. Sự khác biệt giữa isize và i64 trong Rust là gì?
**Mức độ:** `Junior`

isize là một kiểu số nguyên có dấu mà kích thước của nó phụ thuộc vào kiến trúc đích: 32 bit trên nền tảng 32 bit và 64 bit trên nền tảng 64 bit. Ngược lại, i64 luôn có kích thước cố định 64 bit bất kể kiến trúc nào. isize chủ yếu được dùng cho việc lập chỉ mục và các thao tác liên quan đến con trỏ.

### #6. Làm thế nào để khai báo một tuple trong Rust và truy cập các phần tử của nó?
**Mức độ:** `Junior`

Một tuple trong Rust được khai báo bằng dấu ngoặc đơn chứa các giá trị cách nhau bởi dấu phẩy. Để truy cập các phần tử, dùng ký hiệu dấu chấm theo sau là số vị trí, bắt đầu từ 0. Tuple có thể chứa các kiểu khác nhau và có kích thước cố định tại thời điểm biên dịch.

### #7. Cú pháp để khai báo một array có kích thước cố định trong Rust là gì?
**Mức độ:** `Junior`

Trong Rust, một array có kích thước cố định được khai báo bằng dấu ngoặc vuông chứa các phần tử hoặc bằng cú pháp lặp [value; size]. Kiểu được ký hiệu là [T; N] trong đó T là kiểu phần tử và N là kích thước. Không giống Vec, kích thước của một array được biết tại thời điểm biên dịch và là một phần của kiểu của nó.

### #8. Điều gì đặc trưng cho một expression trong Rust so với một statement?
**Mức độ:** `Junior`

Trong Rust, một expression tạo ra một giá trị và không kết thúc bằng dấu chấm phẩy, trong khi một statement thực hiện một hành động và kết thúc bằng dấu chấm phẩy. Sự phân biệt này là cơ bản vì Rust là một ngôn ngữ hướng biểu thức, nơi các khối, if, match và các hàm trả về giá trị của expression cuối cùng của chúng.

### #9. Làm thế nào để trả về một giá trị từ một hàm trong Rust?
**Mức độ:** `Junior`

Trong Rust, có hai cách để trả về một giá trị: dùng từ khóa return với dấu chấm phẩy để trả về tường minh, hoặc đơn giản viết biểu thức cuối cùng không có dấu chấm phẩy để trả về ngầm định. Cách thứ hai mang tính idiomatic và được ưa chuộng trong code Rust.

### #10. Làm thế nào để chỉ định kiểu trả về của một hàm trong Rust?
**Mức độ:** `Junior`

Kiểu trả về của một hàm được chỉ định bằng một mũi tên -> theo sau là kiểu, đặt sau các tham số. Nếu hàm không trả về gì, kiểu trả về có thể được bỏ qua hoặc ghi rõ là () (unit type). Một hàm không bao giờ trả về sử dụng kiểu ! (never type).

### #11. Đặc điểm của biểu thức if trong Rust là gì?
**Mức độ:** `Junior`

Trong Rust, if là một biểu thức trả về một giá trị, cho phép sử dụng nó trong các phép gán. Cả hai nhánh (if và else) phải trả về các giá trị cùng kiểu. Điều này loại bỏ nhu cầu về một toán tử ba ngôi riêng biệt và làm cho mã biểu cảm hơn.

### #12. Sự khác biệt giữa loop, while và for trong Rust là gì?
**Mức độ:** `Junior`

loop tạo ra một vòng lặp vô hạn chỉ dừng lại với break và có thể trả về một giá trị. while tiếp tục chừng nào điều kiện của nó còn đúng. for lặp qua các phần tử của một iterator và là vòng lặp đặc trưng nhất trong Rust để duyệt các collection vì nó tự động xử lý ownership.

### #13. Làm thế nào để trả về một giá trị từ một loop trong Rust?
**Mức độ:** `Junior`

Trong Rust, loop có thể trả về một giá trị bằng cách đặt giá trị đó sau từ khóa break. Tính năng này chỉ có ở loop và không khả dụng cho while hoặc for. Điều này cho phép sử dụng loop như một biểu thức trong các phép gán.

### #14. Pattern matching với match trong Rust là gì?
**Mức độ:** `Junior`

match là một biểu thức điều khiển mạnh mẽ so sánh một giá trị với một loạt các pattern và thực thi mã của pattern khớp đầu tiên. Trình biên dịch đảm bảo tính đầy đủ của các trường hợp được xử lý. match có thể ràng buộc giá trị, sử dụng guard và phân rã các cấu trúc phức tạp.

### #15. Vai trò của pattern _ (underscore) trong một biểu thức match là gì?
**Mức độ:** `Junior`

Pattern _ là một wildcard pattern khớp với bất kỳ giá trị nào mà không ràng buộc nó vào một biến. Nó thường được đặt ở cuối một match để bắt tất cả các trường hợp không được xử lý rõ ràng. Điều này cho phép đáp ứng yêu cầu về tính đầy đủ của trình biên dịch.

### #16. Làm thế nào để tạo một dải giá trị (range) trong Rust?
**Mức độ:** `Junior`

Trong Rust, các dải được tạo bằng cú pháp .. cho dải loại trừ (1..5 cho ra 1,2,3,4) hoặc ..= cho dải bao gồm (1..=5 cho ra 1,2,3,4,5). Các dải thường được dùng trong vòng lặp for và biểu thức match để kiểm tra xem một giá trị có nằm trong một khoảng hay không.

### #17. Kiểu boolean trong Rust là gì và các giá trị có thể có của nó là gì?
**Mức độ:** `Junior`

Kiểu boolean trong Rust là bool và chỉ có thể có hai giá trị: true hoặc false. Khác với một số ngôn ngữ, Rust không thực hiện chuyển đổi ngầm định sang bool, vì vậy số nguyên hay các kiểu khác không thể được dùng trực tiếp trong điều kiện if hoặc while.

### #18. Kiểu ký tự trong Rust là gì và kích thước của nó là bao nhiêu?
**Mức độ:** `Junior`

Kiểu char trong Rust biểu diễn một giá trị vô hướng Unicode và chiếm 4 byte (32 bit). Điều này cho phép biểu diễn bất kỳ ký tự Unicode nào, từ các chữ cái ASCII đến emoji và các ký tự châu Á. Các literal char sử dụng dấu nháy đơn, khác với chuỗi sử dụng dấu nháy kép.

### #19. Kiểu unit () trong Rust là gì?
**Mức độ:** `Junior`

Kiểu unit () là một kiểu đặc biệt chỉ chứa một giá trị duy nhất, cũng được viết là (). Nó biểu thị sự vắng mặt của giá trị có ý nghĩa và là kiểu trả về ngầm định của các hàm không trả về gì. Các câu lệnh như phép gán cũng trả về ().

### #20. Làm thế nào để dùng nhãn vòng lặp trong Rust để điều khiển các vòng lặp lồng nhau?
**Mức độ:** `Junior`

Nhãn vòng lặp trong Rust bắt đầu bằng một dấu nháy đơn theo sau là một định danh, như 'outer:. Chúng cho phép chỉ định vòng lặp nào sẽ được nhắm tới với break hoặc continue trong các vòng lặp lồng nhau. Không có nhãn, break và continue chỉ ảnh hưởng đến vòng lặp trong cùng.

### #21. Làm thế nào để khai báo một hàm có nhiều tham số trong Rust?
**Mức độ:** `Junior`

Trong Rust, mỗi tham số phải có kiểu được chú thích rõ ràng, phân tách bằng dấu phẩy. Khác với một số ngôn ngữ, không thể nhóm nhiều tham số cùng kiểu lại với nhau. Sự dài dòng có chủ đích này cải thiện khả năng đọc và tính tài liệu của mã.

### #22. Guard trong một biểu thức match của Rust là gì?
**Mức độ:** `Junior`

Guard là một điều kiện bổ sung được thêm vào một nhánh match với từ khóa if. Nó cho phép lọc một pattern chính xác hơn bằng cách thêm một điều kiện boolean. Guard chỉ được đánh giá nếu pattern khớp, cho phép các điều kiện phức tạp như kiểm tra phạm vi giá trị.

### #23. Suy luận kiểu hoạt động như thế nào trong Rust?
**Mức độ:** `Junior`

Rust sử dụng suy luận kiểu để tự động suy ra kiểu của một biến từ giá trị ban đầu và cách sử dụng sau đó của nó. Trình biên dịch phân tích mã để xác định kiểu cụ thể nhất có thể. Điều này cho phép viết mã ngắn gọn trong khi vẫn duy trì kiểu tĩnh mạnh mẽ.

### #24. Quy ước đặt tên cho hàm và biến trong Rust là gì?
**Mức độ:** `Junior`

Trong Rust, các hàm và biến sử dụng quy ước snake_case (các từ viết thường được phân tách bằng dấu gạch dưới). Các type, trait và enum sử dụng PascalCase. Các hằng số sử dụng SCREAMING_SNAKE_CASE. Trình biên dịch sẽ phát ra cảnh báo nếu các quy ước này không được tuân theo.

### #25. Kiểu never (!) trong Rust là gì và khi nào nó được sử dụng?
**Mức độ:** `Junior`

Kiểu never, ký hiệu là !, biểu thị một giá trị không bao giờ có thể tồn tại. Nó được sử dụng cho các hàm không bao giờ trả về, chẳng hạn như những hàm lặp vô hạn hoặc gọi panic!. Kiểu này có thể được chuyển đổi sang bất kỳ kiểu nào khác, cho phép sử dụng nó trong các nhánh phân kỳ.
