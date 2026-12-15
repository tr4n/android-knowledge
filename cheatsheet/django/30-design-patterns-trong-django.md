# 30. Design Patterns trong Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#629** (`Senior`) — Mục tiêu chính của Service Layer pattern trong một ứng dụng Django là gì?
- **#630** (`Senior`) — Repository Pattern trừu tượng hóa điều gì trong một ứng dụng Django?
- **#631** (`Senior`) — Nguyên tắc SOLID nào bị vi phạm khi một view của Django chứa cả việc xác thực, logic nghiệp vụ và gửi email?
- **#632** (`Senior`) — Factory Pattern thường được sử dụng như thế nào trong một ứng dụng Django?
- **#633** (`Senior`) — Lợi ích chính của Strategy Pattern khi triển khai các phương thức thanh toán khác nhau trong Django là gì?
- **#634** (`Senior`) — Nguyên tắc SOLID nào được tôn trọng khi sử dụng dependency injection để truyền một dịch vụ email vào một view của Django?
- **#635** (`Senior`) — Trong Clean Architecture áp dụng cho Django, logic nghiệp vụ nên được đặt ở đâu?
- **#636** (`Senior`) — Pattern Observer được triển khai gốc trong Django như thế nào?
- **#637** (`Senior`) — Nhược điểm chính của việc dùng pattern Active Record (model Django chuẩn) cho logic nghiệp vụ phức tạp là gì?
- **#638** (`Senior`) — Làm thế nào để triển khai pattern Decorator trong Python để thêm logging vào một hàm service của Django?
- **#639** (`Senior`) — Pattern nào đảm bảo rằng chỉ có một instance duy nhất của kết nối đến dịch vụ bên ngoài tồn tại trong ứng dụng Django?
- **#640** (`Senior`) — Pattern Command có thể được áp dụng cho các management command của Django như thế nào?
- **#641** (`Senior`) — Nguyên tắc SOLID nào biện minh cho việc tạo các interface cụ thể thay vì một interface nguyên khối cho một repository?
- **#642** (`Senior`) — Pattern Adapter hữu ích như thế nào khi tích hợp một thư viện bên thứ ba vào dự án Django?
- **#643** (`Senior`) — Lợi ích của việc sử dụng pattern Unit of Work với Django ORM cho các transaction phức tạp là gì?
- **#644** (`Senior`) — Làm thế nào để áp dụng Liskov Substitution Principle khi tạo các generic view tùy chỉnh?
- **#645** (`Senior`) — Nên sử dụng pattern nào để xây dựng các QuerySet phức tạp với các bộ lọc tùy chọn một cách dễ đọc?
- **#646** (`Senior`) — Tại sao pattern Facade lại hữu ích trong việc đơn giản hóa interface của một module Django phức tạp?
- **#647** (`Senior`) — Trong bối cảnh Domain-Driven Design với Django, Aggregate Root là gì?
- **#648** (`Senior`) — Pattern Template Method được sử dụng như thế nào trong Class-Based Views của Django?
- **#649** (`Senior`) — Cách tiếp cận nào tôn trọng Open/Closed Principle khi thêm các quy tắc validation mới vào một form Django?
- **#650** (`Senior`) — Pattern Proxy có thể được dùng như thế nào để triển khai lazy loading trong Django?
- **#651** (`Senior`) — Pattern DTO (Data Transfer Object) mang lại lợi thế gì trong một API Django REST Framework?
- **#652** (`Senior`) — Đâu là cách thực hành tốt nhất để tổ chức các service trong một kiến trúc Django quy mô lớn?

---

## Câu hỏi & Câu trả lời nhanh

### #629. Mục tiêu chính của Service Layer pattern trong một ứng dụng Django là gì?
**Mức độ:** `Senior`

Service Layer pattern đóng gói logic nghiệp vụ trong một lớp riêng biệt, tách khỏi view và model. Sự tách biệt này cải thiện khả năng kiểm thử vì logic có thể được kiểm thử độc lập, tạo điều kiện tái sử dụng mã giữa các view hoặc command khác nhau, và giữ cho view gọn nhẹ bằng cách ủy thác các thao tác phức tạp cho service. Điều này tôn trọng Single Responsibility Principle (SRP).

### #630. Repository Pattern trừu tượng hóa điều gì trong một ứng dụng Django?
**Mức độ:** `Senior`

Repository Pattern cung cấp một lớp trừu tượng giữa tầng nghiệp vụ và tầng truy cập dữ liệu. Nó đóng gói các truy vấn ORM của Django trong các phương thức rõ ràng, cho phép thay đổi nguồn dữ liệu dễ dàng mà không cần sửa đổi logic nghiệp vụ. Điều này cũng giúp việc kiểm thử đơn vị dễ dàng hơn bằng cách cho phép mock repository thay vì cơ sở dữ liệu thực tế.

### #631. Nguyên tắc SOLID nào bị vi phạm khi một view của Django chứa cả việc xác thực, logic nghiệp vụ và gửi email?
**Mức độ:** `Senior`

Single Responsibility Principle (SRP) phát biểu rằng một lớp hay một hàm chỉ nên có một lý do duy nhất để thay đổi. Một view xử lý việc xác thực, logic nghiệp vụ và gửi email có ít nhất ba trách nhiệm khác nhau. Bất kỳ thay đổi nào ở một trong các phần này đều buộc phải sửa đổi view, khiến mã trở nên dễ vỡ và khó bảo trì.

### #632. Factory Pattern thường được sử dụng như thế nào trong một ứng dụng Django?
**Mức độ:** `Senior`

Factory Pattern trong Django thường được dùng để tạo các instance đối tượng có logic khởi tạo phức tạp. Nó tập trung hóa việc tạo đối tượng, đặc biệt cho việc kiểm thử với các thư viện như Factory Boy, hoặc để tạo các instance model với giá trị mặc định được tính toán hay các quan hệ được cấu hình sẵn.

### #633. Lợi ích chính của Strategy Pattern khi triển khai các phương thức thanh toán khác nhau trong Django là gì?
**Mức độ:** `Senior`

Strategy Pattern cho phép định nghĩa một họ các thuật toán có thể hoán đổi cho nhau, được đóng gói trong các lớp riêng biệt. Đối với thanh toán, mỗi phương thức (Stripe, PayPal, chuyển khoản ngân hàng) trở thành một strategy riêng. Mã client có thể chuyển đổi strategy tại thời điểm chạy mà không cần sửa đổi logic của nó, do đó tôn trọng Open/Closed Principle.

### #634. Nguyên tắc SOLID nào được tôn trọng khi sử dụng dependency injection để truyền một dịch vụ email vào một view của Django?
**Mức độ:** `Senior`

Dependency Inversion Principle (DIP) phát biểu rằng các module cấp cao không nên phụ thuộc vào các module cấp thấp mà nên phụ thuộc vào các abstraction. Bằng cách inject một dịch vụ email thay vì khởi tạo trực tiếp một SMTP client, view phụ thuộc vào một giao diện trừu tượng. Điều này cho phép dễ dàng thay thế phần triển khai cho việc kiểm thử hoặc các môi trường khác nhau.

### #635. Trong Clean Architecture áp dụng cho Django, logic nghiệp vụ nên được đặt ở đâu?
**Mức độ:** `Senior`

Trong Clean Architecture, logic nghiệp vụ thuộc về lớp Domain (hoặc Use Cases/Interactors). Lớp này nằm ở trung tâm của kiến trúc và không phụ thuộc vào bất kỳ framework nào. View của Django và ORM được coi là các chi tiết hạ tầng phụ thuộc vào domain, chứ không phải ngược lại. Điều này đảm bảo logic nghiệp vụ luôn có thể kiểm thử và dễ dàng chuyển đổi.

### #636. Pattern Observer được triển khai gốc trong Django như thế nào?
**Mức độ:** `Senior`

Django triển khai pattern Observer thông qua hệ thống signal của nó. Các signal như pre_save, post_save, pre_delete cho phép receiver phản ứng với sự kiện mà bên phát không cần biết các bên đăng ký. Điều này tách rời các thành phần và cho phép thêm hành vi (logging, vô hiệu hóa cache) mà không sửa đổi mã hiện có.

### #637. Nhược điểm chính của việc dùng pattern Active Record (model Django chuẩn) cho logic nghiệp vụ phức tạp là gì?
**Mức độ:** `Senior`

Pattern Active Record của Django gắn kết chặt chẽ dữ liệu và logic lưu trữ. Đối với logic nghiệp vụ phức tạp, điều này vi phạm Single Responsibility Principle vì model xử lý đồng thời biểu diễn dữ liệu, kiểm tra hợp lệ, lưu trữ và logic nghiệp vụ. Điều này khiến việc kiểm thử đơn vị trở nên khó khăn vì thường cần đến cơ sở dữ liệu.

### #638. Làm thế nào để triển khai pattern Decorator trong Python để thêm logging vào một hàm service của Django?
**Mức độ:** `Senior`

Python cung cấp cú pháp gốc cho pattern Decorator thông qua các decorator. Một decorator là một hàm nhận một hàm làm đối số và trả về một hàm mới được bổ sung tính năng. Đối với logging, ta tạo một decorator ghi log trước và sau khi thực thi hàm gốc, mà không sửa đổi mã nguồn của nó.

### #639. Pattern nào đảm bảo rằng chỉ có một instance duy nhất của kết nối đến dịch vụ bên ngoài tồn tại trong ứng dụng Django?
**Mức độ:** `Senior`

Singleton Pattern đảm bảo một lớp chỉ có một instance duy nhất và cung cấp một điểm truy cập toàn cục đến nó. Đối với kết nối đến dịch vụ bên ngoài (Redis, API bên thứ ba), điều này tránh việc tạo nhiều kết nối tốn kém. Trong Python, có thể triển khai qua một module, metaclass hoặc class decorator.

### #640. Pattern Command có thể được áp dụng cho các management command của Django như thế nào?
**Mức độ:** `Senior`

Các management command của Django triển khai pattern Command một cách tự nhiên. Mỗi command đóng gói một hành động (phương thức handle), có thể được thực thi theo kiểu trì hoãn và chấp nhận các đối số. Pattern này tách rời việc gọi hành động khỏi việc thực thi, giúp dễ dàng tạo các script tự động, tác vụ theo lịch hoặc giao diện CLI.

### #641. Nguyên tắc SOLID nào biện minh cho việc tạo các interface cụ thể thay vì một interface nguyên khối cho một repository?
**Mức độ:** `Senior`

Interface Segregation Principle (ISP) nêu rằng không client nào nên bị buộc phải phụ thuộc vào các phương thức mà nó không sử dụng. Thay vì một repository với hàng chục phương thức (CRUD, tìm kiếm, tổng hợp), tốt hơn là tạo các interface cụ thể (ReadRepository, WriteRepository) mà client triển khai theo nhu cầu thực tế của họ.

### #642. Pattern Adapter hữu ích như thế nào khi tích hợp một thư viện bên thứ ba vào dự án Django?
**Mức độ:** `Senior`

Pattern Adapter chuyển đổi interface của một lớp thành một interface khác mà client mong đợi. Khi tích hợp một thư viện bên thứ ba, một adapter bao bọc thư viện và cung cấp một interface tuân theo quy ước của dự án. Điều này tách biệt mã nghiệp vụ khỏi các chi tiết triển khai của thư viện và giúp việc thay thế dễ dàng hơn.

### #643. Lợi ích của việc sử dụng pattern Unit of Work với Django ORM cho các transaction phức tạp là gì?
**Mức độ:** `Senior`

Pattern Unit of Work duy trì một danh sách các thay đổi cần thực hiện trên các đối tượng nghiệp vụ và điều phối việc lưu trữ chúng trong một transaction duy nhất. Với Django, điều này cho phép nhóm nhiều thao tác trên các model khác nhau trong một atomic block, đảm bảo tất cả các sửa đổi thành công hoặc thất bại cùng nhau (ACID).

### #644. Làm thế nào để áp dụng Liskov Substitution Principle khi tạo các generic view tùy chỉnh?
**Mức độ:** `Senior`

Liskov Substitution Principle (LSP) yêu cầu các lớp dẫn xuất có thể thay thế các lớp cơ sở của chúng mà không làm thay đổi hành vi đúng đắn của chương trình. Đối với các generic view Django, một view tùy chỉnh kế thừa ListView phải tôn trọng hợp đồng (trả về một context với object_list, phản hồi cùng các phương thức HTTP).

### #645. Nên sử dụng pattern nào để xây dựng các QuerySet phức tạp với các bộ lọc tùy chọn một cách dễ đọc?
**Mức độ:** `Senior`

Pattern Builder cho phép xây dựng các đối tượng phức tạp theo từng bước. Đối với QuerySet Django, một lớp Builder đóng gói quá trình xây dựng dần dần với các phương thức có thể nối chuỗi như with_category(), with_price_range(), active_only(). Điều này làm cho mã dễ đọc và dễ bảo trì hơn so với các điều kiện lồng nhau.

### #646. Tại sao pattern Facade lại hữu ích trong việc đơn giản hóa interface của một module Django phức tạp?
**Mức độ:** `Senior`

Pattern Facade cung cấp một interface đơn giản hóa cho một tập hợp các lớp hoặc hệ thống con phức tạp. Trong Django, một facade có thể đóng gói nhiều service, repository và tiện ích phía sau một API thống nhất. Client chỉ cần biết facade, giảm sự ràng buộc và đơn giản hóa việc sử dụng module.

### #647. Trong bối cảnh Domain-Driven Design với Django, Aggregate Root là gì?
**Mức độ:** `Senior`

Aggregate Root là thực thể chính của một aggregate, đảm bảo tính nhất quán của tất cả các thực thể liên quan. Trong Django, đó là model cha kiểm soát quyền truy cập vào các model con. Ví dụ, Order là Aggregate Root cho OrderItem. Mọi thay đổi đối với OrderItem đều thông qua Order để duy trì tính toàn vẹn nghiệp vụ.

### #648. Pattern Template Method được sử dụng như thế nào trong Class-Based Views của Django?
**Mức độ:** `Senior`

Pattern Template Method định nghĩa khung sườn của một thuật toán trong một phương thức, ủy thác một số bước cho các lớp con. Trong CBV của Django, phương thức dispatch() định nghĩa luồng (kiểm tra HTTP, gọi get/post), trong khi các hook như get_queryset(), get_context_data() có thể được ghi đè để tùy chỉnh hành vi.

### #649. Cách tiếp cận nào tôn trọng Open/Closed Principle khi thêm các quy tắc validation mới vào một form Django?
**Mức độ:** `Senior`

Open/Closed Principle nêu rằng mã nên mở để mở rộng nhưng đóng đối với việc sửa đổi. Đối với validation của Django, việc dùng một hệ thống validators có thể tiêm vào cho phép thêm các quy tắc mới mà không cần sửa đổi mã form hiện có. Mỗi validator là một lớp hoặc hàm độc lập.

### #650. Pattern Proxy có thể được dùng như thế nào để triển khai lazy loading trong Django?
**Mức độ:** `Senior`

Pattern Proxy cung cấp một đối tượng thay thế kiểm soát quyền truy cập vào một đối tượng thực. Đối với lazy loading, một proxy trì hoãn việc tải dữ liệu tốn kém cho đến lần sử dụng đầu tiên. Django dùng pattern này trong QuerySet (đánh giá lazy) và các quan hệ ForeignKey (tải khi truy cập). Một proxy tùy chỉnh có thể đóng gói các lời gọi API bên ngoài.

### #651. Pattern DTO (Data Transfer Object) mang lại lợi thế gì trong một API Django REST Framework?
**Mức độ:** `Senior`

Pattern DTO tạo ra các đối tượng riêng để chuyển dữ liệu giữa các tầng. Trong DRF, một DTO (thường được triển khai qua một Serializer chuyên dụng) tách cấu trúc model khỏi cách biểu diễn của API. Điều này bảo vệ khỏi rò rỉ dữ liệu nhạy cảm và cho phép sửa đổi API mà không ảnh hưởng đến các model.

### #652. Đâu là cách thực hành tốt nhất để tổ chức các service trong một kiến trúc Django quy mô lớn?
**Mức độ:** `Senior`

Trong một kiến trúc Django quy mô lớn, việc tổ chức các service theo miền nghiệp vụ (bounded contexts) thay vì theo loại kỹ thuật giúp cải thiện khả năng bảo trì. Mỗi miền (users, orders, payments) chứa các service, repository và DTO riêng của nó. Điều này giúp dễ hiểu mã, làm việc nhóm và khả năng tiến hóa sang microservices.
