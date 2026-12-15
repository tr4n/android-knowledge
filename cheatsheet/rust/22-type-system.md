# 22. Type System

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#428** (`Senior`) — Zero-cost abstraction trong Rust là gì?
- **#429** (`Senior`) — Lợi ích chính của newtype pattern trong Rust là gì?
- **#430** (`Senior`) — Làm thế nào để khai báo một type alias trong Rust?
- **#431** (`Senior`) — Sự khác biệt giữa type alias và newtype về mặt type safety là gì?
- **#432** (`Senior`) — Phantom type trong Rust là gì?
- **#433** (`Senior`) — Làm thế nào để sử dụng PhantomData để khai báo một phantom type?
- **#434** (`Senior`) — const generics trong Rust là gì?
- **#435** (`Senior`) — Một trường hợp sử dụng điển hình của const generics là gì?
- **#436** (`Senior`) — Vai trò của newtype pattern trong việc vượt qua orphan rule là gì?
- **#437** (`Senior`) — Làm thế nào để truy cập giá trị bên trong của một newtype được định nghĩa là struct Wrapper(T)?
- **#438** (`Senior`) — Tại sao việc triển khai Deref cho một newtype có thể gây vấn đề?
- **#439** (`Senior`) — Lợi ích của việc dùng phantom types để mã hóa state trong type system là gì?
- **#440** (`Senior`) — Dùng cú pháp nào để khai báo một const generic trong struct?
- **#441** (`Senior`) — Kích thước bộ nhớ của một newtype struct Wrapper(T) so với T là bao nhiêu?
- **#442** (`Senior`) — Trình biên dịch Rust đạt được zero-cost abstraction cho iterator bằng cách nào?
- **#443** (`Senior`) — Những kiểu nào có thể được dùng làm tham số const generic trong Rust stable?
- **#444** (`Senior`) — typestate pattern là gì và nó sử dụng phantom type như thế nào?
- **#445** (`Senior`) — Một kiểu phải triển khai trait nào để có thể dùng trong các phép toán số học với const generics?
- **#446** (`Senior`) — type aliases có thể đơn giản hóa việc sử dụng các kiểu generic phức tạp như thế nào?
- **#447** (`Senior`) — Sự khác biệt giữa variance covariant và contravariant đối với PhantomData là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #428. Zero-cost abstraction trong Rust là gì?
**Mức độ:** `Senior`

Zero-cost abstraction là một trừu tượng không gây ra bất kỳ chi phí runtime nào so với mã tương đương được viết thủ công. Trình biên dịch Rust tối ưu hóa các trừu tượng này để mã được sinh ra hiệu quả như mã low-level viết tay, không có overhead bổ sung.

### #429. Lợi ích chính của newtype pattern trong Rust là gì?
**Mức độ:** `Senior`

Newtype pattern tạo ra một kiểu mới riêng biệt bao bọc một kiểu hiện có, cung cấp an toàn kiểu tại compile time. Điều này ngăn việc nhầm lẫn giữa các giá trị có cùng kiểu cơ sở nhưng mang ý nghĩa khác nhau, như user ID và product ID đều được biểu diễn bằng số nguyên.

### #430. Làm thế nào để khai báo một type alias trong Rust?
**Mức độ:** `Senior`

Một type alias được khai báo bằng từ khóa type theo sau là tên alias và kiểu đích. Ví dụ, type Kilometers = i32 tạo một alias cho i32. Khác với newtype pattern, một type alias không phải là một kiểu mới riêng biệt mà chỉ là một từ đồng nghĩa có thể dùng thay thế cho kiểu gốc.

### #431. Sự khác biệt giữa type alias và newtype về mặt type safety là gì?
**Mức độ:** `Senior`

Một type alias chỉ là một từ đồng nghĩa của kiểu gốc và có thể dùng thay thế cho nhau mà không cần bất kỳ kiểm tra bổ sung nào từ trình biên dịch. Một newtype tạo ra một kiểu riêng biệt không thể trộn lẫn với các kiểu khác, ngay cả khi kiểu nền tảng giống hệt nhau, qua đó mang lại type safety tốt hơn.

### #432. Phantom type trong Rust là gì?
**Mức độ:** `Senior`

Một phantom type là một tham số kiểu generic không được sử dụng trong các trường của struct mà phục vụ việc mã hóa thông tin ở cấp độ hệ thống kiểu. Nó cho phép thêm các ràng buộc kiểu tại compile time mà không ảnh hưởng đến biểu diễn bộ nhớ hay hiệu năng runtime.

### #433. Làm thế nào để sử dụng PhantomData để khai báo một phantom type?
**Mức độ:** `Senior`

PhantomData là một marker type từ thư viện chuẩn, báo cho trình biên dịch biết rằng một struct về mặt logic có sử dụng kiểu T dù nó không xuất hiện trong các trường của struct. Nó được dùng với cú pháp _marker: PhantomData<T> để thỏa mãn các ràng buộc variance và yêu cầu sử dụng tham số generic.

### #434. const generics trong Rust là gì?
**Mức độ:** `Senior`

Const generics cho phép tham số hóa một kiểu hoặc một hàm bằng một giá trị hằng được biết tại compile time, chẳng hạn như một số nguyên. Ví dụ, bạn có thể định nghĩa một mảng generic có kích thước cố định với struct Array<T, const N: usize>. Điều này cho phép trừu tượng hóa theo kích thước mà không phải hy sinh các kiểm tra tại compile time.

### #435. Một trường hợp sử dụng điển hình của const generics là gì?
**Mức độ:** `Senior`

Const generics đặc biệt hữu ích để tạo các mảng generic có kích thước cố định, ma trận có kích thước được biết tại compile time, hoặc các buffer có kích thước tham số hóa được. Điều này cho phép trình biên dịch kiểm tra kích thước và tối ưu hóa mã nhờ biết được kích thước chính xác lúc biên dịch.

### #436. Vai trò của newtype pattern trong việc vượt qua orphan rule là gì?
**Mức độ:** `Senior`

orphan rule cấm triển khai một trait bên ngoài cho một type bên ngoài. newtype pattern tạo ra một type cục bộ bao bọc (wrapper) type bên ngoài, từ đó cho phép triển khai bất kỳ trait nào trên type cục bộ mới này. Đây là kỹ thuật phổ biến để thêm hành vi cho các type từ thư viện bên thứ ba.

### #437. Làm thế nào để truy cập giá trị bên trong của một newtype được định nghĩa là struct Wrapper(T)?
**Mức độ:** `Senior`

Để truy cập giá trị bên trong của một newtype tuple struct, dùng cú pháp .0 để truy cập trường đầu tiên (và duy nhất). Ví dụ, nếu let w = Wrapper(42) thì w.0 cho ra 42. Bạn cũng có thể dùng pattern matching với let Wrapper(inner) = w để trích xuất giá trị.

### #438. Tại sao việc triển khai Deref cho một newtype có thể gây vấn đề?
**Mức độ:** `Senior`

Triển khai Deref trên một newtype kích hoạt coercion tự động sang type bên trong, điều này có thể vượt qua tính đóng gói và an toàn kiểu mà newtype lẽ ra phải cung cấp. Các phương thức của type bên trong trở nên có thể truy cập trực tiếp, làm giảm sự phân biệt giữa wrapper và type được bao bọc.

### #439. Lợi ích của việc dùng phantom types để mã hóa state trong type system là gì?
**Mức độ:** `Senior`

phantom types cho phép mã hóa state hoặc thuộc tính trực tiếp vào type system, khiến các chuyển đổi state không hợp lệ không thể biên dịch được. Ví dụ, một file có thể được gán kiểu Open hoặc Closed, ngăn việc gọi write trên file đã đóng ngay tại compile time.

### #440. Dùng cú pháp nào để khai báo một const generic trong struct?
**Mức độ:** `Senior`

Cú pháp của const generic dùng từ khóa const theo sau là tên tham số và kiểu của nó. Ví dụ, struct Buffer<T, const N: usize> khai báo một struct với kiểu T và hằng số N kiểu usize. Kiểu của const generic phải là kiểu nguyên thủy hoặc một số kiểu được trình biên dịch cho phép.

### #441. Kích thước bộ nhớ của một newtype struct Wrapper(T) so với T là bao nhiêu?
**Mức độ:** `Senior`

Một newtype có kích thước bộ nhớ giống hệt với kiểu mà nó bao bọc nhờ tối ưu hóa của trình biên dịch Rust. Đây là một bảo đảm của ngôn ngữ cho các struct một trường, khiến newtype pattern thực sự zero-cost về mặt biểu diễn bộ nhớ.

### #442. Trình biên dịch Rust đạt được zero-cost abstraction cho iterator bằng cách nào?
**Mức độ:** `Senior`

Trình biên dịch Rust dùng monomorphization để chuyên biệt hóa mã iterator generic cho từng kiểu cụ thể được sử dụng. Kết hợp với inlining tích cực, kỹ thuật này loại bỏ các lời gọi hàm ảo và tạo ra mã hiệu quả ngang với vòng lặp for viết tay bằng C.

### #443. Những kiểu nào có thể được dùng làm tham số const generic trong Rust stable?
**Mức độ:** `Senior`

Trong Rust stable, const generics hỗ trợ các kiểu integer (i8, u8, i32, usize, v.v.), boolean (bool) và character (char). Các kiểu phức tạp hơn như string, float hay kiểu tùy chỉnh vẫn chưa được hỗ trợ trong stable, mặc dù một số có sẵn trong nightly.

### #444. typestate pattern là gì và nó sử dụng phantom type như thế nào?
**Mức độ:** `Senior`

typestate pattern dùng phantom type để mã hóa trạng thái của một đối tượng trực tiếp vào kiểu của nó. Ví dụ, Builder<Incomplete> và Builder<Complete> là hai kiểu khác nhau, cho phép trình biên dịch xác minh rằng chỉ một builder hoàn chỉnh mới có thể gọi phương thức build(). Điều này biến các lỗi runtime thành lỗi biên dịch.

### #445. Một kiểu phải triển khai trait nào để có thể dùng trong các phép toán số học với const generics?
**Mức độ:** `Senior`

Để thực hiện các phép toán số học trên const generics, không cần trait cụ thể nào vì các phép toán được giải quyết tại compile time. Tuy nhiên, đối với các biểu thức phức tạp hơn liên quan đến const generics trong bounds, có thể dùng các tính năng thử nghiệm như generic_const_exprs trên nightly.

### #446. type aliases có thể đơn giản hóa việc sử dụng các kiểu generic phức tạp như thế nào?
**Mức độ:** `Senior`

type aliases cho phép đặt những tên ngắn gọn và có ý nghĩa hơn cho các kiểu generic phức tạp với nhiều tham số. Ví dụ, type Result<T> = std::result::Result<T, MyError> tạo ra một alias giúp tránh lặp lại kiểu lỗi mỗi lần sử dụng, cải thiện khả năng đọc và bảo trì mã.

### #447. Sự khác biệt giữa variance covariant và contravariant đối với PhantomData là gì?
**Mức độ:** `Senior`

PhantomData<T> là covariant đối với T, nghĩa là một kiểu Container<&'long str> có thể được dùng ở nơi mong đợi Container<&'short str> nếu 'long outlive 'short. PhantomData<fn(T)> là contravariant, đảo ngược mối quan hệ này. variance ảnh hưởng đến cách lifetime và subtype tương tác với generic.
