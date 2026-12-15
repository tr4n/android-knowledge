# 25. iOS Design Patterns

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#488** (`Senior`) — Pattern nào đảm bảo chỉ có một instance duy nhất của một class trong toàn bộ ứng dụng?
- **#489** (`Senior`) — Pattern nào trừu tượng hóa việc tạo đối tượng mà không để lộ logic khởi tạo chính xác?
- **#490** (`Senior`) — Pattern nào xây dựng các đối tượng phức tạp theo từng bước trong khi tách việc xây dựng khỏi biểu diễn?
- **#491** (`Senior`) — Pattern nào định nghĩa một phụ thuộc một-nhiều trong đó các observer được tự động thông báo về các thay đổi?
- **#492** (`Senior`) — Công dụng chính của Factory để tạo các đối tượng với logic điều kiện là gì?
- **#493** (`Senior`) — Trường hợp sử dụng chính của Builder pattern trong iOS là gì?
- **#494** (`Senior`) — Vai trò chính của Coordinator pattern trong điều hướng iOS là gì?
- **#495** (`Senior`) — Sự khác biệt giữa Repository pattern và DAO về mặt trừu tượng hóa dữ liệu là gì?
- **#496** (`Senior`) — Khi nào nên dùng constructor injection thay vì property injection?
- **#497** (`Senior`) — Lợi ích của Repository pattern đối với khả năng kiểm thử trong iOS là gì?
- **#498** (`Senior`) — Tác động của Dependency Injection Container đối với khả năng bảo trì code là gì?
- **#499** (`Senior`) — Cách tiếp cận nào tốt hơn: truyền Coordinator cho ViewController hay sử dụng callback?
- **#500** (`Senior`) — Làm thế nào để kết hợp Coordinator pattern với dependency injection?
- **#501** (`Senior`) — Tại sao nên dùng Strategy pattern cho các thuật toán lọc dữ liệu?
- **#502** (`Senior`) — Ba lớp chính của Clean Architecture trong iOS là gì?
- **#503** (`Senior`) — Làm thế nào để tôn trọng Single Responsibility Principle trong việc xử lý network request?
- **#504** (`Senior`) — Lợi thế của thiết kế hướng protocol cho việc trừu tượng hóa trong iOS là gì?
- **#505** (`Senior`) — Làm thế nào để áp dụng Liskov Substitution Principle trong một hệ thống phân cấp service?
- **#506** (`Senior`) — Khả năng kiểm thử của một kiến trúc trong đó ViewController phụ thuộc vào một protocol service là gì?
- **#507** (`Senior`) — Làm thế nào để chọn giữa Delegate pattern và Observer pattern cho giao tiếp trong iOS?
- **#508** (`Senior`) — Chiến lược để tái cấu trúc anti-pattern Massive View Controller là gì?
- **#509** (`Senior`) — Làm thế nào để kết hợp Decorator và Adapter để giải quyết anti-pattern 'God Object'?
- **#510** (`Senior`) — Làm thế nào để thiết kế một kiến trúc kết hợp Coordinator, Repository, DI và SOLID cho một ứng dụng có khả năng mở rộng?
- **#511** (`Senior`) — Những đánh đổi giữa khả năng kiểm thử và hiệu năng khi chọn các pattern giao tiếp là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #488. Pattern nào đảm bảo chỉ có một instance duy nhất của một class trong toàn bộ ứng dụng?
**Mức độ:** `Senior`

Singleton pattern giới hạn việc khởi tạo thành một instance toàn cục duy nhất. Trong iOS, nó cho phép truy cập tập trung vào các tài nguyên dùng chung như cấu hình hoặc manager. Tuy nhiên, Singleton làm giảm khả năng kiểm thử vì tạo ra các phụ thuộc toàn cục khó mock.

### #489. Pattern nào trừu tượng hóa việc tạo đối tượng mà không để lộ logic khởi tạo chính xác?
**Mức độ:** `Senior`

Factory pattern đóng gói việc tạo đối tượng trong một method hoặc class chuyên dụng. Điều này cho phép sửa đổi logic tạo mà không ảnh hưởng đến code client. Trong iOS, factory method đơn giản hóa việc quản lý các phụ thuộc phức tạp và tạo điều kiện cho việc kiểm thử thông qua các thay thế dễ dàng.

### #490. Pattern nào xây dựng các đối tượng phức tạp theo từng bước trong khi tách việc xây dựng khỏi biểu diễn?
**Mức độ:** `Senior`

Builder pattern cho phép tạo các đối tượng với nhiều tham số tùy chọn mà không làm quá tải constructor. Trong iOS, nó cải thiện độ rõ ràng của code và việc bảo trì. Khác với Factory trả về ngay lập tức, Builder cho phép cấu hình dần dần và liền mạch.

### #491. Pattern nào định nghĩa một phụ thuộc một-nhiều trong đó các observer được tự động thông báo về các thay đổi?
**Mức độ:** `Senior`

Observer pattern tách rời các thành phần bằng cách cho phép các đối tượng đăng ký các thay đổi mà không cần biết chi tiết triển khai. Trong iOS, Notifications và Combine sử dụng pattern này. Nó cải thiện tính linh hoạt nhưng có thể tăng độ phức tạp với nhiều observer được nối chuỗi.

### #492. Công dụng chính của Factory để tạo các đối tượng với logic điều kiện là gì?
**Mức độ:** `Senior`

Một Factory đóng gói các điều kiện tạo đối tượng và tập trung hóa quyết định về loại nào cần tạo. Trong iOS, factory method nhận các tham số để xác định loại instance được trả về dựa trên logic điều kiện. Điều này đơn giản hóa code client và việc kiểm thử bằng cách cô lập các điều kiện lựa chọn trong factory, tránh trùng lặp logic.

### #493. Trường hợp sử dụng chính của Builder pattern trong iOS là gì?
**Mức độ:** `Senior`

Builder rất hiệu quả trong việc cấu hình các đối tượng với nhiều tham số tùy chọn. Trong iOS, nó áp dụng cho việc tạo network request, các view UI phức tạp, hoặc các model với nhiều cấu hình. Nó thay thế các constructor quá tải và cải thiện khả năng đọc thông qua việc nối chuỗi liền mạch.

### #494. Vai trò chính của Coordinator pattern trong điều hướng iOS là gì?
**Mức độ:** `Senior`

Coordinator pattern tập trung hóa logic điều hướng và tách trách nhiệm điều hướng khỏi ViewController. Điều này giảm sự phụ thuộc giữa các màn hình và cải thiện khả năng tái sử dụng. Một Coordinator quản lý luồng giữa nhiều ViewController và đưa ra các quyết định điều hướng dựa trên logic nghiệp vụ.

### #495. Sự khác biệt giữa Repository pattern và DAO về mặt trừu tượng hóa dữ liệu là gì?
**Mức độ:** `Senior`

Repository pattern trừu tượng hóa việc truy cập dữ liệu ở cấp độ domain, ẩn đi các chi tiết lưu trữ. DAO gần với cấu trúc dữ liệu kỹ thuật hơn. Trong iOS, Repository được ưu tiên vì nó cung cấp các interface nghiệp vụ rõ ràng hơn và đơn giản hóa việc kiểm thử bằng cách thay thế các nguồn dữ liệu khác nhau.

### #496. Khi nào nên dùng constructor injection thay vì property injection?
**Mức độ:** `Senior`

Constructor injection đảm bảo tất cả các phụ thuộc bắt buộc có mặt khi khởi tạo, làm cho đối tượng bất biến và có thể kiểm thử. Property injection mang lại sự linh hoạt nhưng có thể tạo ra các trạng thái không hợp lệ. Trong iOS, ưu tiên constructor cho các phụ thuộc bắt buộc và property cho các phụ thuộc tùy chọn.

### #497. Lợi ích của Repository pattern đối với khả năng kiểm thử trong iOS là gì?
**Mức độ:** `Senior`

Repository pattern cho phép dễ dàng thay thế các triển khai thực bằng mock hoặc stub. Điều này cô lập logic nghiệp vụ khỏi các chi tiết lưu trữ, cho phép kiểm thử đơn vị mà không cần truy cập mạng hoặc cơ sở dữ liệu. Trong iOS, sự tách biệt này cải thiện đáng kể độ phủ kiểm thử và giảm độ phức tạp của kiểm thử tích hợp.

### #498. Tác động của Dependency Injection Container đối với khả năng bảo trì code là gì?
**Mức độ:** `Senior`

Một DI Container tự động hóa việc giải quyết các phụ thuộc và tập trung hóa cấu hình của chúng. Điều này giảm code boilerplate và đơn giản hóa các thay đổi phụ thuộc ở một nơi. Trong iOS, các container đơn giản hóa việc kiểm thử và tái cấu trúc. Tuy nhiên, chúng có thể giảm tính minh bạch và làm phức tạp việc gỡ lỗi ban đầu.

### #499. Cách tiếp cận nào tốt hơn: truyền Coordinator cho ViewController hay sử dụng callback?
**Mức độ:** `Senior`

Việc truyền Coordinator tạo ra sự phụ thuộc trực tiếp giữa ViewController và Coordinator, làm giảm khả năng tái sử dụng. Callback giữ cho ViewController tách rời bằng cách dùng closure để báo hiệu các sự kiện. Trong iOS, callback hoặc protocol được ưu tiên để có khả năng kiểm thử tốt hơn và tái sử dụng linh hoạt.

### #500. Làm thế nào để kết hợp Coordinator pattern với dependency injection?
**Mức độ:** `Senior`

Kết hợp Coordinator và Dependency Injection có nghĩa là tiêm Coordinator vào các service hoặc dùng DI Container để khởi tạo các Coordinator. Điều này tách việc tạo Coordinator khỏi logic của nó. Trong iOS, cách tiếp cận này cải thiện khả năng kiểm thử và tính module bằng cách kiểm thử các Coordinator với các phụ thuộc đã được mock.

### #501. Tại sao nên dùng Strategy pattern cho các thuật toán lọc dữ liệu?
**Mức độ:** `Senior`

Strategy pattern đóng gói các thuật toán có thể hoán đổi trong các đối tượng riêng biệt. Đối với việc lọc, điều này cho phép thay đổi chiến lược động mà không sửa đổi code client. Trong iOS, các strategy đơn giản hóa việc kiểm thử đơn vị và bảo trì bằng cách cô lập từng thuật toán. Kết hợp với Dependency Injection để có sự linh hoạt tối đa và tránh sự ghép nối chặt.

### #502. Ba lớp chính của Clean Architecture trong iOS là gì?
**Mức độ:** `Senior`

Clean Architecture chia ứng dụng thành các lớp: Presentation (UI), Business Logic (Usecases/Interactors), và Data (Repositories). Mỗi lớp phụ thuộc vào lớp bên dưới, không phải ngược lại. Trong iOS, kiến trúc này cải thiện khả năng kiểm thử, bảo trì và khả năng mở rộng bằng cách cô lập các trách nhiệm và giảm sự phụ thuộc lẫn nhau.

### #503. Làm thế nào để tôn trọng Single Responsibility Principle trong việc xử lý network request?
**Mức độ:** `Senior`

Một class chỉ nên có một lý do để thay đổi. Đối với network request, hãy tách: API client (request), Repository (logic lưu trữ), và Interactor (logic nghiệp vụ). Trong iOS, sự tách biệt này tạo điều kiện cho các thay đổi mà không ảnh hưởng đến các thành phần khác và cải thiện khả năng kiểm thử bằng cách cô lập các trách nhiệm.

### #504. Lợi thế của thiết kế hướng protocol cho việc trừu tượng hóa trong iOS là gì?
**Mức độ:** `Senior`

Protocol định nghĩa các hợp đồng mà không triển khai logic, cho phép sự kết hợp và thay thế linh hoạt. Trong iOS, sử dụng protocol thay vì kế thừa giảm độ phức tạp và cải thiện khả năng kiểm thử vì mock chỉ cần triển khai protocol. Protocol extension thêm các triển khai mặc định mà không phá vỡ hợp đồng.

### #505. Làm thế nào để áp dụng Liskov Substitution Principle trong một hệ thống phân cấp service?
**Mức độ:** `Senior`

LSP nêu rằng một lớp con phải có thể thay thế cho lớp cha của nó mà không phá vỡ logic. Trong iOS, hãy dùng protocol thay vì kế thừa và đảm bảo mỗi triển khai tôn trọng hợp đồng protocol. Các service thay thế không được thay đổi hành vi mong đợi hoặc ném ra các exception không lường trước.

### #506. Khả năng kiểm thử của một kiến trúc trong đó ViewController phụ thuộc vào một protocol service là gì?
**Mức độ:** `Senior`

Việc làm cho ViewController phụ thuộc vào một protocol cho phép dễ dàng thay thế service thực bằng mock mà không sửa đổi ViewController. Điều này làm cho kiểm thử đơn vị đơn giản và nhanh chóng mà không có phụ thuộc bên ngoài. Trong iOS, sự trừu tượng hóa này cũng cải thiện khả năng bảo trì vì các thay đổi triển khai không ảnh hưởng đến ViewController.

### #507. Làm thế nào để chọn giữa Delegate pattern và Observer pattern cho giao tiếp trong iOS?
**Mức độ:** `Senior`

Delegate triển khai mối quan hệ một-một trong đó một đối tượng ủy thác trách nhiệm của nó cho đối tượng khác. Observer triển khai một-nhiều trong đó nhiều observer nhận thông báo. Trong iOS, dùng Delegate cho các sự kiện riêng của ViewController và Observer cho các thay đổi trạng thái hệ thống hoặc thông báo đa thành phần.

### #508. Chiến lược để tái cấu trúc anti-pattern Massive View Controller là gì?
**Mức độ:** `Senior`

Massive ViewController tích tụ logic nghiệp vụ, quản lý dữ liệu và trình bày. Tái cấu trúc bằng cách tách: logic nghiệp vụ vào Interactors/Usecases, quản lý dữ liệu vào Repositories, và giữ ViewController cho phần trình bày. Trong iOS, hãy dùng MVVM, MVP, hoặc Clean Architecture để phân tách trách nhiệm này.

### #509. Làm thế nào để kết hợp Decorator và Adapter để giải quyết anti-pattern 'God Object'?
**Mức độ:** `Senior`

God Object tích tụ quá nhiều trách nhiệm. Decorator thêm tính năng một cách động mà không sửa đổi đối tượng gốc. Adapter chuyển đổi một interface không tương thích. Kết hợp cả hai: chia nhỏ các trách nhiệm của God Object thành các decorator chuyên biệt và điều chỉnh các interface cho việc kết hợp. Trong iOS, điều này cải thiện khả năng bảo trì và kiểm thử.

### #510. Làm thế nào để thiết kế một kiến trúc kết hợp Coordinator, Repository, DI và SOLID cho một ứng dụng có khả năng mở rộng?
**Mức độ:** `Senior`

Một kiến trúc có khả năng mở rộng kết hợp: Coordinator cho điều hướng, Repository cho truy cập dữ liệu, Dependency Injection để tách rời các phụ thuộc, và các nguyên tắc SOLID để cấu trúc code. Mỗi lớp có các trách nhiệm rõ ràng. Trong iOS, cách tiếp cận này giúp dễ dàng thêm tính năng mới mà không phá vỡ code hiện có và duy trì khả năng kiểm thử ở quy mô lớn.

### #511. Những đánh đổi giữa khả năng kiểm thử và hiệu năng khi chọn các pattern giao tiếp là gì?
**Mức độ:** `Senior`

Sử dụng protocol và injection cải thiện khả năng kiểm thử nhưng có thể thêm chi phí cho việc tạo đối tượng. Singleton giảm chi phí nhưng làm tổn hại khả năng kiểm thử. Observer tách rời các thành phần nhưng có thể ảnh hưởng hiệu năng khi có nhiều observer. Trong iOS, hãy cân bằng: ưu tiên khả năng kiểm thử và bảo trì trừ khi việc đo hiệu năng cho thấy các vấn đề nghiêm trọng.
