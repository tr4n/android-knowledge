# 02. Lập trình Hướng đối tượng Python

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Class trong Python là gì?
- **#27** (`Junior`) — Vai trò của phương thức __init__ trong class Python là gì?
- **#28** (`Junior`) — Tham số self trong các phương thức class đại diện cho điều gì?
- **#29** (`Junior`) — Sự khác biệt giữa class attribute và instance attribute là gì?
- **#30** (`Junior`) — Làm thế nào để tạo một instance của class tên Person trong Python?
- **#31** (`Junior`) — Làm thế nào để định nghĩa một class con kế thừa từ class cha trong Python?
- **#32** (`Junior`) — Mục đích của hàm super() trong Python là gì?
- **#33** (`Junior`) — Quy ước nào chỉ ra rằng một thuộc tính hoặc phương thức là private trong Python?
- **#34** (`Junior`) — Điều gì xảy ra với name mangling (gạch dưới đôi __attribute)?
- **#35** (`Junior`) — Mục đích của phương thức __str__ trong class Python là gì?
- **#36** (`Junior`) — Sự khác biệt giữa __str__ và __repr__ là gì?
- **#37** (`Junior`) — Làm thế nào để định nghĩa một property trong Python để đóng gói một thuộc tính?
- **#38** (`Junior`) — Sự khác biệt giữa @staticmethod và @classmethod là gì?
- **#39** (`Junior`) — Đa hình (polymorphism) trong lập trình hướng đối tượng là gì?
- **#40** (`Junior`) — Duck typing trong Python là gì?
- **#41** (`Junior`) — Làm thế nào để ghi đè (override) một phương thức class cha trong class con?
- **#42** (`Junior`) — Mục đích của phương thức __len__ trong class Python là gì?
- **#43** (`Junior`) — Lợi ích chính của việc sử dụng @classmethod làm factory method thay thế là gì?
- **#44** (`Junior`) — Vai trò của đa kế thừa trong Python là gì và Python tuân theo thứ tự nào để giải quyết các phương thức?
- **#45** (`Junior`) — Khi nào nên sử dụng dataclass trong Python thay vì class truyền thống?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Class trong Python là gì?
**Mức độ:** `Junior`

Class là một bản thiết kế (blueprint) để tạo các object chia sẻ cùng thuộc tính và phương thức. Nó định nghĩa cấu trúc và hành vi của các object sẽ được khởi tạo từ nó. Class cho phép tổ chức code theo cách module và có thể tái sử dụng bằng cách nhóm dữ liệu và chức năng liên quan lại với nhau.

### #27. Vai trò của phương thức __init__ trong class Python là gì?
**Mức độ:** `Junior`

Phương thức __init__ là constructor của class. Nó được gọi tự động khi tạo một instance mới và cho phép khởi tạo các thuộc tính object với các giá trị cụ thể. Đây là nơi bạn thường định nghĩa trạng thái ban đầu của object bằng cách gán giá trị cho các thuộc tính instance thông qua self.

### #28. Tham số self trong các phương thức class đại diện cho điều gì?
**Mức độ:** `Junior`

Tham số self đại diện cho instance hiện tại của class. Nó cho phép truy cập các thuộc tính và phương thức object từ bên trong class. Mặc dù tên self là một quy ước, nhưng rất khuyến nghị sử dụng nó để dễ đọc code. Python tự động truyền instance làm đối số đầu tiên khi gọi phương thức.

### #29. Sự khác biệt giữa class attribute và instance attribute là gì?
**Mức độ:** `Junior`

Class attribute được định nghĩa trực tiếp trong thân class và được chia sẻ bởi tất cả các instance. Instance attribute được định nghĩa thông qua self (thường là trong __init__) và đặc trưng cho mỗi object. Sửa đổi class attribute ảnh hưởng đến tất cả các instance, trong khi sửa đổi instance attribute chỉ ảnh hưởng đến object cụ thể đó.

### #30. Làm thế nào để tạo một instance của class tên Person trong Python?
**Mức độ:** `Junior`

Để khởi tạo một class, chỉ cần gọi tên của nó như một hàm, truyền các đối số mà __init__ yêu cầu. Cú pháp Person('Alice', 30) tạo một object Person mới. Python tự động gọi __init__ với instance mới được tạo và các đối số được cung cấp. Không giống các ngôn ngữ khác, Python không sử dụng từ khóa new.

### #31. Làm thế nào để định nghĩa một class con kế thừa từ class cha trong Python?
**Mức độ:** `Junior`

Tính kế thừa được định nghĩa bằng cách đặt tên class cha trong dấu ngoặc đơn sau tên class con. Cú pháp class Child(Parent) chỉ ra rằng Child kế thừa từ Parent. Class con sau đó có quyền truy cập vào tất cả thuộc tính và phương thức của class cha, và có thể ghi đè chúng hoặc thêm các phương thức mới khi cần thiết.

### #32. Mục đích của hàm super() trong Python là gì?
**Mức độ:** `Junior`

Hàm super() cho phép truy cập các phương thức class cha từ một class con. Nó thường được sử dụng trong __init__ để gọi constructor cha và khởi tạo các thuộc tính được kế thừa. Điều này tránh việc tham chiếu rõ ràng đến tên class cha và tạo điều kiện thuận lợi cho đa kế thừa bằng cách tuân theo MRO (Method Resolution Order).

### #33. Quy ước nào chỉ ra rằng một thuộc tính hoặc phương thức là private trong Python?
**Mức độ:** `Junior`

Trong Python, một dấu gạch dưới đơn ở đầu (_tên) là một quy ước cho biết thuộc tính hoặc phương thức dành cho sử dụng nội bộ. Đây không phải là hạn chế truy cập thực sự mà là tín hiệu cho các developer khác. Dấu gạch dưới đôi (__tên) kích hoạt name mangling, làm cho việc truy cập khó khăn hơn nhưng không phải là không thể.

### #34. Điều gì xảy ra với name mangling (gạch dưới đôi __attribute)?
**Mức độ:** `Junior`

Name mangling biến đổi __attribute thành _ClassName__attribute, làm cho việc truy cập trực tiếp từ bên ngoài class khó hơn. Cơ chế này ngăn chặn xung đột tên trong kế thừa khi class cha và class con sử dụng cùng tên thuộc tính. Thuộc tính vẫn có thể truy cập về mặt kỹ thuật nhưng với tên đã được sửa đổi.

### #35. Mục đích của phương thức __str__ trong class Python là gì?
**Mức độ:** `Junior`

Phương thức __str__ trả về một chuỗi có thể đọc được bởi con người đại diện cho object. Nó được gọi tự động bởi print() và str(). Phương thức này nên hướng đến người dùng cuối và cung cấp mô tả rõ ràng, dễ hiểu về object, khác với __repr__ nhắm đến developer.

### #36. Sự khác biệt giữa __str__ và __repr__ là gì?
**Mức độ:** `Junior`

__str__ cung cấp một biểu diễn có thể đọc được hướng đến người dùng cuối, trong khi __repr__ cung cấp một biểu diễn kỹ thuật rõ ràng hướng đến developer, lý tưởng cho phép tạo lại object. Nếu __str__ không được định nghĩa, Python sử dụng __repr__ theo mặc định. Trong debug, __repr__ thường hữu ích hơn.

### #37. Làm thế nào để định nghĩa một property trong Python để đóng gói một thuộc tính?
**Mức độ:** `Junior`

Decorator @property biến đổi một phương thức thành một thuộc tính có thể truy cập chỉ đọc. Để thêm setter, sử dụng @tên_phương_thức.setter trên một phương thức thứ hai. Property cho phép đóng gói logic truy cập thuộc tính trong khi vẫn giữ cú pháp truy cập đơn giản (object.attribute thay vì object.get_attribute()).

### #38. Sự khác biệt giữa @staticmethod và @classmethod là gì?
**Mức độ:** `Junior`

@staticmethod định nghĩa một phương thức không có quyền truy cập vào instance (self) hoặc class (cls). Nó hoạt động như một hàm thông thường nhưng được liên kết logic với class. @classmethod nhận class làm đối số đầu tiên (cls) và có thể truy cập các thuộc tính class và tạo các instance mới. Classmethod thường được sử dụng làm factory method thay thế.

### #39. Đa hình (polymorphism) trong lập trình hướng đối tượng là gì?
**Mức độ:** `Junior`

Đa hình cho phép các class khác nhau được xử lý đồng nhất thông qua một interface chung. Trong Python, duck typing cho phép đa hình mà không cần kế thừa rõ ràng: nếu một object có các phương thức mong đợi, nó có thể được sử dụng. Điều này thúc đẩy tính linh hoạt và tái sử dụng code bằng cách tách hành vi khỏi triển khai cụ thể.

### #40. Duck typing trong Python là gì?
**Mức độ:** `Junior`

Duck typing là một triết lý Python: nếu một object đi như vịt và kêu như vịt, thì đó là vịt. Nói cách khác, tính tương thích của object được xác định bởi các phương thức và thuộc tính hiện có của nó, không phải bởi kiểu rõ ràng. Điều này cho phép tính linh hoạt lớn mà không cần kế thừa hình thức và tạo điều kiện thuận lợi cho đa hình động.

### #41. Làm thế nào để ghi đè (override) một phương thức class cha trong class con?
**Mức độ:** `Junior`

Để override một phương thức trong Python, chỉ cần định nghĩa một phương thức cùng tên trong class con. Python sử dụng phương thức từ class cụ thể nhất trong hệ thống phân cấp kế thừa. Để gọi phương thức cha trong khi thêm hành vi, sử dụng super().method_name() bên trong phương thức được override.

### #42. Mục đích của phương thức __len__ trong class Python là gì?
**Mức độ:** `Junior`

Phương thức __len__ cho phép hàm built-in len() hoạt động trên các instance của class. Nó phải trả về một số nguyên đại diện cho kích thước hoặc số phần tử của object. Phương thức đặc biệt này thường được triển khai cho các class container (collection, list tùy chỉnh) để cung cấp hành vi nhất quán với các kiểu Python gốc.

### #43. Lợi ích chính của việc sử dụng @classmethod làm factory method thay thế là gì?
**Mức độ:** `Junior`

Classmethod như là factory method cho phép tạo instance theo nhiều cách khác nhau với tên rõ ràng. Ví dụ, Date.from_string('2024-01-15') dễ đọc hơn Date(2024, 1, 15). Chúng cũng có thể trả về các instance của subclass, làm cho chúng tương thích với kế thừa khác với __init__ cổ điển.

### #44. Vai trò của đa kế thừa trong Python là gì và Python tuân theo thứ tự nào để giải quyết các phương thức?
**Mức độ:** `Junior`

Đa kế thừa cho phép một class kế thừa từ nhiều class cha. Python sử dụng MRO (Method Resolution Order), được tính bằng thuật toán C3, để xác định thứ tự tìm kiếm phương thức. MRO có thể được xem qua phương thức __mro__ hoặc mro(). Điều này đảm bảo thứ tự giải quyết nhất quán và có thể dự đoán được ngay cả với các hệ thống phân cấp phức tạp.

### #45. Khi nào nên sử dụng dataclass trong Python thay vì class truyền thống?
**Mức độ:** `Junior`

Dataclasses (module dataclasses, Python 3.7+) là lý tưởng cho các class chủ yếu dùng để lưu trữ dữ liệu. Decorator @dataclass tự động tạo __init__, __repr__, __eq__ và các phương thức khác. Điều này giảm boilerplate và cải thiện khả năng đọc. Đối với các class có nhiều logic nghiệp vụ, một class truyền thống vẫn được ưu tiên.
