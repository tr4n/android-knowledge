# 24. Hàng đợi với Bull

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#489** (`Mid-level`) — Bull là gì trong ngữ cảnh của NestJS?
- **#490** (`Mid-level`) — Vai trò của một processor trong Bull là gì?
- **#491** (`Mid-level`) — Làm thế nào để thêm một job vào queue Bull trong NestJS?
- **#492** (`Mid-level`) — Chức năng của Redis trong kiến trúc của Bull là gì?
- **#493** (`Mid-level`) — Làm thế nào để định nghĩa một delayed job trong Bull?
- **#494** (`Mid-level`) — repeatable job trong Bull là gì?
- **#495** (`Mid-level`) — Làm thế nào để cấu hình retries tự động cho một job Bull?
- **#496** (`Mid-level`) — Làm thế nào để ưu tiên các jobs trong một queue Bull?
- **#497** (`Mid-level`) — Làm thế nào để lắng nghe các sự kiện của queue Bull?
- **#498** (`Mid-level`) — Làm thế nào để truyền dữ liệu cho một job Bull?
- **#499** (`Mid-level`) — Làm thế nào để xử lý nhiều processors cho một queue Bull duy nhất?
- **#500** (`Mid-level`) — Làm thế nào để giới hạn số lượng jobs đồng thời được xử lý bởi một processor?
- **#501** (`Mid-level`) — Làm thế nào để xóa một job đang chờ khỏi một queue Bull?
- **#502** (`Mid-level`) — Làm thế nào để lấy trạng thái của một job Bull cụ thể?
- **#503** (`Mid-level`) — Khi nào nên sử dụng các tùy chọn removeOnComplete và removeOnFail?
- **#504** (`Mid-level`) — Làm thế nào để triển khai một mẫu retry theo cấp số nhân với Bull?
- **#505** (`Mid-level`) — Làm thế nào để xử lý các stalled jobs trong Bull?
- **#506** (`Mid-level`) — Làm thế nào để giám sát hiệu quả một queue Bull trong môi trường production?
- **#507** (`Mid-level`) — Sự khác biệt giữa add() và addBulk() trong Bull là gì?
- **#508** (`Mid-level`) — Làm thế nào để triển khai một rate limiter với Bull?

---

## Câu hỏi & Câu trả lời nhanh

### #489. Bull là gì trong ngữ cảnh của NestJS?
**Mức độ:** `Mid-level`

Bull là một thư viện Node.js để quản lý các hàng đợi (queues) bền vững dựa trên Redis. Nó cho phép thực thi các tác vụ nền một cách bất đồng bộ, xử lý độ ưu tiên, retries và delayed jobs. NestJS cung cấp một module @nestjs/bull tích hợp Bull một cách native vào kiến trúc module của framework, giúp dễ dàng tạo workers và quản lý các jobs nặng hoặc chạy lâu.

### #490. Vai trò của một processor trong Bull là gì?
**Mức độ:** `Mid-level`

Một processor là một hàm xử lý các jobs từ một queue. Khi một job được thêm vào queue, Bull tự động gọi processor tương ứng để thực thi logic nghiệp vụ. processor nhận job làm tham số và có thể truy cập dữ liệu qua job.data. Nó có thể đồng bộ hoặc bất đồng bộ và phải trả về một giá trị hoặc Promise để báo hiệu job đã hoàn thành.

### #491. Làm thế nào để thêm một job vào queue Bull trong NestJS?
**Mức độ:** `Mid-level`

Để thêm một job, hãy inject queue qua @InjectQueue('queueName') rồi sử dụng phương thức add(). Phương thức này nhận các tham số tùy chọn: tên job, dữ liệu cần xử lý (payload) và các tùy chọn như delay, priority, attempts. Phương thức trả về một Promise chứa job đã tạo cùng với ID duy nhất của nó, cho phép theo dõi hoặc thao tác sau này.

### #492. Chức năng của Redis trong kiến trúc của Bull là gì?
**Mức độ:** `Mid-level`

Redis đóng vai trò là hệ thống lưu trữ bền vững cho các jobs của Bull. Nó lưu trạng thái của mỗi job (waiting, active, completed, failed), dữ liệu liên quan và metadata (số lần thử, timestamps). Redis cũng cho phép phối hợp giữa nhiều workers cùng xử lý một queue theo cách phân tán, đảm bảo một job chỉ được xử lý một lần và cho phép khôi phục khi một worker bị crash.

### #493. Làm thế nào để định nghĩa một delayed job trong Bull?
**Mức độ:** `Mid-level`

Để tạo một job trì hoãn, hãy truyền tùy chọn delay khi thêm job bằng queue.add(data, { delay: milliseconds }). Job sẽ chỉ được xử lý sau khi hết thời gian trì hoãn đã chỉ định. Điều này cho phép, ví dụ, gửi email nhắc nhở 24 giờ sau khi đăng ký, hoặc kích hoạt một hành động sau một timeout. Job vẫn ở trạng thái 'delayed' cho đến khi hết thời gian trì hoãn, sau đó chuyển sang 'waiting'.

### #494. repeatable job trong Bull là gì?
**Mức độ:** `Mid-level`

Repeatable job là một job được thực thi định kỳ dựa trên một mẫu đã định nghĩa (cron hoặc interval). Khác với các cron jobs cổ điển, Bull xử lý tính bền vững và đảm bảo một repeatable job sẽ không bị trùng lặp ngay cả sau khi khởi động lại. Bạn có thể dùng repeat: { cron: '0 9 * * *' } để chạy hàng ngày vào lúc 9 giờ sáng, hoặc repeat: { every: 60000 } để chạy mỗi phút. Hữu ích cho các báo cáo định kỳ hoặc dọn dẹp tự động.

### #495. Làm thế nào để cấu hình retries tự động cho một job Bull?
**Mức độ:** `Mid-level`

retries được cấu hình bằng tùy chọn attempts khi thêm job: queue.add(data, { attempts: 3 }). Nếu processor ném ra lỗi, Bull sẽ tự động thử lại job đến số lần đã chỉ định. Bạn có thể tinh chỉnh bằng backoff để định nghĩa độ trễ giữa các lần thử: { attempts: 5, backoff: { type: 'exponential', delay: 2000 } } sẽ áp dụng độ trễ tăng dần (2s, 4s, 8s, v.v.). Điều này tránh làm quá tải hệ thống khi gặp lỗi tạm thời.

### #496. Làm thế nào để ưu tiên các jobs trong một queue Bull?
**Mức độ:** `Mid-level`

Việc ưu tiên được thực hiện bằng tùy chọn priority khi thêm: queue.add(data, { priority: 1 }). Các jobs có độ ưu tiên thấp hơn (1, 2, 3) được xử lý trước những jobs có độ ưu tiên cao hơn. Theo mặc định, tất cả jobs đều có cùng độ ưu tiên. Điều này cho phép, ví dụ, xử lý thanh toán (độ ưu tiên 1) trước email thông báo (độ ưu tiên 5), đảm bảo xử lý tối ưu các tác vụ quan trọng ngay cả khi tải cao.

### #497. Làm thế nào để lắng nghe các sự kiện của queue Bull?
**Mức độ:** `Mid-level`

Các sự kiện được xử lý bằng @OnQueueEvent() trong một processor. Các sự kiện chính là 'completed' (job hoàn thành thành công), 'failed' (job thất bại), 'active' (job đang chạy), 'stalled' (job bị kẹt), 'progress' (tiến độ job). Điều này cho phép ghi log, thông báo hoặc kích hoạt hành động dựa trên trạng thái job. Ví dụ, gửi một webhook khi xử lý ảnh hoàn tất, hoặc cảnh báo đội kỹ thuật khi thất bại lặp lại.

### #498. Làm thế nào để truyền dữ liệu cho một job Bull?
**Mức độ:** `Mid-level`

Dữ liệu được truyền làm đối số đầu tiên của queue.add(data, options). Nó phải có thể serialize được sang JSON (đối tượng, mảng, kiểu nguyên thủy). Trong processor, truy cập dữ liệu qua job.data. Ví dụ: queue.add({ userId: 123, email: 'user@example.com' }) rồi trong processor: const { userId, email } = job.data. Tránh truyền dữ liệu lớn (> 1MB): nên truyền một ID và lấy dữ liệu từ DB trong processor.

### #499. Làm thế nào để xử lý nhiều processors cho một queue Bull duy nhất?
**Mức độ:** `Mid-level`

Bull cho phép định nghĩa nhiều processors có tên cho một queue duy nhất. Khi thêm một job, hãy chỉ định tên: queue.add('send-email', data) hoặc queue.add('send-sms', data). Trong consumer, sử dụng @Process('send-email') và @Process('send-sms') trên các phương thức khác nhau. Điều này tách biệt logic nghiệp vụ trong khi vẫn duy trì một queue duy nhất, giúp dễ dàng quản lý độ ưu tiên và giám sát tập trung.

### #500. Làm thế nào để giới hạn số lượng jobs đồng thời được xử lý bởi một processor?
**Mức độ:** `Mid-level`

Tính đồng thời được cấu hình bằng tùy chọn concurrency trong decorator @Process(): @Process({ concurrency: 5 }). Điều này giới hạn số lượng jobs được processor này xử lý đồng thời. Hữu ích để kiểm soát tải CPU/bộ nhớ hoặc tuân thủ giới hạn API bên ngoài (ví dụ: tối đa 10 yêu cầu đồng thời). Nếu không có tùy chọn này, Bull sử dụng mức đồng thời mặc định. Cũng có thể cấu hình ở cấp queue với settings.stalledInterval.

### #501. Làm thế nào để xóa một job đang chờ khỏi một queue Bull?
**Mức độ:** `Mid-level`

Để xóa một job, trước tiên hãy lấy tham chiếu của nó theo ID: const job = await queue.getJob(jobId), rồi gọi job.remove(). Bạn cũng có thể xóa tất cả jobs ở một trạng thái nhất định bằng queue.clean(grace, status), trong đó status có thể là 'completed', 'failed', 'delayed', 'waiting'. Hữu ích để dọn dẹp các jobs lỗi thời hoặc hủy các tác vụ đã lên lịch nhưng không còn cần thiết, ví dụ hủy email nhắc nhở nếu người dùng đã thực hiện hành động.

### #502. Làm thế nào để lấy trạng thái của một job Bull cụ thể?
**Mức độ:** `Mid-level`

Để lấy trạng thái, hãy lấy job theo ID: const job = await queue.getJob(jobId), rồi sử dụng phương thức job.getState() trả về 'waiting', 'active', 'completed', 'failed', 'delayed' hoặc 'paused'. Cũng có thể kiểm tra bằng job.isCompleted(), job.isFailed(), job.isActive(). Điều này cho phép tạo các endpoint API để theo dõi tiến độ của các jobs dài (ví dụ: tạo báo cáo, xử lý video) và thông báo cho người dùng theo thời gian thực.

### #503. Khi nào nên sử dụng các tùy chọn removeOnComplete và removeOnFail?
**Mức độ:** `Mid-level`

Các tùy chọn này kiểm soát việc giữ lại các jobs đã hoàn thành. removeOnComplete: true tự động xóa các jobs thành công khỏi Redis, tiết kiệm bộ nhớ cho các jobs dùng một lần (ví dụ: gửi email). removeOnFail: false giữ lại các jobs thất bại để điều tra. Có thể truyền một số để giữ N jobs cuối cùng: { removeOnComplete: 100, removeOnFail: 1000 }. Hữu ích để cân bằng giữa lịch sử gỡ lỗi và mức tiêu thụ bộ nhớ Redis, đặc biệt khi có hàng triệu jobs.

### #504. Làm thế nào để triển khai một mẫu retry theo cấp số nhân với Bull?
**Mức độ:** `Mid-level`

Retry theo cấp số nhân được cấu hình bằng tùy chọn backoff khi thêm: queue.add(data, { attempts: 5, backoff: { type: 'exponential', delay: 1000 } }). Điều này áp dụng độ trễ tăng dần giữa các lần thử (1s, 2s, 4s, 8s, 16s). Lý tưởng để xử lý các lỗi tạm thời từ API bên ngoài hoặc cơ sở dữ liệu, vì nó tránh làm quá tải hệ thống đang lỗi trong khi tối đa hóa khả năng thành công. Cũng có thể dùng 'fixed' cho độ trễ cố định.

### #505. Làm thế nào để xử lý các stalled jobs trong Bull?
**Mức độ:** `Mid-level`

Một job trở thành stalled nếu một worker bị crash hoặc đơ trong khi xử lý. Bull tự động phát hiện các stalled jobs (qua stalledInterval, mặc định 30s) và đưa chúng trở lại trạng thái chờ để xử lý lại. Để tránh stalled jobs: xử lý timeouts một cách rõ ràng, tránh code chặn (blocking), sử dụng health checks. Cũng có thể lắng nghe sự kiện 'stalled' để ghi log hoặc cảnh báo. Stalled jobs lặp lại thường cho thấy có lỗi (memory leaks, deadlocks) trong processor.

### #506. Làm thế nào để giám sát hiệu quả một queue Bull trong môi trường production?
**Mức độ:** `Mid-level`

Việc giám sát được thực hiện qua nhiều cách tiếp cận: sử dụng Bull Board (UI web để trực quan hóa queues, jobs, số liệu), lắng nghe các sự kiện ('completed', 'failed', 'stalled') để thu thập số liệu tùy chỉnh, dùng queue.getJobCounts() để lấy số lượng jobs theo trạng thái, tích hợp với các công cụ APM (Datadog, NewRelic). Theo dõi các số liệu chính: throughput, độ trễ trung bình, tỷ lệ thất bại, jobs đang chờ. Cho phép phát hiện bottlenecks và cảnh báo chủ động khi có suy giảm.

### #507. Sự khác biệt giữa add() và addBulk() trong Bull là gì?
**Mức độ:** `Mid-level`

add() thêm một job duy nhất và trả về một Promise chứa job đó. addBulk() thêm nhiều jobs trong một thao tác Redis duy nhất, hiệu quả hơn nhiều cho việc chèn hàng loạt. Cú pháp: queue.addBulk([{ name: 'email', data: {...} }, { name: 'sms', data: {...} }]). Ưu điểm của addBulk() là giảm đáng kể số lần round-trip tới Redis, từ N thao tác xuống còn 1. Dùng addBulk() để nhập hàng nghìn jobs (ví dụ: gửi newsletter), giảm độ trễ 10x-100x.

### #508. Làm thế nào để triển khai một rate limiter với Bull?
**Mức độ:** `Mid-level`

Rate limiting được cấu hình bằng tùy chọn limiter khi đăng ký queue: BullModule.registerQueue({ name: 'api', limiter: { max: 10, duration: 1000 } }). Điều này giới hạn việc xử lý ở mức max jobs trên mỗi duration mili giây. Ví dụ, max: 100, duration: 60000 giới hạn 100 jobs mỗi phút, hữu ích để tuân thủ giới hạn của các API bên ngoài (Stripe, SendGrid). Rate limiter được chia sẻ giữa tất cả các workers, hoạt động ở chế độ phân tán nhờ Redis. Tránh bị chặn API và chi phí vượt mức.
