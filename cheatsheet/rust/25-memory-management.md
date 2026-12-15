# 25. Memory Management

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#490** (`Senior`) — Trong Rust, các biến cục bộ thuộc kiểu nguyên thủy như i32 hoặc bool được lưu trữ ở đâu?
- **#491** (`Senior`) — Nên dùng smart pointer nào để cấp phát một giá trị trên heap với một chủ sở hữu duy nhất?
- **#492** (`Senior`) — Mẫu RAII (Resource Acquisition Is Initialization) trong Rust là gì?
- **#493** (`Senior`) — Khi nào trait Drop được gọi tự động trong Rust?
- **#494** (`Senior`) — Làm thế nào để tạo ra rò rỉ bộ nhớ (memory leak) với Rc<T> trong Rust?
- **#495** (`Senior`) — Vai trò của Weak<T> trong việc quản lý các chu trình tham chiếu là gì?
- **#496** (`Senior`) — Pin<T> đảm bảo điều gì trong Rust?
- **#497** (`Senior`) — Sự khác biệt chính giữa global allocator và custom allocator trong Rust là gì?
- **#498** (`Senior`) — std::mem::drop() làm gì và khi nào nó hữu ích?
- **#499** (`Senior`) — std::mem::forget() làm gì và việc sử dụng nó tiềm ẩn rủi ro gì?
- **#500** (`Senior`) — Memory alignment hoạt động như thế nào trong Rust?
- **#501** (`Senior`) — Trait Unpin giải quyết vấn đề gì liên quan đến Pin<T>?
- **#502** (`Senior`) — Làm thế nào để tạo một Pin<Box<T>> cho một giá trị cần được pinned trên heap?
- **#503** (`Senior`) — Sự khác biệt giữa std::mem::size_of::<T>() và std::mem::size_of_val(&v) là gì?
- **#504** (`Senior`) — Tại sao không thể triển khai cả Drop và Copy cho cùng một kiểu?
- **#505** (`Senior`) — Arena allocator là gì và khi nào nên dùng nó trong Rust?
- **#506** (`Senior`) — ManuallyDrop<T> cho phép kiểm soát thủ công việc hủy như thế nào?
- **#507** (`Senior`) — Kích thước bộ nhớ của một Vec<T> rỗng trên stack là bao nhiêu (không tính buffer trên heap)?
- **#508** (`Senior`) — Tối ưu hóa niche-filling hoạt động như thế nào đối với Option<NonNull<T>>?
- **#509** (`Senior`) — #[repr(C)] có tác động gì đến memory layout của một struct?

---

## Câu hỏi & Câu trả lời nhanh

### #490. Trong Rust, các biến cục bộ thuộc kiểu nguyên thủy như i32 hoặc bool được lưu trữ ở đâu?
**Mức độ:** `Senior`

Các biến cục bộ thuộc kiểu nguyên thủy được lưu trên stack. Stack cung cấp việc cấp phát và giải phóng rất nhanh vì nó hoạt động theo nguyên tắc LIFO (Last In, First Out). Các kiểu nguyên thủy có kích thước được biết tại thời điểm biên dịch, cho phép trình biên dịch dành sẵn không gian cần thiết trên stack frame của hàm hiện tại.

### #491. Nên dùng smart pointer nào để cấp phát một giá trị trên heap với một chủ sở hữu duy nhất?
**Mức độ:** `Senior`

Box<T> là smart pointer đơn giản nhất để cấp phát trên heap. Nó đảm bảo quyền sở hữu duy nhất và tự động giải phóng bộ nhớ khi Box ra khỏi scope. Box hữu ích cho các kiểu có kích thước không xác định tại thời điểm biên dịch, cho các cấu trúc lớn không muốn sao chép trên stack, hoặc cho các kiểu đệ quy.

### #492. Mẫu RAII (Resource Acquisition Is Initialization) trong Rust là gì?
**Mức độ:** `Senior`

RAII là một mẫu trong đó tài nguyên (bộ nhớ, tệp, kết nối) được thu nhận khi tạo đối tượng và được giải phóng tự động khi đối tượng bị hủy. Trong Rust, điều này được thực hiện thông qua trait Drop, được gọi tự động khi một giá trị ra khỏi scope. Mẫu này đảm bảo không có tài nguyên nào bị bỏ quên và ngăn chặn rò rỉ bộ nhớ.

### #493. Khi nào trait Drop được gọi tự động trong Rust?
**Mức độ:** `Senior`

Trait Drop được gọi tự động khi một giá trị ra khỏi scope (kết thúc khối, trả về từ hàm, gán lại). Thứ tự hủy tuân theo thứ tự khai báo ngược (LIFO). Trình biên dịch tự động chèn các lời gọi drop(), do đó không bao giờ cần gọi thủ công. Để buộc hủy sớm, hãy dùng std::mem::drop().

### #494. Làm thế nào để tạo ra rò rỉ bộ nhớ (memory leak) với Rc<T> trong Rust?
**Mức độ:** `Senior`

Rò rỉ bộ nhớ có thể xảy ra với Rc<T> bằng cách tạo ra các chu trình tham chiếu. Nếu A chứa một Rc đến B và B chứa một Rc đến A, bộ đếm tham chiếu sẽ không bao giờ về không ngay cả khi không còn biến bên ngoài nào tham chiếu đến chu trình đó. Để ngăn điều này, hãy dùng Weak<T> để phá vỡ chu trình bằng cách tạo một tham chiếu không sở hữu.

### #495. Vai trò của Weak<T> trong việc quản lý các chu trình tham chiếu là gì?
**Mức độ:** `Senior`

Weak<T> tạo ra một tham chiếu không sở hữu tới một giá trị được quản lý bởi Rc<T> hoặc Arc<T>. Khác với Rc, Weak không tăng strong count và không ngăn việc hủy giá trị. Để truy cập giá trị, hãy gọi upgrade(), hàm này trả về Option<Rc<T>>. Điều này cho phép phá vỡ các chu trình trong khi vẫn giữ một tham chiếu có thể quan sát được.

### #496. Pin<T> đảm bảo điều gì trong Rust?
**Mức độ:** `Senior`

Pin<T> đảm bảo rằng một giá trị sẽ không bị di chuyển trong bộ nhớ sau khi đã được pin. Điều này rất quan trọng đối với các kiểu tự tham chiếu (chứa con trỏ tới chính chúng), như các Future được sinh ra bởi async/await. Nếu không có Pin, một thao tác di chuyển sẽ làm vô hiệu các con trỏ nội bộ này. Pin không đảm bảo tính bất biến, mà chỉ đảm bảo không có sự di chuyển.

### #497. Sự khác biệt chính giữa global allocator và custom allocator trong Rust là gì?
**Mức độ:** `Senior`

Global allocator (mặc định là jemalloc hoặc của hệ thống) được dùng cho tất cả các cấp phát heap trong chương trình. Một custom allocator cho phép tối ưu cho các trường hợp cụ thể: arena allocator cho các cấp phát theo nhóm, bump allocator cho các cấp phát tuần tự nhanh, hoặc allocator có tracking để gỡ lỗi. Kể từ Rust 1.28, có thể định nghĩa một global allocator thông qua #[global_allocator].

### #498. std::mem::drop() làm gì và khi nào nó hữu ích?
**Mức độ:** `Senior`

std::mem::drop() nhận quyền sở hữu một giá trị và hủy nó ngay lập tức, gọi phần triển khai Drop của nó nếu có. Nó hữu ích để giải phóng tài nguyên trước khi scope kết thúc một cách tự nhiên, ví dụ giải phóng một lock Mutex trước khi hàm kết thúc, hoặc giải phóng một kết nối ngay khi không còn cần thiết để tối ưu việc sử dụng tài nguyên.

### #499. std::mem::forget() làm gì và việc sử dụng nó tiềm ẩn rủi ro gì?
**Mức độ:** `Senior`

std::mem::forget() nhận quyền sở hữu một giá trị và quên nó đi mà không gọi destructor Drop của nó. Bộ nhớ không bao giờ được giải phóng, có thể gây rò rỉ. Đôi khi nó cần thiết trong unsafe Rust hoặc FFI để chuyển quyền sở hữu cho code bên ngoài. Việc dùng forget không phải là unsafe, nhưng có thể gây rò rỉ tài nguyên nếu dùng sai.

### #500. Memory alignment hoạt động như thế nào trong Rust?
**Mức độ:** `Senior`

Mỗi kiểu trong Rust có một alignment xác định các địa chỉ bộ nhớ hợp lệ để lưu trữ nó. Alignment thường là kích thước của trường nguyên thủy lớn nhất. Compiler có thể thêm padding giữa các trường của struct để tuân thủ alignment. #[repr(C)] buộc một layout tương thích với C, trong khi #[repr(packed)] loại bỏ padding nhưng có thể làm giảm hiệu năng.

### #501. Trait Unpin giải quyết vấn đề gì liên quan đến Pin<T>?
**Mức độ:** `Senior`

Unpin là một marker trait được tự động triển khai cho các kiểu có thể di chuyển ngay cả khi đã pinned. Hầu hết các kiểu đều là Unpin theo mặc định. Các kiểu !Unpin (như Future được sinh ra bởi async) không thể di chuyển sau khi đã pinned. Điều này cho phép Pin<T> là một no-op đối với các kiểu chuẩn trong khi vẫn bảo vệ các kiểu tự tham chiếu.

### #502. Làm thế nào để tạo một Pin<Box<T>> cho một giá trị cần được pinned trên heap?
**Mức độ:** `Senior`

Để pin một giá trị trên heap, hãy dùng Box::pin(value), trả về trực tiếp một Pin<Box<T>>. Điều này đảm bảo giá trị sẽ không bao giờ bị di chuyển vì nó được cấp phát trên heap và Pin ngăn việc lấy được tham chiếu mutable cho phép std::mem::swap(). Đây là phương pháp chuẩn cho Future và các kiểu tự tham chiếu.

### #503. Sự khác biệt giữa std::mem::size_of::<T>() và std::mem::size_of_val(&v) là gì?
**Mức độ:** `Senior`

size_of::<T>() trả về kích thước tính bằng byte của một kiểu đã biết tại thời điểm biên dịch (tĩnh). size_of_val(&v) trả về kích thước của một giá trị cụ thể, hữu ích cho các kiểu có kích thước động (DST) như slice hoặc trait object. Đối với một slice, size_of_val trả về tổng kích thước của các phần tử, không phải kích thước của fat pointer.

### #504. Tại sao không thể triển khai cả Drop và Copy cho cùng một kiểu?
**Mức độ:** `Senior`

Copy cho biết một kiểu có thể được nhân bản bằng cách sao chép bit đơn giản (memcpy), không cần logic đặc biệt. Drop cho biết một kiểu cần logic dọn dẹp khi bị hủy. Nếu một kiểu vừa là Copy vừa có Drop, mỗi bản sao sẽ có quá trình hủy riêng, gây ra double-free hoặc các vấn đề khác. Đây là một bất biến nền tảng của hệ thống kiểu trong Rust.

### #505. Arena allocator là gì và khi nào nên dùng nó trong Rust?
**Mức độ:** `Senior`

Một arena allocator cấp phát các đối tượng trong một vùng nhớ lớn được cấp phát trước và giải phóng tất cả trong một thao tác duy nhất. Nó rất hiệu quả cho các cấp phát tạm thời trong một giai đoạn tính toán (parsing, compilation). Các crate như bumpalo hoặc typed-arena cung cấp các triển khai. Lý tưởng khi nhiều cấp phát nhỏ chia sẻ cùng một lifetime.

### #506. ManuallyDrop<T> cho phép kiểm soát thủ công việc hủy như thế nào?
**Mức độ:** `Senior`

ManuallyDrop<T> là một wrapper ngăn việc gọi tự động bộ hủy Drop. Giá trị vẫn hợp lệ nhưng sẽ không bị hủy tự động khi ra khỏi scope. Để hủy nó, dùng ManuallyDrop::drop(&mut val), vốn là unsafe. Hữu ích trong unsafe Rust để kiểm soát chính xác khi nào và liệu một giá trị có bị hủy hay không, đặc biệt trong FFI.

### #507. Kích thước bộ nhớ của một Vec<T> rỗng trên stack là bao nhiêu (không tính buffer trên heap)?
**Mức độ:** `Senior`

Một Vec<T> trên stack chứa ba giá trị có kích thước bằng một pointer: một pointer trỏ đến buffer trên heap, độ dài hiện tại (len) và dung lượng (capacity). Trên kiến trúc 64-bit, tổng cộng là 3 x 8 = 24 bytes. Một Vec rỗng có một pointer dangling (nhưng hợp lệ và được căn chỉnh), len=0 và capacity=0, nên không có cấp phát heap nào được thực hiện.

### #508. Tối ưu hóa niche-filling hoạt động như thế nào đối với Option<NonNull<T>>?
**Mức độ:** `Senior`

Niche-filling sử dụng các giá trị không hợp lệ của một kiểu để biểu diễn None mà không tốn thêm bộ nhớ. NonNull<T> đảm bảo pointer không bao giờ null, nên null có thể biểu diễn None. Do đó Option<NonNull<T>> có cùng kích thước với NonNull<T>. Tối ưu hóa này cũng áp dụng cho Box, Rc, Arc, các tham chiếu và các enum có discriminant không được sử dụng.

### #509. #[repr(C)] có tác động gì đến memory layout của một struct?
**Mức độ:** `Senior`

#[repr(C)] buộc memory layout tương thích với C: các trường được sắp xếp đúng như khi khai báo, với lượng padding tối thiểu cần thiết cho việc căn chỉnh. Nếu không có thuộc tính này, Rust có thể sắp xếp lại các trường để tối ưu kích thước. #[repr(C)] là thiết yếu cho FFI với mã C, cho các cấu trúc chia sẻ bộ nhớ, hoặc để đảm bảo một layout xác định.
