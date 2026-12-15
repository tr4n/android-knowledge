# 25. Flutter Design Patterns

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#492** (`Senior`) — Pattern Singleton trong Dart/Flutter là gì?
- **#493** (`Senior`) — Làm thế nào để triển khai đúng một Singleton trong Dart bằng constructor factory?
- **#494** (`Senior`) — Nhược điểm chính của pattern Singleton trong một ứng dụng Flutter là gì?
- **#495** (`Senior`) — Pattern Factory trong lập trình hướng đối tượng là gì?
- **#496** (`Senior`) — Sự khác biệt giữa Factory Method và Abstract Factory trong Flutter là gì?
- **#497** (`Senior`) — Constructor factory của Dart khác với constructor thông thường như thế nào?
- **#498** (`Senior`) — Pattern Repository trong kiến trúc Flutter là gì?
- **#499** (`Senior`) — Lợi ích của pattern Repository đối với việc kiểm thử là gì?
- **#500** (`Senior`) — Dependency Injection (DI) trong Flutter là gì?
- **#501** (`Senior`) — Sự khác biệt giữa Constructor Injection và Setter Injection là gì?
- **#502** (`Senior`) — Pattern Service Locator là gì và nó khác Dependency Injection như thế nào?
- **#503** (`Senior`) — Vai trò của package GetIt trong Flutter là gì?
- **#504** (`Senior`) — Nguyên tắc SOLID 'S' (Single Responsibility Principle) có nghĩa là gì?
- **#505** (`Senior`) — Nguyên tắc SOLID 'O' (Open/Closed Principle) có nghĩa là gì?
- **#506** (`Senior`) — Nguyên tắc SOLID 'L' (Liskov Substitution Principle) có nghĩa là gì?
- **#507** (`Senior`) — Nguyên tắc SOLID 'I' (Interface Segregation Principle) có nghĩa là gì?
- **#508** (`Senior`) — Nguyên tắc SOLID 'D' (Dependency Inversion Principle) có nghĩa là gì?
- **#509** (`Senior`) — Làm thế nào để áp dụng pattern Repository với chiến lược cache-first trong Flutter?
- **#510** (`Senior`) — Lợi ích của việc dùng injectable với GetIt trong Flutter là gì?
- **#511** (`Senior`) — Pattern Builder là gì và khi nào dùng nó trong Flutter?
- **#512** (`Senior`) — Pattern Observer là gì và nó được dùng như thế nào trong Flutter?
- **#513** (`Senior`) — Tại sao nên ưu tiên composition hơn kế thừa trong Flutter?
- **#514** (`Senior`) — Pattern Adapter được dùng như thế nào trong kiến trúc Flutter?
- **#515** (`Senior`) — Đâu là thực hành tốt nhất để tổ chức các layer trong Clean Architecture của Flutter?

---

## Câu hỏi & Câu trả lời nhanh

### #492. Pattern Singleton trong Dart/Flutter là gì?
**Mức độ:** `Senior`

Singleton đảm bảo một class chỉ có một instance duy nhất và cung cấp điểm truy cập toàn cục đến instance đó. Trong Dart, nó thường được triển khai bằng constructor factory và một instance tĩnh private. Pattern này hữu ích cho các service dùng chung như cấu hình hoặc client API.

### #493. Làm thế nào để triển khai đúng một Singleton trong Dart bằng constructor factory?
**Mức độ:** `Senior`

Cách triển khai chuẩn sử dụng một instance tĩnh private _instance, một constructor private _internal(), và một constructor factory luôn trả về _instance. Cách tiếp cận này đảm bảo chỉ tồn tại một instance và an toàn về thread trong Dart nhờ event loop đơn luồng.

### #494. Nhược điểm chính của pattern Singleton trong một ứng dụng Flutter là gì?
**Mức độ:** `Senior`

Singleton tạo ra trạng thái toàn cục khiến việc kiểm thử đơn vị trở nên khó khăn vì khó mock hoặc thay thế instance. Nó cũng tạo ra sự ràng buộc chặt chẽ giữa các class và có thể che giấu các dependency thực sự, khiến mã khó bảo trì và khó refactor hơn.

### #495. Pattern Factory trong lập trình hướng đối tượng là gì?
**Mức độ:** `Senior`

Pattern Factory ủy thác việc tạo đối tượng cho một method hoặc class chuyên dụng thay vì dùng constructor trực tiếp. Điều này cho phép quyết định động loại đối tượng nào cần tạo, đóng gói logic tạo phức tạp và trả về các kiểu con dựa trên tham số được cung cấp.

### #496. Sự khác biệt giữa Factory Method và Abstract Factory trong Flutter là gì?
**Mức độ:** `Senior`

Factory Method định nghĩa một method để tạo một đối tượng nhưng để các lớp con quyết định kiểu cụ thể. Abstract Factory cung cấp một interface để tạo các họ đối tượng liên quan mà không chỉ định các lớp cụ thể của chúng. Abstract Factory thường dùng nhiều Factory Method.

### #497. Constructor factory của Dart khác với constructor thông thường như thế nào?
**Mức độ:** `Senior`

Một constructor factory không nhất thiết tạo instance mới: nó có thể trả về một instance hiện có, một instance trong cache, hoặc một instance của lớp con. Khác với constructor thông thường, nó không có quyền truy cập this và phải trả về instance một cách tường minh. Nó lý tưởng cho Singleton và caching.

### #498. Pattern Repository trong kiến trúc Flutter là gì?
**Mức độ:** `Senior`

Repository hoạt động như một lớp trừu tượng giữa tầng nghiệp vụ và các nguồn dữ liệu (API, cơ sở dữ liệu cục bộ, cache). Nó tập trung logic truy cập dữ liệu, ẩn chi tiết triển khai và cho phép dễ dàng chuyển đổi nguồn dữ liệu. ViewModel hoặc BLoC sử dụng Repository mà không cần biết nguồn gốc dữ liệu.

### #499. Lợi ích của pattern Repository đối với việc kiểm thử là gì?
**Mức độ:** `Senior`

Repository tạo điều kiện cho việc kiểm thử vì nó có thể dễ dàng được mock thông qua một interface. Các unit test của tầng nghiệp vụ không cần kết nối mạng hoặc cơ sở dữ liệu thực. Có thể tạo các lớp FakeRepository trả về dữ liệu test định nghĩa sẵn, giúp các test nhanh, đáng tin cậy và cô lập.

### #500. Dependency Injection (DI) trong Flutter là gì?
**Mức độ:** `Senior`

Dependency Injection là một kỹ thuật trong đó các dependency của một class được cung cấp từ bên ngoài thay vì được tạo bên trong. Điều này thúc đẩy sự tách rời, tạo điều kiện cho việc kiểm thử và cho phép thay đổi triển khai mà không cần sửa mã client. Trong Flutter, có thể dùng constructor, Provider, GetIt hoặc injectable.

### #501. Sự khác biệt giữa Constructor Injection và Setter Injection là gì?
**Mức độ:** `Senior`

Constructor Injection cung cấp các dependency thông qua constructor, đảm bảo đối tượng luôn ở trạng thái hợp lệ và các dependency là bất biến. Setter Injection sử dụng setter, cho phép thay đổi dependency sau khi tạo nhưng có nguy cơ trạng thái không hợp lệ nếu bị quên. Constructor Injection được ưa chuộng trong Flutter.

### #502. Pattern Service Locator là gì và nó khác Dependency Injection như thế nào?
**Mức độ:** `Senior`

Service Locator là một registry trung tâm nơi các class yêu cầu các dependency của chúng thay vì nhận chúng. GetIt là một ví dụ phổ biến trong Flutter. Khác với DI nơi các dependency là tường minh trong constructor, Service Locator ẩn chúng, khiến các dependency ít rõ ràng hơn nhưng linh hoạt hơn trong một số trường hợp.

### #503. Vai trò của package GetIt trong Flutter là gì?
**Mức độ:** `Senior`

GetIt là một Service Locator nhẹ và nhanh cho Flutter. Nó cho phép đăng ký các service (Singleton, Factory, Lazy Singleton) và lấy chúng ở bất kỳ đâu trong ứng dụng thông qua GetIt.instance. Khác với Provider, nó không phụ thuộc vào cây widget, nên có thể dùng trong các class không phải widget.

### #504. Nguyên tắc SOLID 'S' (Single Responsibility Principle) có nghĩa là gì?
**Mức độ:** `Senior`

Single Responsibility Principle nêu rằng một class chỉ nên có một lý do để thay đổi, nghĩa là một trách nhiệm duy nhất. Trong Flutter, điều này có nghĩa là tách logic UI khỏi service, tách validation khỏi các lệnh gọi API, v.v. Điều này cải thiện khả năng bảo trì, tái sử dụng và kiểm thử của mã.

### #505. Nguyên tắc SOLID 'O' (Open/Closed Principle) có nghĩa là gì?
**Mức độ:** `Senior`

Open/Closed Principle nêu rằng các class nên mở để mở rộng nhưng đóng để sửa đổi. Trong Flutter, hành vi có thể được mở rộng thông qua kế thừa, mixin hoặc composition mà không cần sửa đổi mã hiện có. Điều này cho phép thêm tính năng mà không có nguy cơ làm hỏng mã hiện có.

### #506. Nguyên tắc SOLID 'L' (Liskov Substitution Principle) có nghĩa là gì?
**Mức độ:** `Senior`

Liskov Substitution Principle nêu rằng các đối tượng của lớp dẫn xuất phải có thể thay thế các đối tượng của lớp cơ sở mà không làm thay đổi hành vi mong đợi. Trong Flutter, nếu một Repository trừu tượng định nghĩa một method, tất cả các triển khai cụ thể phải tôn trọng hợp đồng này để có thể thay thế cho nhau.

### #507. Nguyên tắc SOLID 'I' (Interface Segregation Principle) có nghĩa là gì?
**Mức độ:** `Senior`

Interface Segregation Principle nêu rằng không client nào nên phụ thuộc vào các method mà nó không dùng. Tốt hơn là có nhiều interface cụ thể hơn là một interface tổng quát. Trong Flutter, điều này có nghĩa là tạo các interface có mục tiêu (Readable, Writable) thay vì một interface Repository lớn.

### #508. Nguyên tắc SOLID 'D' (Dependency Inversion Principle) có nghĩa là gì?
**Mức độ:** `Senior`

Dependency Inversion Principle nêu rằng các module cấp cao không nên phụ thuộc vào các module cấp thấp, mà vào các lớp trừu tượng. Trong Flutter, một ViewModel không nên phụ thuộc trực tiếp vào ApiService mà vào một interface Repository. Điều này tạo điều kiện cho việc kiểm thử và cho phép thay đổi triển khai dễ dàng.

### #509. Làm thế nào để áp dụng pattern Repository với chiến lược cache-first trong Flutter?
**Mức độ:** `Senior`

Một chiến lược cache-first trong Repository trước tiên kiểm tra cache cục bộ, trả về dữ liệu nếu có, rồi cập nhật trong nền từ API. Nếu cache rỗng hoặc hết hạn, sẽ thực hiện lệnh gọi API rồi lưu cache. Điều này cải thiện hiệu suất cảm nhận và hỗ trợ chế độ offline.

### #510. Lợi ích của việc dùng injectable với GetIt trong Flutter là gì?
**Mức độ:** `Senior`

injectable là một trình tạo mã tự động hóa việc đăng ký service trong GetIt thông qua các annotation (@injectable, @singleton, @lazySingleton). Nó giảm boilerplate, ngăn lỗi đăng ký thủ công và tạo mã cấu hình. Điều này giúp việc quản lý dependency dễ bảo trì hơn trong các dự án lớn.

### #511. Pattern Builder là gì và khi nào dùng nó trong Flutter?
**Mức độ:** `Senior`

Pattern Builder cho phép xây dựng các đối tượng phức tạp từng bước, tách việc xây dựng khỏi biểu diễn. Trong Flutter, nó hữu ích để tạo các request HTTP có thể cấu hình, các đối tượng cấu hình phức tạp, hoặc các widget tùy chỉnh với nhiều tham số tùy chọn có thể nối chuỗi.

### #512. Pattern Observer là gì và nó được dùng như thế nào trong Flutter?
**Mức độ:** `Senior`

Pattern Observer định nghĩa một mối quan hệ một-nhiều trong đó các observer được tự động thông báo về các thay đổi của subject. Trong Flutter, ChangeNotifier với Provider sử dụng pattern này: các widget Consumer lắng nghe các thay đổi và tự động rebuild. Stream và BLoC cũng dùng pattern này.

### #513. Tại sao nên ưu tiên composition hơn kế thừa trong Flutter?
**Mức độ:** `Senior`

Composition cho phép kết hợp các hành vi thông qua các đối tượng được tổ hợp thay vì kế thừa lớp. Flutter ưu tiên composition vì các widget là bất biến và có thể tổ hợp. Điều này mang lại nhiều linh hoạt hơn, tránh các hệ thống phân cấp lớp sâu và tạo điều kiện tái sử dụng hành vi qua mixin hoặc injection.

### #514. Pattern Adapter được dùng như thế nào trong kiến trúc Flutter?
**Mức độ:** `Senior`

Adapter chuyển đổi interface của một class thành một interface khác mà client mong đợi. Trong Flutter, nó thường được dùng để chuyển đổi các phản hồi API (JSON) thành các domain model, hoặc để bọc các package bên thứ ba nhằm cô lập chúng khỏi phần còn lại của ứng dụng và tạo điều kiện thay thế trong tương lai.

### #515. Đâu là thực hành tốt nhất để tổ chức các layer trong Clean Architecture của Flutter?
**Mức độ:** `Senior`

Clean Architecture của Flutter được tổ chức thành 3 layer: Presentation (widget, BLoC/ViewModel), Domain (use case, entity, interface repository) và Data (triển khai repository, data source, DTO). Các dependency hướng vào trong (về Domain), vốn không phụ thuộc vào gì. Điều này đảm bảo khả năng kiểm thử và sự độc lập với framework.
