# 23. Go Design Patterns

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#464** (`Senior`) — Lợi ích chính của pattern Functional Options trong Go là gì?
- **#465** (`Senior`) — Cách tiếp cận nào được khuyến nghị để triển khai pattern Singleton trong Go?
- **#466** (`Senior`) — Nguyên tắc SOLID nào khuyến khích việc sử dụng interface trong Go?
- **#467** (`Senior`) — Làm thế nào để triển khai pattern Factory trong Go một cách idiomatic?
- **#468** (`Senior`) — Vai trò chính của Adapter pattern là gì?
- **#469** (`Senior`) — Sự khác biệt chính giữa Decorator pattern và embedding trong Go là gì?
- **#470** (`Senior`) — Strategy pattern được triển khai một cách tự nhiên trong Go như thế nào?
- **#471** (`Senior`) — Pattern nào giúp việc xây dựng các đối tượng phức tạp theo từng bước trở nên dễ dàng?
- **#472** (`Senior`) — Quy ước idiomatic để đặt tên interface trong Go là gì?
- **#473** (`Senior`) — Nguyên tắc SOLID nào nói rằng một class chỉ nên có một lý do duy nhất để thay đổi?
- **#474** (`Senior`) — Best practice nào của Go khuyến nghị nhận vào interface và trả về kiểu cụ thể?
- **#475** (`Senior`) — Nguyên tắc Interface Segregation áp dụng một cách tự nhiên trong Go như thế nào?
- **#476** (`Senior`) — Trong Go, composition mang lại lợi thế chính nào so với inheritance?
- **#477** (`Senior`) — Trong pattern Functional Options, một hàm option thường trả về gì?
- **#478** (`Senior`) — Pattern nào cho phép thêm các chức năng mới một cách động vào một đối tượng mà không sửa đổi cấu trúc của nó?
- **#479** (`Senior`) — Tại sao nguyên tắc Open/Closed được hỗ trợ bởi interfaces trong Go?
- **#480** (`Senior`) — Pattern nào thường được dùng để quản lý tài nguyên với việc dọn dẹp tự động trong Go?
- **#481** (`Senior`) — Làm thế nào để triển khai nguyên tắc Liskov Substitution với interface trong Go?
- **#482** (`Senior`) — Pattern Singleton có thể có nhược điểm gì trong ngữ cảnh đồng thời?
- **#483** (`Senior`) — Sự khác biệt giữa pattern Factory Method và Abstract Factory là gì?
- **#484** (`Senior`) — Làm thế nào để xử lý lỗi trong pattern Functional Options?
- **#485** (`Senior`) — Pattern nào cho phép xử lý các đối tượng riêng lẻ và các tổ hợp đối tượng một cách thống nhất?
- **#486** (`Senior`) — Khi nào nên ưu tiên pattern Builder hơn pattern Functional Options?
- **#487** (`Senior`) — Sự kết hợp các pattern nào thường được dùng để tạo HTTP middleware trong Go?

---

## Câu hỏi & Câu trả lời nhanh

### #464. Lợi ích chính của pattern Functional Options trong Go là gì?
**Mức độ:** `Senior`

Pattern Functional Options cho phép tạo các API có thể cấu hình với các tham số tùy chọn mà không cần overload constructor. Nó tránh việc có nhiều constructor với các signature khác nhau và cung cấp một API dễ mở rộng và dễ đọc. Pattern này mang tính idiomatic trong Go vì nó tận dụng first-class function và tránh các giá trị mặc định mơ hồ.

### #465. Cách tiếp cận nào được khuyến nghị để triển khai pattern Singleton trong Go?
**Mức độ:** `Senior`

Trong Go, pattern Singleton lý tưởng được triển khai bằng sync.Once, đảm bảo khởi tạo thread-safe và lazy initialization. Cách tiếp cận này tránh các mutex thủ công và double-checked locking vốn dễ gây lỗi. sync.Once đảm bảo một hàm chỉ được thực thi một lần ngay cả khi có nhiều goroutine chạy đồng thời.

### #466. Nguyên tắc SOLID nào khuyến khích việc sử dụng interface trong Go?
**Mức độ:** `Senior`

Nguyên tắc Dependency Inversion phát biểu rằng các module cấp cao không nên phụ thuộc vào các module cấp thấp, mà phụ thuộc vào các trừu tượng (interface). Trong Go, điều này thể hiện qua việc nhận interface và trả về các kiểu cụ thể. Nguyên tắc này tạo điều kiện thuận lợi cho việc kiểm thử (mocking), giảm sự phụ thuộc và khả năng bảo trì mã.

### #467. Làm thế nào để triển khai pattern Factory trong Go một cách idiomatic?
**Mức độ:** `Senior`

Trong Go, pattern Factory thường được triển khai thông qua một hàm constructor (theo quy ước NewXxx) trả về một interface thay vì một kiểu cụ thể. Điều này cho phép ẩn các chi tiết triển khai và tạo điều kiện thay thế các triển khai. Factory cũng có thể xử lý logic tạo phức tạp (khởi tạo, kiểm tra hợp lệ, cấu hình).

### #468. Vai trò chính của Adapter pattern là gì?
**Mức độ:** `Senior`

Adapter pattern cho phép các interface không tương thích hoạt động cùng nhau bằng cách tạo ra một lớp thích ứng. Nó hữu ích để tích hợp mã legacy, thư viện bên thứ ba hoặc API bên ngoài không khớp với interface mong đợi. Adapter triển khai interface đích và ủy thác các lời gọi đến adaptee, chuyển đổi dữ liệu nếu cần.

### #469. Sự khác biệt chính giữa Decorator pattern và embedding trong Go là gì?
**Mức độ:** `Senior`

Decorator pattern sử dụng composition thông qua một interface để thêm hành vi một cách động tại runtime, trong khi embedding là composition cấu trúc được định nghĩa tại compile time. Decorator cho phép thay đổi hành vi tại runtime và kết hợp chúng một cách tự do, trong khi embedding là tĩnh và tự động (method promotion).

### #470. Strategy pattern được triển khai một cách tự nhiên trong Go như thế nào?
**Mức độ:** `Senior`

Trong Go, Strategy pattern được triển khai thông qua các interface định nghĩa hành vi cần thay đổi. Các strategy cụ thể triển khai interface này và có thể được tiêm vào tại runtime. Go ưa chuộng các interface nhỏ (thường chỉ một phương thức), điều này khiến Strategy pattern trở nên rất tự nhiên và đúng phong cách, ví dụ với io.Reader, io.Writer.

### #471. Pattern nào giúp việc xây dựng các đối tượng phức tạp theo từng bước trở nên dễ dàng?
**Mức độ:** `Senior`

Builder pattern cho phép xây dựng các đối tượng phức tạp theo từng bước bằng cách tách quá trình xây dựng khỏi biểu diễn cuối cùng. Trong Go, nó thường được triển khai với một phương thức Build() cuối cùng và các phương thức có thể nối chuỗi (fluent API). Pattern này hữu ích cho các đối tượng có nhiều trường tùy chọn hoặc các xác thực phức tạp trong quá trình xây dựng.

### #472. Quy ước idiomatic để đặt tên interface trong Go là gì?
**Mức độ:** `Senior`

Trong Go, interface một phương thức được đặt tên với hậu tố -er (Reader, Writer, Closer). Quy ước này giúp mã dễ đọc và dễ dự đoán hơn. Đối với interface có nhiều phương thức, người ta dùng tên mô tả mà không có hậu tố cụ thể. Go ưu tiên các interface nhỏ, có thể kết hợp hơn là các interface lớn, nguyên khối.

### #473. Nguyên tắc SOLID nào nói rằng một class chỉ nên có một lý do duy nhất để thay đổi?
**Mức độ:** `Senior`

Nguyên tắc Single Responsibility nói rằng một class hoặc package chỉ nên có một lý do duy nhất để thay đổi, tức là một trách nhiệm duy nhất. Trong Go, điều này thể hiện qua các package tập trung, struct có trách nhiệm rõ ràng và interface tối thiểu. Nguyên tắc này cải thiện khả năng bảo trì và giúp việc kiểm thử đơn vị dễ dàng hơn.

### #474. Best practice nào của Go khuyến nghị nhận vào interface và trả về kiểu cụ thể?
**Mức độ:** `Senior`

Best practice này giúp dễ kiểm thử (mocking), giảm liên kết và tăng tính linh hoạt. Việc nhận vào interface cho phép bên gọi cung cấp các triển khai khác nhau (bao gồm cả mock cho việc kiểm thử). Việc trả về kiểu cụ thể tránh các cấp phát heap không cần thiết và cho phép bên gọi truy cập tất cả phương thức có sẵn mà không cần type assertion.

### #475. Nguyên tắc Interface Segregation áp dụng một cách tự nhiên trong Go như thế nào?
**Mức độ:** `Senior`

Go tự nhiên ưu tiên các interface nhỏ (thường là một phương thức) hơn là các interface lớn, nguyên khối. Điều này phù hợp với nguyên tắc Interface Segregation, vốn nói rằng client không nên phụ thuộc vào các phương thức mà chúng không dùng. Các interface nhỏ linh hoạt hơn, dễ triển khai và kiểm thử hơn.

### #476. Trong Go, composition mang lại lợi thế chính nào so với inheritance?
**Mức độ:** `Senior`

Composition mang lại sự linh hoạt hơn và tránh các vấn đề của hệ thống phân cấp phức tạp. Trong Go, sự vắng mặt của inheritance khuyến khích composition thông qua embedding và interfaces. Composition cho phép thay đổi hành vi tại runtime, giúp việc kiểm thử (dependency injection) dễ dàng hơn và tránh sự ràng buộc chặt chẽ giữa các kiểu. Go tuân theo nguyên tắc composition over inheritance.

### #477. Trong pattern Functional Options, một hàm option thường trả về gì?
**Mức độ:** `Senior`

Một hàm option thường trả về một hàm nhận một con trỏ tới cấu trúc cần cấu hình và có thể trả về một error. Kiểu của nó thường là type Option func(*Config) error. Một số triển khai chỉ đơn giản trả về func(*Config) không có error cho các trường hợp đơn giản. Pattern này cho phép xác thực các option khi áp dụng chúng.

### #478. Pattern nào cho phép thêm các chức năng mới một cách động vào một đối tượng mà không sửa đổi cấu trúc của nó?
**Mức độ:** `Senior`

Pattern Decorator bao bọc một đối tượng trong một hoặc nhiều decorator triển khai cùng interface và thêm các hành vi. Mỗi decorator ủy quyền các lời gọi cho đối tượng được bao bọc trong khi thêm logic riêng của nó trước hoặc sau. Pattern này hữu ích cho logging, xác thực, caching, v.v.

### #479. Tại sao nguyên tắc Open/Closed được hỗ trợ bởi interfaces trong Go?
**Mức độ:** `Senior`

Interfaces cho phép mở rộng hành vi bằng cách tạo các triển khai mới mà không sửa đổi mã hiện có. Mã trở nên mở để mở rộng (các triển khai mới) nhưng đóng đối với sửa đổi (không cần thay đổi mã hiện có). Trong Go, interfaces ngầm định càng hỗ trợ nguyên tắc này hơn vì ta có thể tạo interfaces cho mã hiện có mà không cần sửa đổi nó.

### #480. Pattern nào thường được dùng để quản lý tài nguyên với việc dọn dẹp tự động trong Go?
**Mức độ:** `Senior`

defer pattern mang tính đặc trưng trong Go để dọn dẹp tài nguyên tự động. Chúng ta thường gọi defer file.Close() hoặc defer mu.Unlock() ngay sau khi chiếm dụng tài nguyên. Mặc dù defer không phải là một pattern GoF cổ điển, nó là một thực hành thiết yếu trong Go thay thế cho try-finally của các ngôn ngữ khác.

### #481. Làm thế nào để triển khai nguyên tắc Liskov Substitution với interface trong Go?
**Mức độ:** `Senior`

Nguyên tắc Liskov Substitution phát biểu rằng các triển khai của một interface phải có thể thay thế cho nhau mà không làm thay đổi hành vi đúng đắn của chương trình. Trong Go, điều này có nghĩa là tất cả các triển khai phải tôn trọng hợp đồng ngầm định của interface (điều kiện tiên quyết, điều kiện hậu nghiệm, bất biến). Các interface ngầm định của Go tạo thuận lợi cho nguyên tắc này nhưng trách nhiệm thuộc về lập trình viên.

### #482. Pattern Singleton có thể có nhược điểm gì trong ngữ cảnh đồng thời?
**Mức độ:** `Senior`

Singleton có thể trở thành điểm nghẽn nếu nhiều goroutine truy cập đồng thời bằng mutex. Nó cũng đưa vào trạng thái toàn cục được chia sẻ, làm phức tạp việc kiểm thử (khó mocking, khó reset). Tốt hơn nên dùng dependency injection để chia sẻ instance thay vì một Singleton toàn cục.

### #483. Sự khác biệt giữa pattern Factory Method và Abstract Factory là gì?
**Mức độ:** `Senior`

Factory Method tạo ra một kiểu sản phẩm duy nhất thông qua một phương thức ảo có thể định nghĩa lại, trong khi Abstract Factory tạo ra các họ sản phẩm liên quan. Trong Go, Factory Method tương ứng với một hàm NewXxx, còn Abstract Factory tương ứng với một interface có nhiều phương thức tạo. Abstract Factory hữu ích khi cần tạo các nhóm đối tượng nhất quán cùng nhau.

### #484. Làm thế nào để xử lý lỗi trong pattern Functional Options?
**Mức độ:** `Senior`

Có hai cách tiếp cận: hoặc các option function trả về một error (type Option func(*Config) error) được kiểm tra khi áp dụng, hoặc chúng panic khi gặp lỗi (cho các lỗi lập trình). Cách tiếp cận dùng error linh hoạt hơn và dễ kiểm thử hơn. Constructor tích lũy các lỗi và trả về chúng ở cuối.

### #485. Pattern nào cho phép xử lý các đối tượng riêng lẻ và các tổ hợp đối tượng một cách thống nhất?
**Mức độ:** `Senior`

Pattern Composite tổ chức các đối tượng thành cấu trúc cây để biểu diễn các phân cấp bộ phận-toàn thể. Lá (đối tượng đơn giản) và composite (vùng chứa) cùng triển khai một interface, cho phép client xử lý chúng một cách thống nhất. Pattern này hữu ích cho các cấu trúc đệ quy như hệ thống tập tin, UI tổ hợp, v.v.

### #486. Khi nào nên ưu tiên pattern Builder hơn pattern Functional Options?
**Mức độ:** `Senior`

Pattern Builder phù hợp hơn khi việc xây dựng đòi hỏi kiểm tra phức tạp ở mỗi bước, một thứ tự gọi cụ thể, hoặc tạo các đối tượng bất biến với nhiều trường bắt buộc. Functional Options đơn giản hơn cho các cấu hình tùy chọn không áp đặt thứ tự. Builder mang lại nhiều quyền kiểm soát hơn nhưng dài dòng hơn.

### #487. Sự kết hợp các pattern nào thường được dùng để tạo HTTP middleware trong Go?
**Mức độ:** `Senior`

Các HTTP middleware trong Go kết hợp pattern Decorator (bọc một handler trong handler khác) và Chain of Responsibility (xâu chuỗi nhiều middleware). Mỗi middleware triển khai http.Handler hoặc trả về một hàm bọc handler tiếp theo. Cách tiếp cận này cho phép thêm logging, xác thực, CORS, v.v. theo cách có thể kết hợp và tái sử dụng.
