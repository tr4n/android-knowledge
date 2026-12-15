# 13. async/await

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#250** (`Mid-level`) — Một hàm được khai báo với từ khóa async trong Rust trả về gì?
- **#251** (`Mid-level`) — Vai trò chính của trait Future trong Rust là gì?
- **#252** (`Mid-level`) — Tại sao cần một runtime như tokio để thực thi code async trong Rust?
- **#253** (`Mid-level`) — Sự khác biệt giữa async block và async function trong Rust là gì?
- **#254** (`Mid-level`) — Điều gì xảy ra khi sử dụng .await trên một Future trong Rust?
- **#255** (`Mid-level`) — Làm thế nào để thực thi nhiều Future song song với tokio?
- **#256** (`Mid-level`) — Vai trò của Pin<T> trong ngữ cảnh async của Rust là gì?
- **#257** (`Mid-level`) — Dùng macro nào để chờ Future hoàn thành đầu tiên trong nhiều Future với tokio?
- **#258** (`Mid-level`) — Làm thế nào để hủy đúng cách một Future đang chạy trong Rust?
- **#259** (`Mid-level`) — Stream trong Rust là gì và nó khác Future như thế nào?
- **#260** (`Mid-level`) — Sự khác biệt giữa tokio::spawn và std::thread::spawn là gì?
- **#261** (`Mid-level`) — Tại sao không thể dùng .await trong một hàm đồng bộ?
- **#262** (`Mid-level`) — Một kiểu phải implement trait nào để được dùng với tokio::spawn?
- **#263** (`Mid-level`) — Làm thế nào để triển khai timeout cho một thao tác bất đồng bộ với tokio?
- **#264** (`Mid-level`) — Khái niệm lazy evaluation của Future trong Rust là gì?
- **#265** (`Mid-level`) — Sự khác biệt giữa Poll::Ready và Poll::Pending trong trait Future là gì?
- **#266** (`Mid-level`) — Làm thế nào để chia sẻ dữ liệu có thể thay đổi giữa nhiều task async với tokio?
- **#267** (`Mid-level`) — Executor là gì trong ngữ cảnh async của Rust?
- **#268** (`Mid-level`) — Tại sao nên tránh các thao tác blocking trong mã async?
- **#269** (`Mid-level`) — Làm thế nào để dùng tokio::spawn_blocking để thực thi code blocking?
- **#270** (`Mid-level`) — Lợi thế của tokio::sync::mpsc so với std::sync::mpsc trong giao tiếp giữa các task async là gì?
- **#271** (`Mid-level`) — Làm thế nào để xử lý lỗi trong một chuỗi các thao tác async trong Rust?

---

## Câu hỏi & Câu trả lời nhanh

### #250. Một hàm được khai báo với từ khóa async trong Rust trả về gì?
**Mức độ:** `Mid-level`

Một hàm async tự động trả về một kiểu implement trait Future. Trình biên dịch chuyển đổi thân hàm thành một máy trạng thái (state machine) implement Future. Giá trị trả về không được tính toán ngay lập tức: nó chỉ được tính khi Future được chờ bằng .await hoặc được thực thi bởi một runtime.

### #251. Vai trò chính của trait Future trong Rust là gì?
**Mức độ:** `Mid-level`

Trait Future đại diện cho một phép tính bất đồng bộ có thể chưa hoàn thành. Phương thức poll của nó cho phép executor kiểm tra xem Future đã sẵn sàng (Poll::Ready) hay cần phải chờ (Poll::Pending). Đây là cơ chế nền tảng của tính bất đồng bộ trong Rust, cho phép thực thi non-blocking và hiệu quả.

### #252. Tại sao cần một runtime như tokio để thực thi code async trong Rust?
**Mức độ:** `Mid-level`

Rust không bao gồm runtime bất đồng bộ trong thư viện chuẩn để giữ ngôn ngữ tối giản và cho phép chọn runtime theo nhu cầu. Một runtime như tokio cung cấp executor để poll các Future, scheduler để quản lý các task, và I/O bất đồng bộ. Không có runtime, các Future sẽ không bao giờ được thực thi.

### #253. Sự khác biệt giữa async block và async function trong Rust là gì?
**Mức độ:** `Mid-level`

Một async function là một hàm hoàn chỉnh trả về một Future một cách ngầm định. Một async block là một biểu thức inline bắt giữ môi trường của nó và tạo ra một Future ẩn danh. async block hữu ích để tạo các Future ad-hoc mà không cần định nghĩa một hàm riêng, đặc biệt là để spawn các task hoặc kết hợp các thao tác.

### #254. Điều gì xảy ra khi sử dụng .await trên một Future trong Rust?
**Mức độ:** `Mid-level`

Toán tử .await tạm dừng việc thực thi của hàm async hiện tại và nhường quyền điều khiển cho executor. Nếu Future chưa sẵn sàng, task sẽ bị tạm dừng và các task khác có thể chạy. Khi Future sẵn sàng, executor tiếp tục thực thi từ điểm await. Điều này cho phép concurrency hợp tác hiệu quả.

### #255. Làm thế nào để thực thi nhiều Future song song với tokio?
**Mức độ:** `Mid-level`

Để thực thi các Future song song, hãy dùng tokio::join! để chờ nhiều Future cùng lúc trên cùng một thread, hoặc tokio::spawn để tạo các task chạy đồng thời trên các thread khác nhau trong pool. join! phù hợp khi các task liên quan với nhau, còn spawn khi chúng độc lập và có thể tận dụng được tính song song thực sự.

### #256. Vai trò của Pin<T> trong ngữ cảnh async của Rust là gì?
**Mức độ:** `Mid-level`

Pin<T> đảm bảo rằng một giá trị sẽ không bị di chuyển trong bộ nhớ sau khi đã được pin. Điều này thiết yếu đối với các Future vì chúng có thể chứa các tham chiếu tự thân (con trỏ đến chính các trường của nó). Nếu không có Pin, việc di chuyển sẽ làm các tham chiếu nội bộ này không còn hợp lệ. Nhờ các trừu tượng của runtime, hầu hết các nhà phát triển không tương tác trực tiếp với Pin.

### #257. Dùng macro nào để chờ Future hoàn thành đầu tiên trong nhiều Future với tokio?
**Mức độ:** `Mid-level`

Macro tokio::select! cho phép chờ nhiều Future và phản ứng với cái hoàn thành đầu tiên. Nó hữu ích để triển khai timeout, hủy các thao tác, hoặc phản ứng với nhiều nguồn sự kiện. Các nhánh không được chọn sẽ bị drop theo mặc định, điều này hủy các Future liên quan của chúng.

### #258. Làm thế nào để hủy đúng cách một Future đang chạy trong Rust?
**Mức độ:** `Mid-level`

Trong Rust, việc hủy được thực hiện bằng cách drop Future. Khi một Future bị drop, việc thực thi của nó dừng lại tại điểm await tiếp theo. Không có cơ chế ngắt cưỡng bức. Để hủy theo kiểu hợp tác, người ta thường dùng CancellationToken hoặc select! với tín hiệu dừng, cho phép Future dọn dẹp tài nguyên của nó đúng cách.

### #259. Stream trong Rust là gì và nó khác Future như thế nào?
**Mức độ:** `Mid-level`

Stream là phiên bản bất đồng bộ của Iterator: nó tạo ra một chuỗi các giá trị theo thời gian, trong khi Future tạo ra một giá trị duy nhất. Mỗi lần gọi poll_next trả về Poll::Ready(Some(item)), Poll::Ready(None) khi kết thúc, hoặc Poll::Pending. Stream được dùng cho các luồng dữ liệu như kết nối mạng hoặc sự kiện.

### #260. Sự khác biệt giữa tokio::spawn và std::thread::spawn là gì?
**Mức độ:** `Mid-level`

std::thread::spawn tạo ra một OS thread mới thực thi mã một cách đồng bộ và blocking. tokio::spawn tạo ra một task nhẹ được thực thi bởi thread pool của tokio runtime. Các task tốn ít chi phí hơn nhiều (vài KB so với vài MB) và cho phép tính đồng thời quy mô lớn nhờ sự hợp tác giữa các await points.

### #261. Tại sao không thể dùng .await trong một hàm đồng bộ?
**Mức độ:** `Mid-level`

.await chỉ có thể được dùng trong ngữ cảnh async (hàm hoặc khối) vì nó chuyển đổi mã thành một state machine. Trong một hàm đồng bộ, không có executor nào để quản lý việc tạm dừng và tiếp tục thực thi. Để chạy mã async từ ngữ cảnh đồng bộ, hãy dùng block_on của runtime hoặc tạo một runtime mới.

### #262. Một kiểu phải implement trait nào để được dùng với tokio::spawn?
**Mức độ:** `Mid-level`

tokio::spawn yêu cầu Future phải là Send vì task có thể được di chuyển giữa các thread trong worker pool. Ngoài ra, Future phải là 'static, nghĩa là không được chứa các tham chiếu mượn. Những ràng buộc này đảm bảo task có thể được thực thi an toàn trên bất kỳ thread nào của runtime.

### #263. Làm thế nào để triển khai timeout cho một thao tác bất đồng bộ với tokio?
**Mức độ:** `Mid-level`

tokio::time::timeout bao bọc một Future và trả về Err(Elapsed) nếu vượt quá thời hạn trước khi Future hoàn thành. Cách này thanh lịch hơn việc dùng select! với tokio::time::sleep thủ công. Future ban đầu bị hủy (bị drop) nếu timeout hết hạn, cho phép giải phóng các tài nguyên liên quan.

### #264. Khái niệm lazy evaluation của Future trong Rust là gì?
**Mức độ:** `Mid-level`

Future trong Rust là lazy: chúng không thực thi cho đến khi được poll. Việc tạo một Future không khởi động việc thực thi của nó. Điều này khác với thread hoặc Promise của JavaScript vốn bắt đầu ngay lập tức. Đặc tính này cho phép kết hợp các Future mà không gây ra tác dụng phụ ngoài ý muốn và mang lại khả năng kiểm soát chính xác thời điểm thực thi.

### #265. Sự khác biệt giữa Poll::Ready và Poll::Pending trong trait Future là gì?
**Mức độ:** `Mid-level`

Poll::Ready(value) cho biết Future đã hoàn thành việc tính toán và trả về kết quả. Poll::Pending nghĩa là Future chưa sẵn sàng và phải được poll lại sau. Executor đăng ký một waker để được thông báo khi Future có thể tiến triển, qua đó tránh việc polling chủ động liên tục vốn sẽ lãng phí tài nguyên CPU.

### #266. Làm thế nào để chia sẻ dữ liệu có thể thay đổi giữa nhiều task async với tokio?
**Mức độ:** `Mid-level`

Để chia sẻ dữ liệu có thể thay đổi giữa các task async, người ta thường dùng Arc<Mutex<T>> hoặc Arc<RwLock<T>> của tokio. tokio::sync::Mutex được ưu tiên hơn std::sync::Mutex vì nó được thiết kế để không chặn toàn bộ thread trong khi chờ lock. RwLock hữu ích khi việc đọc diễn ra thường xuyên hơn việc ghi.

### #267. Executor là gì trong ngữ cảnh async của Rust?
**Mức độ:** `Mid-level`

Executor là thành phần chịu trách nhiệm poll các Future và đưa chúng tiến tới hoàn thành. Nó quản lý một pool các task, schedule chúng và đánh thức chúng khi chúng sẵn sàng tiến triển. Tokio, async-std và smol là những ví dụ về các runtime cung cấp executor. Không có executor, các Future không thể thực thi.

### #268. Tại sao nên tránh các thao tác blocking trong mã async?
**Mức độ:** `Mid-level`

Các thao tác blocking (std::thread::sleep, I/O đồng bộ, các phép tính dài) chiếm độc quyền một worker thread của executor, ngăn các task khác chạy. Điều này làm giảm tính đồng thời và thậm chí có thể gây ra deadlock nếu tất cả các thread đều bị chặn. Đối với các thao tác dài, hãy dùng spawn_blocking hoặc tokio::task::block_in_place.

### #269. Làm thế nào để dùng tokio::spawn_blocking để thực thi code blocking?
**Mức độ:** `Mid-level`

tokio::spawn_blocking thực thi một closure trên một thread pool chuyên dụng cho các thao tác blocking, tách biệt với pool async. Điều này tránh chặn các worker async. Hàm trả về một JoinHandle có thể được await để lấy kết quả. Nó lý tưởng cho việc gọi các thư viện đồng bộ, các tính toán nặng về CPU, hoặc I/O tệp đồng bộ.

### #270. Lợi thế của tokio::sync::mpsc so với std::sync::mpsc trong giao tiếp giữa các task async là gì?
**Mức độ:** `Mid-level`

tokio::sync::mpsc được thiết kế cho môi trường async: recv() là một thao tác async tạm dừng task mà không chặn thread, trong khi std::sync::mpsc::recv() chặn thread gọi nó. Ngoài ra, tokio::sync::mpsc còn cung cấp các biến thể bounded và unbounded với ngữ nghĩa phù hợp với các pattern async như backpressure.

### #271. Làm thế nào để xử lý lỗi trong một chuỗi các thao tác async trong Rust?
**Mức độ:** `Mid-level`

Các hàm async có thể trả về Result và dùng toán tử ? để lan truyền lỗi, giống hệt như code đồng bộ. Sự kết hợp async + ? cho phép viết code rõ ràng và súc tích. Với các trường hợp phức tạp hơn, các phương thức của Future như and_then, map_err, hoặc các crate như anyhow/thiserror giúp việc xử lý lỗi có kiểu trở nên dễ dàng hơn.
