# 05. Cơ bản về Goroutine

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#84** (`Junior`) — Goroutine trong Go là gì?
- **#85** (`Junior`) — Làm thế nào để khởi động một goroutine mới trong Go?
- **#86** (`Junior`) — Sự khác biệt chính giữa một goroutine và một thread OS là gì?
- **#87** (`Junior`) — Điều gì xảy ra nếu chương trình chính kết thúc trước khi một goroutine hoàn thành?
- **#88** (`Junior`) — Go runtime quản lý việc thực thi goroutine như thế nào?
- **#89** (`Junior`) — sync.WaitGroup được dùng để làm gì trong Go?
- **#90** (`Junior`) — Phương thức nào nên được gọi trên WaitGroup trước khi khởi chạy một goroutine?
- **#91** (`Junior`) — Phương thức Wait() của một WaitGroup làm gì?
- **#92** (`Junior`) — Điều gì xảy ra nếu Add() được gọi bên trong goroutine thay vì trước khi khởi chạy nó?
- **#93** (`Junior`) — Làm thế nào để tránh deadlock với WaitGroup?
- **#94** (`Junior`) — Có thể tái sử dụng một WaitGroup sau khi gọi Wait() không?
- **#95** (`Junior`) — Vấn đề với đoạn mã này là gì: go func() { wg.Add(1); defer wg.Done(); work() }()?
- **#96** (`Junior`) — Tại sao phải truyền WaitGroup bằng con trỏ cho các goroutine?
- **#97** (`Junior`) — Điều gì xảy ra nếu Done() được gọi nhiều lần hơn Add()?
- **#98** (`Junior`) — Làm thế nào để đảm bảo Done() được gọi ngay cả khi goroutine panic?
- **#99** (`Junior`) — Goroutine leak là gì?
- **#100** (`Junior`) — Vai trò của runtime.GOMAXPROCS trong Go là gì?
- **#101** (`Junior`) — Việc tạo 1 triệu goroutine cùng lúc có tác động gì?
- **#102** (`Junior`) — Làm thế nào để phát hiện goroutine leak trong một ứng dụng Go trên môi trường production?
- **#103** (`Junior`) — Đâu là cách thực hành tốt nhất để giới hạn số lượng goroutine đồng thời?

---

## Câu hỏi & Câu trả lời nhanh

### #84. Goroutine trong Go là gì?
**Mức độ:** `Junior`

Goroutine là một hàm chạy đồng thời với các hàm khác, được quản lý bởi Go runtime thay vì OS. Nó cực kỳ nhẹ (vài KB stack ban đầu) so với một thread OS (vài MB). Go scheduler có thể ghép kênh hàng nghìn thậm chí hàng triệu goroutine trên một số lượng thread OS hạn chế, khiến tính đồng thời trở nên rất dễ tiếp cận trong Go.

### #85. Làm thế nào để khởi động một goroutine mới trong Go?
**Mức độ:** `Junior`

Từ khóa go theo sau bởi một lời gọi hàm sẽ khởi động một goroutine mới. Ví dụ, 'go myFunction()' hoặc 'go func() { ... }()' cho một hàm ẩn danh. Goroutine thực thi ngay lập tức song song với mã gọi. Cảnh báo: hàm main không tự động chờ các goroutine đã khởi chạy hoàn thành.

### #86. Sự khác biệt chính giữa một goroutine và một thread OS là gì?
**Mức độ:** `Junior`

Một goroutine tiêu thụ khoảng 2 KB stack ban đầu, trong khi một thread OS thường cần 1-2 MB. Go runtime quản lý việc scheduling các goroutine trong không gian người dùng (M:N scheduling), ghép kênh hàng nghìn goroutine trên một vài thread OS. Điều này cho phép tạo hàng triệu goroutine mà không làm quá tải hệ thống, không giống như các thread OS vốn bị giới hạn bởi tài nguyên.

### #87. Điều gì xảy ra nếu chương trình chính kết thúc trước khi một goroutine hoàn thành?
**Mức độ:** `Junior`

Goroutine bị ngắt đột ngột mà không có thời gian để hoàn thành việc thực thi. Khi hàm main() trả về, chương trình kết thúc ngay lập tức và tất cả các goroutine đang chạy đều bị dừng. Để ngăn điều này, hãy dùng sync.WaitGroup hoặc channel để đồng bộ và chờ các goroutine hoàn thành trước khi kết thúc chương trình.

### #88. Go runtime quản lý việc thực thi goroutine như thế nào?
**Mức độ:** `Junior`

Go runtime sử dụng một scheduler M:N để ghép kênh M goroutine trên N thread OS. Scheduler dùng chiến lược work-stealing trong đó mỗi thread OS (M) có một hàng đợi cục bộ chứa goroutine (P), và có thể đánh cắp công việc từ các hàng đợi khác nếu hàng đợi của nó trở nên trống. Goroutine có thể bị preempt trong các lời gọi hàm, ngăn một goroutine đơn lẻ độc chiếm một thread.

### #89. sync.WaitGroup được dùng để làm gì trong Go?
**Mức độ:** `Junior`

sync.WaitGroup cho phép chờ một tập hợp goroutine kết thúc trước khi tiếp tục thực thi. Ta tăng bộ đếm bằng Add() trước khi khởi chạy mỗi goroutine, gọi Done() ở cuối mỗi goroutine, và chặn bằng Wait() cho đến khi tất cả goroutine đã gọi Done(). Đây là giải pháp tiêu chuẩn để đồng bộ hóa nhiều goroutine.

### #90. Phương thức nào nên được gọi trên WaitGroup trước khi khởi chạy một goroutine?
**Mức độ:** `Junior`

Bạn phải gọi Add(1) trước khi khởi chạy goroutine bằng 'go'. Điều này tăng bộ đếm nội bộ của WaitGroup. Gọi Add() bên trong chính goroutine tạo ra một race condition vì Wait() có thể được gọi trước khi goroutine kịp tăng bộ đếm. Thực hành tốt nhất luôn là: wg.Add(1) rồi go func() ngay sau đó.

### #91. Phương thức Wait() của một WaitGroup làm gì?
**Mức độ:** `Junior`

Wait() chặn việc thực thi cho đến khi bộ đếm nội bộ của WaitGroup đạt đến không. Mỗi lần gọi Done() làm giảm bộ đếm. Khi bộ đếm đạt 0, tất cả goroutine bị chặn trên Wait() được giải phóng và có thể tiếp tục. Đây là cơ chế đồng bộ hóa đảm bảo tất cả goroutine đã hoàn thành trước khi tiếp tục.

### #92. Điều gì xảy ra nếu Add() được gọi bên trong goroutine thay vì trước khi khởi chạy nó?
**Mức độ:** `Junior`

Điều này tạo ra một race condition có khả năng nguy hiểm. Nếu Wait() được gọi trước khi goroutine kịp thực thi Add(), bộ đếm vẫn ở mức không và Wait() trả về ngay lập tức, mặc dù goroutine thậm chí chưa bắt đầu. Quy tắc rất nghiêm ngặt: luôn gọi Add() TRƯỚC từ khóa go để đảm bảo bộ đếm được tăng đúng cách.

### #93. Làm thế nào để tránh deadlock với WaitGroup?
**Mức độ:** `Junior`

Đảm bảo số lần gọi Add() khớp chính xác với số lần gọi Done(). Quá nhiều Add() mà không có Done() tương ứng sẽ chặn Wait() vô thời hạn (deadlock). Không đủ Add() khiến Wait() trả về quá sớm. Dùng defer wg.Done() đảm bảo Done() được gọi ngay cả khi xảy ra panic. Luôn kiểm tra đẳng thức này: Add(N) = N lần gọi Done().

### #94. Có thể tái sử dụng một WaitGroup sau khi gọi Wait() không?
**Mức độ:** `Junior`

Có, một WaitGroup có thể được tái sử dụng sau khi Wait() đã trả về và bộ đếm bằng không. Chỉ cần gọi lại Add() để bắt đầu một chu kỳ đồng bộ hóa mới. Tuy nhiên, bạn không bao giờ được gọi Add() với bộ đếm dương trong khi một Wait() đang diễn ra, vì điều này vi phạm quy tắc sử dụng và có thể gây ra hành vi không xác định.

### #95. Vấn đề với đoạn mã này là gì: go func() { wg.Add(1); defer wg.Done(); work() }()?
**Mức độ:** `Junior`

Add() được gọi bên trong goroutine thay vì trước khi khởi chạy nó, tạo ra một race condition. Nếu mã chính gọi wg.Wait() trước khi goroutine thực thi wg.Add(1), bộ đếm vẫn ở 0 và Wait() trả về ngay lập tức. Cách sửa là chuyển wg.Add(1) lên trước 'go': wg.Add(1); go func() { defer wg.Done(); work() }().

### #96. Tại sao phải truyền WaitGroup bằng con trỏ cho các goroutine?
**Mức độ:** `Junior`

WaitGroup chứa trạng thái nội bộ (bộ đếm) cần được chia sẻ. Truyền bằng giá trị tạo ra một bản sao, và các lời gọi Done() trên bản sao không sửa đổi WaitGroup gốc, gây ra deadlock ở Wait(). Luôn dùng *sync.WaitGroup làm tham số hoặc bắt WaitGroup bằng closure (closure tự động bắt tham chiếu). Tài liệu Go cấm rõ ràng việc sao chép một WaitGroup sau khi sử dụng.

### #97. Điều gì xảy ra nếu Done() được gọi nhiều lần hơn Add()?
**Mức độ:** `Junior`

Chương trình panic với 'sync: negative WaitGroup counter'. Bộ đếm nội bộ trở thành âm, điều này không hợp lệ và gây ra panic ngay lập tức. Điều này cho thấy một lỗi đồng bộ hóa khi các lời gọi Add() và Done() không cân bằng. Mỗi Done() phải tương ứng chính xác với một Add() trước đó. Sử dụng defer wg.Done() giúp tránh vấn đề này.

### #98. Làm thế nào để đảm bảo Done() được gọi ngay cả khi goroutine panic?
**Mức độ:** `Junior`

Sử dụng defer wg.Done() ở đầu goroutine đảm bảo Done() sẽ được gọi trong mọi trường hợp, kể cả khi panic hoặc return sớm. defer luôn chạy trước khi hàm trả về, bất kể lý do thoát. Đây là cách làm tốt nhất được khuyến nghị để tránh deadlock do các goroutine không báo hiệu hoàn thành.

### #99. Goroutine leak là gì?
**Mức độ:** `Junior`

Goroutine leak xảy ra khi một goroutine được khởi động nhưng không bao giờ kết thúc, vẫn bị chặn vô thời hạn (ví dụ: chờ trên một channel không bao giờ nhận được giá trị). Những goroutine này tích lũy bộ nhớ và tài nguyên mà không bao giờ được garbage collector giải phóng. Nguyên nhân phổ biến là các channel chưa đóng, context không có timeout, hoặc các vòng lặp vô hạn không được kiểm soát.

### #100. Vai trò của runtime.GOMAXPROCS trong Go là gì?
**Mức độ:** `Junior`

runtime.GOMAXPROCS đặt số lượng tối đa thread OS mà Go runtime có thể dùng để thực thi các goroutine đồng thời. Theo mặc định, nó bằng số CPU logic khả dụng. Tăng giá trị này không tạo thêm goroutine, nhưng cho phép scheduler dùng nhiều thread OS hơn để song song hóa việc thực thi của chúng. Kể từ Go 1.5, giá trị mặc định là runtime.NumCPU().

### #101. Việc tạo 1 triệu goroutine cùng lúc có tác động gì?
**Mức độ:** `Junior`

Việc tạo 1 triệu goroutine tiêu thụ khoảng 2 GB RAM (2 KB mỗi goroutine) và vẫn nằm trong khả năng quản lý của Go runtime nhờ scheduler M:N hiệu quả. Tuy nhiên, chi phí thực sự phụ thuộc vào công việc được thực hiện: nếu tất cả đều bị chặn ở I/O thì có thể chấp nhận được. Nếu tất cả đều tính toán tích cực, context switching trở nên tốn kém. Thực hành tốt nhất là giới hạn tính đồng thời bằng worker pool thay vì tạo goroutine không giới hạn.

### #102. Làm thế nào để phát hiện goroutine leak trong một ứng dụng Go trên môi trường production?
**Mức độ:** `Junior`

Sử dụng runtime.NumGoroutine() để giám sát số lượng goroutine đang hoạt động theo thời gian. Sự tăng trưởng liên tục cho thấy có leak. Các công cụ profiling như pprof (http://localhost:6060/debug/pprof/goroutine) cho phép trực quan hóa các goroutine và xác định nơi chúng bị chặn. Các trace hiển thị stack của goroutine để định vị các channel hoặc lock gây ra việc chặn.

### #103. Đâu là cách thực hành tốt nhất để giới hạn số lượng goroutine đồng thời?
**Mức độ:** `Junior`

Sử dụng mô hình worker pool với một số lượng goroutine cố định tiêu thụ công việc từ một channel. Ví dụ, tạo 10 worker đọc từ một job channel. Điều này giới hạn tính đồng thời ở mức 10 goroutine cùng lúc, bất kể khối lượng công việc. Ngoài ra, sử dụng buffered channel như một semaphore để giới hạn tính đồng thời mà không cần một pool tường minh.
