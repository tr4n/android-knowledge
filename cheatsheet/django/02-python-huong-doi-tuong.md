# 02. Python hướng đối tượng

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Class trong Python là gì?
- **#27** (`Junior`) — Vai trò của phương thức __init__ trong một class Python là gì?
- **#28** (`Junior`) — Sự khác biệt giữa thuộc tính class và thuộc tính instance là gì?
- **#29** (`Junior`) — Tham số self trong các phương thức của class Python dùng để làm gì?
- **#30** (`Junior`) — Làm thế nào để triển khai kế thừa đơn trong Python?
- **#31** (`Junior`) — Vai trò của hàm super() trong Python là gì?
- **#32** (`Junior`) — Đa hình (polymorphism) trong lập trình hướng đối tượng là gì?
- **#33** (`Junior`) — Sự khác biệt giữa __str__ và __repr__ là gì?
- **#34** (`Junior`) — dataclass trong Python là gì?
- **#35** (`Junior`) — Lợi ích của việc sử dụng decorator @property là gì?
- **#36** (`Junior`) — Làm thế nào để biến một thuộc tính thành riêng tư theo quy ước trong Python?
- **#37** (`Junior`) — MRO (Method Resolution Order) trong Python là gì?
- **#38** (`Junior`) — Sự khác biệt giữa class method (@classmethod) và static method (@staticmethod) là gì?
- **#39** (`Junior`) — Mục đích của phương thức đặc biệt __eq__ là gì?
- **#40** (`Junior`) — Làm thế nào để tạo một dataclass bất biến (frozen)?
- **#41** (`Junior`) — Abstract class là gì và làm thế nào để tạo một abstract class trong Python?
- **#42** (`Junior`) — Vai trò của phương thức __call__ trong một lớp là gì?
- **#43** (`Junior`) — Làm thế nào để sử dụng field() trong một dataclass để định nghĩa một giá trị mặc định khả biến?
- **#44** (`Junior`) — Duck typing là gì và nó áp dụng cho polymorphism trong Python như thế nào?
- **#45** (`Junior`) — Làm thế nào để triển khai một singleton trong Python bằng cách sử dụng __new__?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Class trong Python là gì?
**Mức độ:** `Junior`

Class là một bản thiết kế (blueprint) để tạo ra các đối tượng. Nó định nghĩa các thuộc tính (dữ liệu) và phương thức (hành vi) mà các đối tượng được tạo từ class này sẽ có. Trong Python, class được định nghĩa bằng từ khóa class và cho phép đóng gói dữ liệu cùng chức năng với nhau, thúc đẩy việc tái sử dụng và tổ chức mã nguồn.

### #27. Vai trò của phương thức __init__ trong một class Python là gì?
**Mức độ:** `Junior`

Phương thức __init__ là constructor của một class Python. Nó được gọi tự động khi tạo một instance mới. Vai trò chính của nó là khởi tạo các thuộc tính của instance với các giá trị được truyền vào dưới dạng tham số. Tham số đầu tiên luôn là self, tham chiếu đến instance đang được tạo.

### #28. Sự khác biệt giữa thuộc tính class và thuộc tính instance là gì?
**Mức độ:** `Junior`

Thuộc tính class được định nghĩa ở cấp độ class và được chia sẻ bởi tất cả các instance. Việc thay đổi thuộc tính này ảnh hưởng đến tất cả instance hiện có. Thuộc tính instance được định nghĩa trong __init__ với self và là duy nhất cho mỗi instance. Mỗi đối tượng có bản sao riêng của thuộc tính instance.

### #29. Tham số self trong các phương thức của class Python dùng để làm gì?
**Mức độ:** `Junior`

Tham số self là một tham chiếu đến instance hiện tại của class. Nó cho phép truy cập các thuộc tính và phương thức của đối tượng từ bên trong class. Mặc dù self là một quy ước đặt tên, việc sử dụng nó làm tham số đầu tiên của bất kỳ phương thức instance nào là bắt buộc để Python có thể liên kết phương thức với đối tượng.

### #30. Làm thế nào để triển khai kế thừa đơn trong Python?
**Mức độ:** `Junior`

Kế thừa trong Python được triển khai bằng cách chỉ định class cha trong dấu ngoặc đơn khi định nghĩa class con. Class con tự động kế thừa tất cả thuộc tính và phương thức từ class cha. Có thể override các phương thức và gọi phương thức cha bằng super().

### #31. Vai trò của hàm super() trong Python là gì?
**Mức độ:** `Junior`

Hàm super() cho phép gọi một phương thức từ class cha bên trong class con. Nó đặc biệt hữu ích để mở rộng hành vi của một phương thức được kế thừa mà không cần viết lại hoàn toàn. Trong __init__, super().__init__() gọi constructor của class cha để khởi tạo các thuộc tính kế thừa trước khi thêm các thuộc tính riêng của class con.

### #32. Đa hình (polymorphism) trong lập trình hướng đối tượng là gì?
**Mức độ:** `Junior`

Đa hình là khả năng của các đối tượng từ những class khác nhau phản hồi cùng một interface hoặc phương thức theo những cách khác nhau. Trong Python, điều này thể hiện qua duck typing: nếu một đối tượng có các phương thức cần thiết, nó có thể được sử dụng bất kể kiểu của nó. Điều này cho phép viết mã linh hoạt hoạt động với nhiều loại đối tượng khác nhau.

### #33. Sự khác biệt giữa __str__ và __repr__ là gì?
**Mức độ:** `Junior`

__str__ trả về biểu diễn dễ đọc cho con người của đối tượng, được dùng bởi print() và str(). __repr__ trả về biểu diễn kỹ thuật dành cho nhà phát triển, lý tưởng là có thể dùng để tái tạo đối tượng. Nếu __str__ không được định nghĩa, Python mặc định dùng __repr__. Quy ước là __repr__ nên rõ ràng không mơ hồ và __str__ nên dễ đọc.

### #34. dataclass trong Python là gì?
**Mức độ:** `Junior`

Một dataclass (từ Python 3.7) là một decorator tự động tạo ra các phương thức đặc biệt như __init__, __repr__ và __eq__ dựa trên chú thích kiểu của các thuộc tính. Nó giảm đáng kể mã boilerplate cho các lớp chủ yếu dùng để lưu trữ dữ liệu. Dataclass cũng hỗ trợ các tùy chọn như frozen=True để tạo các instance bất biến.

### #35. Lợi ích của việc sử dụng decorator @property là gì?
**Mức độ:** `Junior`

Decorator @property cho phép truy cập một phương thức như thể nó là một thuộc tính, đồng thời vẫn kiểm soát hành vi đọc. Kết hợp với @name.setter, nó cho phép triển khai getter và setter theo cách Pythonic, đóng gói logic xác thực hoặc tính toán trong khi vẫn duy trì cú pháp truy cập đơn giản và trực quan.

### #36. Làm thế nào để biến một thuộc tính thành riêng tư theo quy ước trong Python?
**Mức độ:** `Junior`

Trong Python, quy ước là thêm tiền tố gạch dưới vào thuộc tính (_attribute) để chỉ ra rằng nó là riêng tư và không nên được truy cập trực tiếp từ bên ngoài. Gạch dưới đôi (__attribute) kích hoạt name mangling, khiến việc truy cập khó hơn nhưng không phải là không thể. Python không bắt buộc đóng gói nghiêm ngặt, quy ước này dựa vào tính kỷ luật của nhà phát triển.

### #37. MRO (Method Resolution Order) trong Python là gì?
**Mức độ:** `Junior`

MRO định nghĩa thứ tự mà Python tìm kiếm các phương thức trong một cấu trúc phân cấp lớp khi đa kế thừa. Python sử dụng thuật toán C3 linearization để xác định thứ tự này. MRO của một lớp có thể được kiểm tra qua thuộc tính __mro__ hoặc phương thức mro(). Điều này đảm bảo hành vi có thể dự đoán được và tránh vấn đề kim cương.

### #38. Sự khác biệt giữa class method (@classmethod) và static method (@staticmethod) là gì?
**Mức độ:** `Junior`

Một class method nhận lớp (cls) làm đối số đầu tiên và có thể truy cập các thuộc tính lớp cũng như tạo các instance. Một static method không nhận self cũng không nhận cls và hoạt động như một hàm thông thường nằm trong lớp. Class method hữu ích cho factory method, static method cho các tiện ích độc lập với trạng thái của lớp.

### #39. Mục đích của phương thức đặc biệt __eq__ là gì?
**Mức độ:** `Junior`

Phương thức __eq__ định nghĩa hành vi của toán tử so sánh bằng (==) giữa hai đối tượng. Theo mặc định, Python so sánh danh tính (địa chỉ bộ nhớ) của các đối tượng. Bằng cách ghi đè __eq__, các đối tượng có thể được so sánh dựa trên các thuộc tính của chúng. Nên triển khai cả __hash__ nếu __eq__ được ghi đè, để cho phép sử dụng trong set và dictionary.

### #40. Làm thế nào để tạo một dataclass bất biến (frozen)?
**Mức độ:** `Junior`

Để tạo một dataclass bất biến, hãy thêm tham số frozen=True vào decorator @dataclass. Sau khi được tạo, mọi nỗ lực sửa đổi một thuộc tính sẽ gây ra ngoại lệ FrozenInstanceError. Điều này hữu ích để tạo các đối tượng phải giữ nguyên không đổi sau khi tạo, như các khóa dictionary hoặc các phần tử của set.

### #41. Abstract class là gì và làm thế nào để tạo một abstract class trong Python?
**Mức độ:** `Junior`

Abstract class là một lớp không thể được khởi tạo trực tiếp và có thể chứa các abstract method mà các lớp con phải triển khai. Trong Python, module abc được sử dụng với ABC làm lớp cha và decorator @abstractmethod. Điều này thực thi một hợp đồng: bất kỳ lớp con nào cũng phải triển khai các abstract method trước khi có thể được khởi tạo.

### #42. Vai trò của phương thức __call__ trong một lớp là gì?
**Mức độ:** `Junior`

Phương thức __call__ làm cho một instance của lớp có thể gọi được như một hàm. Khi __call__ được định nghĩa, cú pháp object() có thể được dùng để thực thi mã. Điều này hữu ích để tạo các đối tượng đóng gói hành vi có thể tái sử dụng, như các decorator dựa trên class hoặc các functor duy trì trạng thái giữa các lần gọi.

### #43. Làm thế nào để sử dụng field() trong một dataclass để định nghĩa một giá trị mặc định khả biến?
**Mức độ:** `Junior`

Để định nghĩa một giá trị mặc định khả biến (list, dictionary) trong một dataclass, hãy sử dụng field(default_factory=list) hoặc field(default_factory=dict). Nếu không, cùng một instance khả biến sẽ được chia sẻ giữa tất cả các instance, gây ra lỗi. Factory được gọi cho mỗi instance mới, đảm bảo một bản sao mới của giá trị mặc định.

### #44. Duck typing là gì và nó áp dụng cho polymorphism trong Python như thế nào?
**Mức độ:** `Junior`

Duck typing tuân theo nguyên tắc: nếu nó đi như vịt và kêu quạc quạc như vịt, thì nó là vịt. Trong Python, điều này có nghĩa là kiểu của một đối tượng ít quan trọng hơn các phương thức mà nó có. Nếu một đối tượng có các phương thức cần thiết, nó có thể được sử dụng bất kể lớp của nó. Điều này cho phép polymorphism linh hoạt mà không cần hệ thống phân cấp kế thừa nghiêm ngặt.

### #45. Làm thế nào để triển khai một singleton trong Python bằng cách sử dụng __new__?
**Mức độ:** `Junior`

Mẫu singleton đảm bảo chỉ có một instance của một lớp tồn tại. Trong Python, có thể ghi đè __new__ để kiểm soát việc tạo instance. Nếu một instance đã tồn tại (được lưu trong một thuộc tính lớp), __new__ trả về nó thay vì tạo một instance mới. Điều này đảm bảo tất cả các lệnh gọi hàm khởi tạo đều trả về cùng một instance duy nhất của lớp.
