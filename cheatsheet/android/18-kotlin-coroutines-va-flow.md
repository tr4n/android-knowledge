# 18. Kotlin Coroutines và Flow

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#413** (`Mid-level`) — Coroutine trong Kotlin là gì?
- **#414** (`Mid-level`) — Sự khác biệt giữa launch và async là gì?
- **#415** (`Mid-level`) — Từ khóa suspend dùng để làm gì?
- **#416** (`Mid-level`) — Dispatcher trong coroutines là gì?
- **#417** (`Mid-level`) — Khi nào nên dùng Dispatchers.IO?
- **#418** (`Mid-level`) — Job trong coroutines là gì?
- **#419** (`Mid-level`) — Sự khác biệt giữa Job và SupervisorJob là gì?
- **#420** (`Mid-level`) — CoroutineScope là gì?
- **#421** (`Mid-level`) — viewModelScope dùng để làm gì?
- **#422** (`Mid-level`) — lifecycleScope dùng để làm gì?
- **#423** (`Mid-level`) — withContext() dùng để làm gì?
- **#424** (`Mid-level`) — Flow trong Kotlin là gì?
- **#425** (`Mid-level`) — Làm thế nào để tạo một Flow cơ bản?
- **#426** (`Mid-level`) — Sự khác biệt giữa StateFlow và SharedFlow là gì?
- **#427** (`Mid-level`) — Làm thế nào để thu thập giá trị từ một Flow?
- **#428** (`Mid-level`) — Làm thế nào để biến đổi một Flow với map() và filter()?
- **#429** (`Mid-level`) — Làm thế nào để tạo một Flow từ một collection?
- **#430** (`Mid-level`) — Sự khác biệt giữa Cold Flow và Hot Flow là gì?
- **#431** (`Mid-level`) — Làm thế nào để xử lý ngoại lệ trong coroutines?
- **#432** (`Mid-level`) — runBlocking là gì và khi nào nên sử dụng?

---

## Câu hỏi & Câu trả lời nhanh

### #413. Coroutine trong Kotlin là gì?
**Mức độ:** `Mid-level`

Coroutine là một thread nhẹ cho phép viết mã bất đồng bộ theo tuần tự. Nó có thể được suspend mà không chặn thread, cho phép các tác vụ khác thực thi. Hiệu quả hơn các thread truyền thống.

### #414. Sự khác biệt giữa launch và async là gì?
**Mức độ:** `Mid-level`

launch khởi chạy một coroutine không trả về kết quả (trả về Job). async khởi chạy một coroutine trả về kết quả qua Deferred (await()). Dùng async khi bạn cần kết quả.

### #415. Từ khóa suspend dùng để làm gì?
**Mức độ:** `Mid-level`

suspend đánh dấu một hàm có thể được suspend và tiếp tục sau mà không chặn thread. Các hàm này chỉ có thể được gọi từ các suspend functions hoặc coroutines khác. Chúng cho phép các hoạt động bất đồng bộ.

### #416. Dispatcher trong coroutines là gì?
**Mức độ:** `Mid-level`

Dispatcher xác định coroutine thực thi trên thread nào. Dispatchers.Main cho UI, Dispatchers.IO cho các thao tác chặn (mạng, file), Dispatchers.Default cho tính toán nặng, Dispatchers.Unconfined không ràng buộc.

### #417. Khi nào nên dùng Dispatchers.IO?
**Mức độ:** `Mid-level`

Dispatchers.IO được tối ưu cho các thao tác chặn: đọc/ghi file, yêu cầu mạng, truy cập cơ sở dữ liệu. Nó sử dụng một thread pool chia sẻ được điều chỉnh kích thước cho các thao tác này. Đừng dùng cho các tính toán nặng CPU.

### #418. Job trong coroutines là gì?
**Mức độ:** `Mid-level`

Job đại diện cho một coroutine đang chạy. Nó cho phép kiểm soát lifecycle: cancel() để hủy, join() để chờ hoàn thành, isActive/isCompleted để kiểm tra trạng thái. launch() trả về một Job.

### #419. Sự khác biệt giữa Job và SupervisorJob là gì?
**Mức độ:** `Mid-level`

Với Job, nếu một coroutine con ném ngoại lệ, tất cả các coroutine khác bị hủy. Với SupervisorJob, sự thất bại của một con không ảnh hưởng đến các con khác. SupervisorJob cô lập lỗi để có độ bền tốt hơn.

### #420. CoroutineScope là gì?
**Mức độ:** `Mid-level`

CoroutineScope định nghĩa ngữ cảnh và lifecycle của coroutines. Nó kết hợp một Job và một Dispatcher. Tất cả coroutines phải được khởi chạy trong một scope. Khi scope bị hủy, tất cả coroutines của nó cũng bị hủy.

### #421. viewModelScope dùng để làm gì?
**Mức độ:** `Mid-level`

viewModelScope là một CoroutineScope gắn với lifecycle của ViewModel. Các coroutines được khởi chạy trong scope này tự động bị hủy khi ViewModel bị hủy (onCleared). Được cung cấp bởi lifecycle-viewmodel-ktx.

### #422. lifecycleScope dùng để làm gì?
**Mức độ:** `Mid-level`

lifecycleScope là một CoroutineScope gắn với Lifecycle của Activity hoặc Fragment. Các coroutines bị hủy khi lifecycle bị hủy. Hữu ích cho các thao tác liên quan đến UI. Được cung cấp bởi lifecycle-runtime-ktx.

### #423. withContext() dùng để làm gì?
**Mức độ:** `Mid-level`

withContext() tạm thời thay đổi ngữ cảnh thực thi (dispatcher) của một coroutine. Nó suspend cho đến khi khối hoàn thành, rồi trả về ngữ cảnh trước đó. Hữu ích để chuyển đổi giữa Dispatchers.IO và Dispatchers.Main.

### #424. Flow trong Kotlin là gì?
**Mức độ:** `Mid-level`

Flow là một stream dữ liệu bất đồng bộ phát ra các giá trị theo tuần tự. Nó cold (bắt đầu khi thu thập), hỗ trợ các toán tử (map, filter) và xử lý backpressure. Thay thế hiện đại cho callbacks và LiveData.

### #425. Làm thế nào để tạo một Flow cơ bản?
**Mức độ:** `Mid-level`

Dùng builder flow {} và emit() để phát ra giá trị. Ví dụ: flow { emit(1); emit(2) }. Code trong block chỉ thực thi khi một collector tiêu thụ Flow.

### #426. Sự khác biệt giữa StateFlow và SharedFlow là gì?
**Mức độ:** `Mid-level`

StateFlow là hot flow luôn giữ và phát ra giá trị mới nhất cho các collectors mới. SharedFlow cũng là hot flow nhưng không yêu cầu giá trị ban đầu, cho phép replay và buffering. StateFlow dùng cho state, SharedFlow cho events.

### #427. Làm thế nào để thu thập giá trị từ một Flow?
**Mức độ:** `Mid-level`

Dùng collect {} trong một coroutine. Đây là suspend function thu thập tất cả các giá trị được phát ra. Bạn cũng có thể dùng collectLatest (hủy cái trước), first(), toList(), v.v. tùy nhu cầu.

### #428. Làm thế nào để biến đổi một Flow với map() và filter()?
**Mức độ:** `Mid-level`

Áp dụng map {} để biến đổi từng giá trị được phát ra, filter {} để chỉ giữ những giá trị thỏa mãn điều kiện. Các toán tử này trả về một Flow mới. Ví dụ: flow.filter { it > 0 }.map { it * 2 }.

### #429. Làm thế nào để tạo một Flow từ một collection?
**Mức độ:** `Mid-level`

Gọi .asFlow() trên bất kỳ collection nào (List, Set, v.v.). Ví dụ: listOf(1,2,3).asFlow() tạo một Flow phát ra 1, sau đó 2, sau đó 3. Bạn cũng có thể dùng flowOf(1,2,3).

### #430. Sự khác biệt giữa Cold Flow và Hot Flow là gì?
**Mức độ:** `Mid-level`

Cold Flow (flow {}) bắt đầu thực thi tại mỗi collect(), mỗi collector nhận tất cả các giá trị từ đầu. Hot Flow (StateFlow, SharedFlow) hoạt động bất kể collectors, chia sẻ giá trị giữa tất cả collectors.

### #431. Làm thế nào để xử lý ngoại lệ trong coroutines?
**Mức độ:** `Mid-level`

Dùng try-catch xung quanh code suspend, CoroutineExceptionHandler cho các ngoại lệ chưa được bắt, hoặc supervisorScope để cô lập lỗi. launch lan truyền ngoại lệ lên parent, async đóng gói chúng trong Deferred.

### #432. runBlocking là gì và khi nào nên sử dụng?
**Mức độ:** `Mid-level`

runBlocking chặn thread hiện tại cho đến khi tất cả coroutines bên trong hoàn thành. Dùng chủ yếu trong hàm tests. Tránh trong code production Android vì nó chặn thread.
