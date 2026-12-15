# 23. Tokio & Async I/O

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#448** (`Senior`) — Vai trò chính của runtime Tokio trong một ứng dụng Rust bất đồng bộ là gì?
- **#449** (`Senior`) — Làm thế nào để khởi tạo runtime Tokio bằng macro #[tokio::main]?
- **#450** (`Senior`) — Sự khác biệt giữa #[tokio::main] và #[tokio::main(flavor = "current_thread")] là gì?
- **#451** (`Senior`) — tokio::spawn() làm gì và nó trả về kiểu dữ liệu nào?
- **#452** (`Senior`) — Tại sao các future được truyền vào tokio::spawn() phải là 'static?
- **#453** (`Senior`) — Làm thế nào để dùng tokio::join! để thực thi nhiều future một cách đồng thời?
- **#454** (`Senior`) — Sự khác biệt giữa tokio::join! và tokio::try_join! là gì?
- **#455** (`Senior`) — tokio::select! hoạt động như thế nào và khi nào nên dùng nó?
- **#456** (`Senior`) — Làm thế nào để triển khai timeout cho một thao tác async với Tokio?
- **#457** (`Senior`) — Sự khác biệt giữa tokio::time::sleep và std::thread::sleep là gì?
- **#458** (`Senior`) — Làm thế nào để đọc một file bất đồng bộ với Tokio?
- **#459** (`Senior`) — Làm thế nào để thiết lập một kết nối TCP bất đồng bộ với Tokio?
- **#460** (`Senior`) — Vai trò của tokio::spawn_blocking là gì và khi nào nên dùng nó?
- **#461** (`Senior`) — Làm thế nào để dùng các async channel của Tokio cho việc giao tiếp giữa các task?
- **#462** (`Senior`) — Sự khác biệt giữa tokio::sync::Mutex và std::sync::Mutex trong ngữ cảnh async là gì?
- **#463** (`Senior`) — Làm thế nào để xử lý việc hủy một async task trong Tokio?
- **#464** (`Senior`) — Điều gì xảy ra nếu một task được spawn bằng tokio::spawn bị panic?
- **#465** (`Senior`) — Làm thế nào để triển khai một TCP server async chấp nhận nhiều kết nối đồng thời?
- **#466** (`Senior`) — Lợi thế của việc dùng tokio::sync::broadcast so với mpsc là gì?
- **#467** (`Senior`) — Làm thế nào để tạo một Tokio runtime thủ công mà không dùng macro #[tokio::main] hoặc #[tokio::test]?
- **#468** (`Senior`) — Làm thế nào để dùng tokio::sync::watch để chia sẻ giữa các task một giá trị thay đổi theo thời gian?
- **#469** (`Senior`) — Tại sao quan trọng là không thực hiện các phép tính nặng về CPU trực tiếp trong một task async của Tokio?

---

## Câu hỏi & Câu trả lời nhanh

### #448. Vai trò chính của runtime Tokio trong một ứng dụng Rust bất đồng bộ là gì?
**Mức độ:** `Senior`

Runtime Tokio cung cấp một executor để poll các future cho đến khi hoàn thành. Nó cũng quản lý một scheduler đa thread (mặc định) để phân phối các task trên nhiều thread OS, cùng với một reactor cho các thao tác I/O bất đồng bộ. Nếu không có runtime, các future của Rust sẽ không làm gì cả vì chúng mặc định là lazy.

### #449. Làm thế nào để khởi tạo runtime Tokio bằng macro #[tokio::main]?
**Mức độ:** `Senior`

Macro #[tokio::main] biến đổi một hàm async main() thành một điểm vào đồng bộ, tạo ra một runtime Tokio đa thread và thực thi hàm async. Macro này tự động sinh ra phần boilerplate cần thiết để tạo runtime và block cho đến khi future chính hoàn thành.

### #450. Sự khác biệt giữa #[tokio::main] và #[tokio::main(flavor = "current_thread")] là gì?
**Mức độ:** `Senior`

Theo mặc định, #[tokio::main] tạo ra một runtime đa thread phân phối các task trên một pool worker thread. Với flavor = "current_thread", runtime chỉ thực thi tất cả các task trên thread chính, điều này hữu ích cho việc kiểm thử, các ứng dụng đơn giản hoặc khi cần tránh chia sẻ dữ liệu giữa các thread.

### #451. tokio::spawn() làm gì và nó trả về kiểu dữ liệu nào?
**Mức độ:** `Senior`

tokio::spawn() khởi chạy một task async mới chạy đồng thời với các task khác của runtime. Task có thể được scheduled trên bất kỳ worker thread nào. Hàm này trả về một JoinHandle<T> cho phép chờ task hoàn thành và lấy kết quả của nó bằng .await.

### #452. Tại sao các future được truyền vào tokio::spawn() phải là 'static?
**Mức độ:** `Senior`

Các task được spawn có thể tồn tại lâu hơn scope đã tạo ra chúng và chạy trên bất kỳ thread nào của runtime. Ràng buộc 'static đảm bảo task không chứa tham chiếu đến dữ liệu có thể bị vô hiệu hóa. Điều này đảm bảo an toàn bộ nhớ bằng cách tránh dangling reference trong bối cảnh đa thread.

### #453. Làm thế nào để dùng tokio::join! để thực thi nhiều future một cách đồng thời?
**Mức độ:** `Senior`

Macro tokio::join! nhận nhiều future và poll tất cả chúng một cách đồng thời trên cùng một task. Nó trả về một tuple chứa kết quả của tất cả các future sau khi tất cả đã hoàn thành. Điều này hữu ích khi cần kết quả từ nhiều thao tác async độc lập.

### #454. Sự khác biệt giữa tokio::join! và tokio::try_join! là gì?
**Mức độ:** `Senior`

tokio::join! chờ tất cả các future hoàn thành, ngay cả khi một số bị lỗi. tokio::try_join! được thiết kế cho các future trả về Result: nó trả về lỗi ngay lập tức khi một future bị lỗi, hủy bỏ những future còn lại. Điều này cho phép trả về sớm khi có lỗi trong khi vẫn duy trì thực thi đồng thời.

### #455. tokio::select! hoạt động như thế nào và khi nào nên dùng nó?
**Mức độ:** `Senior`

tokio::select! poll nhiều future một cách đồng thời và thực thi branch của future hoàn thành đầu tiên. Các future khác bị drop (hủy bỏ). Nó hữu ích để triển khai timeout, lắng nghe nhiều nguồn sự kiện, hoặc phản ứng với sự kiện khả dụng đầu tiên trong số nhiều lựa chọn.

### #456. Làm thế nào để triển khai timeout cho một thao tác async với Tokio?
**Mức độ:** `Senior`

tokio::time::timeout(duration, future) bọc một future và trả về Result<T, Elapsed>. Nếu future không hoàn thành trong khoảng thời gian quy định, nó bị hủy và Err(Elapsed) được trả về. Bạn cũng có thể dùng select! với tokio::time::sleep để kiểm soát chi tiết hơn hành vi khi timeout.

### #457. Sự khác biệt giữa tokio::time::sleep và std::thread::sleep là gì?
**Mức độ:** `Senior`

tokio::time::sleep là async và nhường quyền điều khiển cho runtime mà không chặn thread, cho phép các task khác chạy. std::thread::sleep chặn toàn bộ thread OS, ngăn bất kỳ task nào khác tiến triển trên thread đó. Trong ngữ cảnh async, dùng std::thread::sleep sẽ chặn toàn bộ worker thread.

### #458. Làm thế nào để đọc một file bất đồng bộ với Tokio?
**Mức độ:** `Senior`

tokio::fs cung cấp các phiên bản async tương đương với các thao tác std::fs. tokio::fs::read_to_string(path).await đọc toàn bộ một file vào một String theo cách non-blocking. Tokio sử dụng một thread pool riêng cho các thao tác file vì các syscall file thường là blocking trên hầu hết các hệ điều hành.

### #459. Làm thế nào để thiết lập một kết nối TCP bất đồng bộ với Tokio?
**Mức độ:** `Senior`

tokio::net::TcpStream::connect(addr).await thiết lập một kết nối TCP theo cách bất đồng bộ. TcpStream được trả về triển khai AsyncRead và AsyncWrite cho các thao tác I/O non-blocking. Tokio sử dụng epoll/kqueue/IOCP tùy theo hệ điều hành để ghép kênh các socket một cách hiệu quả.

### #460. Vai trò của tokio::spawn_blocking là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

tokio::spawn_blocking thực thi một closure đồng bộ blocking trên một thread pool tách biệt với các async worker thread. Điều này ngăn việc làm blocking async runtime bởi các thao tác tốn CPU hoặc các lời gọi đồng bộ kéo dài. Closure có thể truy cập các API non-async mà không ảnh hưởng đến hiệu năng của các task async khác.

### #461. Làm thế nào để dùng các async channel của Tokio cho việc giao tiếp giữa các task?
**Mức độ:** `Senior`

tokio::sync::mpsc cung cấp các async channel multi-producer single-consumer. mpsc::channel(capacity) tạo một bounded channel, mpsc::unbounded_channel() tạo một channel unbounded. Sender có thể được clone và chia sẻ giữa các task. Receiver cho phép nhận với recv().await theo cách non-blocking.

### #462. Sự khác biệt giữa tokio::sync::Mutex và std::sync::Mutex trong ngữ cảnh async là gì?
**Mức độ:** `Senior`

tokio::sync::Mutex cho phép giữ lock qua các điểm .await vì lock().await yield cho runtime thay vì làm blocking thread. std::sync::Mutex làm blocking thread và không được giữ trong một .await, nếu không nó sẽ làm blocking worker thread. Với các lock ngắn không có .await, std::sync::Mutex thường có hiệu năng cao hơn.

### #463. Làm thế nào để xử lý việc hủy một async task trong Tokio?
**Mức độ:** `Senior`

Trong Rust async, việc hủy được thực hiện bằng cách drop future. Khi một JoinHandle bị drop hoặc khi select! chọn một branch khác, future tương ứng sẽ bị drop. Để cleanup đúng cách, hãy triển khai Drop hoặc dùng tokio::select! với một branch dành riêng cho việc hủy (ví dụ tín hiệu shutdown qua channel).

### #464. Điều gì xảy ra nếu một task được spawn bằng tokio::spawn bị panic?
**Mức độ:** `Senior`

panic được runtime bắt lại và không làm crash ứng dụng. JoinHandle sẽ trả về JoinError::Panicked khi .await được gọi. Điều này cô lập panic của từng task riêng lẻ. Bạn có thể dùng catch_unwind bên trong task hoặc kiểm tra JoinError để xử lý panic đúng cách.

### #465. Làm thế nào để triển khai một TCP server async chấp nhận nhiều kết nối đồng thời?
**Mức độ:** `Senior`

TcpListener::bind(addr).await tạo ra listener. Trong một vòng lặp, listener.accept().await chấp nhận mỗi kết nối và trả về (TcpStream, SocketAddr). Để xử lý nhiều client đồng thời, hãy spawn một task mới bằng tokio::spawn cho mỗi kết nối được chấp nhận, cho phép xử lý client song song.

### #466. Lợi thế của việc dùng tokio::sync::broadcast so với mpsc là gì?
**Mức độ:** `Senior`

broadcast cho phép nhiều receiver nhận mỗi message được gửi (fan-out), trong khi mpsc phân phối mỗi message chỉ tới một receiver. broadcast lý tưởng để thông báo cho nhiều task về một sự kiện (tín hiệu shutdown, thay đổi config). Mỗi receiver nhận bản sao riêng của message thông qua Clone.

### #467. Làm thế nào để tạo một Tokio runtime thủ công mà không dùng macro #[tokio::main] hoặc #[tokio::test]?
**Mức độ:** `Senior`

tokio::runtime::Runtime::new() hoặc Builder::new_multi_thread().build() tạo runtime một cách thủ công. Sau đó bạn có thể dùng runtime.block_on(future) để chạy một future cho đến khi hoàn tất. Cách này cho phép kiểm soát nhiều hơn cấu hình runtime (số lượng thread, đặt tên thread, v.v.).

### #468. Làm thế nào để dùng tokio::sync::watch để chia sẻ giữa các task một giá trị thay đổi theo thời gian?
**Mức độ:** `Senior`

tokio::sync::watch tạo một channel single-producer multi-consumer trong đó chỉ giữ lại giá trị mới nhất. Các receiver có thể gọi changed().await để được thông báo về các thay đổi, sau đó borrow() để đọc giá trị hiện tại. Lý tưởng để chia sẻ cấu hình hoặc một trạng thái đang thay đổi.

### #469. Tại sao quan trọng là không thực hiện các phép tính nặng về CPU trực tiếp trong một task async của Tokio?
**Mức độ:** `Senior`

Các task async chia sẻ một số lượng worker thread giới hạn. Một phép tính nặng về CPU sẽ chặn thread mà không yield lại cho runtime, ngăn các task khác trên thread đó tiến triển. Điều này gây ra lag và làm giảm throughput. Hãy dùng tokio::spawn_blocking hoặc tokio::task::yield_now() định kỳ cho các phép tính dài.
