# 12. Concurrency Basics

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#230** (`Mid-level`) — Nên dùng hàm nào để tạo một thread mới trong Rust?
- **#231** (`Mid-level`) — Phương thức join() trả về gì khi được gọi trên một JoinHandle?
- **#232** (`Mid-level`) — Tại sao dùng từ khóa move với một closure được truyền cho thread::spawn?
- **#233** (`Mid-level`) — Vai trò của trait Send trong Rust là gì?
- **#234** (`Mid-level`) — Vai trò của trait Sync trong Rust là gì?
- **#235** (`Mid-level`) — mpsc có nghĩa là gì trong ngữ cảnh các channel của Rust?
- **#236** (`Mid-level`) — Làm thế nào để tạo một channel mpsc trong Rust?
- **#237** (`Mid-level`) — Điều gì xảy ra khi gọi recv() trên một Receiver có tất cả Sender đã bị drop?
- **#238** (`Mid-level`) — Làm thế nào để có nhiều producer (Sender) cho cùng một channel mpsc?
- **#239** (`Mid-level`) — Tại sao Rc<T> không phải là Send cũng không phải là Sync?
- **#240** (`Mid-level`) — Làm thế nào để chia sẻ dữ liệu có thể thay đổi an toàn giữa nhiều thread?
- **#241** (`Mid-level`) — Sự khác biệt giữa Mutex<T> và RwLock<T> là gì?
- **#242** (`Mid-level`) — Điều gì xảy ra nếu một thread panic trong khi đang giữ một Mutex lock?
- **#243** (`Mid-level`) — Sự khác biệt giữa mpsc::channel() và mpsc::sync_channel(n) là gì?
- **#244** (`Mid-level`) — Làm thế nào để ngăn deadlock khi sử dụng nhiều Mutex?
- **#245** (`Mid-level`) — Nên dùng phương thức nào để nhận thông điệp mà không chặn thread?
- **#246** (`Mid-level`) — Data race là gì và Rust ngăn chặn chúng như thế nào?
- **#247** (`Mid-level`) — Làm thế nào để dùng thread::scope nhằm tránh từ khóa move?
- **#248** (`Mid-level`) — Dùng kiểu nào cho một bộ đếm nguyên tử được chia sẻ giữa các thread?
- **#249** (`Mid-level`) — Tác động của Ordering trong các phép toán nguyên tử là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #230. Nên dùng hàm nào để tạo một thread mới trong Rust?
**Mức độ:** `Mid-level`

Hàm thread::spawn từ module std::thread tạo một thread thực thi mới. Nó nhận một closure làm tham số và trả về một JoinHandle cho phép chờ thread kết thúc bằng phương thức join(). Hàm này là điểm vào chính cho lập trình đồng thời dựa trên thread trong Rust.

### #231. Phương thức join() trả về gì khi được gọi trên một JoinHandle?
**Mức độ:** `Mid-level`

Phương thức join() trả về một Result<T, E> trong đó T là kiểu trả về của closure của thread. Nếu thread kết thúc bình thường, bạn nhận được Ok(giá trị). Nếu thread bị panic, bạn nhận được Err chứa thông tin panic. Điều này cho phép lấy kết quả của thread hoặc xử lý lỗi của nó một cách an toàn.

### #232. Tại sao dùng từ khóa move với một closure được truyền cho thread::spawn?
**Mức độ:** `Mid-level`

Từ khóa move buộc closure lấy ownership của các biến mà nó bắt giữ thay vì mượn chúng. Điều này thiết yếu với thread::spawn vì thread mới có thể sống lâu hơn phạm vi nơi các biến được định nghĩa. Không có move, trình biên dịch từ chối vì không thể đảm bảo các tham chiếu sẽ hợp lệ trong suốt vòng đời của thread.

### #233. Vai trò của trait Send trong Rust là gì?
**Mức độ:** `Mid-level`

Trait Send cho biết một kiểu có thể được chuyển an toàn từ thread này sang thread khác. Hầu hết các kiểu nguyên thủy và các struct chỉ gồm các kiểu Send đều tự động là Send. Các kiểu như Rc<T> không phải là Send vì bộ đếm tham chiếu của chúng không thread-safe. Trait này là nền tảng để đảm bảo an toàn bộ nhớ trong ngữ cảnh đa luồng.

### #234. Vai trò của trait Sync trong Rust là gì?
**Mức độ:** `Mid-level`

Trait Sync cho biết một kiểu có thể được tham chiếu an toàn từ nhiều thread cùng lúc. Nói cách khác, nếu T là Sync thì &T là Send. Các kiểu có interior mutability không thread-safe như RefCell<T> không phải là Sync. Trait này bổ sung cho Send để đảm bảo an toàn khi truy cập đồng thời vào dữ liệu dùng chung.

### #235. mpsc có nghĩa là gì trong ngữ cảnh các channel của Rust?
**Mức độ:** `Mid-level`

mpsc là viết tắt của Multiple Producer, Single Consumer. Loại channel này cho phép nhiều thread gửi thông điệp đến một thread nhận duy nhất. Sender có thể được nhân bản để có nhiều producer, nhưng chỉ có một Receiver. Đây là mẫu giao tiếp giữa các thread phổ biến nhất trong thư viện chuẩn của Rust.

### #236. Làm thế nào để tạo một channel mpsc trong Rust?
**Mức độ:** `Mid-level`

Hàm mpsc::channel() trả về một tuple (Sender<T>, Receiver<T>). Sender được dùng để gửi thông điệp với send() và Receiver để nhận chúng với recv(). Hàm này tạo một channel bất đồng bộ với buffer không giới hạn. Đối với channel đồng bộ có buffer giới hạn, dùng mpsc::sync_channel(n).

### #237. Điều gì xảy ra khi gọi recv() trên một Receiver có tất cả Sender đã bị drop?
**Mức độ:** `Mid-level`

Khi tất cả các Sender liên kết với một channel đã bị drop, recv() trả về Err(RecvError). Điều này có nghĩa là channel đã đóng và sẽ không bao giờ có thông điệp mới được gửi. Cơ chế này cho phép phát hiện rõ ràng khi kết thúc giao tiếp và chấm dứt các vòng lặp nhận một cách thanh lịch.

### #238. Làm thế nào để có nhiều producer (Sender) cho cùng một channel mpsc?
**Mức độ:** `Mid-level`

Sender triển khai trait Clone, vì vậy chỉ cần gọi clone() trên Sender hiện có để tạo một producer mới gửi đến cùng channel. Mỗi bản sao là độc lập và có thể được move sang một thread khác. Channel vẫn mở chừng nào còn ít nhất một Sender tồn tại.

### #239. Tại sao Rc<T> không phải là Send cũng không phải là Sync?
**Mức độ:** `Mid-level`

Rc<T> sử dụng bộ đếm tham chiếu không nguyên tử vì lý do hiệu năng. Nếu Rc<T> được chia sẻ giữa các thread, nhiều thread có thể sửa đổi bộ đếm cùng lúc, gây ra data race và hỏng bộ nhớ. Để chia sẻ đa luồng, dùng Arc<T> sử dụng các phép toán nguyên tử cho bộ đếm của nó.

### #240. Làm thế nào để chia sẻ dữ liệu có thể thay đổi an toàn giữa nhiều thread?
**Mức độ:** `Mid-level`

Để chia sẻ dữ liệu có thể thay đổi giữa các thread, dùng Arc<Mutex<T>>. Arc cho phép chia sẻ ownership giữa các thread (Send + Sync), và Mutex đảm bảo loại trừ lẫn nhau cho các thay đổi. Mỗi thread phải lấy lock bằng lock() trước khi sửa đổi dữ liệu, đảm bảo chỉ một thread truy cập tại một thời điểm.

### #241. Sự khác biệt giữa Mutex<T> và RwLock<T> là gì?
**Mức độ:** `Mid-level`

Mutex<T> chỉ cho phép một truy cập tại một thời điểm (đọc hoặc ghi). RwLock<T> cho phép nhiều bên đọc đồng thời HOẶC một bên ghi độc quyền. RwLock hiệu quả hơn khi việc đọc thường xuyên và ghi hiếm khi xảy ra, vì các bên đọc không chặn lẫn nhau. Tuy nhiên, RwLock có overhead cao hơn Mutex.

### #242. Điều gì xảy ra nếu một thread panic trong khi đang giữ một Mutex lock?
**Mức độ:** `Mid-level`

Khi một thread panic trong khi đang giữ một lock, Mutex bị đánh dấu là poisoned (nhiễm độc). Các lần gọi lock() sau đó trả về Err(PoisonError) chứa guard. Điều này cho phép phát hiện rằng dữ liệu được bảo vệ có thể đang ở trạng thái không nhất quán. Có thể khôi phục guard bằng into_inner() nếu muốn tiếp tục bất chấp poison.

### #243. Sự khác biệt giữa mpsc::channel() và mpsc::sync_channel(n) là gì?
**Mức độ:** `Mid-level`

mpsc::channel() tạo một channel bất đồng bộ với buffer không giới hạn: send() trả về ngay lập tức mà không chặn. mpsc::sync_channel(n) tạo một channel với buffer kích thước n: send() chặn nếu buffer đầy cho đến khi một thông điệp được tiêu thụ. Với n=0, channel là rendezvous: send() chặn cho đến khi recv() được gọi.

### #244. Làm thế nào để ngăn deadlock khi sử dụng nhiều Mutex?
**Mức độ:** `Mid-level`

Để tránh deadlock, hãy luôn lấy các lock theo một thứ tự nhất quán trong toàn bộ chương trình. Nếu thread A lấy Mutex1 rồi Mutex2, tất cả các thread phải tuân theo cùng thứ tự đó. Giới hạn phạm vi của lock ở mức tối thiểu cần thiết và tránh gọi mã bên ngoài trong khi giữ lock cũng là những thực hành tốt thiết yếu.

### #245. Nên dùng phương thức nào để nhận thông điệp mà không chặn thread?
**Mức độ:** `Mid-level`

Phương thức try_recv() trên Receiver cố gắng nhận một thông điệp mà không chặn. Nó trả về Ok(thông điệp) nếu có thông điệp, hoặc Err(TryRecvError::Empty) nếu channel rỗng, hoặc Err(TryRecvError::Disconnected) nếu tất cả Sender đã bị drop. Điều này cho phép kiểm tra thông điệp định kỳ trong khi làm việc khác.

### #246. Data race là gì và Rust ngăn chặn chúng như thế nào?
**Mức độ:** `Mid-level`

Một data race xảy ra khi nhiều thread truy cập cùng một vùng nhớ cùng lúc, với ít nhất một truy cập ghi, mà không có đồng bộ hóa. Rust ngăn chặn data race tại thời điểm biên dịch nhờ các trait Send và Sync cùng hệ thống ownership/borrowing. Trình biên dịch từ chối mọi mã có thể gây ra data race, đảm bảo thread safety mà không có overhead runtime.

### #247. Làm thế nào để dùng thread::scope nhằm tránh từ khóa move?
**Mức độ:** `Mid-level`

thread::scope tạo một phạm vi trong đó các thread có thể mượn dữ liệu từ phạm vi cha. Các thread được spawn trong phạm vi này được đảm bảo kết thúc trước khi phạm vi kết thúc, vì vậy trình biên dịch có thể chứng minh các phép mượn là hợp lệ. Điều này tránh phải clone hoặc dùng Arc để chia sẻ dữ liệu chỉ đọc với các thread tạm thời.

### #248. Dùng kiểu nào cho một bộ đếm nguyên tử được chia sẻ giữa các thread?
**Mức độ:** `Mid-level`

Đối với một bộ đếm nguyên tử, dùng AtomicUsize (hoặc AtomicI32, AtomicU64, v.v.) từ module std::sync::atomic. Các kiểu này cung cấp các phép toán nguyên tử như fetch_add() và load() mà không cần Mutex. Chúng hiệu quả hơn Mutex cho các thao tác đơn giản trên giá trị nguyên thủy vì sử dụng trực tiếp các lệnh nguyên tử của CPU.

### #249. Tác động của Ordering trong các phép toán nguyên tử là gì?
**Mức độ:** `Mid-level`

Ordering chỉ định các đảm bảo đồng bộ hóa bộ nhớ. Relaxed chỉ cung cấp tính nguyên tử mà không đảm bảo thứ tự. Acquire/Release tạo đồng bộ điểm-đến-điểm giữa các thread. SeqCst (Sequentially Consistent) đảm bảo một thứ tự toàn cục mà tất cả các thread đều quan sát được. Việc chọn đúng Ordering rất quan trọng cho hiệu năng trong khi vẫn duy trì tính đúng đắn của chương trình đồng thời.
