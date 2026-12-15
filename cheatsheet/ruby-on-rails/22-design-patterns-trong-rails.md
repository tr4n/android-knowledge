# 22. Design Patterns trong Rails

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#447** (`Senior`) — Service Object trong Rails là gì?
- **#448** (`Senior`) — Lợi ích chính của việc dùng Service Object thay vì đặt logic trong controller là gì?
- **#449** (`Senior`) — Làm thế nào để cấu trúc một Service Object với quy ước đặt tên rõ ràng?
- **#450** (`Senior`) — Form Object là gì và khi nào dùng nó?
- **#451** (`Senior`) — Nên include module Ruby nào trong Form Object để tận dụng các validation của ActiveRecord?
- **#452** (`Senior`) — Decorator pattern là gì và gem nào thường được dùng trong Rails?
- **#453** (`Senior`) — Sự khác biệt giữa Decorator và Presenter là gì?
- **#454** (`Senior`) — Query Object là gì và khi nào dùng nó?
- **#455** (`Senior`) — Sự khác biệt giữa Query Object và ActiveRecord scope là gì?
- **#456** (`Senior`) — Concern trong Rails là gì và đặt nó ở đâu?
- **#457** (`Senior`) — Dùng khối nào trong một Concern để thêm các phương thức class?
- **#458** (`Senior`) — Tại sao nên ưu tiên Concern hơn việc kế thừa nhiều lớp?
- **#459** (`Senior`) — Làm thế nào để xử lý lỗi trong một Service Object một cách thanh lịch?
- **#460** (`Senior`) — Value Object là gì và khi nào dùng nó?
- **#461** (`Senior`) — Làm thế nào để triển khai Interactor pattern trong Rails?
- **#462** (`Senior`) — Policy Object là gì và gem nào thường triển khai nó?
- **#463** (`Senior`) — Làm thế nào để tổ chức Service Object trong một ứng dụng Rails lớn?
- **#464** (`Senior`) — Service Object tuân theo nguyên tắc SOLID nào một cách trực tiếp nhất?
- **#465** (`Senior`) — Làm thế nào để kiểm thử Service Object một cách hiệu quả?
- **#466** (`Senior`) — Khi nào nên dùng Form Object thay vì accepts_nested_attributes_for?
- **#467** (`Senior`) — Làm thế nào để tránh fat model trong Rails bằng cách dùng design pattern?
- **#468** (`Senior`) — Sự khác biệt giữa một Concern và một module Ruby tiêu chuẩn là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #447. Service Object trong Rails là gì?
**Mức độ:** `Senior`

Service Object là một lớp Ruby thuần (PORO) đóng gói logic nghiệp vụ phức tạp, thường là một thao tác duy nhất. Nó tách logic khỏi controller và model để duy trì Single Responsibility Principle (SRP). Thông thường, một service object chỉ expose một phương thức public duy nhất như call hoặc execute, giúp dễ kiểm thử và tái sử dụng.

### #448. Lợi ích chính của việc dùng Service Object thay vì đặt logic trong controller là gì?
**Mức độ:** `Senior`

Lợi ích chính là khả năng kiểm thử và tái sử dụng. Service Object là một lớp Ruby độc lập, dễ kiểm thử riêng biệt mà không cần mô phỏng toàn bộ ngữ cảnh HTTP của controller. Ngoài ra, cùng một logic có thể được gọi từ nhiều nơi khác nhau (controller, job, console) mà không trùng lặp mã.

### #449. Làm thế nào để cấu trúc một Service Object với quy ước đặt tên rõ ràng?
**Mức độ:** `Senior`

Quy ước được khuyến nghị là dùng một động từ theo sau bởi một danh từ, phản ánh hành động được thực hiện (ví dụ: CreateUser, ProcessPayment, SendInvitation). Service expose phương thức call làm điểm vào duy nhất và có thể được gọi qua UserCreator.call(params) hoặc UserCreator.new(params).call. Quy ước này giúp mã tự mô tả và dễ đoán.

### #450. Form Object là gì và khi nào dùng nó?
**Mức độ:** `Senior`

Form Object là một lớp đóng gói logic kiểm tra và xử lý của một form, đặc biệt hữu ích khi form liên quan đến nhiều model hoặc các kiểm tra phức tạp không ánh xạ trực tiếp tới một model. Nó include ActiveModel::Model để tận dụng các validation và tính tương thích với form_with. Nó lý tưởng cho các form đăng ký nhiều bước hoặc màn hình tạo liên quan đến nhiều thực thể.

### #451. Nên include module Ruby nào trong Form Object để tận dụng các validation của ActiveRecord?
**Mức độ:** `Senior`

ActiveModel::Model là module cần include để biến một lớp Ruby thành đối tượng tương thích với form của Rails. Nó cung cấp các validation (validates :email, presence: true), xử lý thuộc tính, lỗi (errors.full_messages) và tính tương thích với form_with. Đây là module nhẹ không bao gồm việc lưu trữ vào cơ sở dữ liệu, khác với ActiveRecord::Base.

### #452. Decorator pattern là gì và gem nào thường được dùng trong Rails?
**Mức độ:** `Senior`

Decorator pattern thêm các hành vi hoặc phương thức trình bày cho một đối tượng mà không sửa đổi lớp của nó. Trong Rails, gem Draper là phổ biến nhất để triển khai pattern này. Nó cho phép tạo các decorator bao bọc model và thêm các phương thức định dạng (ví dụ: formatted_date, full_name) trong khi ủy quyền các phương thức không xác định cho model gốc thông qua method_missing.

### #453. Sự khác biệt giữa Decorator và Presenter là gì?
**Mức độ:** `Senior`

Sự khác biệt tinh tế nhưng quan trọng: một Decorator bao bọc một đối tượng duy nhất và mở rộng khả năng của nó một cách trong suốt (ủy quyền phương thức). Một Presenter có thể kết hợp nhiều đối tượng hoặc dữ liệu không liên quan đến model để chuẩn bị ngữ cảnh cho một view phức tạp. Presenter thường đặc thù cho từng view trong khi Decorator dễ tái sử dụng hơn trên nhiều view khác nhau.

### #454. Query Object là gì và khi nào dùng nó?
**Mức độ:** `Senior`

Query Object đóng gói một truy vấn cơ sở dữ liệu phức tạp trong một lớp riêng. Nó hữu ích khi một truy vấn liên quan đến nhiều join, điều kiện hoặc được tái sử dụng ở nhiều nơi. Thay vì có một scope phức tạp trong model, Query Object cô lập logic này và có thể kết hợp với các truy vấn khác. Ví dụ: UsersWithRecentOrdersQuery.call trả về một relation ActiveRecord.

### #455. Sự khác biệt giữa Query Object và ActiveRecord scope là gì?
**Mức độ:** `Senior`

Một scope được định nghĩa trong model và lý tưởng cho các bộ lọc đơn giản, có thể tái sử dụng (scope :active, -> { where(active: true) }). Một Query Object là một lớp bên ngoài, thích hợp hơn cho các truy vấn phức tạp liên quan đến nhiều model, các phép tính hoặc logic điều kiện đáng kể. Query Object cung cấp khả năng kiểm thử biệt lập tốt hơn và tránh làm model quá tải với quá nhiều logic.

### #456. Concern trong Rails là gì và đặt nó ở đâu?
**Mức độ:** `Senior`

Concern là một module Ruby sử dụng ActiveSupport::Concern để chia sẻ mã giữa nhiều lớp (model hoặc controller). Nó tách mã chung và dùng các khối included và class_methods để thêm các phương thức instance và class. Concern được đặt trong app/models/concerns/ cho model và app/controllers/concerns/ cho controller.

### #457. Dùng khối nào trong một Concern để thêm các phương thức class?
**Mức độ:** `Senior`

Trong một Concern, khối class_methods cho phép định nghĩa các phương thức class sẽ có sẵn trên lớp include concern đó. Ngoài ra, có thể dùng ClassMethods như một module lồng nhau. Khối included được dùng để thực thi mã tại thời điểm include (như các validation, callback hoặc scope). Sự tách biệt này cho phép tổ chức mã dùng chung một cách rõ ràng.

### #458. Tại sao nên ưu tiên Concern hơn việc kế thừa nhiều lớp?
**Mức độ:** `Senior`

Ruby không hỗ trợ kế thừa nhiều lớp, chỉ hỗ trợ kế thừa đơn. Concern (module) khắc phục hạn chế này thông qua mixin, cho phép một lớp include nhiều hành vi mà không tạo ra một cấu trúc phân cấp phức tạp. Ngoài ra, Concern với ActiveSupport::Concern tự động xử lý các phụ thuộc giữa các module và cung cấp cú pháp gọn gàng hơn so với các module Ruby tiêu chuẩn.

### #459. Làm thế nào để xử lý lỗi trong một Service Object một cách thanh lịch?
**Mức độ:** `Senior`

Có nhiều cách tiếp cận: trả về một Result Object (Success/Failure) với dữ liệu hoặc lỗi, dùng exception tùy chỉnh cho các trường hợp ngoại lệ, hoặc triển khai một monad pattern với các gem như dry-monads. Cách tiếp cận Result Object phổ biến vì nó tránh dùng exception cho việc điều khiển luồng và cho phép nối chuỗi các thao tác. Ví dụ: Result.success(user) hoặc Result.failure(:invalid_email).

### #460. Value Object là gì và khi nào dùng nó?
**Mức độ:** `Senior`

Value Object là một đối tượng bất biến được xác định bởi các thuộc tính của nó thay vì bởi một danh tính. Hai Value Object có cùng thuộc tính được coi là bằng nhau. Nó lý tưởng để biểu diễn các khái niệm như Money, Email, Address hoặc DateRange. Trong Ruby, ghi đè phương thức == để so sánh theo giá trị và freeze đối tượng để đảm bảo tính bất biến. Điều này ngăn ngừa các lỗi liên quan đến hiệu ứng phụ.

### #461. Làm thế nào để triển khai Interactor pattern trong Rails?
**Mức độ:** `Senior`

Một Interactor đóng gói một đơn vị logic nghiệp vụ duy nhất và expose một phương thức call kèm một context. Gem interactor phổ biến và cho phép nối chuỗi nhiều interactor thông qua Organizers. Mỗi interactor có thể truy cập context, sửa đổi nó và báo hiệu thất bại qua context.fail!. Nó tương tự Service Object nhưng có cấu trúc chính quy hơn và hỗ trợ rollback tự động.

### #462. Policy Object là gì và gem nào thường triển khai nó?
**Mức độ:** `Senior`

Một Policy Object đóng gói các quy tắc phân quyền để xác định liệu người dùng có thể thực hiện một hành động trên một tài nguyên hay không. Gem Pundit là phổ biến nhất để triển khai pattern này. Mỗi policy chứa các phương thức như show?, create?, update? trả về một boolean. Điều này tách logic phân quyền khỏi controller và model, giúp việc kiểm thử và bảo trì các quy tắc truy cập phức tạp dễ dàng hơn.

### #463. Làm thế nào để tổ chức Service Object trong một ứng dụng Rails lớn?
**Mức độ:** `Senior`

Trong một ứng dụng lớn, hãy tổ chức các service theo domain nghiệp vụ trong các thư mục con của app/services/. Ví dụ: app/services/users/create.rb, app/services/payments/process.rb. Sử dụng namespace Ruby (module Users; class Create; end; end) để tránh xung đột tên. Một số nhóm thích app/domains/ hoặc app/operations/ cho kiến trúc hexagonal hoặc DDD.

### #464. Service Object tuân theo nguyên tắc SOLID nào một cách trực tiếp nhất?
**Mức độ:** `Senior`

Single Responsibility Principle (SRP) là nguyên tắc được tuân theo trực tiếp nhất. Một Service Object đóng gói một thao tác nghiệp vụ duy nhất, do đó chỉ có một lý do để thay đổi. Khác với model hay controller có thể tích lũy nhiều trách nhiệm, một service như CreateUser chỉ làm một việc: tạo một user cùng logic liên quan.

### #465. Làm thế nào để kiểm thử Service Object một cách hiệu quả?
**Mức độ:** `Senior`

Kiểm thử một Service Object rất đơn giản vì đó là một lớp Ruby độc lập. Khởi tạo service với các dependency được mock nếu cần, gọi phương thức call và kiểm tra kết quả trả về (thành công/thất bại, dữ liệu). Unit test nên bao quát các trường hợp khác nhau (thành công, validation thất bại, lỗi bên ngoài). Mock các dependency bên ngoài (API, email) để có các bài kiểm thử nhanh và xác định.

### #466. Khi nào nên dùng Form Object thay vì accepts_nested_attributes_for?
**Mức độ:** `Senior`

Hãy ưu tiên Form Object khi form liên quan đến logic phức tạp, validation có điều kiện, hoặc thao tác trên nhiều model không liên kết trực tiếp. accepts_nested_attributes_for phù hợp với các liên kết parent-child đơn giản. Form Object mang lại nhiều quyền kiểm soát hơn, dễ kiểm thử hơn và tránh làm bẩn model bằng logic form đặc thù cho một trường hợp sử dụng.

### #467. Làm thế nào để tránh fat model trong Rails bằng cách dùng design pattern?
**Mức độ:** `Senior`

Tách logic bằng nhiều pattern: Service Objects cho các thao tác nghiệp vụ phức tạp, Query Objects cho các truy vấn phức tạp, Form Objects cho việc validation form, Decorators cho phần trình bày, và Concerns cho mã được chia sẻ giữa các model. Mỗi pattern nhắm vào một loại trách nhiệm cụ thể, giữ cho model tập trung vào các association, validation đơn giản và các callback thiết yếu.

### #468. Sự khác biệt giữa một Concern và một module Ruby tiêu chuẩn là gì?
**Mức độ:** `Senior`

ActiveSupport::Concern bổ sung các tính năng so với module Ruby tiêu chuẩn: khối included được thực thi trong ngữ cảnh của lớp bao gồm nó (không cần self.included(base)), class_methods đơn giản hóa việc thêm các class method, và các phụ thuộc giữa các concern được xử lý tự động. Điều này tránh được các vấn đề về thứ tự include và làm cho mã dễ đọc, dễ bảo trì hơn.
