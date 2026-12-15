# 20. Trait nâng cao

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#386** (`Senior`) — Sự khác biệt chính giữa associated type và tham số generic trong một trait là gì?
- **#387** (`Senior`) — Từ khóa nào được dùng để tạo một trait object trong Rust?
- **#388** (`Senior`) — Vtable là gì trong ngữ cảnh của trait object?
- **#389** (`Senior`) — Một trait phải đáp ứng điều kiện nào để trở thành object-safe?
- **#390** (`Senior`) — Tại sao trait Clone không phải là object-safe?
- **#391** (`Senior`) — Kích thước của một trait object kiểu &dyn Trait trong bộ nhớ là bao nhiêu?
- **#392** (`Senior`) — Khi nào nên ưu tiên associated type hơn là generic parameter trong định nghĩa một trait?
- **#393** (`Senior`) — GAT (Generic Associated Type) trong Rust là gì?
- **#394** (`Senior`) — Sự khác biệt giữa static dispatch và dynamic dispatch là gì?
- **#395** (`Senior`) — Làm thế nào để lưu trữ nhiều kiểu khác nhau cùng triển khai một trait trong một Vec?
- **#396** (`Senior`) — Lợi thế chính của static dispatch so với dynamic dispatch là gì?
- **#397** (`Senior`) — Tại sao một method có tham số generic lại khiến một trait không còn object-safe?
- **#398** (`Senior`) — Làm thế nào để khiến một method của trait tùy chọn không thể dispatch nhằm giữ object safety?
- **#399** (`Senior`) — GATs giải quyết vấn đề gì cho các iterator trả về tham chiếu?
- **#400** (`Senior`) — Cú pháp đúng để định nghĩa một GAT với tham số lifetime là gì?
- **#401** (`Senior`) — Tại sao impl Trait ở vị trí trả về lại không tương đương với một trait object?
- **#402** (`Senior`) — Tác động lên kích thước binary giữa static dispatch và dynamic dispatch là gì?
- **#403** (`Senior`) — Làm thế nào để downcast một trait object về kiểu cụ thể trong Rust?
- **#404** (`Senior`) — Sự khác biệt giữa Box<dyn Trait> và &dyn Trait là gì?
- **#405** (`Senior`) — Làm thế nào để kết hợp nhiều trait bound trên một trait object?
- **#406** (`Senior`) — Tại sao một trait có phương thức async lại không object-safe theo mặc định?
- **#407** (`Senior`) — Nên dùng pattern nào để triển khai một trait object có thể clone?

---

## Câu hỏi & Câu trả lời nhanh

### #386. Sự khác biệt chính giữa associated type và tham số generic trong một trait là gì?
**Mức độ:** `Senior`

Associated type chỉ cho phép một triển khai trait cho mỗi kiểu, trong khi tham số generic cho phép nhiều triển khai. Với associated type, kiểu được xác định bởi chính phần triển khai, giúp đơn giản hóa việc suy luận kiểu và tránh phải chỉ định kiểu ở mỗi lần sử dụng.

### #387. Từ khóa nào được dùng để tạo một trait object trong Rust?
**Mức độ:** `Senior`

Từ khóa dyn được dùng để tạo một trait object trong Rust. Nó cho biết việc dispatch phương thức sẽ diễn ra động tại thời điểm chạy thông qua một vtable, trái với static dispatch của generic vốn được giải quyết tại thời điểm biên dịch.

### #388. Vtable là gì trong ngữ cảnh của trait object?
**Mức độ:** `Senior`

vtable (virtual table) là một bảng các con trỏ trỏ tới các triển khai phương thức của trait cho một kiểu cụ thể. Nó được dùng cho dynamic dispatch của trait object, cho phép gọi đúng phương thức tại thời điểm chạy mà không cần biết kiểu cụ thể tại thời điểm biên dịch.

### #389. Một trait phải đáp ứng điều kiện nào để trở thành object-safe?
**Mức độ:** `Senior`

Một trait là object-safe nếu nó không chứa phương thức có Self trong kiểu trả về, không có tham số generic trên các phương thức, và không yêu cầu Sized. Những hạn chế này tồn tại vì trình biên dịch phải có khả năng dựng vtable mà không cần biết kiểu cụ thể.

### #390. Tại sao trait Clone không phải là object-safe?
**Mức độ:** `Senior`

Trait Clone không phải là object-safe vì phương thức clone của nó trả về Self, điều này đòi hỏi phải biết kiểu cụ thể tại thời điểm biên dịch. Với một trait object, kiểu cụ thể chỉ được biết tại thời điểm chạy, khiến cho việc tạo vtable cho phương thức này là không thể.

### #391. Kích thước của một trait object kiểu &dyn Trait trong bộ nhớ là bao nhiêu?
**Mức độ:** `Senior`

Một trait object &dyn Trait là một fat pointer gồm hai con trỏ: một con trỏ tới dữ liệu và một con trỏ tới vtable. Trên kiến trúc 64-bit, điều này tương đương 16 byte (2 x 8 byte). Sự gián tiếp này cho phép dynamic dispatch.

### #392. Khi nào nên ưu tiên associated type hơn là generic parameter trong định nghĩa một trait?
**Mức độ:** `Senior`

Dùng associated type khi mỗi kiểu chỉ có một cách hiện thực hợp lý duy nhất, như Iterator::Item. Điều này đơn giản hóa API vì bên gọi không cần chỉ định kiểu. Generics được ưu tiên khi cần nhiều cách hiện thực cho cùng một kiểu.

### #393. GAT (Generic Associated Type) trong Rust là gì?
**Mức độ:** `Senior`

GAT là một associated type mà bản thân nó có thể có các generic parameter hoặc lifetime. Điều này cho phép định nghĩa các mẫu biểu đạt phong phú hơn như iterator trả về tham chiếu với lifetime thay đổi. GAT được ổn định hóa trong Rust 1.65.

### #394. Sự khác biệt giữa static dispatch và dynamic dispatch là gì?
**Mức độ:** `Senior`

Static dispatch giải quyết các lời gọi phương thức tại thời điểm biên dịch thông qua monomorphization, sinh ra mã chuyên biệt cho từng kiểu. Dynamic dispatch dùng vtable lúc chạy, cho phép linh hoạt hơn nhưng có chi phí hiệu năng do sự gián tiếp.

### #395. Làm thế nào để lưu trữ nhiều kiểu khác nhau cùng triển khai một trait trong một Vec?
**Mức độ:** `Senior`

Cần dùng một Vec gồm các trait object với Box để cấp phát trên heap. Cú pháp là Vec<Box<dyn Trait>>. Mỗi phần tử là một Box chứa một trait object, cho phép lưu trữ các kiểu không đồng nhất cùng triển khai một trait.

### #396. Lợi thế chính của static dispatch so với dynamic dispatch là gì?
**Mức độ:** `Senior`

Static dispatch cho phép compiler inline các lời gọi phương thức và áp dụng các tối ưu hóa khác vì mã được monomorphize. Không có sự gián tiếp qua vtable, loại bỏ chi phí tra cứu phương thức lúc chạy.

### #397. Tại sao một method có tham số generic lại khiến một trait không còn object-safe?
**Mức độ:** `Senior`

Một method generic cần monomorphization cho mỗi kiểu được sử dụng, nhưng với trait object thì kiểu cụ thể chỉ được biết tại thời điểm chạy. Vtable chỉ có thể chứa một con trỏ cho mỗi method, không phải vô số phiên bản đã được monomorphized.

### #398. Làm thế nào để khiến một method của trait tùy chọn không thể dispatch nhằm giữ object safety?
**Mức độ:** `Senior`

Thêm bound where Self: Sized vào method khiến nó chỉ khả dụng cho các kiểu có kích thước đã biết, loại trừ trait object. Điều này giúp phần còn lại của trait vẫn object-safe trong khi vẫn giữ method cho static dispatch.

### #399. GATs giải quyết vấn đề gì cho các iterator trả về tham chiếu?
**Mức độ:** `Senior`

Trước khi có GATs, không thể định nghĩa một iterator trait mà kiểu Item mượn từ self với lifetime thay đổi. GATs cho phép gắn lifetime của Item với lifetime của lệnh gọi next, mở ra các mẫu như streaming iterators.

### #400. Cú pháp đúng để định nghĩa một GAT với tham số lifetime là gì?
**Mức độ:** `Senior`

Cú pháp cho một GAT có lifetime là type Item<'a>, trong đó 'a được khai báo trên chính associated type. Điều này cho phép mỗi implementation chỉ định cách lifetime được sử dụng, khác với các lifetime trên trait vốn áp dụng toàn cục.

### #401. Tại sao impl Trait ở vị trí trả về lại không tương đương với một trait object?
**Mức độ:** `Senior`

impl Trait ở vị trí trả về dùng static dispatch với một kiểu cụ thể duy nhất được xác định lúc biên dịch. Kiểu chính xác được trình biên dịch biết nhưng ẩn với phía gọi. Một trait object cho phép trả về các kiểu cụ thể khác nhau tại thời điểm chạy.

### #402. Tác động lên kích thước binary giữa static dispatch và dynamic dispatch là gì?
**Mức độ:** `Senior`

Static dispatch thông qua monomorphization tạo ra mã trùng lặp cho mỗi kiểu cụ thể, làm tăng kích thước binary. Dynamic dispatch sử dụng một phiên bản mã duy nhất với vtable dùng chung, giảm kích thước nhưng có chi phí runtime.

### #403. Làm thế nào để downcast một trait object về kiểu cụ thể trong Rust?
**Mức độ:** `Senior`

Sử dụng trait Any từ thư viện chuẩn cùng với phương thức downcast_ref hoặc downcast_mut của nó. Kiểu phải triển khai Any (tự động đối với các kiểu 'static). Thao tác này trả về một Option vì kiểu cụ thể có thể không khớp.

### #404. Sự khác biệt giữa Box<dyn Trait> và &dyn Trait là gì?
**Mức độ:** `Senior`

Box<dyn Trait> sở hữu dữ liệu trên heap với ownership, trait object được giải phóng khi Box ra khỏi scope. &dyn Trait là một tham chiếu mượn đến một trait object đã tồn tại, với lifetime gắn với dữ liệu gốc.

### #405. Làm thế nào để kết hợp nhiều trait bound trên một trait object?
**Mức độ:** `Senior`

Sử dụng cú pháp dyn Trait1 + Trait2 để kết hợp nhiều trait thành một trait object duy nhất. Tất cả trait ngoại trừ một phải là auto trait (Send, Sync, v.v.) hoặc lifetime bound. Hạn chế này tồn tại vì vtable chỉ có thể tham chiếu một trait chính.

### #406. Tại sao một trait có phương thức async lại không object-safe theo mặc định?
**Mức độ:** `Senior`

Một phương thức async trả về một kiểu Future ẩn danh khác nhau cho mỗi triển khai. Vì kiểu trả về thay đổi theo từng implementor, không thể xây dựng một vtable. Sử dụng async_trait hoặc Box<dyn Future> cho phép khắc phục hạn chế này.

### #407. Nên dùng pattern nào để triển khai một trait object có thể clone?
**Mức độ:** `Senior`

Tạo một phương thức clone_box trả về Box<dyn Trait> thay vì Self, và triển khai một blanket impl của Clone cho Box<dyn Trait>. Pattern này khắc phục hạn chế của Clone vốn trả về Self bằng cách box bản clone vào một trait object.
