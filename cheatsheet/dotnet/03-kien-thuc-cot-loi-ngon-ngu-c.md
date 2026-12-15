# 03. Kiến thức cốt lõi ngôn ngữ C#

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 15 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Cú pháp đúng để khai báo một biến nullable int trong C# là gì?
- **#47** (`Junior`) — Toán tử nào cho phép cung cấp giá trị mặc định nếu một biến nullable là null?
- **#48** (`Junior`) — Sự khác biệt giữa casting với '(Type)' và 'as' trong C# là gì?
- **#49** (`Junior`) — Làm thế nào để kiểm tra một biến nullable có giá trị trước khi sử dụng?
- **#50** (`Junior`) — Cú pháp để khai báo một lớp generic với ràng buộc kiểu là gì?
- **#51** (`Junior`) — Khi nào nên dùng ràng buộc 'where T : new()' cho một kiểu generic?
- **#52** (`Junior`) — Làm thế nào để định nghĩa một extension method trong C#?
- **#53** (`Junior`) — Sự khác biệt giữa List<T> và IEnumerable<T> trong một tham số phương thức là gì?
- **#54** (`Junior`) — Nên dùng ràng buộc generic nào để đảm bảo một kiểu triển khai một interface cụ thể?
- **#55** (`Junior`) — Sự khác biệt giữa 'is' và 'as' khi kiểm tra kiểu của một đối tượng là gì?
- **#56** (`Junior`) — Lợi thế của việc dùng extension method thay vì các lớp tiện ích static là gì?
- **#57** (`Junior`) — Attribute được dùng để làm gì trong C#?
- **#58** (`Junior`) — Làm thế nào để định nghĩa một attribute tùy chỉnh trong C#?
- **#59** (`Junior`) — Làm thế nào để dùng attribute [Flags] với một enum?
- **#60** (`Junior`) — Sự khác biệt giữa default(T) và new T() cho một kiểu generic là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Cú pháp đúng để khai báo một biến nullable int trong C# là gì?
**Mức độ:** `Junior`

Trong C#, một nullable type cho value types được khai báo bằng hậu tố '?' sau kiểu (int?, bool?, DateTime?). Điều này cho phép value types có giá trị null, điều vốn không thể theo mặc định. Nullable types hữu ích để biểu diễn sự vắng mặt của giá trị trong các tình huống database hoặc API.

### #47. Toán tử nào cho phép cung cấp giá trị mặc định nếu một biến nullable là null?
**Mức độ:** `Junior`

Toán tử null-coalescing '??' trả về giá trị bên trái nếu nó không null, ngược lại trả về giá trị bên phải. Toán tử này rất hữu ích để xử lý nullable types và tránh NullReferenceException. Cũng có toán tử '??=' cho phép gán có điều kiện được giới thiệu trong C# 8.

### #48. Sự khác biệt giữa casting với '(Type)' và 'as' trong C# là gì?
**Mức độ:** `Junior`

Phép cast '(Type)object' ném ra InvalidCastException nếu chuyển đổi thất bại, trong khi toán tử 'as' trả về null khi thất bại. Toán tử 'as' chỉ hoạt động với reference types và nullable value types. Dùng 'as' để tránh ngoại lệ trong các trường hợp null là một giá trị chấp nhận được.

### #49. Làm thế nào để kiểm tra một biến nullable có giá trị trước khi sử dụng?
**Mức độ:** `Junior`

Thuộc tính 'HasValue' trả về true nếu nullable type chứa một giá trị. Bạn cũng có thể truy cập giá trị qua thuộc tính 'Value', nhưng điều này ném ra InvalidOperationException nếu giá trị là null. Nên kiểm tra 'HasValue' trước khi truy cập 'Value', hoặc dùng pattern matching 'is not null'.

### #50. Cú pháp để khai báo một lớp generic với ràng buộc kiểu là gì?
**Mức độ:** `Junior`

Các ràng buộc generic dùng từ khóa 'where' theo sau là tham số kiểu và ràng buộc. Các ràng buộc phổ biến gồm 'class' (reference type), 'struct' (value type), 'new()' (constructor không tham số), và các kiểu cụ thể như interface. Ràng buộc cho phép sử dụng các thành viên đặc thù của kiểu trong code generic.

### #51. Khi nào nên dùng ràng buộc 'where T : new()' cho một kiểu generic?
**Mức độ:** `Junior`

Ràng buộc 'new()' đảm bảo kiểu T có một constructor public không tham số, cho phép khởi tạo bằng 'new T()' trong code generic. Ràng buộc này hữu ích cho các factory pattern hoặc repository generic cần tạo các thể hiện. Ràng buộc 'new()' phải luôn xuất hiện cuối cùng nếu dùng nhiều ràng buộc.

### #52. Làm thế nào để định nghĩa một extension method trong C#?
**Mức độ:** `Junior`

Một extension method là một phương thức static trong một lớp static, với tham số đầu tiên được đặt trước bởi từ khóa 'this'. Extension method cho phép thêm chức năng cho các kiểu hiện có mà không sửa đổi mã nguồn. Chúng được dùng rộng rãi trong LINQ và phải được định nghĩa trong một namespace có thể truy cập qua using.

### #53. Sự khác biệt giữa List<T> và IEnumerable<T> trong một tham số phương thức là gì?
**Mức độ:** `Junior`

IEnumerable<T> là một interface cơ sở cho các collection có thể lặp, linh hoạt hơn và phù hợp cho tham số vì nó chấp nhận mọi loại collection (List, Array, v.v.). List<T> là một triển khai cụ thể với các phương thức như Add hoặc Remove. Dùng IEnumerable<T> cho tham số thúc đẩy tính linh hoạt và tuân theo nguyên tắc phụ thuộc vào các trừu tượng.

### #54. Nên dùng ràng buộc generic nào để đảm bảo một kiểu triển khai một interface cụ thể?
**Mức độ:** `Junior`

Ràng buộc 'where T : IInterface' đảm bảo kiểu T triển khai interface được chỉ định. Điều này cho phép gọi các thành viên của interface trong code generic mà không cần cast. Có thể kết hợp nhiều ràng buộc interface bằng dấu phẩy, và C# 7.3 đã giới thiệu các ràng buộc Enum, Delegate và unmanaged để linh hoạt hơn.

### #55. Sự khác biệt giữa 'is' và 'as' khi kiểm tra kiểu của một đối tượng là gì?
**Mức độ:** `Junior`

Toán tử 'is' trả về một boolean cho biết đối tượng có thuộc kiểu được chỉ định hay không, mà không chuyển đổi. Toán tử 'as' thử chuyển đổi và trả về null khi thất bại. Từ C# 7, 'is' hỗ trợ pattern matching với khai báo biến, cho phép kiểm tra và cast trong một biểu thức duy nhất.

### #56. Lợi thế của việc dùng extension method thay vì các lớp tiện ích static là gì?
**Mức độ:** `Junior`

Extension method cung cấp cú pháp mượt mà và tự nhiên bằng cách tích hợp trực tiếp vào IntelliSense của kiểu được mở rộng. Khác với các lớp tiện ích yêu cầu gọi một phương thức static với tham số, extension cho phép code dễ đọc hơn và nhất quán với API hiện có. LINQ là ví dụ nổi tiếng nhất về extension method.

### #57. Attribute được dùng để làm gì trong C#?
**Mức độ:** `Junior`

Attribute là metadata khai báo được gắn vào các phần tử của code (class, method, property). Chúng cho phép thêm thông tin hành vi hoặc cấu hình mà không sửa đổi logic của code. Attribute được dùng rộng rãi cho serialization (JsonProperty), validation (Required), routing ([HttpGet]), testing ([Fact]) và reflection.

### #58. Làm thế nào để định nghĩa một attribute tùy chỉnh trong C#?
**Mức độ:** `Junior`

Một attribute tùy chỉnh kế thừa từ lớp Attribute và có thể định nghĩa các thuộc tính hoặc tham số constructor để lưu metadata. Attribute AttributeUsage chỉ định các mục tiêu hợp lệ (class, method, property, v.v.) và liệu attribute có thể được áp dụng nhiều lần hay không. Attribute được đọc qua reflection lúc runtime.

### #59. Làm thế nào để dùng attribute [Flags] với một enum?
**Mức độ:** `Junior`

Attribute [Flags] cho biết một enum biểu diễn một tập hợp các flag có thể kết hợp bằng các phép toán bitwise. Các giá trị phải là lũy thừa của 2 (1, 2, 4, 8, 16...) để cho phép kết hợp với toán tử OR. Điều này cho phép lưu nhiều giá trị trong một biến và kiểm tra chúng bằng HasFlag hoặc các phép toán bitwise.

### #60. Sự khác biệt giữa default(T) và new T() cho một kiểu generic là gì?
**Mức độ:** `Junior`

default(T) trả về giá trị mặc định của kiểu (null cho reference types, 0 cho int, false cho bool, v.v.) mà không cần ràng buộc. new T() yêu cầu ràng buộc 'where T : new()' và luôn tạo một thể hiện mới. Từ C# 7.1, bạn có thể dùng 'default' mà không cần chỉ định kiểu. default(T) hữu ích để khởi tạo các biến generic mà không biết kiểu cụ thể.
