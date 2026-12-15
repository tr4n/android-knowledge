# 11. Smart Pointers

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#208** (`Mid-level`) — Trường hợp sử dụng chính của Box<T> trong Rust là gì?
- **#209** (`Mid-level`) — Làm thế nào để định nghĩa một kiểu đệ quy như danh sách liên kết trong Rust?
- **#210** (`Mid-level`) — Sự khác biệt chính giữa Rc<T> và Arc<T> là gì?
- **#211** (`Mid-level`) — Trait Deref cho phép làm gì trong Rust?
- **#212** (`Mid-level`) — Interior mutability (tính khả biến nội tại) trong Rust là gì?
- **#213** (`Mid-level`) — Điều gì xảy ra khi cố gắng borrow mutable một RefCell<T> hai lần cùng lúc?
- **#214** (`Mid-level`) — Làm thế nào để tạo một instance Rc<T> mới chia sẻ cùng dữ liệu với một instance đã tồn tại?
- **#215** (`Mid-level`) — Khi nào trait Drop được gọi cho một giá trị trong Rust?
- **#216** (`Mid-level`) — Làm thế nào để buộc giải phóng sớm một giá trị trước khi kết thúc scope của nó?
- **#217** (`Mid-level`) — Vấn đề của các chu trình tham chiếu khi dùng Rc<T> là gì?
- **#218** (`Mid-level`) — Làm thế nào để tránh các chu trình tham chiếu với Rc<T>?
- **#219** (`Mid-level`) — Sự khác biệt giữa Cell<T> và RefCell<T> là gì?
- **#220** (`Mid-level`) — Làm thế nào để kết hợp Rc<T> và RefCell<T> để có quyền truy cập có thể thay đổi được chia sẻ?
- **#221** (`Mid-level`) — Phương thức Weak::upgrade() trả về gì?
- **#222** (`Mid-level`) — Tại sao Rc<T> không triển khai trait Send?
- **#223** (`Mid-level`) — Deref coercion trong Rust là gì?
- **#224** (`Mid-level`) — Chữ ký của trait Deref là gì?
- **#225** (`Mid-level`) — Làm thế nào để lấy số lượng strong reference của một Rc<T>?
- **#226** (`Mid-level`) — Khi nào nên dùng Arc<Mutex<T>> thay vì Rc<RefCell<T>>?
- **#227** (`Mid-level`) — Điều gì xảy ra nếu Drop được implement cho một kiểu cũng implement Copy?
- **#228** (`Mid-level`) — Làm thế nào để tạo một Weak<T> từ một Rc<T>?
- **#229** (`Mid-level`) — Dùng phương thức nào để kiểm tra xem việc borrow RefCell có khả thi mà không gây panic?

---

## Câu hỏi & Câu trả lời nhanh

### #208. Trường hợp sử dụng chính của Box<T> trong Rust là gì?
**Mức độ:** `Mid-level`

Box<T> cấp phát dữ liệu trên heap thay vì stack. Điều này hữu ích cho các kiểu có kích thước không xác định tại thời điểm biên dịch (kiểu đệ quy), để chuyển ownership của dữ liệu lớn mà không cần sao chép, hoặc để tạo trait object. Bản thân con trỏ Box có kích thước cố định trên stack.

### #209. Làm thế nào để định nghĩa một kiểu đệ quy như danh sách liên kết trong Rust?
**Mức độ:** `Mid-level`

Một kiểu đệ quy trực tiếp như enum List { Cons(i32, List), Nil } không biên dịch được vì trình biên dịch không thể xác định kích thước. Sử dụng Box<List> tạo ra một mức gián tiếp với kích thước cố định (con trỏ), cho phép trình biên dịch tính được kích thước của kiểu.

### #210. Sự khác biệt chính giữa Rc<T> và Arc<T> là gì?
**Mức độ:** `Mid-level`

Rc (Reference Counted) sử dụng bộ đếm tham chiếu không atomic, giúp nó hiệu năng cao hơn nhưng chỉ giới hạn trong một luồng. Arc (Atomically Reference Counted) sử dụng các thao tác atomic cho bộ đếm, cho phép chia sẻ giữa các luồng nhưng có một chút overhead về hiệu năng.

### #211. Trait Deref cho phép làm gì trong Rust?
**Mức độ:** `Mid-level`

Trait Deref cho phép tùy chỉnh hành vi của toán tử giải tham chiếu (*). Nó cũng kích hoạt deref coercion, cho phép trình biên dịch tự động chuyển đổi một tham chiếu tới kiểu triển khai Deref thành tham chiếu tới kiểu đích, chẳng hạn &Box<T> thành &T.

### #212. Interior mutability (tính khả biến nội tại) trong Rust là gì?
**Mức độ:** `Mid-level`

Interior mutability là một design pattern cho phép thay đổi dữ liệu ngay cả khi đang tồn tại các tham chiếu immutable đến dữ liệu đó. Nó sử dụng các kiểu như RefCell<T> hoặc Cell<T>, vốn chuyển việc kiểm tra borrow sang runtime thay vì lúc biên dịch.

### #213. Điều gì xảy ra khi cố gắng borrow mutable một RefCell<T> hai lần cùng lúc?
**Mức độ:** `Mid-level`

RefCell<T> áp dụng các quy tắc borrow tại runtime. Nếu borrow_mut() được gọi hai lần mà chưa giải phóng borrow đầu tiên, chương trình sẽ panic. Đây là cái giá của interior mutability: các lỗi borrow trở thành lỗi runtime thay vì lỗi lúc biên dịch.

### #214. Làm thế nào để tạo một instance Rc<T> mới chia sẻ cùng dữ liệu với một instance đã tồn tại?
**Mức độ:** `Mid-level`

Phương thức Rc::clone() tăng bộ đếm tham chiếu và trả về một Rc mới trỏ tới cùng dữ liệu. Khác với deep clone, thao tác này tốn ít chi phí vì nó chỉ sao chép con trỏ và tăng một bộ đếm số nguyên.

### #215. Khi nào trait Drop được gọi cho một giá trị trong Rust?
**Mức độ:** `Mid-level`

Trait Drop được compiler gọi tự động khi một giá trị ra khỏi phạm vi của nó. Điều này cho phép giải phóng các tài nguyên như bộ nhớ heap, các file đang mở hoặc các kết nối mạng. Thứ tự drop tuân theo thứ tự ngược lại với thứ tự tạo biến.

### #216. Làm thế nào để buộc giải phóng sớm một giá trị trước khi kết thúc scope của nó?
**Mức độ:** `Mid-level`

Hàm std::mem::drop() buộc giải phóng một giá trị trước khi kết thúc scope của nó. Điều này hữu ích để giải phóng các tài nguyên như lock sớm hơn dự kiến. Bạn không thể gọi value.drop() trực tiếp vì compiler đã tự động gọi nó.

### #217. Vấn đề của các chu trình tham chiếu khi dùng Rc<T> là gì?
**Mức độ:** `Mid-level`

Các chu trình tham chiếu với Rc<T> tạo ra rò rỉ bộ nhớ. Nếu A tham chiếu B và B tham chiếu A qua Rc, các bộ đếm không bao giờ về không ngay cả khi không còn biến bên ngoài nào tham chiếu các giá trị này. Bộ nhớ không bao giờ được giải phóng vì mỗi phần tử giữ cho phần tử kia tồn tại.

### #218. Làm thế nào để tránh các chu trình tham chiếu với Rc<T>?
**Mức độ:** `Mid-level`

Weak<T> là phiên bản không sở hữu của Rc<T> và không làm tăng strong count. Khi tất cả các tham chiếu Rc được giải phóng, giá trị sẽ bị hủy ngay cả khi vẫn còn các tham chiếu Weak. Để truy cập giá trị, cần gọi upgrade(), hàm này trả về Option<Rc<T>>.

### #219. Sự khác biệt giữa Cell<T> và RefCell<T> là gì?
**Mức độ:** `Mid-level`

Cell<T> hoạt động bằng cách sao chép: bạn có thể get() và set() toàn bộ giá trị nhưng không thể lấy được tham chiếu. RefCell<T> hoạt động bằng cách mượn (borrow): bạn có thể lấy tham chiếu (&T qua borrow(), &mut T qua borrow_mut()). Cell<T> nhẹ hơn nhưng giới hạn ở các kiểu Copy.

### #220. Làm thế nào để kết hợp Rc<T> và RefCell<T> để có quyền truy cập có thể thay đổi được chia sẻ?
**Mức độ:** `Mid-level`

Pattern Rc<RefCell<T>> cho phép có nhiều owner (Rc) đối với dữ liệu có thể thay đổi (RefCell). Mỗi owner có thể chỉnh sửa giá trị thông qua borrow_mut(). Đây là một pattern phổ biến cho các đồ thị hoặc cây có tham chiếu cha/con lẫn nhau.

### #221. Phương thức Weak::upgrade() trả về gì?
**Mức độ:** `Mid-level`

Weak::upgrade() trả về Option<Rc<T>>. Nó trả về Some(Rc<T>) nếu giá trị vẫn còn tồn tại (strong count > 0), hoặc None nếu giá trị đã được giải phóng. Điều này cần thiết vì Weak không đảm bảo rằng giá trị vẫn còn tồn tại.

### #222. Tại sao Rc<T> không triển khai trait Send?
**Mức độ:** `Mid-level`

Rc<T> sử dụng bộ đếm tham chiếu không nguyên tử (non-atomic) và không thread-safe. Nếu hai thread sửa đổi bộ đếm cùng lúc, nó sẽ gây ra data race. Arc<T> sử dụng các thao tác nguyên tử (atomic) cho bộ đếm và triển khai Send và Sync.

### #223. Deref coercion trong Rust là gì?
**Mức độ:** `Mid-level`

Deref coercion là một phép chuyển đổi tự động được trình biên dịch thực hiện trên các kiểu triển khai Deref. Ví dụ, từ &String sang &str, hoặc từ &Box<T> sang &T. Điều này cho phép sử dụng &String ở bất cứ nơi nào mong đợi &str mà không cần chuyển đổi tường minh.

### #224. Chữ ký của trait Deref là gì?
**Mức độ:** `Mid-level`

Trait Deref định nghĩa một associated type Target và một phương thức deref() trả về &Self::Target. Điều này cho phép toán tử * chuyển đổi &T thành &Target. Trait DerefMut tương tự nhưng trả về &mut Self::Target cho các dereference mutable.

### #225. Làm thế nào để lấy số lượng strong reference của một Rc<T>?
**Mức độ:** `Mid-level`

Rc::strong_count(&rc) trả về số lượng strong reference (Rc) trỏ đến giá trị. Rc::weak_count(&rc) trả về số lượng weak reference (Weak). Các hàm này hữu ích cho việc debugging và hiểu hành vi của chương trình.

### #226. Khi nào nên dùng Arc<Mutex<T>> thay vì Rc<RefCell<T>>?
**Mức độ:** `Mid-level`

Arc<Mutex<T>> cần thiết cho việc chia sẻ mutable giữa các thread. Arc cung cấp đếm nguyên tử thread-safe, và Mutex cung cấp loại trừ lẫn nhau (mutual exclusion) cho tính mutable. Rc<RefCell<T>> không thread-safe và chỉ có thể dùng trong ngữ cảnh single-thread.

### #227. Điều gì xảy ra nếu Drop được implement cho một kiểu cũng implement Copy?
**Mức độ:** `Mid-level`

Điều này là không thể trong Rust. Các kiểu Copy được sao chép theo từng bit và sẽ không rõ khi nào nên gọi drop(). Nếu drop() được gọi trên mỗi bản sao, nó sẽ gây ra double-free. Trình biên dịch từ chối implement cả hai trait trên cùng một kiểu.

### #228. Làm thế nào để tạo một Weak<T> từ một Rc<T>?
**Mức độ:** `Mid-level`

Phương thức Rc::downgrade(&rc) tạo một Weak<T> từ một Rc<T>. Thao tác này tăng weak count nhưng không tăng strong count. Weak tạo ra có thể gọi upgrade() sau đó để thử lấy một Rc, trả về None nếu giá trị đã được giải phóng.

### #229. Dùng phương thức nào để kiểm tra xem việc borrow RefCell có khả thi mà không gây panic?
**Mức độ:** `Mid-level`

Các phương thức try_borrow() và try_borrow_mut() trả về Result thay vì gây panic. Chúng trả về Ok(Ref) hoặc Ok(RefMut) nếu việc borrow hợp lệ, hoặc Err(BorrowError) nếu việc borrow vi phạm quy tắc. Điều này hữu ích khi panic không được chấp nhận.
