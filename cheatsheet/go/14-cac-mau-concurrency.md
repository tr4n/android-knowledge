# 14. Các mẫu Concurrency

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#270** (`Mid-level`) — Worker pool trong Go là gì?
- **#271** (`Mid-level`) — Lợi ích chính của việc dùng worker pool thay vì tạo một goroutine cho mỗi task là gì?
- **#272** (`Mid-level`) — Pipeline trong bối cảnh concurrency của Go là gì?
- **#273** (`Mid-level`) — Làm thế nào để đóng channel đúng cách trong worker pool nhằm báo hiệu kết thúc xử lý?
- **#274** (`Mid-level`) — Sự khác biệt giữa fan-out và fan-in là gì?
- **#275** (`Mid-level`) — Tại sao nên dùng buffered channel trong worker pool?
- **#276** (`Mid-level`) — Nên dùng mẫu nào để chờ nhiều goroutine hoàn tất trong worker pool?
- **#277** (`Mid-level`) — Vai trò của context.Context trong việc quản lý hủy goroutine là gì?
- **#278** (`Mid-level`) — Làm thế nào để triển khai mẫu fan-in nhằm gộp nhiều channel thành một?
- **#279** (`Mid-level`) — Thực hành tốt nhất để xử lý lỗi trong worker pool là gì?
- **#280** (`Mid-level`) — Tại sao nên dùng context.WithCancel trong một pipeline xử lý?
- **#281** (`Mid-level`) — Làm thế nào để tránh rò rỉ goroutine trong worker pool có hủy?
- **#282** (`Mid-level`) — Sự khác biệt giữa context.WithTimeout và context.WithDeadline là gì?
- **#283** (`Mid-level`) — Làm thế nào để triển khai graceful shutdown cho worker pool khi nhận tín hiệu hệ thống?
- **#284** (`Mid-level`) — Lợi ích của việc dùng select với default trong worker pool là gì?
- **#285** (`Mid-level`) — Khi nào nên dùng errgroup thay vì sync.WaitGroup?
- **#286** (`Mid-level`) — Làm thế nào để giới hạn tính đồng thời bằng semaphore trong Go?
- **#287** (`Mid-level`) — Vấn đề với đoạn mã fan-in dùng select không có default là gì?
- **#288** (`Mid-level`) — Làm thế nào để lan truyền các giá trị request-scoped (như trace ID) trong một pipeline?
- **#289** (`Mid-level`) — Chiến lược tốt nhất để xử lý backpressure trong một pipeline là gì?
- **#290** (`Mid-level`) — Làm thế nào để triển khai mẫu circuit breaker với context và channel?
- **#291** (`Mid-level`) — Lợi ích của việc dùng sync.Once trong mẫu lazy initialization với goroutine là gì?
- **#292** (`Mid-level`) — Làm thế nào để gỡ lỗi hiệu quả rò rỉ goroutine trong một pipeline phức tạp?
- **#293** (`Mid-level`) — Nên dùng mẫu nào để triển khai rate limiter với token bucket trong Go?

---

## Câu hỏi & Câu trả lời nhanh

### #270. Worker pool trong Go là gì?
**Mức độ:** `Mid-level`

Worker pool là một mẫu concurrency sử dụng một số lượng goroutine (worker) cố định để xử lý các task từ một channel dùng chung. Mẫu này cho phép giới hạn số lượng goroutine đang hoạt động và kiểm soát mức tiêu thụ tài nguyên hệ thống. Khác với việc tạo một goroutine cho mỗi task, worker pool tái sử dụng một tập hợp worker để xử lý hiệu quả khối lượng task lớn.

### #271. Lợi ích chính của việc dùng worker pool thay vì tạo một goroutine cho mỗi task là gì?
**Mức độ:** `Mid-level`

Giới hạn số lượng goroutine đang hoạt động cho phép kiểm soát mức tiêu thụ tài nguyên hệ thống (bộ nhớ và CPU) và tránh quá tải. Tạo một goroutine cho mỗi task có thể dẫn đến hàng nghìn hoặc hàng triệu goroutine đồng thời, làm bão hòa scheduler và cạn kiệt bộ nhớ. Worker pool duy trì số lượng worker tối ưu xử lý task tuần tự, đảm bảo hiệu năng có thể dự đoán được ngay cả khi tải cao.

### #272. Pipeline trong bối cảnh concurrency của Go là gì?
**Mức độ:** `Mid-level`

Pipeline là một chuỗi các giai đoạn (stage) được kết nối bằng channel, trong đó mỗi giai đoạn là một nhóm goroutine thực thi cùng một hàm. Mỗi giai đoạn nhận dữ liệu qua channel đầu vào, thực hiện xử lý, rồi gửi kết quả qua channel đầu ra. Mẫu này cho phép phân rã quá trình xử lý phức tạp thành các giai đoạn đơn giản và có thể tái sử dụng, giúp dễ dàng kết hợp và kiểm thử từng thành phần một cách độc lập.

### #273. Làm thế nào để đóng channel đúng cách trong worker pool nhằm báo hiệu kết thúc xử lý?
**Mức độ:** `Mid-level`

Chỉ bên gửi mới được đóng channel, không bao giờ là bên nhận. Trong worker pool, producer đóng channel task sau khi đã gửi tất cả task. Các worker tự động phát hiện việc đóng qua vòng lặp for-range và kết thúc gọn gàng. Đóng một channel từ nhiều goroutine hoặc từ bên nhận sẽ gây panic. Quy tắc này đảm bảo sự phối hợp an toàn giữa producer và consumer.

### #274. Sự khác biệt giữa fan-out và fan-in là gì?
**Mức độ:** `Mid-level`

Fan-out là việc khởi động nhiều goroutine để đọc từ cùng một channel đầu vào và phân phối công việc, cho phép xử lý song song. Fan-in là thao tác ngược lại: ghép nhiều channel đầu vào thành một channel đầu ra duy nhất, kết hợp kết quả từ nhiều goroutine. Hai mẫu này thường được dùng cùng nhau trong pipeline để song song hóa quá trình xử lý rồi hợp nhất lại kết quả.

### #275. Tại sao nên dùng buffered channel trong worker pool?
**Mức độ:** `Mid-level`

Buffered channel cho phép producer tiếp tục gửi task mà không bị chặn ngay lập tức khi worker đang bận. Điều này cải thiện throughput bằng cách giảm tranh chấp (contention) và cho phép tách rời tạm thời producer với consumer. Kích thước buffer nên được chọn dựa trên throughput kỳ vọng và độ trễ chấp nhận được. Buffer quá nhỏ gây chặn thường xuyên, buffer quá lớn lãng phí bộ nhớ không cần thiết.

### #276. Nên dùng mẫu nào để chờ nhiều goroutine hoàn tất trong worker pool?
**Mức độ:** `Mid-level`

sync.WaitGroup là cơ chế tiêu chuẩn để chờ nhiều goroutine kết thúc. Mỗi worker gọi Add(1) trước khi bắt đầu và Done() khi kết thúc. Goroutine chính gọi Wait() để chặn cho đến khi tất cả worker hoàn tất. Mẫu này đảm bảo tất cả task hoàn thành trước khi đóng channel đầu ra hoặc kết thúc chương trình, tránh rò rỉ goroutine.

### #277. Vai trò của context.Context trong việc quản lý hủy goroutine là gì?
**Mức độ:** `Mid-level`

context.Context cho phép lan truyền các tín hiệu hủy và deadline qua một hệ thống phân cấp goroutine. Khi context cha bị hủy, tất cả context con sẽ tự động bị hủy. Các goroutine theo dõi channel ctx.Done() và kết thúc gọn gàng khi nó bị đóng. Cơ chế này cho phép triển khai tắt graceful cho các pipeline phức tạp và tránh rò rỉ goroutine khi timeout hoặc người dùng hủy.

### #278. Làm thế nào để triển khai mẫu fan-in nhằm gộp nhiều channel thành một?
**Mức độ:** `Mid-level`

Fan-in dùng một goroutine cho mỗi channel đầu vào để đọc và chuyển vào channel đầu ra duy nhất. Mỗi goroutine chạy vòng lặp for-range trên channel nguồn của nó và gửi đến channel đích. Một sync.WaitGroup chờ tất cả goroutine chuyển dữ liệu hoàn tất, rồi đóng channel đầu ra. Cách tiếp cận này đảm bảo mọi giá trị đều được truyền và channel đầu ra được đóng đúng cách khi tất cả channel đầu vào đã cạn.

### #279. Thực hành tốt nhất để xử lý lỗi trong worker pool là gì?
**Mức độ:** `Mid-level`

Các worker nên gửi lỗi qua một channel chuyên dụng thay vì ghi log hoặc bỏ qua chúng. Goroutine chính thu thập các lỗi này và quyết định chiến lược phù hợp: tiếp tục với các task khác, hủy qua context, hoặc tích lũy để xử lý sau. Cách tiếp cận tập trung này cho phép xử lý lỗi nhất quán và giúp việc gỡ lỗi dễ dàng hơn. Ngoài ra, dùng errgroup giúp đơn giản hóa mẫu này bằng cách kết hợp WaitGroup và xử lý lỗi.

### #280. Tại sao nên dùng context.WithCancel trong một pipeline xử lý?
**Mức độ:** `Mid-level`

context.WithCancel cho phép dừng gọn gàng tất cả các giai đoạn của pipeline khi xảy ra lỗi hoặc yêu cầu hủy. Khi một giai đoạn phát hiện lỗi nghiêm trọng, nó gọi hàm cancel() để đóng channel Done() của context. Tất cả goroutine đang theo dõi context này sẽ kết thúc một cách graceful, giải phóng tài nguyên. Điều này tránh tiếp tục xử lý dữ liệu không cần thiết và đảm bảo việc tắt toàn bộ pipeline một cách phối hợp.

### #281. Làm thế nào để tránh rò rỉ goroutine trong worker pool có hủy?
**Mức độ:** `Mid-level`

Các worker phải kiểm tra channel ctx.Done() trong vòng lặp xử lý của chúng thông qua select, cho phép thoát sớm khi bị hủy. Mỗi worker phải gọi wg.Done() trong một defer để đảm bảo việc giảm bộ đếm ngay cả khi return sớm. Producer cũng phải tôn trọng context khi gửi đến channel. Nếu không có các biện pháp này, goroutine có thể bị chặn vô thời hạn trên các thao tác channel, gây rò rỉ bộ nhớ.

### #282. Sự khác biệt giữa context.WithTimeout và context.WithDeadline là gì?
**Mức độ:** `Mid-level`

context.WithTimeout nhận một duration (độ trễ tương đối) trong khi WithDeadline nhận một time.Time tuyệt đối. WithTimeout tiện hơn cho các timeout tương đối so với thời điểm tạo, còn WithDeadline phù hợp cho các thời hạn tuyệt đối. Bên trong, WithTimeout gọi WithDeadline bằng cách cộng duration vào thời gian hiện tại. Cả hai đều trả về một context có thể hủy và một hàm cancel() cần gọi để giải phóng tài nguyên.

### #283. Làm thế nào để triển khai graceful shutdown cho worker pool khi nhận tín hiệu hệ thống?
**Mức độ:** `Mid-level`

Dùng signal.Notify để bắt các tín hiệu SIGINT/SIGTERM trong một channel chuyên dụng. Khi nhận được tín hiệu, gọi hàm cancel() của context gốc để lan truyền việc hủy đến tất cả worker. Đóng channel task để ngăn các lần gửi mới. Gọi wg.Wait() để chờ tất cả goroutine đang chạy hoàn tất. Cách tiếp cận này đảm bảo các task đang thực hiện hoàn thành gọn gàng trước khi chương trình tắt hoàn toàn.

### #284. Lợi ích của việc dùng select với default trong worker pool là gì?
**Mức độ:** `Mid-level`

Trường hợp default trong select làm cho các thao tác trở nên non-blocking. Điều này cho phép một worker thử đọc channel hoặc kiểm tra việc hủy mà không bị chặn vô thời hạn. Thường dùng để triển khai các timeout ngắn, thao tác try-send/try-receive, hoặc để goroutine làm việc khác nếu không có channel nào sẵn sàng. Nếu không có default, select sẽ chặn cho đến khi ít nhất một case sẵn sàng.

### #285. Khi nào nên dùng errgroup thay vì sync.WaitGroup?
**Mức độ:** `Mid-level`

errgroup (từ gói golang.org/x/sync/errgroup) đơn giản hóa việc quản lý kết hợp giữa chờ đợi và xử lý lỗi. Nó cung cấp một context dẫn xuất, tự động quản lý Wait() và thu thập lỗi đầu tiên được trả về. Dùng errgroup khi các goroutine có thể thất bại và lỗi đầu tiên cần dừng quá trình xử lý. Đối với các task không có lỗi hoặc cần thu thập đầy đủ các lỗi, sync.WaitGroup với một channel lỗi chuyên dụng vẫn phù hợp.

### #286. Làm thế nào để giới hạn tính đồng thời bằng semaphore trong Go?
**Mức độ:** `Mid-level`

Một semaphore có thể được triển khai bằng một buffered channel với dung lượng đại diện cho số lượng goroutine đồng thời tối đa. Gửi vào channel trước khi bắt đầu công việc (acquire), nhận sau khi hoàn tất (release). Gói golang.org/x/sync/semaphore cung cấp một triển khai mạnh mẽ với Acquire() và Release(). Semaphore hữu ích để giới hạn truy cập đồng thời vào tài nguyên bên ngoài như kết nối DB hoặc API bị giới hạn tốc độ (rate-limited).

### #287. Vấn đề với đoạn mã fan-in dùng select không có default là gì?
**Mức độ:** `Mid-level`

Dùng select không có default để ghép nhiều channel có thể gây ra việc đọc liên tục từ các channel đã đóng nếu các case không bị vô hiệu hóa. Một channel đã đóng trả về ngay giá trị zero, tạo ra một vòng lặp vô hạn. Giải pháp là kiểm tra giá trị trả về thứ hai (ok) và đặt channel thành nil khi đã đóng, vô hiệu hóa case đó. Ngoài ra, có thể dùng một goroutine cho mỗi channel với for-range, vốn tự kết thúc khi channel đóng.

### #288. Làm thế nào để lan truyền các giá trị request-scoped (như trace ID) trong một pipeline?
**Mức độ:** `Mid-level`

context.WithValue cho phép gắn các giá trị request-scoped vào context và tự động lan truyền chúng qua tất cả các giai đoạn của pipeline. Các goroutine con truy cập các giá trị này qua ctx.Value(key). Dùng các kiểu riêng tư (private) cho key giúp tránh xung đột. Mẫu này phổ biến cho trace ID, user ID hoặc metadata của request. Cẩn thận đừng lạm dụng: context.Value không thay thế các tham số tường minh cho dữ liệu nghiệp vụ.

### #289. Chiến lược tốt nhất để xử lý backpressure trong một pipeline là gì?
**Mức độ:** `Mid-level`

Các unbuffered channel hoặc channel có buffer giới hạn tự nhiên tạo ra backpressure: producer bị chặn nếu consumer chậm. Để kiểm soát tinh, dùng semaphore để giới hạn goroutine đang hoạt động, hoặc context.WithTimeout để từ bỏ các task chậm. Giám sát độ sâu hàng đợi cho phép điều chỉnh động. Từ chối task mới bằng select+default tránh bão hòa bộ nhớ nhưng cần xử lý từ chối một cách tường minh.

### #290. Làm thế nào để triển khai mẫu circuit breaker với context và channel?
**Mức độ:** `Mid-level`

Một circuit breaker giám sát lỗi qua một bộ đếm atomic hoặc được bảo vệ bằng mutex. Sau N lần thất bại liên tiếp, nó chuyển sang trạng thái OPEN và trả về lỗi ngay lập tức mà không thực hiện thao tác. Một ticker định kỳ cố gắng chuyển sang HALF_OPEN để kiểm tra việc phục hồi. Context cho phép lan truyền việc hủy đến các thao tác đang chạy khi chuyển sang OPEN. Mẫu này bảo vệ các dịch vụ phụ thuộc và tránh lỗi dây chuyền (cascading).

### #291. Lợi ích của việc dùng sync.Once trong mẫu lazy initialization với goroutine là gì?
**Mức độ:** `Mid-level`

sync.Once đảm bảo một hàm được thực thi đúng một lần, ngay cả khi được gọi bởi nhiều goroutine cùng lúc. Goroutine đầu tiên thực thi hàm, các goroutine khác bị chặn cho đến khi hoàn tất rồi tiếp tục. Khác với một mutex đơn giản cần double-checking, Once đơn giản hóa mã và tránh race. Lý tưởng để khởi tạo singleton, kết nối DB, hoặc các tài nguyên tốn kém được chia sẻ giữa các worker.

### #292. Làm thế nào để gỡ lỗi hiệu quả rò rỉ goroutine trong một pipeline phức tạp?
**Mức độ:** `Mid-level`

Dùng runtime.NumGoroutine() để giám sát số lượng goroutine theo thời gian. Gói runtime/pprof với pprof.Lookup("goroutine") cho phép dump stack trace của tất cả goroutine và xác định những goroutine nào đang bị chặn. Tìm các goroutine bị chặn trên các thao tác channel mà không có timeout hoặc không tôn trọng context.Done(). Các công cụ như go tool trace trực quan hóa việc thực thi đồng thời. Thêm log với các định danh duy nhất giúp theo dõi vòng đời của goroutine.

### #293. Nên dùng mẫu nào để triển khai rate limiter với token bucket trong Go?
**Mức độ:** `Mid-level`

Gói golang.org/x/time/rate cung cấp một triển khai token bucket mạnh mẽ với rate.NewLimiter(). Ngoài ra, có thể triển khai thủ công bằng một ticker gửi token theo các khoảng đều đặn vào một buffered channel (dung lượng = burst). Các worker cố gắng nhận một token trước khi xử lý một task. Mẫu time.Tick với select cho phép tạo các rate limiter đơn giản. Đối với nhu cầu nâng cao, kết hợp với context để hủy và semaphore để giới hạn tính đồng thời.
