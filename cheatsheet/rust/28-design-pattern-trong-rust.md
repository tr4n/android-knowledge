# 28. Design Pattern trong Rust

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#552** (`Senior`) — Lợi ích chính của Builder pattern trong Rust so với một constructor có nhiều tham số là gì?
- **#553** (`Senior`) — Trong Newtype pattern, việc bọc một kiểu primitive trong một tuple struct giải quyết vấn đề gì?
- **#554** (`Senior`) — Pattern RAII đảm bảo việc giải phóng tài nguyên trong Rust như thế nào?
- **#555** (`Senior`) — Nguyên lý của Typestate pattern để mã hóa các trạng thái của đối tượng trong type system là gì?
- **#556** (`Senior`) — Pattern error handling nào được khuyến nghị để truyền lỗi kèm theo ngữ cảnh bổ sung?
- **#557** (`Senior`) — Trong trường hợp nào nên dùng RefCell<T> cho interior mutability thay vì Cell<T>?
- **#558** (`Senior`) — Làm thế nào để triển khai pattern Builder với việc kiểm tra compile-time các trường bắt buộc?
- **#559** (`Senior`) — Lợi ích của pattern Newtype khi triển khai một trait bên ngoài trên một kiểu bên ngoài là gì?
- **#560** (`Senior`) — Mẫu RAII áp dụng cho lock với MutexGuard như thế nào?
- **#561** (`Senior`) — Nên dùng tổ hợp smart pointer nào cho interior mutability thread-safe với ownership chia sẻ?
- **#562** (`Senior`) — Mẫu thiserror tạo điều kiện thuận lợi cho việc tạo các lỗi custom với source được nối chuỗi như thế nào?
- **#563** (`Senior`) — Nên dùng mẫu nào để biểu diễn một kết nối TCP với các trạng thái Open, Closed và Listening riêng biệt?
- **#564** (`Senior`) — Làm thế nào để triển khai pattern Extension Trait nhằm thêm các phương thức vào một kiểu đã tồn tại?
- **#565** (`Senior`) — Rủi ro chính của RefCell là gì và làm thế nào để giảm thiểu nó trong mã production?
- **#566** (`Senior`) — Pattern Visitor được triển khai theo cách idiomatic trong Rust như thế nào?
- **#567** (`Senior`) — Nên dùng pattern nào để đảm bảo một file được đóng ngay cả khi xảy ra panic hoặc early return?
- **#568** (`Senior`) — Làm thế nào để triển khai pattern Singleton theo cách thread-safe trong Rust?
- **#569** (`Senior`) — Pattern Deref coercion mang lại lợi ích gì cho các kiểu wrapper như String sang &str?
- **#570** (`Senior`) — Pattern Handle tránh các vấn đề tự tham chiếu trong cấu trúc dữ liệu như thế nào?
- **#571** (`Senior`) — Sự khác biệt giữa anyhow và thiserror trong việc xử lý lỗi ở Rust là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #552. Lợi ích chính của Builder pattern trong Rust so với một constructor có nhiều tham số là gì?
**Mức độ:** `Senior`

Builder pattern cho phép xây dựng đối tượng dễ đọc và linh hoạt bằng cách chuỗi các phương thức fluent. Trong Rust, nó tránh các lỗi liên quan đến thứ tự tham số, cho phép giá trị mặc định và làm cho code tự ghi tài liệu. Khác với một constructor có nhiều tham số theo vị trí, Builder làm cho mỗi trường trở nên rõ ràng thông qua tên phương thức của nó.

### #553. Trong Newtype pattern, việc bọc một kiểu primitive trong một tuple struct giải quyết vấn đề gì?
**Mức độ:** `Senior`

Newtype pattern tạo ra một kiểu riêng biệt ở cấp độ type system, ngăn chặn sự nhầm lẫn giữa các giá trị khác nhau về mặt ngữ nghĩa nhưng có cùng kiểu cơ sở. Ví dụ, UserId(u64) và ProductId(u64) không tương thích tại compile-time, tránh các bug khi một ID sản phẩm được truyền vào nơi mong đợi một ID người dùng. Pattern này có chi phí runtime bằng không nhờ đảm bảo biểu diễn bộ nhớ giống hệt nhau.

### #554. Pattern RAII đảm bảo việc giải phóng tài nguyên trong Rust như thế nào?
**Mức độ:** `Senior`

RAII (Resource Acquisition Is Initialization) gắn vòng đời của một tài nguyên với scope của một biến. Trong Rust, trait Drop được gọi tự động khi một giá trị ra khỏi scope, đảm bảo việc giải phóng tài nguyên một cách xác định mà không cần garbage collector. Pattern này là nền tảng cho file, kết nối mạng, lock và bất kỳ tài nguyên nào cần dọn dẹp tường minh.

### #555. Nguyên lý của Typestate pattern để mã hóa các trạng thái của đối tượng trong type system là gì?
**Mức độ:** `Senior`

Typestate pattern sử dụng các kiểu generic hoặc các struct riêng biệt để biểu diễn từng trạng thái của đối tượng. Các chuyển đổi trạng thái là các phương thức tiêu thụ self và trả về một kiểu mới biểu diễn trạng thái tiếp theo. Điều này cho phép trình biên dịch xác minh tĩnh rằng các thao tác được gọi theo đúng thứ tự, loại bỏ các lỗi trạng thái không hợp lệ tại runtime.

### #556. Pattern error handling nào được khuyến nghị để truyền lỗi kèm theo ngữ cảnh bổ sung?
**Mức độ:** `Senior`

Pattern error context sử dụng các crate như anyhow hoặc thiserror để làm phong phú lỗi với thông tin ngữ cảnh. Phương thức context() hoặc with_context() thêm một thông điệp mô tả trong khi vẫn giữ nguyên lỗi gốc. Điều này cho phép xây dựng một chuỗi lỗi có thể truy vết, hỗ trợ debugging trong môi trường production mà không mất đi nguyên nhân gốc rễ.

### #557. Trong trường hợp nào nên dùng RefCell<T> cho interior mutability thay vì Cell<T>?
**Mức độ:** `Senior`

RefCell<T> nên được sử dụng khi cần các tham chiếu có thể thay đổi đến nội dung (&mut T), vì Cell<T> chỉ cho phép thay thế hoàn toàn giá trị (get/set). RefCell cho phép borrow nội dung qua borrow() và borrow_mut(), kiểm tra các quy tắc borrowing tại runtime. Cell bị giới hạn ở các kiểu Copy vì nó sao chép giá trị mỗi lần truy cập.

### #558. Làm thế nào để triển khai pattern Builder với việc kiểm tra compile-time các trường bắt buộc?
**Mức độ:** `Senior`

Ta kết hợp pattern Builder với Typestate bằng cách dùng generics PhantomData để theo dõi những trường nào đã được thiết lập. Mỗi phương thức setter trả về một Builder với kiểu khác đánh dấu trường đó là đã có. Phương thức build() chỉ tồn tại trên kiểu cuối cùng nơi tất cả các trường bắt buộc được đánh dấu là đã có, đảm bảo tại compile-time rằng không có gì bị bỏ sót.

### #559. Lợi ích của pattern Newtype khi triển khai một trait bên ngoài trên một kiểu bên ngoài là gì?
**Mức độ:** `Senior`

Trong Rust, orphan rule cấm việc triển khai một trait bên ngoài trên một kiểu bên ngoài. Pattern Newtype lách qua giới hạn này bằng cách tạo một kiểu wrapper cục bộ bao quanh kiểu bên ngoài. Khi đó, bất kỳ trait nào cũng có thể được triển khai trên wrapper cục bộ này. Việc triển khai Deref cho phép truy cập dễ dàng các phương thức của kiểu bên trong.

### #560. Mẫu RAII áp dụng cho lock với MutexGuard như thế nào?
**Mức độ:** `Senior`

MutexGuard là một ví dụ điển hình của RAII cho lock. Khi gọi mutex.lock(), ta nhận được một MutexGuard giữ lock. Guard này triển khai Drop: khi ra khỏi scope, lock được giải phóng tự động. Điều này đảm bảo rằng không thể quên giải phóng một lock, ngay cả khi panic hoặc return sớm, tránh được deadlock.

### #561. Nên dùng tổ hợp smart pointer nào cho interior mutability thread-safe với ownership chia sẻ?
**Mức độ:** `Senior`

Arc<Mutex<T>> kết hợp Arc cho ownership chia sẻ thread-safe (đếm tham chiếu nguyên tử) với Mutex cho interior mutability thread-safe. Arc một mình không cho phép mutation, và Mutex một mình không cho phép chia sẻ ownership. Kết hợp lại, chúng cho phép nhiều thread sửa đổi cùng một dữ liệu một cách an toàn, mỗi lần truy cập sẽ lock Mutex.

### #562. Mẫu thiserror tạo điều kiện thuận lợi cho việc tạo các lỗi custom với source được nối chuỗi như thế nào?
**Mức độ:** `Senior`

thiserror cung cấp các macro derive để tự động sinh ra các triển khai Display và Error. Thuộc tính #[source] trên một field tự động thiết lập chuỗi nguyên nhân thông qua Error::source(). Thuộc tính #[from] còn sinh thêm triển khai From cho việc chuyển đổi tự động với toán tử ?. Điều này giảm boilerplate đồng thời giữ cho các lỗi có kiểu và có thể truy vết.

### #563. Nên dùng mẫu nào để biểu diễn một kết nối TCP với các trạng thái Open, Closed và Listening riêng biệt?
**Mức độ:** `Senior`

Mẫu Typestate là lý tưởng để mô hình hóa một kết nối TCP vì mỗi trạng thái có các thao tác hợp lệ khác nhau. Các struct riêng biệt được tạo ra (TcpClosed, TcpListening, TcpOpen) và các phương thức chuyển tiếp tiêu thụ self để trả về kiểu mới. Do đó, connect() trên TcpClosed trả về TcpOpen, và trình biên dịch ngăn việc gọi send() trên một kết nối đã đóng.

### #564. Làm thế nào để triển khai pattern Extension Trait nhằm thêm các phương thức vào một kiểu đã tồn tại?
**Mức độ:** `Senior`

Pattern Extension Trait định nghĩa một trait với các phương thức mới, sau đó cung cấp một blanket implementation cho kiểu mục tiêu. Ví dụ, trait StringExt với fn truncate(&self) rồi impl StringExt for str. Người dùng import trait để truy cập các phương thức. Pattern này phổ biến trong thư viện chuẩn với các trait như IteratorExt.

### #565. Rủi ro chính của RefCell là gì và làm thế nào để giảm thiểu nó trong mã production?
**Mức độ:** `Senior`

RefCell kiểm tra các quy tắc borrowing tại runtime và panic nếu chúng bị vi phạm (double mutable borrow hoặc mutable + immutable đồng thời). Để giảm thiểu rủi ro này, hãy dùng try_borrow() và try_borrow_mut() trả về Result thay vì panic. Trong production, ưu tiên các giải pháp compile-time khi có thể và giới hạn scope của borrow ở mức tối thiểu.

### #566. Pattern Visitor được triển khai theo cách idiomatic trong Rust như thế nào?
**Mức độ:** `Senior`

Trong Rust, pattern Visitor sử dụng enum với match đầy đủ thay vì double dispatch cổ điển của OOP. Một enum được định nghĩa với tất cả các variant có thể có và một hàm match trên enum để áp dụng hành vi phù hợp. Cách tiếp cận này idiomatic hơn vì Rust ưu tiên dữ liệu với hành vi bên ngoài thay vì các đối tượng với phương thức bên trong.

### #567. Nên dùng pattern nào để đảm bảo một file được đóng ngay cả khi xảy ra panic hoặc early return?
**Mức độ:** `Senior`

RAII với trait Drop đảm bảo việc đóng tự động. Trong Rust, File triển khai Drop, tự động đóng file descriptor khi biến ra khỏi scope. Sự đảm bảo này áp dụng ngay cả khi xảy ra panic (trong quá trình stack unwinding) hoặc early return. Đó là lý do close() không bao giờ được gọi thủ công trong Rust idiomatic.

### #568. Làm thế nào để triển khai pattern Singleton theo cách thread-safe trong Rust?
**Mức độ:** `Senior`

Crate once_cell hoặc lazy_static cho phép khởi tạo lười (lazy) một giá trị static theo cách thread-safe. once_cell::sync::Lazy đảm bảo việc khởi tạo chỉ diễn ra một lần duy nhất, ngay cả khi có nhiều thread chạy đồng thời. Từ Rust 1.70, OnceLock trong thư viện chuẩn cung cấp một giải pháp thay thế native. Singleton vẫn là một anti-pattern trong nhiều trường hợp, nên ưu tiên dependency injection.

### #569. Pattern Deref coercion mang lại lợi ích gì cho các kiểu wrapper như String sang &str?
**Mức độ:** `Senior`

Deref coercion cho phép trình biên dịch tự động chuyển đổi một reference đến một kiểu thành reference đến một kiểu khác khi kiểu đầu tiên implement Deref. Nhờ đó, &String tự động trở thành &str ở những nơi cần thiết. Điều này khiến các hàm nhận &str trở nên tiện dụng hơn vì chúng hoạt động với String, &String, hoặc &str mà không cần chuyển đổi tường minh.

### #570. Pattern Handle tránh các vấn đề tự tham chiếu trong cấu trúc dữ liệu như thế nào?
**Mức độ:** `Senior`

Pattern Handle thay thế các reference trực tiếp bằng các chỉ số (index) hoặc định danh trong một collection bên ngoài (arena, slotmap). Thay vì có một Node với &Node cho parent, ta có Node với ParentHandle(usize) đánh chỉ số vào Vec<Node>. Điều này tránh được các vấn đề về lifetime và self-borrowing vì các handle là Copy và không phụ thuộc vào borrow checker.

### #571. Sự khác biệt giữa anyhow và thiserror trong việc xử lý lỗi ở Rust là gì?
**Mức độ:** `Senior`

thiserror được thiết kế cho thư viện: nó tạo ra các kiểu lỗi có cấu trúc và được định kiểu mà người dùng có thể match. anyhow được thiết kế cho ứng dụng: nó cung cấp một kiểu lỗi động (anyhow::Error) bao bọc bất kỳ lỗi nào kèm theo ngữ cảnh. Trên thực tế, một thư viện phơi bày các lỗi thiserror, và ứng dụng tiêu thụ chúng bằng anyhow để có mã ngắn gọn hơn.
