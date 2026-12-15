# 02. Lập trình hướng đối tượng trong Ruby

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Làm thế nào để định nghĩa một class trong Ruby?
- **#27** (`Junior`) — Vai trò của phương thức initialize trong Ruby là gì?
- **#28** (`Junior`) — Sự khác biệt giữa attr_reader, attr_writer và attr_accessor là gì?
- **#29** (`Junior`) — Kế thừa class hoạt động như thế nào trong Ruby?
- **#30** (`Junior`) — Sự khác biệt giữa module và class trong Ruby là gì?
- **#31** (`Junior`) — Sự khác biệt giữa include và extend khi sử dụng một module là gì?
- **#32** (`Junior`) — Từ khóa self trong Ruby đại diện cho điều gì?
- **#33** (`Junior`) — Làm thế nào để định nghĩa một class method trong Ruby?
- **#34** (`Junior`) — Sự khác biệt giữa instance variable (@var) và class variable (@@var) là gì?
- **#35** (`Junior`) — Các phương thức private trong Ruby hoạt động như thế nào?
- **#36** (`Junior`) — Sự khác biệt giữa private và protected trong Ruby là gì?
- **#37** (`Junior`) — Vai trò của phương thức super trong Ruby là gì?
- **#38** (`Junior`) — Làm thế nào để tạo một mixin có thể tái sử dụng trong Ruby?
- **#39** (`Junior`) — Method Resolution Order (MRO) trong Ruby là gì?
- **#40** (`Junior`) — Sự khác biệt giữa include và prepend khi đưa vào một module là gì?
- **#41** (`Junior`) — Duck typing hoạt động như thế nào trong Ruby?
- **#42** (`Junior`) — Vai trò của method_missing trong Ruby là gì?
- **#43** (`Junior`) — Làm thế nào để định nghĩa một constant trong class Ruby và scope của nó là gì?
- **#44** (`Junior`) — Vai trò của included hook trong một module Ruby là gì?
- **#45** (`Junior`) — Làm thế nào để dùng define_method để tạo phương thức một cách động trong Ruby?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Làm thế nào để định nghĩa một class trong Ruby?
**Mức độ:** `Junior`

Trong Ruby, một class được định nghĩa bằng từ khóa class theo sau là tên class (theo quy ước viết CamelCase) và kết thúc bằng end. Phương thức initialize đóng vai trò là constructor và được gọi tự động khi tạo một instance mới với Class.new. Các biến instance (có tiền tố @) lưu trữ trạng thái của mỗi đối tượng.

### #27. Vai trò của phương thức initialize trong Ruby là gì?
**Mức độ:** `Junior`

Phương thức initialize là constructor trong Ruby. Nó được gọi tự động khi một đối tượng mới được tạo qua Class.new. Nó cho phép khởi tạo các biến instance và thiết lập trạng thái ban đầu của đối tượng. Khác với các ngôn ngữ khác, constructor không mang tên của class mà luôn được gọi là initialize.

### #28. Sự khác biệt giữa attr_reader, attr_writer và attr_accessor là gì?
**Mức độ:** `Junior`

Ba phương thức class này tự động tạo ra các accessor. attr_reader chỉ tạo getter (đọc), attr_writer chỉ tạo setter (ghi), và attr_accessor tạo cả hai cùng lúc. Điều này tránh phải viết thủ công các phương thức getter/setter lặp đi lặp lại, giúp mã ngắn gọn và dễ đọc hơn.

### #29. Kế thừa class hoạt động như thế nào trong Ruby?
**Mức độ:** `Junior`

Ruby sử dụng kế thừa đơn với toán tử <. Một class con kế thừa tất cả các phương thức và thuộc tính từ class cha của nó. Phương thức super cho phép gọi phương thức cùng tên trong class cha. Ruby không hỗ trợ kế thừa nhiều class, nhưng mixin thông qua module cung cấp một giải pháp thay thế linh hoạt.

### #30. Sự khác biệt giữa module và class trong Ruby là gì?
**Mức độ:** `Junior`

Một module không thể được khởi tạo và không hỗ trợ kế thừa, khác với class. Module chủ yếu dùng để nhóm các phương thức (namespace) và tạo các mixin có thể tái sử dụng qua include hoặc extend. Một class chỉ có thể kế thừa từ một class khác nhưng có thể include nhiều module, do đó cung cấp một dạng composition.

### #31. Sự khác biệt giữa include và extend khi sử dụng một module là gì?
**Mức độ:** `Junior`

include thêm các phương thức của module dưới dạng instance method, có thể truy cập trên các đối tượng của class. extend thêm các phương thức của module dưới dạng class method, có thể truy cập trực tiếp trên chính class. Sự phân biệt này cho phép lựa chọn liệu chức năng của module nên khả dụng ở cấp instance hay cấp class.

### #32. Từ khóa self trong Ruby đại diện cho điều gì?
**Mức độ:** `Junior`

self tham chiếu đến đối tượng hiện tại trong ngữ cảnh thực thi. Trong một instance method, self chỉ đến instance đó. Ở cấp class (bên ngoài các instance method), self chỉ đến chính class. self được dùng để định nghĩa class method (def self.method_name) và để loại bỏ sự nhập nhằng khi gọi setter.

### #33. Làm thế nào để định nghĩa một class method trong Ruby?
**Mức độ:** `Junior`

Một class method được định nghĩa bằng def self.method_name hoặc sử dụng cú pháp class << self. Các phương thức này được gọi trực tiếp trên class (ClassName.method_name) thay vì trên một instance. Chúng hữu ích cho factory method, các phương thức tiện ích hoặc quản lý dữ liệu ở cấp class.

### #34. Sự khác biệt giữa instance variable (@var) và class variable (@@var) là gì?
**Mức độ:** `Junior`

Một instance variable (@var) thuộc về một instance cụ thể và mỗi đối tượng có bản sao riêng. Một class variable (@@var) được chia sẻ giữa tất cả các instance của class và các subclass của nó. class variable có thể gây ra vấn đề trong kế thừa vì các thay đổi ảnh hưởng đến tất cả các class trong hệ thống phân cấp.

### #35. Các phương thức private trong Ruby hoạt động như thế nào?
**Mức độ:** `Junior`

Các phương thức private chỉ có thể được gọi với receiver ngầm định (self). Chúng không thể được gọi với receiver tường minh, kể cả self. Từ khóa private ảnh hưởng đến tất cả các phương thức được định nghĩa sau nó cho đến hết class hoặc cho đến một bộ điều chỉnh khả kiến khác (public, protected).

### #36. Sự khác biệt giữa private và protected trong Ruby là gì?
**Mức độ:** `Junior`

Khác với phương thức private, phương thức protected có thể được gọi bởi các instance khác của cùng class hoặc các lớp con của nó. Điều này cho phép, ví dụ, so sánh hai instance trong một phương thức bằng cách truy cập các thuộc tính protected của instance khác được truyền vào làm tham số.

### #37. Vai trò của phương thức super trong Ruby là gì?
**Mức độ:** `Junior`

super gọi phương thức cùng tên trong class cha hoặc module được include trước đó trong chuỗi ancestor. Khi không có đối số, super tự động truyền tất cả các đối số nhận được. Với cặp ngoặc rỗng super(), không có đối số nào được truyền. Phương thức này rất cần thiết để mở rộng hành vi được kế thừa thay vì thay thế hoàn toàn nó.

### #38. Làm thế nào để tạo một mixin có thể tái sử dụng trong Ruby?
**Mức độ:** `Junior`

Một mixin được tạo bằng cách định nghĩa một module chứa các phương thức, sau đó include nó vào các class cần dùng bằng include hoặc extend. Mixin cho phép chia sẻ hành vi giữa các class không liên quan qua kế thừa. Đây là một giải pháp thay thế mạnh mẽ cho đa kế thừa mà Ruby không hỗ trợ nguyên bản.

### #39. Method Resolution Order (MRO) trong Ruby là gì?
**Mức độ:** `Junior`

Ruby tìm kiếm đầu tiên trong class của object, sau đó trong các module được include (từ cuối lên đầu), tiếp theo trong class cha và các module của nó, đi lên đến BasicObject. Phương thức ancestors trả về toàn bộ chuỗi. prepend chèn một module trước class trong chuỗi này, khác với include vốn chèn nó vào sau.

### #40. Sự khác biệt giữa include và prepend khi đưa vào một module là gì?
**Mức độ:** `Junior`

include chèn module vào sau class trong chuỗi ancestor, nên các phương thức của class được ưu tiên. prepend chèn module vào trước class, nên các phương thức của module được ưu tiên và có thể bọc các phương thức của class. prepend hữu ích để tạo decorator hoặc chặn các lời gọi phương thức.

### #41. Duck typing hoạt động như thế nào trong Ruby?
**Mức độ:** `Junior`

duck typing nghĩa là Ruby không kiểm tra kiểu của một object mà kiểm tra liệu nó có phản hồi các phương thức được gọi hay không. Nếu một object triển khai các phương thức cần thiết, nó có thể được sử dụng bất kể class của nó. Phương thức respond_to? cho phép kiểm tra xem một object có phản hồi một phương thức hay không trước khi gọi nó.

### #42. Vai trò của method_missing trong Ruby là gì?
**Mức độ:** `Junior`

method_missing được gọi tự động khi một phương thức không tồn tại được gọi trên một object. Nó nhận tên phương thức và các đối số của nó, cho phép xử lý các lời gọi một cách động. Đây là một kỹ thuật metaprogramming mạnh mẽ được dùng trong DSL và proxy objects, nhưng nên dùng cẩn thận vì lý do hiệu năng.

### #43. Làm thế nào để định nghĩa một constant trong class Ruby và scope của nó là gì?
**Mức độ:** `Junior`

Một constant được định nghĩa với tên bắt đầu bằng chữ in hoa (quy ước: SCREAMING_SNAKE_CASE). Nó có thể được truy cập qua ClassName::CONSTANT_NAME. Constant không thực sự bất biến trong Ruby (có thể sửa đổi kèm warning). Chúng được kế thừa bởi các subclasses và có thể truy cập từ bên ngoài nếu là public.

### #44. Vai trò của included hook trong một module Ruby là gì?
**Mức độ:** `Junior`

Callback included được gọi tự động khi một module được include vào một class qua include. Nó nhận class đang include làm tham số, cho phép thực thi mã khởi tạo hoặc thêm class methods qua extend. Đây là một mẫu phổ biến cho các module cần thêm cả instance methods và class methods.

### #45. Làm thế nào để dùng define_method để tạo phương thức một cách động trong Ruby?
**Mức độ:** `Junior`

define_method là một class method tạo ra một instance method mới với tên đã cho. Block được truyền vào trở thành thân của phương thức. Kỹ thuật metaprogramming này cho phép tạo phương thức tức thời dựa trên dữ liệu hoặc các mẫu lặp lại, giảm trùng lặp mã.
