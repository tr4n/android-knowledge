# 24. Concurrency & async/await

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 26
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#462** (`Senior`) — Hàm async trong Swift là gì?
- **#463** (`Senior`) — Vai trò của từ khóa await trong Swift là gì?
- **#464** (`Senior`) — Task trong Swift concurrency là gì?
- **#465** (`Senior`) — Sự khác biệt giữa Task và Task.detached là gì?
- **#466** (`Senior`) — Cách sử dụng async let cho concurrency như thế nào?
- **#467** (`Senior`) — Trường hợp sử dụng chính của Task cancellation là gì?
- **#468** (`Senior`) — Làm thế nào để kiểm tra xem một Task đã bị hủy chưa?
- **#469** (`Senior`) — Lợi ích của việc dùng @MainActor trên toàn bộ một class là gì?
- **#470** (`Senior`) — Khi nào nên dùng try/catch để xử lý lỗi trong ngữ cảnh async?
- **#471** (`Senior`) — actor trong Swift concurrency là gì?
- **#472** (`Senior`) — Lợi ích của actor isolation là gì?
- **#473** (`Senior`) — Làm thế nào để truy cập an toàn các thuộc tính của actor?
- **#474** (`Senior`) — Vấn đề với việc truy cập dữ liệu giữa các actor là gì?
- **#475** (`Senior`) — Async sequence là gì?
- **#476** (`Senior`) — Cách dùng for await in để duyệt qua một async sequence như thế nào?
- **#477** (`Senior`) — TaskGroup trong Swift concurrency là gì?
- **#478** (`Senior`) — Lợi thế của việc dùng TaskGroup thay vì nhiều Task.detached là gì?
- **#479** (`Senior`) — Làm thế nào để xử lý lỗi trong TaskGroup?
- **#480** (`Senior`) — Structured concurrency trong Swift là gì?
- **#481** (`Senior`) — Ưu điểm của structured concurrency so với callbacks là gì?
- **#482** (`Senior`) — Làm thế nào để kết hợp TaskGroup với async let để tối ưu hóa song song hóa?
- **#483** (`Senior`) — Mức độ ưu tiên của Task ảnh hưởng như thế nào đến scheduling?
- **#484** (`Senior`) — Làm thế nào để quản lý việc chờ nhiều task với timeouts?
- **#485** (`Senior`) — Sự khác biệt giữa await và waitForValue trong ngữ cảnh async là gì?
- **#486** (`Senior`) — Thách thức chính khi debug code bất đồng bộ là gì?
- **#487** (`Senior`) — Làm thế nào để tránh deadlock khi sử dụng structured concurrency?

---

## Câu hỏi & Câu trả lời nhanh

### #462. Hàm async trong Swift là gì?
**Mức độ:** `Senior`

Hàm async là hàm có thể tạm dừng và tiếp tục mà không chặn thread. Nó dùng từ khóa async để chỉ ra rằng có thể chờ các thao tác bất đồng bộ bằng await. Trình biên dịch Swift tự động tạo mã để quản lý trạng thái tạm dừng, cho phép các task khác thực thi trong thời gian chờ.

### #463. Vai trò của từ khóa await trong Swift là gì?
**Mức độ:** `Senior`

Từ khóa await đánh dấu một điểm tạm dừng tiềm năng nơi hàm có thể bị tạm dừng trong khi chờ kết quả của một thao tác bất đồng bộ. Nó báo hiệu cho trình biên dịch và Swift runtime rằng ngữ cảnh thực thi có thể thay đổi tại thời điểm này, cho phép hệ thống thực thi các task khác trong thời gian chờ. Đây là nền tảng của mô hình concurrency hợp tác của Swift.

### #464. Task trong Swift concurrency là gì?
**Mức độ:** `Senior`

Task là một đơn vị công việc bất đồng bộ đại diện cho một thao tác thực thi độc lập. Nó đóng gói một thao tác bất đồng bộ và quản lý vòng đời của nó, cho phép khởi chạy code async từ ngữ cảnh đồng bộ.

### #465. Sự khác biệt giữa Task và Task.detached là gì?
**Mức độ:** `Senior`

Task kế thừa ngữ cảnh từ task cha (ưu tiên, actors, isolation), trong khi Task.detached tạo ra một task hoàn toàn độc lập không có ngữ cảnh cha. Sử dụng Task.detached cho các task chạy dài không phụ thuộc vào người gọi.

### #466. Cách sử dụng async let cho concurrency như thế nào?
**Mức độ:** `Senior`

async let cho phép khai báo nhiều biến được đánh giá đồng thời. Các biểu thức bắt đầu ngay lập tức song song, và await chờ tất cả các biến async let hoàn thành, cung cấp cách dễ đọc để song song hóa công việc.

### #467. Trường hợp sử dụng chính của Task cancellation là gì?
**Mức độ:** `Senior`

Task cancellation dừng việc thực thi một thao tác bất đồng bộ khi không còn cần thiết nữa, giải phóng tài nguyên. Nó rất quan trọng cho các thao tác chạy dài, các yêu cầu mạng, hoặc khi người dùng rời khỏi màn hình đã khởi động chúng.

### #468. Làm thế nào để kiểm tra xem một Task đã bị hủy chưa?
**Mức độ:** `Senior`

Dùng Task.isCancelled để kiểm tra trạng thái hủy. Thuộc tính boolean này trả về true nếu task được đánh dấu để hủy. Thường kiểm tra tại các điểm tạm dừng hoặc dùng try Task.checkCancellation() để ném ra một exception hủy.

### #469. Lợi ích của việc dùng @MainActor trên toàn bộ một class là gì?
**Mức độ:** `Senior`

Áp dụng @MainActor cho một class đảm bảo tất cả các thuộc tính và phương thức của nó thực thi trên main thread, giúp đơn giản hóa việc quản lý truy cập đồng thời. Điều này rất quan trọng với các class thao tác UI, tránh race conditions và crash do cập nhật UI ngoài main thread.

### #470. Khi nào nên dùng try/catch để xử lý lỗi trong ngữ cảnh async?
**Mức độ:** `Senior`

Dùng try/catch xung quanh các lời gọi await để bắt lỗi do các hàm async ném ra. Điều này cho phép xử lý lỗi có cấu trúc và triển khai mã dọn dẹp khi cần, giúp tăng độ bền của code bất đồng bộ.

### #471. actor trong Swift concurrency là gì?
**Mức độ:** `Senior`

actor là một kiểu tham chiếu bảo vệ trạng thái của nó khỏi truy cập đồng thời. Nó đảm bảo chỉ một phương thức thực thi tại một thời điểm, loại bỏ race conditions mà không cần lock tường minh. actor lý tưởng để đóng gói trạng thái có thể thay đổi được chia sẻ giữa các async task.

### #472. Lợi ích của actor isolation là gì?
**Mức độ:** `Senior`

Actor isolation ngăn chặn truy cập dữ liệu không an toàn bằng cách phát hiện các truy cập trạng thái actor-isolated tại thời điểm biên dịch. Điều này tránh race conditions mà không cần khóa tường minh, cải thiện an toàn concurrency và giảm các bug liên quan đến threading.

### #473. Làm thế nào để truy cập an toàn các thuộc tính của actor?
**Mức độ:** `Senior`

Truy cập các thuộc tính của actor yêu cầu await khi truy cập cross-actor. Trình biên dịch bắt buộc sử dụng await cho mỗi lần truy cập, đảm bảo đồng bộ hóa và ngăn race conditions. Các truy cập từ bên trong actor không cần await.

### #474. Vấn đề với việc truy cập dữ liệu giữa các actor là gì?
**Mức độ:** `Senior`

Truy cập dữ liệu giữa các actor có thể tạo ra race conditions nếu không được xử lý đúng cách. Trạng thái của một actor có thể thay đổi giữa lúc kiểm tra và sử dụng, gây ra các lỗi khó phát hiện. Structured concurrency giải quyết điều này bằng cách bắt buộc đồng bộ hóa đúng cách qua await.

### #475. Async sequence là gì?
**Mức độ:** `Senior`

Async sequence tương tự Sequence nhưng dành cho các giá trị được tạo ra bất đồng bộ. Nó sử dụng AsyncSequence và cho phép duyệt qua các luồng dữ liệu đến theo thời gian, như cập nhật từ cảm biến hoặc tin nhắn từ máy chủ.

### #476. Cách dùng for await in để duyệt qua một async sequence như thế nào?
**Mức độ:** `Senior`

for await in cho phép duyệt qua AsyncSequence trong khi chờ từng giá trị. Cú pháp này tạm dừng vòng lặp cho đến khi giá trị tiếp theo sẵn sàng, cung cấp cách xử lý các luồng dữ liệu bất đồng bộ dễ đọc mà không cần callbacks.

### #477. TaskGroup trong Swift concurrency là gì?
**Mức độ:** `Senior`

TaskGroup cho phép tạo và quản lý nhiều child task chạy đồng thời. Nó cung cấp một ngữ cảnh để thêm task động và chờ hoàn thành, với hỗ trợ gốc cho việc lan truyền lỗi và cancellation.

### #478. Lợi thế của việc dùng TaskGroup thay vì nhiều Task.detached là gì?
**Mức độ:** `Senior`

TaskGroup cung cấp quản lý vòng đời tập trung: chờ đợi tập thể, lan truyền lỗi có phối hợp và cancellation. Điều này ngăn chặn rò rỉ task bị quên và đảm bảo tất cả child task hoàn thành trước khi tiếp tục.

### #479. Làm thế nào để xử lý lỗi trong TaskGroup?
**Mức độ:** `Senior`

TaskGroup tự động lan truyền lỗi từ các child task. Nếu một task ném lỗi, TaskGroup thoát khỏi vòng lặp thêm task và lỗi được ném tại điểm await. Dùng try để bắt và xử lý các lỗi này một cách tập thể.

### #480. Structured concurrency trong Swift là gì?
**Mức độ:** `Senior`

Structured concurrency là một mô hình trong đó mỗi task có mối quan hệ cha-con rõ ràng. Các child task kế thừa ngữ cảnh từ cha và vòng đời của chúng được lồng vào nhau, đảm bảo task cha không bao giờ chờ con một cách vô thời hạn.

### #481. Ưu điểm của structured concurrency so với callbacks là gì?
**Mức độ:** `Senior`

Structured concurrency tránh callback hell, cải thiện khả năng đọc code và áp dụng quản lý lỗi cũng như vòng đời một cách ngầm định. Các Task có vòng đời có thể dự đoán, loại bỏ rò rỉ tài nguyên và trạng thái không xác định có thể xảy ra với callbacks.

### #482. Làm thế nào để kết hợp TaskGroup với async let để tối ưu hóa song song hóa?
**Mức độ:** `Senior`

Dùng async let cho số lượng cố định các tác vụ song song đã biết, và TaskGroup cho số lượng động hoặc chưa biết. Kết hợp cả hai xử lý các kịch bản phức tạp: ví dụ, async let cho các yêu cầu chính và TaskGroup cho xử lý kết quả động.

### #483. Mức độ ưu tiên của Task ảnh hưởng như thế nào đến scheduling?
**Mức độ:** `Senior`

Mức ưu tiên của Task (high, default, low, background) ảnh hưởng đến scheduling của hệ thống. Các Task có mức ưu tiên cao thường được thực thi trước những Task có mức ưu tiên thấp, cho phép tối ưu hóa hiệu suất cho các thao tác quan trọng như cập nhật UI.

### #484. Làm thế nào để quản lý việc chờ nhiều task với timeouts?
**Mức độ:** `Senior`

Dùng Task.sleep(nanoseconds:) để triển khai timeout, thường kết hợp với Task.detached hoặc async let để song song hóa việc chờ timeout với công việc thực tế. Kiểm tra TaskGroup hoặc các Task riêng lẻ để hủy sau khi timeout hết hạn.

### #485. Sự khác biệt giữa await và waitForValue trong ngữ cảnh async là gì?
**Mức độ:** `Senior`

await là từ khóa Swift chuẩn để chờ hàm async và tạm dừng thực thi. waitForValue không tồn tại trong Swift concurrency; await là cơ chế duy nhất. Một số framework bên thứ ba có thể cung cấp tiện ích, nhưng await là chuẩn mực.

### #486. Thách thức chính khi debug code bất đồng bộ là gì?
**Mức độ:** `Senior`

Debug code async khó vì quá trình thực thi không tuyến tính: các task có thể tạm dừng, tiếp tục và đan xen phức tạp. Stack trace bị phân mảnh và trạng thái biến thay đổi khó lường giữa các điểm tạm dừng.

### #487. Làm thế nào để tránh deadlock khi sử dụng structured concurrency?
**Mức độ:** `Senior`

Structured concurrency tránh deadlock nhờ bản chất phân cấp của nó: task cha không bao giờ trao đổi trạng thái với task con, và các task con không thể chờ nhau theo vòng tròn. Việc không có khóa tường minh và cô lập actor cũng ngăn ngừa deadlock.
