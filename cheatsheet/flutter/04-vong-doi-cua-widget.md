# 04. Vòng đời của Widget

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#59** (`Junior`) — Phương thức nào được gọi đầu tiên khi tạo một StatefulWidget?
- **#60** (`Junior`) — Thứ tự đúng của các phương thức vòng đời khi một StatefulWidget được tạo là gì?
- **#61** (`Junior`) — Mục đích chính của phương thức initState() là gì?
- **#62** (`Junior`) — Tại sao bắt buộc phải gọi super.initState() trong initState()?
- **#63** (`Junior`) — Điều gì xảy ra khi setState() được gọi trong một StatefulWidget?
- **#64** (`Junior`) — Tại sao không bao giờ nên gọi setState() bên trong initState()?
- **#65** (`Junior`) — Mục đích chính của phương thức dispose() là gì?
- **#66** (`Junior`) — Phương thức didUpdateWidget() được gọi khi nào?
- **#67** (`Junior`) — Sự khác biệt giữa StatelessWidget và StatefulWidget là gì?
- **#68** (`Junior`) — Phương thức didChangeDependencies() được gọi khi nào?
- **#69** (`Junior`) — Chú thích @override trên các phương thức vòng đời có ý nghĩa gì?
- **#70** (`Junior`) — Tại sao việc gọi super.dispose() ở cuối dispose() lại quan trọng?
- **#71** (`Junior`) — Làm thế nào để tối ưu hiệu năng bằng cách tránh các rebuild không cần thiết?
- **#72** (`Junior`) — Thuộc tính nào của đối tượng State cho biết widget có còn được mount trong cây hay không?
- **#73** (`Junior`) — Điều gì xảy ra nếu setState() được gọi sau khi widget đã bị dispose?
- **#74** (`Junior`) — Làm thế nào để lấy widget cũ trong didUpdateWidget() để so sánh các thuộc tính?
- **#75** (`Junior`) — Phương thức nào cho phép phản ứng với việc một widget bị vô hiệu hóa tạm thời trong cây?
- **#76** (`Junior`) — Tại sao hàm khởi tạo const lại quan trọng đối với việc tối ưu hóa widget?
- **#77** (`Junior`) — Vai trò của Keys trong vòng đời widget là gì?
- **#78** (`Junior`) — Cách thực hành tốt nhất để khởi tạo một AnimationController trong StatefulWidget là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #59. Phương thức nào được gọi đầu tiên khi tạo một StatefulWidget?
**Mức độ:** `Junior`

Phương thức createState() là phương thức đầu tiên được gọi khi khởi tạo một StatefulWidget. Nó tạo ra đối tượng State liên kết với widget. Phương thức này được framework Flutter gọi tự động khi widget được chèn vào widget tree lần đầu tiên.

### #60. Thứ tự đúng của các phương thức vòng đời khi một StatefulWidget được tạo là gì?
**Mức độ:** `Junior`

Thứ tự đúng là: createState() tạo đối tượng State, sau đó initState() khởi tạo trạng thái, didChangeDependencies() được gọi sau initState và mỗi khi các phụ thuộc thay đổi, và cuối cùng build() dựng giao diện. Trình tự này đảm bảo trạng thái được khởi tạo đúng cách trước khi render.

### #61. Mục đích chính của phương thức initState() là gì?
**Mức độ:** `Junior`

initState() được dùng để khởi tạo dữ liệu phụ thuộc vào context hoặc để thiết lập các listener, animation controller và subscription. Phương thức này chỉ được gọi một lần khi đối tượng State được tạo, khiến nó trở thành nơi lý tưởng cho các khởi tạo chạy một lần.

### #62. Tại sao bắt buộc phải gọi super.initState() trong initState()?
**Mức độ:** `Junior`

Việc gọi super.initState() là bắt buộc vì nó cho phép lớp State cha thực hiện các khởi tạo quan trọng của riêng nó. Không gọi nó có thể gây ra lỗi hoặc hành vi không lường trước được. Theo quy ước, super.initState() nên được gọi ở đầu phương thức.

### #63. Điều gì xảy ra khi setState() được gọi trong một StatefulWidget?
**Mức độ:** `Junior`

setState() đánh dấu widget là dirty và lên lịch cho một lần rebuild. Sau đó framework Flutter gọi phương thức build() ở frame tiếp theo để dựng lại giao diện với các giá trị trạng thái mới. Việc sửa đổi trạng thái nên được thực hiện bên trong callback truyền vào setState().

### #64. Tại sao không bao giờ nên gọi setState() bên trong initState()?
**Mức độ:** `Junior`

Gọi setState() bên trong initState() là vô ích vì widget chưa được dựng. Phương thức build() sẽ được gọi tự động sau initState(). Hơn nữa, điều này có thể gây ra lỗi vì framework không ở trạng thái có thể lên lịch một lần dựng lại.

### #65. Mục đích chính của phương thức dispose() là gì?
**Mức độ:** `Junior`

dispose() được dùng để giải phóng các tài nguyên mà State đã cấp phát: đóng streams, hủy các subscription, hủy AnimationController và TextEditingController. Nó được gọi khi State bị xóa vĩnh viễn khỏi cây. Không giải phóng tài nguyên có thể gây rò rỉ bộ nhớ.

### #66. Phương thức didUpdateWidget() được gọi khi nào?
**Mức độ:** `Junior`

didUpdateWidget() được gọi khi widget cha dựng lại và cung cấp một instance widget mới có cùng runtimeType và key. Instance widget cũ được truyền vào dưới dạng tham số, cho phép so sánh các thuộc tính cũ và mới để quyết định có cần hành động hay không.

### #67. Sự khác biệt giữa StatelessWidget và StatefulWidget là gì?
**Mức độ:** `Junior`

StatelessWidget là bất biến và không thể thay đổi sau khi được tạo. StatefulWidget có một đối tượng State khả biến, có thể thay đổi trong suốt vòng đời của widget thông qua setState(). Dùng StatelessWidget khi UI chỉ phụ thuộc vào các tham số của constructor, dùng StatefulWidget khi trạng thái nội bộ cần thay đổi.

### #68. Phương thức didChangeDependencies() được gọi khi nào?
**Mức độ:** `Junior`

didChangeDependencies() được gọi ngay sau initState() và mỗi khi một InheritedWidget mà widget này phụ thuộc vào thay đổi. Đây là nơi thích hợp để thực hiện các thao tác phụ thuộc vào InheritedWidget như Theme.of(context) hoặc MediaQuery.of(context).

### #69. Chú thích @override trên các phương thức vòng đời có ý nghĩa gì?
**Mức độ:** `Junior`

Chú thích @override cho biết phương thức ghi đè một phương thức từ lớp cha State. Nó giúp trình biên dịch phát hiện lỗi nếu tên phương thức viết sai hoặc nếu chữ ký không khớp. Đây là một thực hành tốt được khuyến nghị để tăng khả năng đọc và độ an toàn của mã.

### #70. Tại sao việc gọi super.dispose() ở cuối dispose() lại quan trọng?
**Mức độ:** `Junior`

super.dispose() nên được gọi ở cuối dispose() (khác với super.initState() được gọi ở đầu) để cho phép mã dọn dẹp tùy chỉnh thực thi trước khi lớp cha hoàn tất việc hủy. Điều này đảm bảo tất cả tài nguyên được giải phóng theo đúng thứ tự.

### #71. Làm thế nào để tối ưu hiệu năng bằng cách tránh các rebuild không cần thiết?
**Mức độ:** `Junior`

Để tránh các rebuild không cần thiết: dùng const cho các widget không bao giờ thay đổi, tách các widget tĩnh thành StatelessWidget riêng, sử dụng Keys đúng cách, và tránh tạo đối tượng trong build(). Nhờ các tối ưu này, widget sẽ không bị dựng lại nếu không có gì thay đổi.

### #72. Thuộc tính nào của đối tượng State cho biết widget có còn được mount trong cây hay không?
**Mức độ:** `Junior`

Thuộc tính mounted trả về true nếu đối tượng State hiện đang nằm trong widget tree. Việc kiểm tra mounted trước khi gọi setState() trong các callback bất đồng bộ là rất quan trọng, vì widget có thể đã bị dispose trong khoảng thời gian đó. Gọi setState() trên một widget chưa được mount sẽ gây ra lỗi.

### #73. Điều gì xảy ra nếu setState() được gọi sau khi widget đã bị dispose?
**Mức độ:** `Junior`

Gọi setState() sau dispose() sẽ ném ra lỗi "setState() called after dispose()". Đây là một vấn đề phổ biến với các thao tác bất đồng bộ như các lệnh gọi mạng. Giải pháp là kiểm tra if (mounted) trước khi gọi setState() trong các callback bất đồng bộ.

### #74. Làm thế nào để lấy widget cũ trong didUpdateWidget() để so sánh các thuộc tính?
**Mức độ:** `Junior`

didUpdateWidget() nhận widget cũ làm tham số, thường được đặt tên là oldWidget. Điều này cho phép so sánh các thuộc tính giữa oldWidget và widget (instance mới) để xác định xem có cần hành động hay không, chẳng hạn như khởi động lại một animation hoặc tải lại dữ liệu.

### #75. Phương thức nào cho phép phản ứng với việc một widget bị vô hiệu hóa tạm thời trong cây?
**Mức độ:** `Junior`

Phương thức deactivate() được gọi khi đối tượng State bị xóa tạm thời khỏi widget tree. Khác với dispose(), widget có thể được chèn lại. Phương thức này hiếm khi được dùng nhưng hữu ích cho các GlobalKeys cho phép di chuyển widget trong cây.

### #76. Tại sao hàm khởi tạo const lại quan trọng đối với việc tối ưu hóa widget?
**Mức độ:** `Junior`

Một widget có hàm khởi tạo const có thể được Flutter tái sử dụng thay vì được tạo lại mỗi lần rebuild. Framework phát hiện rằng instance là giống hệt nhau và tránh việc xây dựng lại subtree. Điều này giảm đáng kể khối lượng công việc của framework và cải thiện hiệu suất render.

### #77. Vai trò của Keys trong vòng đời widget là gì?
**Mức độ:** `Junior`

Keys giúp Flutter nhận diện duy nhất các widget trong một danh sách hoặc trong quá trình sắp xếp lại. Không có Key, Flutter dựa vào kiểu và vị trí. Với một Key, Flutter có thể giữ nguyên trạng thái của widget ngay cả khi nó thay đổi vị trí trong cây, do đó tránh được các lời gọi dispose() và createState() không cần thiết.

### #78. Cách thực hành tốt nhất để khởi tạo một AnimationController trong StatefulWidget là gì?
**Mức độ:** `Junior`

AnimationController nên được tạo trong initState() với vsync: this (State phải mixin TickerProviderStateMixin) và được dispose trong dispose() để giải phóng tài nguyên. Quên dispose AnimationController sẽ gây ra rò rỉ bộ nhớ và một cảnh báo trong debug console.
