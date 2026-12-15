# 02. Kiến thức cơ bản về OOP trong PHP

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Lớp (class) trong PHP là gì?
- **#27** (`Junior`) — Làm thế nào để tạo một instance của một class trong PHP?
- **#28** (`Junior`) — Sự khác biệt giữa thuộc tính 'public' và 'private' trong PHP là gì?
- **#29** (`Junior`) — Vai trò của phạm vi truy cập 'protected' trong PHP là gì?
- **#30** (`Junior`) — Làm thế nào để định nghĩa một constructor trong PHP?
- **#31** (`Junior`) — Làm thế nào để truy cập một thuộc tính của object từ bên trong class của nó?
- **#32** (`Junior`) — Inheritance (kế thừa) trong PHP là gì?
- **#33** (`Junior`) — Làm thế nào một child class có thể định nghĩa lại một method được kế thừa từ parent class của nó?
- **#34** (`Junior`) — Interface trong PHP là gì?
- **#35** (`Junior`) — Sự khác biệt giữa interface và abstract class trong PHP là gì?
- **#36** (`Junior`) — trait trong PHP là gì?
- **#37** (`Junior`) — Làm thế nào để sử dụng một trait trong một class PHP?
- **#38** (`Junior`) — Phương thức static trong PHP là gì?
- **#39** (`Junior`) — Làm thế nào để truy cập một thuộc tính static từ bên trong một class trong PHP?
- **#40** (`Junior`) — 'Constructor property promotion' được giới thiệu trong PHP 8.0 là gì?
- **#41** (`Junior`) — Abstract class trong PHP là gì?
- **#42** (`Junior`) — Sự khác biệt giữa 'self::' và 'static::' trong PHP là gì?
- **#43** (`Junior`) — Polymorphism trong PHP là gì?
- **#44** (`Junior`) — Encapsulation trong OOP là gì?
- **#45** (`Junior`) — Phương pháp tốt nhất để tổ chức các class PHP trong một dự án Laravel là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Lớp (class) trong PHP là gì?
**Mức độ:** `Junior`

Lớp (class) là một bản thiết kế (blueprint) định nghĩa các thuộc tính và phương thức của một đối tượng. Nó đóng gói dữ liệu (thuộc tính) và hành vi (phương thức) trong một cấu trúc có thể tái sử dụng. Lớp cho phép tạo nhiều thể hiện (đối tượng) có cùng cấu trúc nhưng giá trị khác nhau.

### #27. Làm thế nào để tạo một instance của một class trong PHP?
**Mức độ:** `Junior`

Từ khóa 'new' cho phép khởi tạo một class và tạo một object. Ví dụ, 'new User()' tạo một instance mới của class User. Nếu class có constructor, các đối số có thể được truyền trực tiếp: 'new User("John")', việc này tự động gọi __construct() với các tham số được cung cấp.

### #28. Sự khác biệt giữa thuộc tính 'public' và 'private' trong PHP là gì?
**Mức độ:** `Junior`

Một thuộc tính 'public' có thể truy cập từ bên ngoài class (qua object hoặc trong các class con), trong khi một thuộc tính 'private' chỉ có thể truy cập từ chính class định nghĩa nó. Sử dụng 'private' đóng gói dữ liệu và ngăn truy cập trực tiếp, buộc phải dùng getter/setter để kiểm soát việc thao tác dữ liệu. Đây là một thực hành được khuyến nghị để bảo vệ tính toàn vẹn của dữ liệu.

### #29. Vai trò của phạm vi truy cập 'protected' trong PHP là gì?
**Mức độ:** `Junior`

Phạm vi truy cập 'protected' làm cho một thuộc tính hoặc phương thức có thể truy cập trong class định nghĩa nó VÀ trong tất cả các class con của nó (kế thừa), nhưng không thể từ bên ngoài. Đây là mức trung gian giữa 'public' (truy cập được ở mọi nơi) và 'private' (chỉ truy cập được trong class). Điều này cho phép chia sẻ code với các class con đồng thời ngăn truy cập trực tiếp từ bên ngoài.

### #30. Làm thế nào để định nghĩa một constructor trong PHP?
**Mức độ:** `Junior`

constructor được định nghĩa bằng magic method __construct(). Phương thức này được tự động gọi khi tạo một object bằng 'new'. Nó cho phép khởi tạo các thuộc tính của object tại thời điểm tạo. Kể từ PHP 8.0, 'constructor property promotion' cho phép khai báo và khởi tạo các thuộc tính trực tiếp trong các tham số của constructor.

### #31. Làm thế nào để truy cập một thuộc tính của object từ bên trong class của nó?
**Mức độ:** `Junior`

Từ khóa '$this' tham chiếu đến instance hiện tại của class. Nó cho phép truy cập các thuộc tính và method không tĩnh từ bên trong class. Ví dụ, '$this->name' truy cập thuộc tính 'name' của instance hiện tại. Ngược lại, 'self::' được dùng để truy cập các thành viên static của class.

### #32. Inheritance (kế thừa) trong PHP là gì?
**Mức độ:** `Junior`

Inheritance cho phép một child class kế thừa các thuộc tính và method từ một parent class bằng từ khóa 'extends'. Điều này cho phép tái sử dụng code và tạo các cây phân cấp class. Child class có thể truy cập các thành viên 'public' và 'protected' của parent class, nhưng không truy cập được các thành viên 'private'. PHP không hỗ trợ đa kế thừa, một class chỉ có thể kế thừa từ một parent class duy nhất.

### #33. Làm thế nào một child class có thể định nghĩa lại một method được kế thừa từ parent class của nó?
**Mức độ:** `Junior`

Đây là khái niệm 'method overriding' (ghi đè method). Child class khai báo một method có cùng tên với method của parent class, nhưng với cách triển khai khác. Để gọi method gốc của parent class từ child class, ta dùng 'parent::methodName()'. Điều này cho phép thay đổi hành vi của method được kế thừa trong khi vẫn giữ được khả năng gọi phiên bản của parent.

### #34. Interface trong PHP là gì?
**Mức độ:** `Junior`

interface là một hợp đồng định nghĩa các method mà một class phải triển khai, mà không cung cấp phần triển khai của chúng. Nó dùng từ khóa 'interface' và chỉ chứa các chữ ký method (mặc định là public). Một class triển khai một interface bằng từ khóa 'implements'. Khác với inheritance, một class có thể triển khai nhiều interface. interface đảm bảo rằng một class tuân thủ một hợp đồng nhất định, giúp việc đa hình (polymorphism) trở nên dễ dàng hơn.

### #35. Sự khác biệt giữa interface và abstract class trong PHP là gì?
**Mức độ:** `Junior`

Một interface chỉ chứa chữ ký của các phương thức (không có phần triển khai), trong khi một abstract class có thể chứa cả phương thức abstract (không triển khai) lẫn phương thức cụ thể (có triển khai). Một class có thể triển khai nhiều interface nhưng chỉ có thể kế thừa từ một abstract class. interface được dùng để định nghĩa hợp đồng, còn abstract class được dùng để chia sẻ mã chung giữa các class tương tự.

### #36. trait trong PHP là gì?
**Mức độ:** `Junior`

trait là một cơ chế tái sử dụng mã cho phép chia sẻ các phương thức giữa nhiều class. Nó giải quyết vấn đề PHP không hỗ trợ đa kế thừa. Một class có thể sử dụng nhiều trait bằng từ khóa 'use'. trait có thể chứa các phương thức và thuộc tính, nhưng không thể được khởi tạo trực tiếp. Chúng đặc biệt hữu ích để chia sẻ các mối quan tâm xuyên suốt (logging, timestamps) mà không cần tạo ra một hệ thống phân cấp class phức tạp.

### #37. Làm thế nào để sử dụng một trait trong một class PHP?
**Mức độ:** `Junior`

Để sử dụng một trait trong một class, hãy dùng từ khóa 'use' theo sau là tên trait bên trong phần khai báo class. Ví dụ: 'use Timestampable;'. Một class có thể sử dụng nhiều trait bằng cách phân tách chúng bằng dấu phẩy hoặc dùng nhiều câu lệnh 'use'. Nếu hai trait có các phương thức cùng tên, bạn có thể giải quyết xung đột bằng 'insteadof' hoặc tạo bí danh bằng 'as'.

### #38. Phương thức static trong PHP là gì?
**Mức độ:** `Junior`

Một phương thức static thuộc về chính class chứ không phải một instance cụ thể. Nó được khai báo bằng từ khóa 'static' và được gọi bằng toán tử '::' (scope resolution operator). Ví dụ: 'MyClass::myStaticMethod()'. Các phương thức static không thể truy cập '$this' vì chúng không gắn với một instance. Chúng hữu ích cho các hàm tiện ích không phụ thuộc vào trạng thái của object.

### #39. Làm thế nào để truy cập một thuộc tính static từ bên trong một class trong PHP?
**Mức độ:** `Junior`

Để truy cập một thuộc tính static từ bên trong class, hãy dùng 'self::$propertyName' hoặc 'static::$propertyName'. Sự khác biệt là 'self::' tham chiếu đến class nơi mã được viết (early binding), trong khi 'static::' sử dụng late static binding và tham chiếu đến class thực sự được gọi tại thời điểm chạy. Từ bên ngoài, dùng 'ClassName::$propertyName'.

### #40. 'Constructor property promotion' được giới thiệu trong PHP 8.0 là gì?
**Mức độ:** `Junior`

'Constructor property promotion' cho phép khai báo và khởi tạo các thuộc tính trực tiếp trong tham số của constructor. Thay vì khai báo các thuộc tính trong class rồi gán chúng trong __construct(), bạn có thể dùng một modifier về phạm vi truy cập (public, protected, private) ngay trong tham số của constructor. Điều này giảm mã boilerplate và cải thiện khả năng đọc cho các class đơn giản có nhiều thuộc tính.

### #41. Abstract class trong PHP là gì?
**Mức độ:** `Junior`

Abstract class là một class không thể được khởi tạo trực tiếp và đóng vai trò là khuôn mẫu cho các class khác. Nó được khai báo bằng từ khóa 'abstract' và có thể chứa các phương thức trừu tượng (không có phần triển khai) và các phương thức cụ thể (có phần triển khai). Các class kế thừa từ một abstract class phải triển khai tất cả các phương thức trừu tượng. Abstract class cho phép định nghĩa một cấu trúc chung trong khi để lại một số chi tiết triển khai cho các class con.

### #42. Sự khác biệt giữa 'self::' và 'static::' trong PHP là gì?
**Mức độ:** `Junior`

'self::' sử dụng early binding và tham chiếu đến class nơi mã được viết, trong khi 'static::' sử dụng late static binding (LSB) và tham chiếu đến class thực sự được gọi tại thời điểm chạy. Sự khác biệt này quan trọng trong kế thừa: nếu một phương thức của class cha dùng 'self::', nó sẽ luôn tham chiếu đến class cha, ngay cả khi được gọi từ một class con. Với 'static::', tham chiếu sẽ đến class con đã gọi phương thức đó.

### #43. Polymorphism trong PHP là gì?
**Mức độ:** `Junior`

Polymorphism cho phép các object thuộc các class khác nhau được xử lý đồng nhất nếu chúng triển khai cùng một interface hoặc kế thừa từ cùng một class cha. Điều này có nghĩa là một method có thể nhận tham số kiểu interface, và bất kỳ class nào triển khai interface đó đều có thể được truyền vào. Polymorphism tạo điều kiện cho khả năng mở rộng và giảm sự phụ thuộc bằng cách cho phép lập trình hướng đến các abstraction thay vì các triển khai cụ thể.

### #44. Encapsulation trong OOP là gì?
**Mức độ:** `Junior`

Encapsulation là nguyên tắc nhóm dữ liệu (thuộc tính) và hành vi (method) trong một class, đồng thời ẩn đi các chi tiết triển khai nội bộ. Các bộ điều chỉnh khả năng truy cập (private, protected, public) được dùng để kiểm soát quyền truy cập vào các thuộc tính và method. Các thuộc tính thường là private và được truy cập thông qua getter/setter công khai. Điều này bảo vệ tính toàn vẹn của dữ liệu, tạo điều kiện bảo trì và cho phép thay đổi triển khai nội bộ mà không ảnh hưởng đến mã của client.

### #45. Phương pháp tốt nhất để tổ chức các class PHP trong một dự án Laravel là gì?
**Mức độ:** `Junior`

Trong Laravel, các class được tổ chức theo trách nhiệm trong các thư mục cụ thể tuân theo quy ước PSR-4. Model nằm trong 'app/Models', controller trong 'app/Http/Controllers', service trong 'app/Services', v.v. Mỗi class nên tuân thủ Single Responsibility Principle (SRP) và nằm trong một namespace tương ứng với cấu trúc thư mục của nó. Laravel sử dụng autoloading PSR-4 được cấu hình trong composer.json để tự động tải các class theo namespace của chúng.
