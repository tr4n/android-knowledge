# 02. Kiến thức cơ bản về ngôn ngữ Dart

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 15 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Mixin trong Dart là gì?
- **#27** (`Junior`) — Sự khác biệt giữa lớp trừu tượng và interface trong Dart là gì?
- **#28** (`Junior`) — Làm thế nào để tạo một extension method trong Dart?
- **#29** (`Junior`) — Vai trò của từ khóa async trong một hàm Dart là gì?
- **#30** (`Junior`) — Sự khác biệt giữa Future và Stream trong Dart là gì?
- **#31** (`Junior`) — Làm thế nào để định nghĩa một tham số generic trong một lớp Dart?
- **#32** (`Junior`) — Làm thế nào để xử lý lỗi trong một hàm async trong Dart?
- **#33** (`Junior`) — Lợi ích của việc sử dụng factory constructor trong Dart là gì?
- **#34** (`Junior`) — Làm thế nào để lắng nghe các sự kiện từ một Stream trong Dart?
- **#35** (`Junior`) — Đặc điểm của từ khóa late trong Dart là gì?
- **#36** (`Junior`) — Làm thế nào để tạo một StreamController trong Dart?
- **#37** (`Junior`) — Sự khác biệt giữa extends và with đối với mixin là gì?
- **#38** (`Junior`) — Làm thế nào để ràng buộc một kiểu generic vào một kiểu cụ thể trong Dart?
- **#39** (`Junior`) — Vai trò của async* và yield trong một hàm Dart là gì?
- **#40** (`Junior`) — Làm thế nào để ném và truyền một ngoại lệ tùy chỉnh trong Dart?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Mixin trong Dart là gì?
**Mức độ:** `Junior`

Mixin là một cách để tái sử dụng mã trên nhiều phân cấp lớp mà không cần sử dụng kế thừa truyền thống. Khác với kế thừa đơn vốn giới hạn ở một lớp cha duy nhất, mixin cho phép kết hợp nhiều hành vi vào một lớp bằng từ khóa with. Điều này thúc đẩy một kiến trúc linh hoạt hơn và tránh được các vấn đề của kế thừa đa.

### #27. Sự khác biệt giữa lớp trừu tượng và interface trong Dart là gì?
**Mức độ:** `Junior`

Trong Dart, bất kỳ lớp nào cũng có thể đóng vai trò là interface bằng từ khóa implements. Khác biệt chính là lớp trừu tượng có thể chứa các triển khai phương thức mà lớp con kế thừa, trong khi interface (qua implements) buộc lớp phải triển khai lại tất cả phương thức. Dùng extends để kế thừa hành vi và implements để đảm bảo một hợp đồng.

### #28. Làm thế nào để tạo một extension method trong Dart?
**Mức độ:** `Junior`

Extension method cho phép thêm chức năng vào các kiểu hiện có mà không cần sửa đổi mã nguồn của chúng. Cú pháp sử dụng từ khóa extension theo sau là một tên tùy chọn, rồi on TênKiểu để chỉ định kiểu được mở rộng. Tính năng này đặc biệt hữu ích để làm phong phú các lớp thư viện bên thứ ba hoặc các kiểu native như String hay List.

### #29. Vai trò của từ khóa async trong một hàm Dart là gì?
**Mức độ:** `Junior`

Từ khóa async đánh dấu một hàm là bất đồng bộ, cho phép sử dụng await bên trong để chờ các thao tác Future. Một hàm async tự động trả về một Future, ngay cả khi thân hàm không chứa câu lệnh return rõ ràng. Điều này đơn giản hóa việc viết mã bất đồng bộ bằng cách tránh các callback lồng nhau và chuỗi gọi then.

### #30. Sự khác biệt giữa Future và Stream trong Dart là gì?
**Mức độ:** `Junior`

Một Future biểu diễn một giá trị duy nhất sẽ có trong tương lai, chẳng hạn như kết quả của một yêu cầu HTTP. Một Stream cho phép nhận một chuỗi giá trị theo thời gian, chẳng hạn như sự kiện người dùng hoặc dữ liệu thời gian thực. Stream được lắng nghe bằng listen() hoặc StreamBuilder, trong khi Future được chờ bằng await.

### #31. Làm thế nào để định nghĩa một tham số generic trong một lớp Dart?
**Mức độ:** `Junior`

Generic cho phép tạo các lớp và hàm có thể tái sử dụng với các kiểu khác nhau. Một tham số kiểu được khai báo trong dấu ngoặc nhọn sau tên lớp. Kiểu có thể được ràng buộc bằng extends để giới hạn các kiểu được chấp nhận. Ví dụ, một danh sách của T có thể là List<String> hoặc List<int> tùy theo cách khởi tạo.

### #32. Làm thế nào để xử lý lỗi trong một hàm async trong Dart?
**Mức độ:** `Junior`

Trong một hàm async, try-catch được dùng để bắt các ngoại lệ do các thao tác await ném ra. Khối catch nhận ngoại lệ và cho phép xử lý nó mà không làm ứng dụng bị sập. Finally cũng có thể được dùng để thực thi mã dọn dẹp. Đối với Future không có async, dùng catchError() hoặc onError trong then().

### #33. Lợi ích của việc sử dụng factory constructor trong Dart là gì?
**Mức độ:** `Junior`

Một factory constructor cung cấp nhiều quyền kiểm soát hơn đối với việc tạo instance. Nó có thể trả về một instance hiện có từ cache, một lớp con, hoặc quyết định việc tạo dựa trên các điều kiện nhất định. Khác với constructor tiêu chuẩn luôn tạo một instance mới, factory cho phép triển khai các mẫu như Singleton hoặc mẫu Factory.

### #34. Làm thế nào để lắng nghe các sự kiện từ một Stream trong Dart?
**Mức độ:** `Junior`

Phương thức listen() cho phép đăng ký một Stream và nhận các sự kiện của nó. Nó chấp nhận các callback cho dữ liệu, lỗi và sự hoàn tất của Stream. Đối với widget Flutter, StreamBuilder được ưu tiên vì nó tự động quản lý việc đăng ký và hủy đăng ký. await for cũng có thể được dùng để lặp qua một Stream trong một hàm async.

### #35. Đặc điểm của từ khóa late trong Dart là gì?
**Mức độ:** `Junior`

Từ khóa late cho phép khai báo một biến non-nullable sẽ được khởi tạo sau, sau khi khai báo nó. Điều này khác với biến nullable vì late đảm bảo biến sẽ có giá trị khi được sử dụng. Nếu một biến late được truy cập trước khi khởi tạo, một LateInitializationError sẽ được ném ra tại runtime.

### #36. Làm thế nào để tạo một StreamController trong Dart?
**Mức độ:** `Junior`

StreamController cho phép tạo một Stream tùy chỉnh và thêm sự kiện thủ công qua sink.add() hoặc add(). Theo mặc định, một StreamController là single-subscription (chỉ một listener). Để cho phép nhiều listener, dùng StreamController.broadcast(). Điều quan trọng là đóng controller bằng close() để tránh rò rỉ bộ nhớ.

### #37. Sự khác biệt giữa extends và with đối với mixin là gì?
**Mức độ:** `Junior`

Từ khóa extends tạo ra mối quan hệ kế thừa cổ điển với một lớp cha duy nhất, kế thừa hành vi và trạng thái của nó. Từ khóa with áp dụng một hoặc nhiều mixin để thêm chức năng mà không có mối quan hệ kế thừa. Cả hai có thể kết hợp: một lớp có thể extends một lớp cha và with nhiều mixin cùng lúc.

### #38. Làm thế nào để ràng buộc một kiểu generic vào một kiểu cụ thể trong Dart?
**Mức độ:** `Junior`

Sử dụng extends sau tham số kiểu để giới hạn các kiểu được chấp nhận. Ví dụ, T extends Comparable chỉ cho phép các kiểu triển khai Comparable. Điều này đảm bảo rằng các phương thức của kiểu bị ràng buộc có sẵn và cho phép trình biên dịch xác minh các lời gọi phương thức tại thời điểm biên dịch thay vì runtime.

### #39. Vai trò của async* và yield trong một hàm Dart là gì?
**Mức độ:** `Junior`

Một hàm được đánh dấu async* (có dấu sao) trả về một Stream thay vì một Future. Từ khóa yield cho phép phát ra các giá trị từng cái một vào Stream này, trong khi yield* ủy quyền cho một Stream hoặc Iterable khác. Điều này đơn giản hóa việc tạo Stream tùy chỉnh mà không phải quản lý StreamController một cách thủ công.

### #40. Làm thế nào để ném và truyền một ngoại lệ tùy chỉnh trong Dart?
**Mức độ:** `Junior`

Sử dụng từ khóa throw theo sau là một đối tượng ngoại lệ để ném ra một ngoại lệ. Để tạo một ngoại lệ tùy chỉnh, bạn có thể triển khai interface Exception hoặc mở rộng Exception/Error. Ngoại lệ truyền lên call stack cho đến khi được bắt bởi một try-catch. Nếu không được bắt, nó kết thúc chương trình hoặc được framework xử lý.
