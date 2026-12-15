# 03. Interface trong Go

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Interface trong Go là gì?
- **#47** (`Junior`) — Một kiểu triển khai interface trong Go như thế nào?
- **#48** (`Junior`) — Điều gì đặc biệt ở empty interface (interface{}) trong Go?
- **#49** (`Junior`) — Từ Go 1.18, bí danh của kiểu interface{} là gì?
- **#50** (`Junior`) — Cú pháp của type assertion trong Go là gì?
- **#51** (`Junior`) — Làm thế nào để thực hiện type assertion mà không có nguy cơ panic?
- **#52** (`Junior`) — type switch trong Go dùng để làm gì?
- **#53** (`Junior`) — Cú pháp đúng của type switch là gì?
- **#54** (`Junior`) — Một kiểu phải triển khai phương thức nào để thỏa mãn interface error?
- **#55** (`Junior`) — Làm thế nào để tạo một kiểu error tùy chỉnh có mã lỗi?
- **#56** (`Junior`) — Điều gì xảy ra khi so sánh hai giá trị interface bằng ==?
- **#57** (`Junior`) — Interface nil trong Go là gì?
- **#58** (`Junior`) — Làm thế nào để tạo một interface kết hợp nhiều interface đã có?
- **#59** (`Junior`) — Sự khác biệt giữa type assertion và chuyển đổi kiểu (type conversion) là gì?
- **#60** (`Junior`) — Thực hành tốt nhất về kích thước interface trong Go là gì?
- **#61** (`Junior`) — Có thể thực hiện type assertion sang một kiểu interface không?
- **#62** (`Junior`) — Interface nào cho phép tùy chỉnh biểu diễn dạng văn bản của một kiểu với fmt?
- **#63** (`Junior`) — Một giá trị interface chứa gì bên trong?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Interface trong Go là gì?
**Mức độ:** `Junior`

Interface trong Go là một kiểu định nghĩa một tập hợp các chữ ký phương thức. Một kiểu triển khai interface một cách ngầm định bằng cách định nghĩa tất cả các phương thức của nó, không cần khai báo tường minh. Điều này mang lại sự tách rời mạnh mẽ và linh hoạt trong thiết kế chương trình Go.

### #47. Một kiểu triển khai interface trong Go như thế nào?
**Mức độ:** `Junior`

Trong Go, việc triển khai interface là ngầm định: một kiểu chỉ cần định nghĩa tất cả các phương thức của interface. Không cần khai báo tường minh (như 'implements' trong Java). Điều này cho phép thêm interface vào các kiểu hiện có mà không cần sửa đổi mã nguồn của chúng.

### #48. Điều gì đặc biệt ở empty interface (interface{}) trong Go?
**Mức độ:** `Junior`

Empty interface (interface{}) không định nghĩa phương thức nào, nghĩa là mọi kiểu đều tự động triển khai nó. Do đó, nó có thể chứa giá trị của bất kỳ kiểu nào. Từ Go 1.18, nó được đặt bí danh bằng kiểu định nghĩa sẵn 'any' để rõ ràng hơn.

### #49. Từ Go 1.18, bí danh của kiểu interface{} là gì?
**Mức độ:** `Junior`

Từ Go 1.18, kiểu định nghĩa sẵn 'any' là bí danh của interface{}. Nó giúp mã dễ đọc và biểu cảm hơn, đặc biệt trong chữ ký của các hàm generic. Cả hai cách viết hoàn toàn tương đương và có thể dùng thay thế cho nhau.

### #50. Cú pháp của type assertion trong Go là gì?
**Mức độ:** `Junior`

Cú pháp của type assertion là x.(T), trong đó x là giá trị interface và T là kiểu cụ thể cần tìm. Nó trả về hai giá trị: giá trị đã chuyển đổi và một boolean cho biết thành công hay không. Nếu không kiểm tra boolean, một assertion thất bại sẽ gây ra panic.

### #51. Làm thế nào để thực hiện type assertion mà không có nguy cơ panic?
**Mức độ:** `Junior`

Dùng dạng hai giá trị 'value, ok := x.(T)' cho phép thực hiện type assertion an toàn. Nếu assertion thành công, ok là true và value chứa giá trị đã chuyển đổi. Nếu thất bại, ok là false và value là giá trị zero của kiểu T, mà không gây ra panic.

### #52. type switch trong Go dùng để làm gì?
**Mức độ:** `Junior`

type switch cho phép kiểm tra kiểu cụ thể của một giá trị interface trong số nhiều kiểu khả dĩ, thanh lịch hơn một loạt type assertion. Cú pháp là 'switch v := x.(type)', trong đó 'type' là một từ khóa đặc biệt, và mỗi case chỉ định một kiểu cần kiểm tra.

### #53. Cú pháp đúng của type switch là gì?
**Mức độ:** `Junior`

Cú pháp đúng là 'switch v := x.(type)', trong đó 'type' là một từ khóa được dành riêng (không phải tên kiểu). Trong mỗi case, v sẽ mang kiểu cụ thể tương ứng. Cú pháp này dành riêng cho type switch và không thể dùng ở nơi khác.

### #54. Một kiểu phải triển khai phương thức nào để thỏa mãn interface error?
**Mức độ:** `Junior`

Interface error chỉ định nghĩa một phương thức duy nhất: Error() string. Bất kỳ kiểu nào triển khai phương thức này đều tự động thỏa mãn interface error và có thể được dùng làm error. Đây là cách idiomatic để tạo các kiểu error tùy chỉnh trong Go.

### #55. Làm thế nào để tạo một kiểu error tùy chỉnh có mã lỗi?
**Mức độ:** `Junior`

Tạo một struct với các trường mong muốn (Code, Message, v.v.) và triển khai phương thức Error() string trả về biểu diễn dạng văn bản của lỗi. Ví dụ: 'type AppError struct { Code int; Msg string }' rồi '(e *AppError) Error() string { return fmt.Sprintf("[%d] %s", e.Code, e.Msg) }'.

### #56. Điều gì xảy ra khi so sánh hai giá trị interface bằng ==?
**Mức độ:** `Junior`

Các giá trị interface có thể so sánh bằng ==. Phép so sánh thành công nếu cả hai interface chứa cùng kiểu cụ thể VÀ cùng giá trị. Nếu các kiểu cụ thể không thể so sánh được (slice, map, hàm), phép so sánh sẽ gây ra panic khi chạy.

### #57. Interface nil trong Go là gì?
**Mức độ:** `Junior`

Một interface chỉ là nil khi cả kiểu động VÀ giá trị động của nó đều là nil. Một interface chứa một con trỏ nil tới một kiểu cụ thể thì không phải nil vì kiểu động của nó đã được thiết lập. Sự tinh tế này là nguồn gây bug thường gặp khi kiểm tra lỗi.

### #58. Làm thế nào để tạo một interface kết hợp nhiều interface đã có?
**Mức độ:** `Junior`

Sử dụng interface embedding bằng cách liệt kê các interface cần kết hợp trong định nghĩa. Ví dụ: 'type ReadWriteCloser interface { Reader; Writer; Closer }'. Khi đó một kiểu phải triển khai tất cả các phương thức từ các interface được nhúng để thỏa mãn interface tổng hợp.

### #59. Sự khác biệt giữa type assertion và chuyển đổi kiểu (type conversion) là gì?
**Mức độ:** `Junior`

Một type assertion (x.(T)) trích xuất kiểu cụ thể từ một interface và có thể thất bại khi chạy. Một chuyển đổi kiểu (T(x)) biến đổi một giá trị từ kiểu này sang kiểu tương thích khác và được kiểm tra lúc biên dịch. Việc chuyển đổi bị giới hạn ở các kiểu có quan hệ tương thích được định nghĩa.

### #60. Thực hành tốt nhất về kích thước interface trong Go là gì?
**Mức độ:** `Junior`

Ưu tiên các interface nhỏ với ít phương thức (lý tưởng là 1-3 phương thức). Interface nhỏ hơn dễ triển khai hơn, linh hoạt hơn và thúc đẩy sự kết hợp (composition). Châm ngôn của Go nói: 'The bigger the interface, the weaker the abstraction'.

### #61. Có thể thực hiện type assertion sang một kiểu interface không?
**Mức độ:** `Junior`

Có, có thể thực hiện type assertion sang một kiểu interface. Điều này cho phép kiểm tra xem giá trị cụ thể có triển khai một interface cụ thể hơn hay không. Ví dụ: 'if w, ok := x.(io.Writer); ok { ... }' kiểm tra xem x có triển khai io.Writer hay không.

### #62. Interface nào cho phép tùy chỉnh biểu diễn dạng văn bản của một kiểu với fmt?
**Mức độ:** `Junior`

Interface fmt.Stringer định nghĩa phương thức String() string. Khi một kiểu triển khai interface này, phương thức String() được tự động gọi bởi fmt.Print, fmt.Println và %v/%s trong fmt.Printf để lấy biểu diễn dạng văn bản tùy chỉnh của kiểu.

### #63. Một giá trị interface chứa gì bên trong?
**Mức độ:** `Junior`

Một giá trị interface chứa hai thành phần: một kiểu động (kiểu cụ thể của giá trị) và một giá trị động (chính giá trị cụ thể). Cặp (kiểu, giá trị) này cho phép runtime của Go biết kiểu cụ thể nào đang được lưu trữ và gọi đúng các phương thức thông qua bảng phương thức (itable).
