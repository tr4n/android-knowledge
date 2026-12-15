# 20. Quản lý bộ nhớ

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#398** (`Senior`) — Sự khác biệt chính giữa cấp phát trên stack và cấp phát trên heap trong Go là gì?
- **#399** (`Senior`) — Escape analysis trong Go là gì?
- **#400** (`Senior`) — Làm thế nào để xem kết quả escape analysis trong quá trình biên dịch?
- **#401** (`Senior`) — Trong trường hợp nào một biến cục bộ escape sang heap?
- **#402** (`Senior`) — Vai trò chính của garbage collector trong Go là gì?
- **#403** (`Senior`) — GOGC=100 (giá trị mặc định) có nghĩa là gì?
- **#404** (`Senior`) — Làm thế nào để buộc thực hiện garbage collection thủ công trong Go?
- **#405** (`Senior`) — Lợi ích chính của việc sử dụng sync.Pool là gì?
- **#406** (`Senior`) — Lệnh nào cho phép profiling mức sử dụng bộ nhớ của một chương trình Go đang chạy?
- **#407** (`Senior`) — 'inuse_space' đại diện cho điều gì trong một pprof heap profile?
- **#408** (`Senior`) — Nguyên nhân phổ biến nhất gây ra memory leak trong Go là gì?
- **#409** (`Senior`) — Làm thế nào để tránh memory leak khi reslice một slice lớn?
- **#410** (`Senior`) — debug.FreeOSMemory() làm gì?
- **#411** (`Senior`) — Làm thế nào để phát hiện các goroutine bị rò rỉ bộ nhớ?
- **#412** (`Senior`) — Loại cấp phát nào (new vs make) có khả năng nằm trên stack cao hơn?
- **#413** (`Senior`) — Sự khác biệt giữa 'alloc_objects' và 'inuse_objects' trong pprof là gì?
- **#414** (`Senior`) — Làm thế nào để lấy thống kê chi tiết về garbage collector trong quá trình thực thi?
- **#415** (`Senior`) — Tại sao interface có thể gây ra nhiều cấp phát heap hơn?
- **#416** (`Senior`) — Tác động của kích thước GOMAXPROCS đến garbage collector là gì?
- **#417** (`Senior`) — Làm thế nào một string có thể gây ra memory leak khi nó là một chuỗi con (substring)?
- **#418** (`Senior`) — Chiến lược tốt nhất để giảm cấp phát trong mã quan trọng là gì?
- **#419** (`Senior`) — Garbage collector của Go xử lý các vòng tham chiếu như thế nào?
- **#420** (`Senior`) — Tác động của runtime.KeepAlive() đến quản lý bộ nhớ là gì?
- **#421** (`Senior`) — Trong những trường hợp nào nên cân nhắc điều chỉnh GOGC trong môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #398. Sự khác biệt chính giữa cấp phát trên stack và cấp phát trên heap trong Go là gì?
**Mức độ:** `Senior`

Stack được quản lý tự động và việc cấp phát cực kỳ nhanh (chỉ đơn giản là dịch chuyển stack pointer). Các biến trên stack được tự động giải phóng khi hàm trả về. Heap cần garbage collector để giải phóng bộ nhớ và việc cấp phát chậm hơn vì có sự tham gia của Go runtime. Các biến tồn tại vượt ra ngoài hàm hoặc có kích thước không xác định tại thời điểm biên dịch sẽ nằm trên heap.

### #399. Escape analysis trong Go là gì?
**Mức độ:** `Senior`

Escape analysis là một phân tích tĩnh được trình biên dịch Go thực hiện để xác định xem một biến có thể nằm trên stack hay phải được cấp phát trên heap. Nếu trình biên dịch phát hiện một biến được tham chiếu bên ngoài hàm tạo ra nó (qua một con trỏ được trả về, lưu trong biến toàn cục, v.v.), biến đó 'escape' và sẽ được cấp phát trên heap. Phân tích này tự động tối ưu hóa việc cấp phát bộ nhớ.

### #400. Làm thế nào để xem kết quả escape analysis trong quá trình biên dịch?
**Mức độ:** `Senior`

Cờ -gcflags=-m cho phép xem các quyết định của escape analysis. Sử dụng -m=2 hoặc -m=3 cung cấp thêm chi tiết về lý do một biến escape. Ví dụ 'go build -gcflags=-m=2' sẽ hiển thị các thông báo như 'moved to heap: x' để cho biết một biến đã được chuyển sang heap. Công cụ này rất cần thiết để tối ưu hóa việc cấp phát bộ nhớ trong mã quan trọng.

### #401. Trong trường hợp nào một biến cục bộ escape sang heap?
**Mức độ:** `Senior`

Một biến cục bộ escape sang heap chủ yếu khi địa chỉ của nó được hàm trả về, vì stack frame sẽ bị hủy khi trả về. Nó cũng escape nếu được lưu trong biến toàn cục, được truyền vào một interface mà kiểu cụ thể không xác định tại thời điểm biên dịch, hoặc nếu kích thước của nó quá lớn hay không xác định tại thời điểm biên dịch. Trình biên dịch thận trọng và ưu tiên cấp phát trên heap khi không chắc chắn.

### #402. Vai trò chính của garbage collector trong Go là gì?
**Mức độ:** `Senior`

Garbage collector (GC) trong Go tự động giải phóng bộ nhớ heap không còn truy cập được từ chương trình. Nó sử dụng thuật toán mark-and-sweep đồng thời, đánh dấu các đối tượng có thể truy cập rồi giải phóng những đối tượng còn lại. GC của Go được thiết kế để giảm thiểu các khoảng dừng (stop-the-world) bằng cách thực hiện phần lớn công việc song song với ứng dụng. Nó nhắm tới các khoảng dừng dưới 1ms cho hầu hết các ứng dụng.

### #403. GOGC=100 (giá trị mặc định) có nghĩa là gì?
**Mức độ:** `Senior`

GOGC=100 nghĩa là garbage collector được kích hoạt khi kích thước heap tăng gấp đôi so với kích thước sau lần GC trước. Ví dụ, nếu live heap sau GC là 10MB, lần GC tiếp theo sẽ được kích hoạt khi heap đạt khoảng 20MB. Giá trị cao hơn (ví dụ: 200) giảm tần suất GC nhưng tăng mức sử dụng bộ nhớ. Giá trị thấp hơn (ví dụ: 50) chạy GC thường xuyên hơn nhưng giảm mức tiêu thụ bộ nhớ.

### #404. Làm thế nào để buộc thực hiện garbage collection thủ công trong Go?
**Mức độ:** `Senior`

Hàm runtime.GC() buộc thực hiện một lần thu gom đồng bộ ngay lập tức. Tuy nhiên, việc buộc GC thủ công thường không được khuyến khích trong môi trường production vì GC tự động đã được tối ưu tốt. Các trường hợp sử dụng hợp lệ bao gồm benchmark (để tránh GC can thiệp vào kết quả đo), kiểm thử, hoặc ngay trước một giai đoạn quan trọng đòi hỏi độ trễ thấp. GC thủ công chặn cho đến khi quá trình thu gom hoàn tất.

### #405. Lợi ích chính của việc sử dụng sync.Pool là gì?
**Mức độ:** `Senior`

sync.Pool cho phép tái sử dụng các đối tượng tạm thời giữa nhiều lần cấp phát, qua đó giảm áp lực lên garbage collector. Nó đặc biệt hữu ích cho các đối tượng được cấp phát thường xuyên và bị loại bỏ nhanh chóng như buffer. Pool không đảm bảo các đối tượng được giữ lại (chúng có thể bị GC giải phóng bất cứ lúc nào), nên nó chỉ phù hợp cho các đối tượng tạm thời. Cách dùng điển hình là trong các HTTP handler để tái sử dụng buffer phản hồi.

### #406. Lệnh nào cho phép profiling mức sử dụng bộ nhớ của một chương trình Go đang chạy?
**Mức độ:** `Senior`

Lệnh go tool pprof http://localhost:6060/debug/pprof/heap (nếu net/http/pprof được import) cho phép profiling bộ nhớ. Nó thu thập một snapshot của heap và cho phép phân tích các cấp phát bằng các lệnh như top, list, hoặc web. Để bật pprof trong một HTTP server, chỉ cần import _ 'net/http/pprof' như một side-effect. Cũng có thể tạo memory profile theo cách lập trình với pprof.WriteHeapProfile().

### #407. 'inuse_space' đại diện cho điều gì trong một pprof heap profile?
**Mức độ:** `Senior`

inuse_space đại diện cho lượng bộ nhớ hiện đang được sử dụng (live) tại thời điểm chụp profile. Điều này khác với alloc_space vốn hiển thị tất cả các cấp phát tích lũy từ khi chương trình bắt đầu. inuse_space giúp xác định các đối tượng tiêu thụ nhiều bộ nhớ nhất tại một thời điểm nhất định, điều này rất quan trọng để tối ưu hóa dung lượng bộ nhớ. Để phát hiện rò rỉ, hãy theo dõi sự thay đổi của inuse_space theo thời gian.

### #408. Nguyên nhân phổ biến nhất gây ra memory leak trong Go là gì?
**Mức độ:** `Senior`

Nguyên nhân phổ biến nhất gây ra memory leak trong Go là giữ các tham chiếu đến những đối tượng sẽ không còn được sử dụng, khiến GC không thể giải phóng chúng. Ví dụ điển hình: các goroutine không bao giờ kết thúc, slice giữ tham chiếu đến mảng nền sau khi reslice, map không bao giờ được dọn dẹp, hoặc timer/ticker không được dừng. Các goroutine bị chặn vô thời hạn trên một channel mà không có timeout đặc biệt nghiêm trọng vì chúng và các biến của chúng vẫn nằm trong bộ nhớ.

### #409. Làm thế nào để tránh memory leak khi reslice một slice lớn?
**Mức độ:** `Senior`

Khi reslice, slice mới giữ một tham chiếu đến toàn bộ mảng nền, khiến GC không thể giải phóng phần không sử dụng. Để tránh rò rỉ này, hãy sao chép rõ ràng các phần tử cần thiết vào một slice mới bằng copy() hoặc append vào một slice rỗng. Từ Go 1.21, slices.Clone() hoặc slices.Clip() cũng có thể được dùng. Clip() giảm dung lượng cho khớp với độ dài, cho phép GC thu hồi bộ nhớ không sử dụng.

### #410. debug.FreeOSMemory() làm gì?
**Mức độ:** `Senior`

debug.FreeOSMemory() buộc thực hiện garbage collection rồi trả lại càng nhiều bộ nhớ càng tốt cho hệ điều hành. Thông thường, Go runtime giữ lại bộ nhớ cho các cấp phát tương lai ngay cả sau một lần GC. Hàm này hữu ích để tạm thời giảm dung lượng bộ nhớ của tiến trình, ví dụ trước một giai đoạn nhàn rỗi dài hoặc để tuân thủ các giới hạn container nghiêm ngặt. Không nên gọi nó thường xuyên trong môi trường production.

### #411. Làm thế nào để phát hiện các goroutine bị rò rỉ bộ nhớ?
**Mức độ:** `Senior`

Sử dụng runtime.NumGoroutine() để theo dõi số lượng goroutine đang hoạt động theo thời gian. Nếu con số này tăng liên tục, đó là dấu hiệu của rò rỉ. Goroutine profile của pprof (debug/pprof/goroutine) cho phép xem stack trace của tất cả các goroutine đang chạy và xác định nơi chúng bị chặn. Tìm các goroutine bị chặn trên channel mà không có timeout, select không có case mặc định, hoặc vòng lặp vô hạn không có điều kiện thoát.

### #412. Loại cấp phát nào (new vs make) có khả năng nằm trên stack cao hơn?
**Mức độ:** `Senior`

Cả new() lẫn make() đều không đảm bảo cấp phát trên stack hay heap - chính escape analysis quyết định. Tuy nhiên, các kiểu có kích thước cố định được cấp phát bằng new() (như new(int)) có nhiều khả năng nằm trên stack hơn nếu chúng không escape. make() chỉ được dùng cho slice, map và channel vốn có cấu trúc nội bộ phức tạp và escape dễ dàng hơn. Trong mọi trường hợp, yếu tố quyết định là liệu biến có escape hay không, chứ không phải từ khóa cấp phát được dùng.

### #413. Sự khác biệt giữa 'alloc_objects' và 'inuse_objects' trong pprof là gì?
**Mức độ:** `Senior`

alloc_objects hiển thị tổng số đối tượng được cấp phát từ khi chương trình bắt đầu (bộ đếm tích lũy), hữu ích để xác định các cấp phát thường xuyên. inuse_objects hiển thị số đối tượng hiện đang nằm trong bộ nhớ (snapshot), hữu ích để xác định các đối tượng tồn tại lâu. Để phát hiện các đối tượng tạm thời được cấp phát hàng loạt, hãy xem alloc_objects với tốc độ cao. Để phát hiện rò rỉ, hãy xem inuse_objects tăng theo thời gian.

### #414. Làm thế nào để lấy thống kê chi tiết về garbage collector trong quá trình thực thi?
**Mức độ:** `Senior`

Sử dụng runtime.ReadMemStats() để điền vào một cấu trúc runtime.MemStats với thống kê chi tiết bao gồm số lần GC, các khoảng dừng, bộ nhớ đã cấp phát/giải phóng, v.v. Hoặc, GODEBUG=gctrace=1 in các trace GC ra stderr tại mỗi lần thu gom, hiển thị thời gian các giai đoạn, kích thước heap trước/sau, và các khoảng dừng. Các chỉ số này rất quan trọng để hiểu hành vi GC và điều chỉnh GOGC nếu cần.

### #415. Tại sao interface có thể gây ra nhiều cấp phát heap hơn?
**Mức độ:** `Senior`

Lưu một giá trị cụ thể vào một interface thường đòi hỏi cấp phát heap vì trình biên dịch không phải lúc nào cũng biết kiểu cụ thể tại thời điểm biên dịch. Quá trình này gọi là 'boxing', cấp phát trên heap để chứa giá trị và metadata kiểu. Các giá trị nhỏ đôi khi có thể nằm trên stack nếu trình biên dịch chứng minh được interface không escape, nhưng điều đó hiếm khi xảy ra. Chỉ dùng interface khi cần cho tính đa hình.

### #416. Tác động của kích thước GOMAXPROCS đến garbage collector là gì?
**Mức độ:** `Senior`

GOMAXPROCS xác định số luồng OS mà Go có thể sử dụng đồng thời. GC sử dụng khoảng 25% CPU khả dụng trong giai đoạn mark đồng thời. Tăng GOMAXPROCS cấp nhiều CPU hơn cho GC để làm việc song song, có khả năng giảm các khoảng dừng nhưng tăng tổng chi phí CPU. Trên máy có nhiều core, GC có thể mở rộng hiệu quả. Giá trị mặc định (số core) thường là tối ưu.

### #417. Làm thế nào một string có thể gây ra memory leak khi nó là một chuỗi con (substring)?
**Mức độ:** `Senior`

Trong Go, tạo một substring bằng s[i:j] không sao chép dữ liệu - nó chia sẻ mảng byte nền với chuỗi gốc. Nếu giữ một substring nhỏ của một chuỗi rất lớn, toàn bộ mảng gốc vẫn nằm trong bộ nhớ. Để tránh rò rỉ này, hãy tạo rõ ràng một chuỗi mới bằng strings.Clone() (Go 1.18+) hoặc string([]byte(substring)). Vấn đề này tương tự rò rỉ slice khi reslicing.

### #418. Chiến lược tốt nhất để giảm cấp phát trong mã quan trọng là gì?
**Mức độ:** `Senior`

Sử dụng benchmark với -benchmem để đo cấp phát, sau đó áp dụng các tối ưu sau: tái sử dụng buffer với sync.Pool, cấp phát trước slice với dung lượng đúng, tránh các chuyển đổi []byte/string không cần thiết, dùng giá trị thay vì con trỏ khi có thể, và kiểm tra escape analysis (-gcflags=-m) để hiểu tại sao biến escape. Luôn profiling trước và sau để xác nhận cải thiện thực sự, vì tối ưu hóa quá sớm có thể làm hại tính dễ đọc.

### #419. Garbage collector của Go xử lý các vòng tham chiếu như thế nào?
**Mức độ:** `Senior`

Garbage collector của Go sử dụng thuật toán tri-color mark-and-sweep tự động phát hiện các vòng tham chiếu không thể truy cập. Nó đánh dấu tất cả các đối tượng có thể truy cập từ các gốc (biến toàn cục, stack của goroutine) rồi giải phóng mọi thứ không được đánh dấu. Khác với reference counting, thuật toán này xử lý các vòng một cách tự nhiên. Lập trình viên không cần phá vỡ các vòng thủ công như trong Python hay Objective-C, GC tự xử lý điều đó.

### #420. Tác động của runtime.KeepAlive() đến quản lý bộ nhớ là gì?
**Mức độ:** `Senior`

runtime.KeepAlive(x) đảm bảo một biến vẫn có thể truy cập đến điểm đó, ngăn GC thu gom nó hoặc trình biên dịch tối ưu loại bỏ nó. Điều này rất quan trọng khi dùng unsafe.Pointer hoặc cgo, vì nếu không trình biên dịch có thể coi một biến là không dùng nữa ngay cả khi bộ nhớ nền của nó vẫn cần thiết. Ví dụ, trong các system call với con trỏ tới buffer Go. KeepAlive là no-op tại thời điểm chạy nhưng ảnh hưởng đến phân tích liveness của trình biên dịch.

### #421. Trong những trường hợp nào nên cân nhắc điều chỉnh GOGC trong môi trường production?
**Mức độ:** `Senior`

Điều chỉnh GOGC phù hợp trong các trường hợp cụ thể: nếu ứng dụng có ràng buộc bộ nhớ nghiêm ngặt (container hạn chế), hãy giảm GOGC (ví dụ: 50) để giảm dung lượng với cái giá là nhiều chu kỳ GC hơn. Nếu ứng dụng có nhiều bộ nhớ khả dụng và ưu tiên throughput, hãy tăng GOGC (ví dụ: 200) để giảm tần suất GC. Đối với các workload có đỉnh lưu lượng, GOGC cao hơn có thể làm mượt các cấp phát. Luôn đo tác động bằng các chỉ số thực tế trước và sau.
