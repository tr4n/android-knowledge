# 19. Unsafe Rust

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#366** (`Senior`) — Từ khóa nào kích hoạt các siêu năng lực của chế độ unsafe trong Rust?
- **#367** (`Senior`) — Code unsafe mở khóa thêm bao nhiêu khả năng so với safe Rust?
- **#368** (`Senior`) — Cú pháp đúng để tạo một raw pointer immutable tới một biến trong Rust là gì?
- **#369** (`Senior`) — Sự khác biệt giữa *const T và *mut T trong Rust là gì?
- **#370** (`Senior`) — Tại sao việc tạo raw pointer được phép trong safe Rust nhưng việc dereference chúng thì không?
- **#371** (`Senior`) — Làm thế nào để dereference một raw pointer đúng cách trong Rust?
- **#372** (`Senior`) — Undefined Behavior (UB) trong Rust là gì?
- **#373** (`Senior`) — Ví dụ nào sau đây cấu thành một Undefined Behavior trong Rust?
- **#374** (`Senior`) — unsafe fn trong Rust là gì?
- **#375** (`Senior`) — unsafe trait trong Rust là gì và khi nào dùng nó?
- **#376** (`Senior`) — Trait Send đảm bảo điều gì trong Rust?
- **#377** (`Senior`) — Trait Sync đảm bảo điều gì trong Rust?
- **#378** (`Senior`) — Vai trò của từ khóa extern trong ngữ cảnh FFI của Rust là gì?
- **#379** (`Senior`) — Làm thế nào để khai báo và gọi một hàm C bên ngoài từ Rust?
- **#380** (`Senior`) — Sử dụng thuộc tính nào để phơi bày một hàm Rust với calling convention C?
- **#381** (`Senior`) — Thực hành tốt nhất để đóng gói mã unsafe trong Rust là gì?
- **#382** (`Senior`) — Nên dùng phương thức nào để đọc một giá trị từ raw pointer mà không lấy ownership?
- **#383** (`Senior`) — Sự khác biệt giữa std::ptr::read và std::ptr::read_volatile là gì?
- **#384** (`Senior`) — Nên dùng công cụ nào để tự động tạo bindings Rust từ các headers C?
- **#385** (`Senior`) — Tại sao việc truy cập các trường của một union Rust lại cần một khối unsafe?

---

## Câu hỏi & Câu trả lời nhanh

### #366. Từ khóa nào kích hoạt các siêu năng lực của chế độ unsafe trong Rust?
**Mức độ:** `Senior`

Từ khóa unsafe mở khóa năm khả năng bị cấm trong safe Rust: dereference raw pointers, gọi hàm unsafe, truy cập biến static mutable, triển khai unsafe traits, và truy cập field của union. Block này báo cho compiler biết rằng lập trình viên chịu trách nhiệm đảm bảo memory safety.

### #367. Code unsafe mở khóa thêm bao nhiêu khả năng so với safe Rust?
**Mức độ:** `Senior`

Chế độ unsafe mở khóa chính xác năm khả năng: dereference các raw pointer, gọi các hàm hoặc phương thức unsafe, truy cập hoặc sửa đổi các biến static mutable, implement các trait unsafe, và truy cập các trường của union. Năm thao tác này là những khác biệt duy nhất giữa safe và unsafe Rust.

### #368. Cú pháp đúng để tạo một raw pointer immutable tới một biến trong Rust là gì?
**Mức độ:** `Senior`

Cú pháp để tạo một raw pointer immutable là let ptr = &x as *const T. Kiểu *const T biểu thị một raw pointer immutable. Việc tạo raw pointer là safe, chỉ deref mới cần một khối unsafe. Cũng có thể dùng ép kiểu ngầm định với let ptr: *const T = &x.

### #369. Sự khác biệt giữa *const T và *mut T trong Rust là gì?
**Mức độ:** `Senior`

*const T là một raw pointer immutable, không cho phép (về mặt ngữ nghĩa) sửa đổi giá trị được trỏ tới, trong khi *mut T là một raw pointer mutable cho phép sửa đổi. Tuy nhiên, khác với các tham chiếu, các chú thích này là gợi ý ngữ nghĩa chứ không phải là bảo đảm của trình biên dịch trong code unsafe.

### #370. Tại sao việc tạo raw pointer được phép trong safe Rust nhưng việc dereference chúng thì không?
**Mức độ:** `Senior`

Việc tạo một raw pointer tự nó không gây nguy hiểm vì nó chỉ lưu trữ một địa chỉ bộ nhớ mà không truy cập vào đó. Nguy hiểm chỉ xảy ra khi dereference, lúc đó con trỏ có thể không hợp lệ, null, hoặc vi phạm các quy tắc aliasing. Sự tách biệt này cho phép chuẩn bị các con trỏ trong safe code trước khi sử dụng chúng trong các khối unsafe có chủ đích.

### #371. Làm thế nào để dereference một raw pointer đúng cách trong Rust?
**Mức độ:** `Senior`

Việc dereference một raw pointer cần một khối unsafe vì trình biên dịch không thể bảo đảm con trỏ hợp lệ. Cú pháp để đọc giá trị được trỏ tới là unsafe { *ptr }. Việc bảo đảm con trỏ không phải null và trỏ tới vùng nhớ hợp lệ, được căn chỉnh là trách nhiệm của lập trình viên.

### #372. Undefined Behavior (UB) trong Rust là gì?
**Mức độ:** `Senior`

Undefined Behavior là trạng thái trong đó chương trình vi phạm các bất biến của ngôn ngữ, khiến hành vi của nó không thể dự đoán được. Compiler có thể tối ưu hóa với giả định rằng UB không bao giờ xảy ra, điều này có thể tạo ra kết quả bất ngờ hoặc crash. Trong Rust, UB chỉ có thể xảy ra trong unsafe code, và việc tránh nó là trách nhiệm của lập trình viên.

### #373. Ví dụ nào sau đây cấu thành một Undefined Behavior trong Rust?
**Mức độ:** `Senior`

Tạo hai tham chiếu khả biến đến cùng một dữ liệu đồng thời và sử dụng chúng là một UB điển hình trong Rust vì nó vi phạm quy tắc cơ bản của borrow checker. Ngay cả trong unsafe, quy tắc này phải được tuân thủ để tránh data races và hỏng bộ nhớ. Compiler tối ưu hóa với giả định rằng không có aliasing khả biến nào tồn tại.

### #374. unsafe fn trong Rust là gì?
**Mức độ:** `Senior`

Một unsafe fn được khai báo bằng unsafe fn và chỉ có thể được gọi từ một unsafe block. Nó cho biết rằng bên gọi phải duy trì các bất biến nhất định mà compiler không thể xác minh (như tính hợp lệ của pointer). Bản thân hàm có thể chứa unsafe code mà không cần khối tường minh vì toàn bộ thân hàm ngầm định là unsafe.

### #375. unsafe trait trong Rust là gì và khi nào dùng nó?
**Mức độ:** `Senior`

Một unsafe trait được khai báo bằng unsafe trait và việc triển khai nó yêu cầu unsafe impl. Nó được dùng khi việc triển khai trait đúng cách là thiết yếu cho safety của chương trình và không thể được compiler xác minh. Các ví dụ điển hình là Send và Sync, vốn đảm bảo thread safety.

### #376. Trait Send đảm bảo điều gì trong Rust?
**Mức độ:** `Senior`

Trait Send cho biết rằng một kiểu có thể được chuyển (moved) một cách an toàn sang thread khác. Hầu hết các kiểu đều là Send theo mặc định, nhưng những kiểu chứa con trỏ không thread-safe như Rc<T> hoặc raw pointers thì không. Send là một unsafe trait vì việc triển khai không đúng có thể gây ra data races.

### #377. Trait Sync đảm bảo điều gì trong Rust?
**Mức độ:** `Senior`

Trait Sync cho biết một kiểu có thể được chia sẻ giữa các thread thông qua tham chiếu bất biến (&T). Về mặt hình thức, T là Sync nếu &T là Send. Các kiểu có interior mutability không được đồng bộ như Cell<T> và RefCell<T> không phải là Sync vì chúng cho phép thay đổi qua &T mà không có sự đồng bộ.

### #378. Vai trò của từ khóa extern trong ngữ cảnh FFI của Rust là gì?
**Mức độ:** `Senior`

Từ khóa extern cho phép khai báo các hàm sử dụng calling convention bên ngoài (như C) và phơi bày các hàm Rust cho các ngôn ngữ khác. extern "C" fn khai báo một hàm với calling convention C, và extern block cho phép khai báo các hàm bên ngoài để gọi từ Rust.

### #379. Làm thế nào để khai báo và gọi một hàm C bên ngoài từ Rust?
**Mức độ:** `Senior`

Để gọi một hàm C, hãy khai báo nó trong một khối extern "C" cùng với chữ ký của nó, rồi gọi nó trong một khối unsafe. Lời gọi này là unsafe vì trình biên dịch Rust không thể xác minh rằng hàm C tuân thủ các bất biến đã khai báo của nó (kiểu, null-safety, v.v.).

### #380. Sử dụng thuộc tính nào để phơi bày một hàm Rust với calling convention C?
**Mức độ:** `Senior`

Thuộc tính #[no_mangle] kết hợp với extern "C" cho phép phơi bày một hàm Rust để có thể gọi từ C. #[no_mangle] ngăn trình biên dịch thay đổi tên hàm (name mangling), và extern "C" đảm bảo calling convention tương thích với C.

### #381. Thực hành tốt nhất để đóng gói mã unsafe trong Rust là gì?
**Mức độ:** `Senior`

Thực hành tốt nhất là đóng gói mã unsafe trong một hàm hoặc phương thức safe phơi bày một API an toàn. Lớp trừu tượng safe này phải đảm bảo rằng tất cả các bất biến unsafe được tuân thủ bên trong, cho phép người dùng gọi mã mà không cần khối unsafe và không có rủi ro UB.

### #382. Nên dùng phương thức nào để đọc một giá trị từ raw pointer mà không lấy ownership?
**Mức độ:** `Senior`

Phương thức ptr.read() hoặc ptr::read(ptr) đọc giá trị được trỏ tới mà không di chuyển (move) nó và không làm vô hiệu con trỏ nguồn. Nó thực hiện sao chép bit-by-bit giá trị. Với các kiểu triển khai Copy, kết quả giống hệt deref, nhưng với các kiểu khác thì sự khác biệt này rất quan trọng.

### #383. Sự khác biệt giữa std::ptr::read và std::ptr::read_volatile là gì?
**Mức độ:** `Senior`

read_volatile ngăn trình biên dịch sắp xếp lại hoặc loại bỏ thao tác đọc, đảm bảo việc truy cập bộ nhớ thực sự diễn ra. Điều này rất cần thiết cho mã tương tác với hardware (memory-mapped I/O) hoặc bộ nhớ chia sẻ, nơi giá trị có thể thay đổi độc lập với chương trình Rust.

### #384. Nên dùng công cụ nào để tự động tạo bindings Rust từ các headers C?
**Mức độ:** `Senior`

bindgen là công cụ tiêu chuẩn để tự động tạo bindings Rust từ headers C/C++. Nó parse các tệp .h và tạo mã Rust với các khai báo extern phù hợp, các kiểu FFI tương ứng và tài liệu. Điều này tránh phải viết thủ công hàng trăm khai báo FFI.

### #385. Tại sao việc truy cập các trường của một union Rust lại cần một khối unsafe?
**Mức độ:** `Senior`

Các union cho phép lưu trữ những kiểu khác nhau trong cùng một vùng bộ nhớ, nhưng Rust không thể biết kiểu nào đang được lưu trữ. Đọc một trường với kiểu sai sẽ diễn giải các bit không chính xác, gây ra Undefined Behavior. Lập trình viên phải đảm bảo trường được đọc tương ứng với kiểu hiện đang được lưu trữ.
