# 03. Structs & Enums

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#48** (`Junior`) — Struct trong Rust là gì?
- **#49** (`Junior`) — Làm thế nào để khai báo một struct tên Point với hai trường x và y kiểu i32?
- **#50** (`Junior`) — Tuple struct trong Rust là gì?
- **#51** (`Junior`) — Làm thế nào để truy cập các trường của tuple struct Color(u8, u8, u8)?
- **#52** (`Junior`) — Khối impl trong Rust là gì?
- **#53** (`Junior`) — Sự khác biệt giữa một method và một associated function trong khối impl là gì?
- **#54** (`Junior`) — Sự khác biệt giữa &self, &mut self và self trong một method là gì?
- **#55** (`Junior`) — Enum trong Rust là gì?
- **#56** (`Junior`) — Làm thế nào để khai báo một enum Message với variant Quit không có dữ liệu và variant Move với x và y?
- **#57** (`Junior`) — Kiểu Option trong Rust là gì?
- **#58** (`Junior`) — Kiểu Result trong Rust là gì?
- **#59** (`Junior`) — Làm thế nào để tạo một instance của struct User với các trường name và age?
- **#60** (`Junior`) — Cú pháp rút gọn khởi tạo trường (field init shorthand) là gì?
- **#61** (`Junior`) — Cú pháp cập nhật struct (struct update syntax) với .. là gì?
- **#62** (`Junior`) — Làm thế nào để dùng match để xử lý các variant của một enum Option?
- **#63** (`Junior`) — Unit struct trong Rust là gì?
- **#64** (`Junior`) — Vai trò thông thường của associated function new() là gì?
- **#65** (`Junior`) — Sự khác biệt giữa Option::unwrap() và Option::expect() là gì?
- **#66** (`Junior`) — Làm thế nào để định nghĩa một method sửa đổi các trường của một struct?
- **#67** (`Junior`) — Việc dùng Result mang lại lợi thế gì so với việc panic khi gặp lỗi?

---

## Câu hỏi & Câu trả lời nhanh

### #48. Struct trong Rust là gì?
**Mức độ:** `Junior`

Struct trong Rust là một kiểu dữ liệu tùy chỉnh cho phép nhóm nhiều giá trị liên quan dưới một tên duy nhất. Nó tương tự như class trong các ngôn ngữ khác nhưng không có kế thừa. Struct là nền tảng để mô hình hóa dữ liệu có cấu trúc và được sử dụng rộng rãi trong mọi chương trình Rust.

### #49. Làm thế nào để khai báo một struct tên Point với hai trường x và y kiểu i32?
**Mức độ:** `Junior`

Cú pháp khai báo struct trong Rust dùng từ khóa struct theo sau là tên và các trường trong dấu ngoặc nhọn. Mỗi trường chỉ định tên của nó theo sau là dấu hai chấm và kiểu của nó. Cú pháp này là dạng chuẩn để định nghĩa struct có tên trong Rust.

### #50. Tuple struct trong Rust là gì?
**Mức độ:** `Junior`

Tuple struct là một struct có các trường được xác định bằng vị trí thay vì bằng tên. Nó được khai báo bằng dấu ngoặc đơn thay vì dấu ngoặc nhọn và cho phép tạo một kiểu mới riêng biệt từ một tuple. Tuple struct hữu ích để tạo newtype hoặc khi tên trường sẽ dư thừa.

### #51. Làm thế nào để truy cập các trường của tuple struct Color(u8, u8, u8)?
**Mức độ:** `Junior`

Các trường của tuple struct được truy cập bằng chỉ số numeric của chúng sử dụng ký hiệu dấu chấm. Trường đầu tiên được truy cập qua .0, trường thứ hai qua .1, và cứ thế tiếp tục. Cú pháp này giống hệt với việc truy cập các phần tử của một tuple chuẩn trong Rust.

### #52. Khối impl trong Rust là gì?
**Mức độ:** `Junior`

Một khối impl cho phép định nghĩa các method và associated function cho một kiểu. Nó liên kết các hành vi với một struct hoặc enum mà không sử dụng kế thừa. Một kiểu có thể có nhiều khối impl, cho phép tổ chức mã và triển khai các trait khác nhau một cách riêng biệt.

### #53. Sự khác biệt giữa một method và một associated function trong khối impl là gì?
**Mức độ:** `Junior`

Một method nhận self (hoặc một trong các biến thể của nó) làm tham số đầu tiên và được gọi trên một instance của kiểu bằng ký hiệu dấu chấm. Một associated function không nhận self và được gọi trên chính kiểu đó bằng cú pháp Type::function(). Hàm new() là một ví dụ điển hình của associated function.

### #54. Sự khác biệt giữa &self, &mut self và self trong một method là gì?
**Mức độ:** `Junior`

&self mượn instance một cách bất biến (chỉ đọc), &mut self mượn instance một cách khả biến (đọc và ghi), và self lấy ownership của instance (tiêu thụ). Lựa chọn phụ thuộc vào những gì method cần làm: đọc, sửa đổi, hoặc tiêu thụ instance.

### #55. Enum trong Rust là gì?
**Mức độ:** `Junior`

Enum trong Rust là một kiểu có thể có nhiều variant riêng biệt, trong đó mỗi variant có thể chứa dữ liệu khác nhau. Không giống như enum trong các ngôn ngữ như Java hay C, enum của Rust là các kiểu đại số có thể đóng gói giá trị. Option và Result là những ví dụ nổi tiếng về enum trong thư viện chuẩn.

### #56. Làm thế nào để khai báo một enum Message với variant Quit không có dữ liệu và variant Move với x và y?
**Mức độ:** `Junior`

Các variant của enum có thể có nhiều dạng khác nhau: không có dữ liệu (unit variant), với dữ liệu có tên giống một struct (struct variant), hoặc với dữ liệu vị trí giống một tuple. Sự linh hoạt này cho phép mô hình hóa các kiểu dữ liệu phức tạp một cách thanh lịch và type-safe.

### #57. Kiểu Option trong Rust là gì?
**Mức độ:** `Junior`

Option là một enum từ thư viện chuẩn đại diện cho một giá trị có thể hiện diện (Some) hoặc vắng mặt (None). Nó thay thế khái niệm null có trong các ngôn ngữ khác và buộc phải xử lý rõ ràng các trường hợp một giá trị có thể vắng mặt, do đó loại bỏ các lỗi null pointer.

### #58. Kiểu Result trong Rust là gì?
**Mức độ:** `Junior`

Result là một enum với hai variant: Ok(T) cho giá trị thành công và Err(E) cho lỗi. Nó được dùng để xử lý lỗi trong Rust và buộc mã phải xử lý rõ ràng các trường hợp thành công và thất bại. Cách tiếp cận này tránh các exception không được xử lý và làm cho luồng lỗi trở nên rõ ràng.

### #59. Làm thế nào để tạo một instance của struct User với các trường name và age?
**Mức độ:** `Junior`

Để tạo một instance struct, cần chỉ định tên struct theo sau là dấu ngoặc nhọn chứa các giá trị cho từng trường. Cú pháp field: value được dùng cho mỗi trường. Tất cả các trường phải được khởi tạo tại thời điểm tạo, trừ khi giá trị mặc định được định nghĩa.

### #60. Cú pháp rút gọn khởi tạo trường (field init shorthand) là gì?
**Mức độ:** `Junior`

Khi một biến có cùng tên với một trường của struct, Rust cho phép bỏ qua phần giá trị trong quá trình khởi tạo. Thay vì viết User { name: name }, chỉ cần viết User { name }. Cú pháp này giảm sự dư thừa và làm cho mã ngắn gọn và dễ đọc hơn.

### #61. Cú pháp cập nhật struct (struct update syntax) với .. là gì?
**Mức độ:** `Junior`

Cú pháp ..instance_khác cho phép tạo một struct mới bằng cách sao chép các trường không được chỉ định từ một instance hiện có. Điều này tránh việc lặp lại tất cả các trường khi tạo một struct tương tự. Các trường được chỉ định rõ ràng được ưu tiên hơn các trường từ instance nguồn.

### #62. Làm thế nào để dùng match để xử lý các variant của một enum Option?
**Mức độ:** `Junior`

Pattern matching với match cho phép xử lý từng variant của enum một cách đầy đủ. Đối với Option, xử lý Some(value) để trích xuất giá trị và None cho trường hợp vắng mặt. Trình biên dịch xác minh rằng tất cả các trường hợp đều được xử lý, đảm bảo xử lý đầy đủ.

### #63. Unit struct trong Rust là gì?
**Mức độ:** `Junior`

Một unit struct là một struct không có bất kỳ trường nào, được khai báo đơn giản với tên của nó theo sau là dấu chấm phẩy. Nó hữu ích để triển khai trait trên một kiểu không có dữ liệu hoặc để tạo các kiểu đánh dấu (marker type). Cú pháp rất tối giản: struct MarkerType; là đủ để định nghĩa nó.

### #64. Vai trò thông thường của associated function new() là gì?
**Mức độ:** `Junior`

Hàm new() là một quy ước của Rust để tạo các instance của một kiểu, đóng vai trò của một constructor. Nó được gọi trên kiểu với Type::new() và thường trả về một instance đã được khởi tạo. Quy ước này được áp dụng rộng rãi nhưng không bị ngôn ngữ bắt buộc.

### #65. Sự khác biệt giữa Option::unwrap() và Option::expect() là gì?
**Mức độ:** `Junior`

Cả hai method đều trích xuất giá trị từ Some và panic khi gặp None, nhưng expect() cho phép chỉ định một thông báo lỗi tùy chỉnh. Sử dụng expect() với một thông báo mô tả giúp việc debug dễ dàng hơn bằng cách cho biết tại sao giá trị được kỳ vọng. Các method này nên được dùng khi chắc chắn rằng None là không thể xảy ra.

### #66. Làm thế nào để định nghĩa một method sửa đổi các trường của một struct?
**Mức độ:** `Junior`

Để sửa đổi các trường của một struct trong một method, hãy dùng &mut self làm tham số đầu tiên. Điều này mượn instance một cách khả biến, cho phép sửa đổi trường. Nếu không có &mut self, trình biên dịch sẽ từ chối bất kỳ nỗ lực sửa đổi dữ liệu nào.

### #67. Việc dùng Result mang lại lợi thế gì so với việc panic khi gặp lỗi?
**Mức độ:** `Junior`

Result cho phép xử lý lỗi rõ ràng và có thể phục hồi, để người gọi quyết định cách xử lý thất bại. Không giống như panic! làm chấm dứt chương trình hoặc thread, Result truyền lỗi theo cách được kiểm soát. Cách tiếp cận này thúc đẩy tính bền vững của mã và cho phép xây dựng các ứng dụng có khả năng phục hồi.
