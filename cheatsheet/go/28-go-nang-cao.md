# 28. Go Nâng cao

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#578** (`Senior`) — Công cụ nào trong toolchain Go cho phép kiểm tra mã assembly do compiler tạo ra?
- **#579** (`Senior`) — Mục đích chính của package unsafe trong Go là gì?
- **#580** (`Senior`) — Scheduler của Go (GPM) tổ chức việc thực thi goroutine như thế nào?
- **#581** (`Senior`) — cgo là gì và nên được sử dụng trong ngữ cảnh nào?
- **#582** (`Senior`) — Chỉ thị nào cho phép biên dịch mã có điều kiện dựa trên OS hoặc kiến trúc đích?
- **#583** (`Senior`) — Hàm nào trong package unsafe cho phép chuyển đổi một con trỏ bất kỳ thành unsafe.Pointer?
- **#584** (`Senior`) — Vai trò của chỉ thị //go:noescape trong mã Go là gì?
- **#585** (`Senior`) — Compiler Go thực hiện escape analysis như thế nào?
- **#586** (`Senior`) — Tác động chính của việc sử dụng cgo đến hiệu năng là gì?
- **#587** (`Senior`) — Làm thế nào để viết mã assembly Go trong một tệp riêng?
- **#588** (`Senior`) — Sự khác biệt giữa unsafe.Sizeof và reflect.TypeOf().Size() là gì?
- **#589** (`Senior`) — Điều gì xảy ra khi một goroutine thực hiện một lời gọi hệ thống chặn (blocking)?
- **#590** (`Senior`) — Làm thế nào để dùng build tags để loại trừ một tệp khỏi quá trình biên dịch?
- **#591** (`Senior`) — Chỉ thị nào của compiler ngăn một hàm bị inline?
- **#592** (`Senior`) — Work stealing hoạt động như thế nào trong scheduler của Go?
- **#593** (`Senior`) — Quy tắc chuyển đổi con trỏ hợp lệ với unsafe.Pointer là gì?
- **#594** (`Senior`) — Làm thế nào để khai báo một hàm assembly Go có tham số và giá trị trả về?
- **#595** (`Senior`) — Mục đích của directive //go:linkname là gì?
- **#596** (`Senior`) — Runtime Go xử lý việc preemption goroutine như thế nào kể từ Go 1.14?
- **#597** (`Senior`) — Cú pháp đúng để kết hợp nhiều build tags với các toán tử logic là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #578. Công cụ nào trong toolchain Go cho phép kiểm tra mã assembly do compiler tạo ra?
**Mức độ:** `Senior`

Lệnh go tool compile -S hiển thị mã assembly do compiler Go tạo ra. Công cụ này rất cần thiết để hiểu các tối ưu hóa của compiler và phân tích mã quan trọng về hiệu năng. Cũng có thể sử dụng go build -gcflags=-S để đạt được kết quả tương tự trong quá trình build tiêu chuẩn.

### #579. Mục đích chính của package unsafe trong Go là gì?
**Mức độ:** `Senior`

Package unsafe cho phép bỏ qua hệ thống kiểu của Go để thực hiện các thao tác bộ nhớ ở mức thấp. Nó cung cấp các hàm như Pointer, Sizeof, Alignof và Offsetof cho phép thao tác trực tiếp với địa chỉ bộ nhớ. Việc sử dụng nó không được khuyến khích trừ các trường hợp cụ thể như khả năng tương tác với mã C hoặc các tối ưu hóa quan trọng.

### #580. Scheduler của Go (GPM) tổ chức việc thực thi goroutine như thế nào?
**Mức độ:** `Senior`

Scheduler của Go sử dụng mô hình GPM: G đại diện cho goroutine, P đại diện cho bộ xử lý logic (GOMAXPROCS), và M đại diện cho thread hệ thống. Mỗi P có một run queue cục bộ chứa các goroutine. Khi một M bị chặn trên một syscall, P có thể được tách ra và liên kết với một M khác để tiếp tục thực thi goroutine. Thiết kế này cho phép lập lịch hiệu quả với số lần context switch tối thiểu.

### #581. cgo là gì và nên được sử dụng trong ngữ cảnh nào?
**Mức độ:** `Senior`

Cgo là một công cụ cho phép gọi mã C từ Go và ngược lại. Nó tạo ra mã binding cần thiết cho khả năng tương tác giữa hai ngôn ngữ. Cgo hữu ích để tái sử dụng các thư viện C hiện có, truy cập các API hệ thống không có sẵn trong Go thuần túy, hoặc tích hợp mã legacy. Tuy nhiên, việc sử dụng nó có chi phí về mặt hiệu năng và độ phức tạp của build.

### #582. Chỉ thị nào cho phép biên dịch mã có điều kiện dựa trên OS hoặc kiến trúc đích?
**Mức độ:** `Senior`

Build tags (hay build constraints) cho phép bao gồm hoặc loại trừ các tệp trong quá trình biên dịch dựa trên các điều kiện. Cú pháp hiện đại sử dụng //go:build theo sau là các biểu thức boolean (linux, amd64, !windows). Cú pháp cũ // +build vẫn được hỗ trợ nhưng đã lỗi thời. Build tags rất cần thiết cho mã đa nền tảng và các triển khai dành riêng cho nền tảng.

### #583. Hàm nào trong package unsafe cho phép chuyển đổi một con trỏ bất kỳ thành unsafe.Pointer?
**Mức độ:** `Senior`

unsafe.Pointer là một kiểu đặc biệt có thể được chuyển đổi từ và sang bất kỳ kiểu con trỏ nào. Không giống như con trỏ có kiểu, unsafe.Pointer không thể được dereference trực tiếp. Việc chuyển đổi được thực hiện bằng cast tường minh, ví dụ unsafe.Pointer(&variable). Cơ chế này cho phép bỏ qua hệ thống kiểu cho các thao tác ở mức thấp như thao tác với các cấu trúc trong bộ nhớ.

### #584. Vai trò của chỉ thị //go:noescape trong mã Go là gì?
**Mức độ:** `Senior`

Chỉ thị //go:noescape cho compiler biết rằng các con trỏ được truyền vào một hàm không escape lên heap. Điều này cho phép compiler giữ các biến trên stack thay vì cấp phát chúng trên heap, cải thiện hiệu năng bằng cách tránh các cấp phát GC. Chỉ thị này chủ yếu được dùng cho các hàm assembly hoặc giao tiếp với mã C nơi escape analysis không thể suy luận được hành vi.

### #585. Compiler Go thực hiện escape analysis như thế nào?
**Mức độ:** `Senior`

Escape analysis là một phân tích tĩnh được compiler thực hiện để xác định liệu một biến có thể được cấp phát trên stack hay phải được cấp phát trên heap. Một biến escape nếu nó tồn tại sau khi hàm trả về (được trả về, được lưu trong biến toàn cục, được truyền cho một goroutine). Các quyết định có thể được trực quan hóa bằng go build -gcflags=-m. Mục tiêu là giảm thiểu các cấp phát heap để giảm áp lực lên GC.

### #586. Tác động chính của việc sử dụng cgo đến hiệu năng là gì?
**Mức độ:** `Senior`

Việc gọi các hàm C qua cgo gây ra chi phí (overhead) đáng kể do context switch giữa stack của Go và C. Mỗi lần gọi cgo yêu cầu lưu trạng thái goroutine, cấp phát một C stack, và chặn thread M trong khi thực thi C. Chi phí này có thể vào khoảng 50-100ns cho mỗi lần gọi, không đáng kể đối với các thao tác dài nhưng đáng kể đối với các lần gọi thường xuyên.

### #587. Làm thế nào để viết mã assembly Go trong một tệp riêng?
**Mức độ:** `Senior`

Mã assembly Go được viết trong các tệp có phần mở rộng .s và sử dụng một cú pháp đặc thù gọi là Plan 9 assembly. Các tệp này thường đi kèm với một tệp Go chứa các khai báo hàm không có thân. Assembly Go có thể di động giữa các kiến trúc nhờ các pseudo-instruction, mặc dù tồn tại các biến thể cụ thể (như file_amd64.s). Các hàm assembly được khai báo bằng TEXT và biến toàn cục bằng DATA/GLOBL.

### #588. Sự khác biệt giữa unsafe.Sizeof và reflect.TypeOf().Size() là gì?
**Mức độ:** `Senior`

unsafe.Sizeof được đánh giá tại thời điểm biên dịch và không yêu cầu chi phí runtime, trả về kích thước tính bằng byte của một biến. reflect.TypeOf().Size() được đánh giá tại runtime thông qua hệ thống reflection, điều này gây ra chi phí nhưng cho phép làm việc với các kiểu động. Đối với các kiểu đã biết tại thời điểm biên dịch, unsafe.Sizeof được ưu tiên về hiệu năng. Cả hai đều trả về cùng một giá trị cho một kiểu nhất định.

### #589. Điều gì xảy ra khi một goroutine thực hiện một lời gọi hệ thống chặn (blocking)?
**Mức độ:** `Senior`

Khi một goroutine thực hiện một syscall chặn, scheduler tách P (bộ xử lý logic) khỏi M (thread) bị chặn và gắn nó vào một M khác khả dụng hoặc tạo một M mới. Điều này cho phép các goroutine khác tiếp tục thực thi. Khi syscall hoàn tất, M cố gắng lấy lại P của nó hoặc lấy một P khác. Cơ chế này đảm bảo rằng tính song song không bị giới hạn bởi các syscall chặn.

### #590. Làm thế nào để dùng build tags để loại trừ một tệp khỏi quá trình biên dịch?
**Mức độ:** `Senior`

Để loại trừ một tệp khỏi quá trình biên dịch tiêu chuẩn, hãy dùng //go:build ignore ở dòng đầu tiên của tệp. Chỉ thị này cho compiler biết không bao giờ bao gồm tệp này trừ khi được yêu cầu rõ ràng. Nó hữu ích cho các công cụ tạo mã, ví dụ, hoặc tệp tài liệu. Cú pháp cũ // +build ignore tương đương nhưng đã lỗi thời kể từ Go 1.17.

### #591. Chỉ thị nào của compiler ngăn một hàm bị inline?
**Mức độ:** `Senior`

Chỉ thị //go:noinline đặt ngay trước một khai báo hàm sẽ ngăn compiler inline hàm đó. Inlining là một tối ưu hóa trong đó thân của một hàm được sao chép tại mỗi vị trí gọi để tránh chi phí gọi. Việc vô hiệu hóa inlining có thể hữu ích cho việc debug, profiling chính xác, hoặc khi inlining sẽ làm tăng kích thước tệp nhị phân quá mức.

### #592. Work stealing hoạt động như thế nào trong scheduler của Go?
**Mức độ:** `Senior`

Khi một P (bộ xử lý logic) không còn goroutine nào trong run queue cục bộ của nó, nó cố gắng đánh cắp công việc từ các P khác. Scheduler trước tiên kiểm tra global run queue, sau đó cố gắng đánh cắp một nửa số goroutine từ một P ngẫu nhiên khác. Cơ chế work stealing này đảm bảo phân phối tải cân bằng và tối đa hóa việc sử dụng CPU bằng cách ngăn một số P ở trạng thái rảnh trong khi những P khác bị quá tải.

### #593. Quy tắc chuyển đổi con trỏ hợp lệ với unsafe.Pointer là gì?
**Mức độ:** `Senior`

Các chuyển đổi qua unsafe.Pointer phải tuân theo các mẫu cụ thể để hợp lệ. Quy tắc chính là việc chuyển đổi phải đi qua unsafe.Pointer làm trung gian: *T1 sang unsafe.Pointer sang *T2. Việc chuyển đổi sang uintptr được phép nhưng nguy hiểm vì uintptr không được GC coi là một tham chiếu. Việc chuyển đổi từ uintptr sang unsafe.Pointer chỉ hợp lệ trong cùng một biểu thức để ngăn GC di chuyển đối tượng trong khoảng thời gian đó.

### #594. Làm thế nào để khai báo một hàm assembly Go có tham số và giá trị trả về?
**Mức độ:** `Senior`

Trong assembly Go, các hàm được khai báo bằng TEXT theo sau là tên đầy đủ và kích thước frame. Các tham số và giá trị trả về được truy cập qua các offset từ frame pointer (FP). Ví dụ, TEXT ·Add(SB), NOSPLIT, $0-24 khai báo một hàm Add với 24 byte đối số. Các đối số được truy cập như a+0(FP), b+8(FP), và giá trị trả về như ret+16(FP).

### #595. Mục đích của directive //go:linkname là gì?
**Mức độ:** `Senior`

Directive //go:linkname cho phép liên kết một định danh cục bộ với một symbol từ package khác, ngay cả khi nó không được export. Điều này cho phép truy cập các hàm hoặc biến nội bộ của runtime hoặc các package khác. Directive này nguy hiểm vì nó bỏ qua tính đóng gói và có thể hỏng khi cập nhật Go. Nó chủ yếu được sử dụng bởi chính runtime Go và yêu cầu import package unsafe.

### #596. Runtime Go xử lý việc preemption goroutine như thế nào kể từ Go 1.14?
**Mức độ:** `Senior`

Kể từ Go 1.14, runtime sử dụng preemption bất đồng bộ dựa trên signal. Trước đây, preemption chỉ có thể xảy ra tại các safe point (lời gọi hàm). Giờ đây, runtime có thể gửi một signal SIGURG để ngắt một goroutine ở gần như bất kỳ thời điểm nào. Điều này giải quyết vấn đề các vòng lặp tight không có lời gọi hàm, vốn có thể chặn scheduler và ngăn garbage collector chạy.

### #597. Cú pháp đúng để kết hợp nhiều build tags với các toán tử logic là gì?
**Mức độ:** `Senior`

Cú pháp //go:build hiện đại hỗ trợ các toán tử boolean && (AND), || (OR), ! (NOT) và dấu ngoặc đơn để nhóm. Ví dụ, //go:build (linux || darwin) && amd64 chỉ biên dịch tệp trên Linux hoặc macOS với kiến trúc 64-bit. Cú pháp này đã thay thế cú pháp cũ // +build vốn dùng khoảng trắng cho OR và dấu phẩy cho AND, một nguồn gây nhầm lẫn thường gặp.
