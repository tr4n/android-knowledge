# 15. Primitive đồng bộ hóa

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#294** (`Mid-level`) — sync.Mutex trong Go là gì?
- **#295** (`Mid-level`) — Điều gì xảy ra nếu chúng ta quên gọi Unlock sau Lock trên một sync.Mutex?
- **#296** (`Mid-level`) — Sự khác biệt chính giữa sync.Mutex và sync.RWMutex là gì?
- **#297** (`Mid-level`) — Tại sao dùng defer với Unlock trên một sync.Mutex?
- **#298** (`Mid-level`) — Khi nào nên ưu tiên sync.RWMutex hơn sync.Mutex?
- **#299** (`Mid-level`) — Dùng phương thức nào để lấy read lock trên một sync.RWMutex?
- **#300** (`Mid-level`) — Điều gì xảy ra nếu chúng ta gọi RUnlock trước RLock trên một sync.RWMutex?
- **#301** (`Mid-level`) — sync.Once trong Go dùng để làm gì?
- **#302** (`Mid-level`) — Làm thế nào để sử dụng sync.Once đúng cách?
- **#303** (`Mid-level`) — Mục đích chính của sync.Pool là gì?
- **#304** (`Mid-level`) — Làm thế nào để lấy một đối tượng từ sync.Pool?
- **#305** (`Mid-level`) — Tại sao không nên dùng sync.Pool để lưu trữ các kết nối database?
- **#306** (`Mid-level`) — Đặc điểm của sync.Map so với một map thông thường dùng Mutex là gì?
- **#307** (`Mid-level`) — Các phương thức chính của sync.Map là gì?
- **#308** (`Mid-level`) — Khi nào nên ưu tiên một map thông thường dùng RWMutex hơn sync.Map?
- **#309** (`Mid-level`) — sync.Cond trong Go dùng để làm gì?
- **#310** (`Mid-level`) — Phương thức Broadcast làm gì trên một sync.Cond?
- **#311** (`Mid-level`) — Tại sao channel thường được ưu tiên hơn sync.Cond trong Go?
- **#312** (`Mid-level`) — Các phép toán atomic trong package sync/atomic là gì?
- **#313** (`Mid-level`) — Khi nào nên dùng atomic.AddInt64 thay vì sync.Mutex cho một bộ đếm?
- **#314** (`Mid-level`) — atomic.CompareAndSwap làm gì?
- **#315** (`Mid-level`) — Hạn chế chính của các phép toán atomic so với mutex là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #294. sync.Mutex trong Go là gì?
**Mức độ:** `Mid-level`

Một sync.Mutex (mutual exclusion lock) là một primitive đồng bộ hóa đảm bảo chỉ một goroutine có thể truy cập critical section tại một thời điểm. Gọi Lock sẽ chặn cho đến khi mutex khả dụng, và Unlock giải phóng nó cho các goroutine khác. Dùng để bảo vệ truy cập đồng thời vào dữ liệu dùng chung.

### #295. Điều gì xảy ra nếu chúng ta quên gọi Unlock sau Lock trên một sync.Mutex?
**Mức độ:** `Mid-level`

Quên Unlock tạo ra một deadlock tiềm ẩn vì các goroutine khác sẽ chờ vô thời hạn để giành được mutex. Thực hành tốt nhất là dùng defer để đảm bảo Unlock sẽ được gọi ngay cả khi xảy ra panic. Luôn ghép cặp Lock và Unlock trong cùng một scope để tránh rò rỉ lock.

### #296. Sự khác biệt chính giữa sync.Mutex và sync.RWMutex là gì?
**Mức độ:** `Mid-level`

sync.RWMutex cho phép nhiều lượt đọc đồng thời qua RLock nhưng chỉ một lượt ghi độc quyền qua Lock. Điều này cải thiện hiệu năng cho các tình huống đọc nhiều vì các reader không chặn lẫn nhau. Dùng RWMutex khi đọc thường xuyên và ghi hiếm khi xảy ra.

### #297. Tại sao dùng defer với Unlock trên một sync.Mutex?
**Mức độ:** `Mid-level`

Dùng defer đảm bảo Unlock sẽ được gọi ngay cả khi xảy ra panic trong critical section, nhờ đó tránh được deadlock. defer luôn thực thi trước khi hàm trả về, bất kể đường thực thi nào. Cách làm này khiến mã bền vững hơn và dễ bảo trì hơn.

### #298. Khi nào nên ưu tiên sync.RWMutex hơn sync.Mutex?
**Mức độ:** `Mid-level`

Hãy ưu tiên sync.RWMutex cho các tình huống đọc nhiều, nơi đọc thường xuyên và ghi hiếm khi xảy ra. Các reader đồng thời không chặn lẫn nhau với RLock, nhờ đó cải thiện throughput. Nếu ghi thường xuyên, chi phí bổ sung của RWMutex có thể làm giảm hiệu năng so với một Mutex đơn giản.

### #299. Dùng phương thức nào để lấy read lock trên một sync.RWMutex?
**Mức độ:** `Mid-level`

Dùng RLock để lấy read lock trên một sync.RWMutex, vốn cho phép nhiều reader đồng thời. Luôn gọi RUnlock sau RLock, tốt nhất là với defer. Đừng bao giờ trộn lẫn Lock/RLock với Unlock/RUnlock sai thứ tự vì điều đó gây deadlock.

### #300. Điều gì xảy ra nếu chúng ta gọi RUnlock trước RLock trên một sync.RWMutex?
**Mức độ:** `Mid-level`

Gọi RUnlock trước RLock gây ra một panic nghiêm trọng vì runtime Go phát hiện sự mất cân bằng lock. Lỗi này cho thấy một bug logic trong mã. Luôn tuân thủ thứ tự nghiêm ngặt RLock rồi RUnlock, và dùng defer để đảm bảo tính nhất quán ngay cả khi có lỗi.

### #301. sync.Once trong Go dùng để làm gì?
**Mức độ:** `Mid-level`

sync.Once đảm bảo một hàm sẽ được thực thi đúng một lần, ngay cả khi có nhiều goroutine đồng thời. Dùng nó cho các khởi tạo tốn kém như singleton hoặc kết nối mạng. Phương thức Do là thread-safe và chặn các goroutine sau đó cho đến khi lần thực thi đầu tiên hoàn tất.

### #302. Làm thế nào để sử dụng sync.Once đúng cách?
**Mức độ:** `Mid-level`

Gọi phương thức Do với một hàm ẩn danh hoặc hàm có tên thực hiện việc khởi tạo. sync.Once phải được khai báo ở cấp package hoặc struct để được chia sẻ giữa các goroutine. Sau khi Do được thực thi lần đầu, mọi lời gọi sau đó đều là no-op tức thì mà không chặn.

### #303. Mục đích chính của sync.Pool là gì?
**Mức độ:** `Mid-level`

sync.Pool cho phép tái sử dụng các đối tượng tạm thời để giảm áp lực lên garbage collector. Hữu ích cho việc cấp phát thường xuyên các đối tượng ngắn hạn như buffer hoặc connection. Các đối tượng trong pool có thể bị GC thu hồi bất cứ lúc nào, vì vậy đừng dùng nó cho trạng thái lâu dài.

### #304. Làm thế nào để lấy một đối tượng từ sync.Pool?
**Mức độ:** `Mid-level`

Gọi pool.Get trả về interface{} mà phải dùng type assertion về kiểu mong muốn. Nếu pool rỗng, Get gọi hàm New được định nghĩa khi tạo pool. Luôn trả đối tượng về pool bằng Put sau khi dùng để tối đa hóa việc tái sử dụng.

### #305. Tại sao không nên dùng sync.Pool để lưu trữ các kết nối database?
**Mức độ:** `Mid-level`

sync.Pool không đảm bảo tính bền vững của đối tượng vì garbage collector có thể thu hồi chúng bất cứ lúc nào. Các kết nối database cần quản lý vòng đời tường minh và một giới hạn cố định. Thay vào đó hãy dùng connection pooling tích hợp của database/sql vốn quản lý các kết nối dài hạn đúng cách.

### #306. Đặc điểm của sync.Map so với một map thông thường dùng Mutex là gì?
**Mức độ:** `Mid-level`

sync.Map được tối ưu cho hai tình huống: đọc nhiều với ghi hiếm, và phân vùng theo khóa nơi mỗi goroutine truy cập một tập con riêng biệt. Tránh cấp phát mutex cho từng entry. Đối với các trường hợp tổng quát có ghi thường xuyên, một map thông thường với RWMutex thường có hiệu năng tốt hơn.

### #307. Các phương thức chính của sync.Map là gì?
**Mức độ:** `Mid-level`

Các phương thức chính là Store để ghi, Load để đọc, LoadOrStore để đọc hoặc ghi một cách atomic nếu chưa có, Delete để xóa, và Range để duyệt. Tất cả các thao tác này đều thread-safe. Lưu ý rằng Load trả về hai giá trị: giá trị và một boolean cho biết khóa có tồn tại hay không.

### #308. Khi nào nên ưu tiên một map thông thường dùng RWMutex hơn sync.Map?
**Mức độ:** `Mid-level`

Hãy ưu tiên map với RWMutex khi ghi thường xuyên hoặc khi biết chính xác kiểu tại thời điểm biên dịch. Map thông thường với RWMutex cung cấp kiểu mạnh và hiệu năng tốt hơn cho truy cập đọc-ghi hỗn hợp. sync.Map chỉ tối ưu cho đọc nhiều hoặc các khóa được phân vùng.

### #309. sync.Cond trong Go dùng để làm gì?
**Mức độ:** `Mid-level`

sync.Cond cho phép các goroutine chờ hoặc được thông báo về một thay đổi điều kiện. Hữu ích để triển khai các mẫu producer-consumer phức tạp. Các phương thức Wait, Signal và Broadcast điều phối các goroutine. Ít được dùng hơn channel vì nó ở mức thấp hơn và dễ dùng sai hơn.

### #310. Phương thức Broadcast làm gì trên một sync.Cond?
**Mức độ:** `Mid-level`

Phương thức Broadcast đánh thức tất cả các goroutine đang chờ trên Wait, khác với Signal chỉ đánh thức một. Hữu ích khi một thay đổi ảnh hưởng đến tất cả các waiter cùng lúc. Luôn gọi Broadcast khi mutex liên kết với Cond đang được khóa để tránh race condition.

### #311. Tại sao channel thường được ưu tiên hơn sync.Cond trong Go?
**Mức độ:** `Mid-level`

Channel mang tính idiomatic trong Go và cung cấp một API đơn giản và an toàn hơn cho việc điều phối goroutine. Chúng tránh các lỗi phổ biến với Cond như quên mutex hoặc gọi Wait mà không có vòng lặp. sync.Cond vẫn hữu ích cho các mẫu rất đặc thù nơi channel sẽ kém hiệu năng hơn.

### #312. Các phép toán atomic trong package sync/atomic là gì?
**Mức độ:** `Mid-level`

Các phép toán atomic cho phép đọc và sửa đổi giá trị mà không cần mutex trong khi đảm bảo tính atomic ở mức phần cứng. Có thể dùng cho các bộ đếm đơn giản, cờ boolean và các primitive khác. Hiệu năng cao hơn Mutex nhưng giới hạn ở các kiểu nguyên thủy và các phép toán đơn giản như Add, Load, Store, CompareAndSwap.

### #313. Khi nào nên dùng atomic.AddInt64 thay vì sync.Mutex cho một bộ đếm?
**Mức độ:** `Mid-level`

Dùng atomic.AddInt64 cho các bộ đếm đơn giản không có logic liên quan vì nó hiệu năng hơn và tránh deadlock. Các phép toán atomic là lock-free và mở rộng tốt hơn dưới mức đồng thời cao. Nếu bộ đếm là một phần của trạng thái phức tạp cần tính nhất quán với các biến khác, hãy ưu tiên Mutex.

### #314. atomic.CompareAndSwap làm gì?
**Mức độ:** `Mid-level`

Hàm atomic.CompareAndSwap so sánh một cách atomic một giá trị với một giá trị mong đợi và thay thế nó nếu bằng nhau, trả về một boolean thành công. Cho phép triển khai các thuật toán lock-free phức tạp và các vòng lặp thử lại. Hữu ích để tránh vấn đề ABA và đảm bảo giá trị không thay đổi giữa đọc và ghi.

### #315. Hạn chế chính của các phép toán atomic so với mutex là gì?
**Mức độ:** `Mid-level`

Các phép toán atomic chỉ hoạt động với các kiểu nguyên thủy đơn giản và các phép toán riêng lẻ. Không thể bảo vệ nhiều biến hoặc thực thi mã phức tạp một cách atomic. Để đồng bộ trạng thái phức tạp với nhiều trường hoặc logic điều kiện, cần có một Mutex để đảm bảo tính nhất quán.
