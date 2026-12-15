# 01. PHP Hiện Đại (8.1+)

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Cú pháp đúng để khai báo một enumeration (enum) trong PHP 8.1+ là gì?
- **#2** (`Junior`) — Backed enum trong PHP 8.1+ là gì?
- **#3** (`Junior`) — Làm thế nào để khai báo một thuộc tính readonly trong PHP 8.1+?
- **#4** (`Junior`) — Ràng buộc chính của một thuộc tính readonly trong PHP 8.1+ là gì?
- **#5** (`Junior`) — Constructor property promotion trong PHP 8.0+ là gì?
- **#6** (`Junior`) — Cú pháp đúng để sử dụng constructor property promotion là gì?
- **#7** (`Junior`) — Làm thế nào để sử dụng named arguments trong PHP 8.0+?
- **#8** (`Junior`) — Lợi ích chính của named arguments khi gọi các hàm có nhiều tham số tùy chọn là gì?
- **#9** (`Junior`) — Làm thế nào để khai báo một union type trong PHP 8.0+?
- **#10** (`Junior`) — Sự khác biệt giữa union type và kiểu mixed trong PHP 8.0+ là gì?
- **#11** (`Junior`) — Biểu thức match trong PHP 8.0+ là gì và nó khác với switch như thế nào?
- **#12** (`Junior`) — Cú pháp đúng của biểu thức match trong PHP 8.0+ là gì?
- **#13** (`Junior`) — attribute trong PHP 8.0+ là gì?
- **#14** (`Junior`) — Cú pháp đúng để áp dụng một attribute cho một lớp trong PHP 8.0+ là gì?
- **#15** (`Junior`) — Làm thế nào để bật chế độ kiểu nghiêm ngặt trong PHP?
- **#16** (`Junior`) — declare(strict_types=1) có tác động gì đến các lời gọi hàm?
- **#17** (`Junior`) — Làm thế nào để lấy giá trị của một backed enum trong PHP 8.1+?
- **#18** (`Junior`) — Sự khác biệt giữa các phương thức from() và tryFrom() của một backed enum là gì?
- **#19** (`Junior`) — Làm thế nào để tạo một readonly class hoàn chỉnh trong PHP 8.2+?
- **#20** (`Junior`) — Sử dụng kiểu trả về nào cho một hàm không bao giờ trả về giá trị (luôn ném ra ngoại lệ hoặc lặp vô hạn)?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Cú pháp đúng để khai báo một enumeration (enum) trong PHP 8.1+ là gì?
**Mức độ:** `Junior`

Trong PHP 8.1+, các enumeration được khai báo bằng từ khóa enum theo sau là tên và các case có thể trong dấu ngoặc nhọn. Enums cho phép định nghĩa một kiểu với tập hợp hữu hạn các giá trị có thể, giúp cải thiện độ an toàn về kiểu và làm cho mã biểu cảm hơn. Backed enums có thể có các giá trị string hoặc int liên kết.

### #2. Backed enum trong PHP 8.1+ là gì?
**Mức độ:** `Junior`

Backed enum là một kiểu liệt kê trong đó mỗi case được liên kết với một giá trị vô hướng (string hoặc int). Giá trị này cho phép tuần tự hóa và lưu trữ trong cơ sở dữ liệu. Cú pháp dùng dấu hai chấm sau tên enum để chỉ định kiểu backing, sau đó mỗi case nhận một giá trị với dấu bằng.

### #3. Làm thế nào để khai báo một thuộc tính readonly trong PHP 8.1+?
**Mức độ:** `Junior`

Bộ điều chỉnh readonly được đặt trước kiểu của thuộc tính. Một thuộc tính readonly chỉ có thể được khởi tạo một lần, hoặc trong phần khai báo hoặc trong constructor. Sau khi được đặt, giá trị của nó không thể thay đổi, điều này đảm bảo tính bất biến của thuộc tính đó.

### #4. Ràng buộc chính của một thuộc tính readonly trong PHP 8.1+ là gì?
**Mức độ:** `Junior`

Một thuộc tính readonly chỉ có thể được khởi tạo một lần và chỉ từ bên trong lớp khai báo nó (trong constructor hoặc khi khai báo). Sau khi khởi tạo, mọi nỗ lực sửa đổi sẽ ném ra một lỗi nghiêm trọng (fatal error). Ràng buộc này đảm bảo tính bất biến và cải thiện khả năng dự đoán của mã.

### #5. Constructor property promotion trong PHP 8.0+ là gì?
**Mức độ:** `Junior`

Constructor property promotion cho phép khai báo và khởi tạo các thuộc tính trực tiếp trong chữ ký của constructor bằng cách thêm một bộ điều chỉnh phạm vi truy cập. Điều này giảm đáng kể mã lặp lại (boilerplate) và làm cho các lớp gọn gàng hơn trong khi vẫn giữ nguyên chức năng.

### #6. Cú pháp đúng để sử dụng constructor property promotion là gì?
**Mức độ:** `Junior`

Để sử dụng promotion thuộc tính, chỉ cần thêm một bộ điều chỉnh phạm vi truy cập (public, protected, private) trước tham số của constructor. PHP sẽ tự động tạo thuộc tính và khởi tạo nó với giá trị của tham số. Có thể kết hợp với readonly kể từ PHP 8.1.

### #7. Làm thế nào để sử dụng named arguments trong PHP 8.0+?
**Mức độ:** `Junior`

Named arguments cho phép truyền giá trị vào một hàm bằng cách chỉ định tên tham số theo sau là dấu hai chấm và giá trị. Điều này cải thiện khả năng đọc của mã, cho phép bỏ qua các tham số tùy chọn và làm cho thứ tự đối số linh hoạt. Named arguments có thể được kết hợp với các đối số vị trí.

### #8. Lợi ích chính của named arguments khi gọi các hàm có nhiều tham số tùy chọn là gì?
**Mức độ:** `Junior`

Named arguments cho phép chỉ định chỉ những tham số mong muốn mà không cần tuân theo thứ tự khai báo. Điều này tránh việc phải truyền các giá trị mặc định rõ ràng cho các tham số trung gian. Mã trở nên dễ đọc và dễ bảo trì hơn, đặc biệt đối với các hàm có nhiều tham số tùy chọn.

### #9. Làm thế nào để khai báo một union type trong PHP 8.0+?
**Mức độ:** `Junior`

Union types cho phép chỉ định rằng một biến có thể chấp nhận nhiều kiểu khác nhau. Các kiểu được phân tách bằng ký tự pipe (|). Điều này mang lại nhiều linh hoạt hơn trong khi vẫn duy trì kiểu chặt chẽ. Union types có thể được sử dụng cho tham số, giá trị trả về của hàm và thuộc tính của lớp.

### #10. Sự khác biệt giữa union type và kiểu mixed trong PHP 8.0+ là gì?
**Mức độ:** `Junior`

Một union type chỉ định rõ ràng các kiểu được chấp nhận, cung cấp xác thực chính xác và tài liệu mã tốt hơn. Kiểu mixed chấp nhận bất kỳ kiểu nào mà không có hạn chế, tương đương với việc không chỉ định kiểu nhưng theo cách rõ ràng. Nên ưu tiên union types để có kiểu chặt chẽ hơn và dễ bảo trì hơn.

### #11. Biểu thức match trong PHP 8.0+ là gì và nó khác với switch như thế nào?
**Mức độ:** `Junior`

Biểu thức match là một giải pháp thay thế nghiêm ngặt hơn cho switch. Nó trả về một giá trị, sử dụng so sánh nghiêm ngặt (===), không yêu cầu break và ném ra lỗi nếu không có case nào khớp. Nó ngắn gọn hơn và tránh các lỗi switch phổ biến như fall-through vô tình.

### #12. Cú pháp đúng của biểu thức match trong PHP 8.0+ là gì?
**Mức độ:** `Junior`

Biểu thức match sử dụng cú pháp mũi tên kép (=>) để liên kết các trường hợp với giá trị trả về của chúng. Nhiều giá trị có thể được nhóm lại bằng dấu phẩy. Trường hợp default xử lý các giá trị không khớp. Toàn bộ biểu thức phải kết thúc bằng dấu chấm phẩy vì nó trả về một giá trị.

### #13. attribute trong PHP 8.0+ là gì?
**Mức độ:** `Junior`

Attribute là siêu dữ liệu có cấu trúc được gắn vào lớp, phương thức, thuộc tính, tham số hoặc hàm. Chúng thay thế các chú thích DocBlock bằng cú pháp gốc của PHP. Attribute được định nghĩa bằng #[...] và có thể được đọc thông qua Reflection API để thay đổi hành vi khi chạy.

### #14. Cú pháp đúng để áp dụng một attribute cho một lớp trong PHP 8.0+ là gì?
**Mức độ:** `Junior`

Attribute sử dụng cú pháp #[AttributeName] hoặc #[AttributeName(arguments)] đặt ngay trước phần khai báo. Nhiều attribute có thể được áp dụng trên nhiều dòng hoặc nhóm lại bằng dấu phẩy. Các attribute Symfony phổ biến gồm #[Route], #[ORM Entity], #[Assert NotBlank].

### #15. Làm thế nào để bật chế độ kiểu nghiêm ngặt trong PHP?
**Mức độ:** `Junior`

Khai báo declare(strict_types=1) bật chế độ nghiêm ngặt cho tệp nơi nó được khai báo. Nó phải là câu lệnh đầu tiên sau thẻ PHP. Ở chế độ nghiêm ngặt, PHP sẽ ném ra một TypeError nếu kiểu của các đối số không khớp chính xác với kiểu đã khai báo, mà không tự động ép kiểu.

### #16. declare(strict_types=1) có tác động gì đến các lời gọi hàm?
**Mức độ:** `Junior`

Với strict_types=1, PHP không còn thực hiện ép kiểu tự động nữa. Truyền chuỗi '42' cho một hàm mong đợi kiểu int sẽ ném ra một TypeError. Nếu không có chế độ nghiêm ngặt, PHP sẽ âm thầm chuyển chuỗi thành số nguyên. Chế độ nghiêm ngặt chỉ áp dụng cho các lời gọi được thực hiện từ tệp nơi nó được khai báo.

### #17. Làm thế nào để lấy giá trị của một backed enum trong PHP 8.1+?
**Mức độ:** `Junior`

Thuộc tính value cho phép truy cập giá trị vô hướng được liên kết với một case của backed enum. Để tạo một case enum từ một giá trị, sử dụng các phương thức tĩnh from() (ném ra ngoại lệ nếu giá trị không tồn tại) hoặc tryFrom() (trả về null trong trường hợp đó).

### #18. Sự khác biệt giữa các phương thức from() và tryFrom() của một backed enum là gì?
**Mức độ:** `Junior`

Phương thức from() ném ra ValueError nếu giá trị được cung cấp không khớp với bất kỳ case enum nào, trong khi tryFrom() trả về null trong trường hợp đó. Sử dụng from() khi giá trị bắt buộc phải tồn tại, và tryFrom() để kiểm tra mềm dẻo với việc xử lý trường hợp null.

### #19. Làm thế nào để tạo một readonly class hoàn chỉnh trong PHP 8.2+?
**Mức độ:** `Junior`

PHP 8.2 giới thiệu các readonly class, trong đó tất cả các thuộc tính đều tự động là readonly. Bộ điều chỉnh readonly được đặt trước từ khóa class. Điều này tránh việc lặp lại readonly trên mỗi thuộc tính và đảm bảo tính bất biến hoàn toàn của đối tượng sau khi khởi tạo.

### #20. Sử dụng kiểu trả về nào cho một hàm không bao giờ trả về giá trị (luôn ném ra ngoại lệ hoặc lặp vô hạn)?
**Mức độ:** `Junior`

Kiểu never, được giới thiệu trong PHP 8.1, cho biết rằng một hàm không bao giờ trả về một cách bình thường. Nó phải ném ra ngoại lệ, gọi exit/die, hoặc lặp vô hạn. Điều này hữu ích cho các hàm lỗi nghiêm trọng hoặc vòng lặp máy chủ, giúp cải thiện phân tích mã tĩnh.
