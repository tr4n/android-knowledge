# 21. Tối ưu hóa hiệu năng

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#422** (`Senior`) — Công cụ pprof trong Go là gì?
- **#423** (`Senior`) — Làm thế nào để bật CPU profiling trong một ứng dụng Go?
- **#424** (`Senior`) — Sự khác biệt giữa CPU profiling và memory profiling là gì?
- **#425** (`Senior`) — Làm thế nào để tạo một benchmark trong Go với package testing?
- **#426** (`Senior`) — Kết quả '1000 ns/op' trong một benchmark Go có nghĩa là gì?
- **#427** (`Senior`) — Làm thế nào để hiển thị các cấp phát bộ nhớ trong một benchmark Go?
- **#428** (`Senior`) — Vai trò của b.ResetTimer() trong một benchmark Go là gì?
- **#429** (`Senior`) — Làm thế nào để phân tích một CPU profile được tạo bởi pprof?
- **#430** (`Senior`) — Flamegraph là gì và nó được dùng để làm gì trong profiling?
- **#431** (`Senior`) — Làm thế nào để profiling một ứng dụng web Go trong production mà không khởi động lại nó?
- **#432** (`Senior`) — Sự khác biệt giữa heap profiling và alloc profiling trong Go là gì?
- **#433** (`Senior`) — Làm thế nào để xác định một memory leak trong ứng dụng Go?
- **#434** (`Senior`) — Escape analysis trong Go là gì và làm thế nào để dùng nó cho việc tối ưu hóa?
- **#435** (`Senior`) — Làm thế nào để giảm các cấp phát bộ nhớ trong một vòng lặp quan trọng?
- **#436** (`Senior`) — sync.Pool dùng để làm gì và khi nào nên dùng nó?
- **#437** (`Senior`) — Sự khác biệt giữa go build -gcflags='-m' và -gcflags='-m -m' là gì?
- **#438** (`Senior`) — Làm thế nào để so sánh hiệu năng của hai cách triển khai với benchstat?
- **#439** (`Senior`) — Garbage collector tác động đến hiệu năng như thế nào và làm thế nào để tinh chỉnh nó?
- **#440** (`Senior`) — Làm thế nào để tối ưu hóa các chuyển đổi lặp lại giữa string và []byte?
- **#441** (`Senior`) — Goroutine profiling là gì và khi nào nên dùng nó?
- **#442** (`Senior`) — Làm thế nào để dùng runtime/trace để phân tích hiệu năng đồng thời?
- **#443** (`Senior`) — Cách tiếp cận tốt nhất để tối ưu hóa một chương trình Go chậm là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #422. Công cụ pprof trong Go là gì?
**Mức độ:** `Senior`

pprof là công cụ profiling tích hợp sẵn của Go cho phép phân tích hiệu năng CPU, bộ nhớ, goroutine và các chỉ số khác. Nó tạo ra các profile ở định dạng nhị phân có thể phân tích bằng go tool pprof. Công cụ này rất cần thiết để xác định các bottleneck hiệu năng và tối ưu hóa các ứng dụng Go trong môi trường production.

### #423. Làm thế nào để bật CPU profiling trong một ứng dụng Go?
**Mức độ:** `Senior`

CPU profiling được bật bằng pprof.StartCPUProfile(file) và dừng bằng pprof.StopCPUProfile(). Cách tiếp cận này ghi lại mức sử dụng CPU trong quá trình chương trình chạy. Đối với các ứng dụng web, việc dùng package net/http/pprof sẽ tự động expose các endpoint profiling.

### #424. Sự khác biệt giữa CPU profiling và memory profiling là gì?
**Mức độ:** `Senior`

CPU profiling đo thời gian dành cho mỗi hàm để xác định các bottleneck thực thi, trong khi memory profiling đo các cấp phát bộ nhớ để phát hiện rò rỉ và sử dụng quá mức. CPU profiling mặc định lấy mẫu mỗi 10ms, memory profiling ghi lại tất cả các cấp phát hoặc một mẫu tùy theo cấu hình.

### #425. Làm thế nào để tạo một benchmark trong Go với package testing?
**Mức độ:** `Senior`

Các benchmark được tạo bằng một hàm bắt đầu bằng Benchmark, nhận tham số *testing.B và thực thi mã được kiểm thử trong vòng lặp for i := 0; i < b.N; i++. Framework tự động điều chỉnh b.N để có kết quả có ý nghĩa thống kê. Chạy với go test -bench=. để thực thi tất cả các benchmark.

### #426. Kết quả '1000 ns/op' trong một benchmark Go có nghĩa là gì?
**Mức độ:** `Senior`

Kết quả '1000 ns/op' có nghĩa là mỗi thao tác mất trung bình 1000 nanosecond (1 microsecond) để thực thi. Chỉ số này cho phép so sánh hiệu năng giữa các cách triển khai khác nhau. Các benchmark cũng hiển thị số lần lặp đã thực thi và có thể bao gồm B/op (byte trên mỗi thao tác) và allocs/op (số cấp phát trên mỗi thao tác).

### #427. Làm thế nào để hiển thị các cấp phát bộ nhớ trong một benchmark Go?
**Mức độ:** `Senior`

Các cấp phát bộ nhớ được hiển thị bằng cách thêm flag -benchmem vào lệnh go test -bench=.. Điều này thêm hai chỉ số vào kết quả: B/op (số byte được cấp phát trên mỗi thao tác) và allocs/op (số lần cấp phát trên mỗi thao tác). Các chỉ số này rất cần thiết để tối ưu hóa việc sử dụng bộ nhớ và giảm áp lực lên garbage collector.

### #428. Vai trò của b.ResetTimer() trong một benchmark Go là gì?
**Mức độ:** `Senior`

b.ResetTimer() đặt lại bộ đếm thời gian của benchmark để loại trừ thời gian chuẩn bị (setup) khỏi các phép đo. Điều này cho phép chỉ đo mã cần tối ưu, không tính việc khởi tạo dữ liệu kiểm thử. Dùng b.ResetTimer() sau phần setup và trước vòng lặp for i := 0; i < b.N; i++ đảm bảo các phép đo chính xác.

### #429. Làm thế nào để phân tích một CPU profile được tạo bởi pprof?
**Mức độ:** `Senior`

Một CPU profile được phân tích bằng lệnh go tool pprof cpu.prof, lệnh này mở một shell tương tác. Các lệnh top, list và web cho phép khám phá các hàm tốn kém nhất. Tùy chọn -http khởi động một web server với giao diện đồ họa tương tác bao gồm flamegraph để trực quan hóa các bottleneck hiệu năng.

### #430. Flamegraph là gì và nó được dùng để làm gì trong profiling?
**Mức độ:** `Senior`

Flamegraph là một biểu diễn đồ họa của các profile hiệu năng, cho thấy phân cấp các lệnh gọi hàm và thời gian thực thi của chúng. Chiều rộng của mỗi thanh biểu thị thời gian CPU đã tiêu thụ. Flamegraph cho phép nhanh chóng xác định các hotspot hiệu năng và hiểu các đường thực thi tốn kém trong mã.

### #431. Làm thế nào để profiling một ứng dụng web Go trong production mà không khởi động lại nó?
**Mức độ:** `Senior`

Việc import package net/http/pprof vào ứng dụng sẽ tự động expose các endpoint profiling tại /debug/pprof/. Khi đó có thể thu thập các profile CPU, bộ nhớ hoặc goroutine từ xa bằng go tool pprof http://localhost:6060/debug/pprof/profile. Cách tiếp cận này cho phép profiling trong production mà không cần sửa mã hay khởi động lại dịch vụ.

### #432. Sự khác biệt giữa heap profiling và alloc profiling trong Go là gì?
**Mức độ:** `Senior`

Heap profiling cho thấy bộ nhớ hiện đang được cấp phát và còn sống trong heap (snapshot hiện tại), trong khi alloc profiling cho thấy tất cả các cấp phát kể từ khi chương trình bắt đầu, kể cả những cấp phát đã được GC giải phóng. Alloc profiling hữu ích để phát hiện các cấp phát quá mức kể cả tạm thời, còn heap profiling để xác định rò rỉ bộ nhớ và bộ nhớ thường trú.

### #433. Làm thế nào để xác định một memory leak trong ứng dụng Go?
**Mức độ:** `Senior`

Một memory leak được phát hiện bằng cách so sánh nhiều heap profile được lấy ở các thời điểm khác nhau với go tool pprof -base=old.prof new.prof. Nếu bộ nhớ heap liên tục tăng mặc dù có garbage collector, có lẽ đang có rò rỉ. Các nguyên nhân phổ biến bao gồm goroutine bị chặn, các tham chiếu trong cache không giới hạn hoặc các closure giữ các cấu trúc lớn.

### #434. Escape analysis trong Go là gì và làm thế nào để dùng nó cho việc tối ưu hóa?
**Mức độ:** `Senior`

Escape analysis xác định xem một biến có thể ở lại trên stack hay phải được cấp phát trên heap. Dùng go build -gcflags='-m' để hiển thị các quyết định của trình biên dịch. Một biến không escape khỏi hàm của nó sẽ ở lại trên stack (nhanh), nếu không thì nó đi vào heap (chậm, cần GC). Tối ưu hóa bằng cách trả về giá trị thay vì con trỏ khi có thể sẽ giảm các cấp phát heap.

### #435. Làm thế nào để giảm các cấp phát bộ nhớ trong một vòng lặp quan trọng?
**Mức độ:** `Senior`

Giảm các cấp phát trong vòng lặp đòi hỏi tái sử dụng buffer với sync.Pool, cấp phát trước các slice với make([]T, 0, capacity), tránh các chuyển đổi kiểu gây cấp phát (string/[]byte) và dùng giá trị thay vì con trỏ khi có thể. Một benchmark với -benchmem xác nhận việc giảm các cấp phát (allocs/op).

### #436. sync.Pool dùng để làm gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

sync.Pool là một bộ nhớ đệm các đối tượng có thể tái sử dụng, giúp giảm áp lực lên garbage collector bằng cách tái chế các đối tượng tạm thời. Dùng sync.Pool cho buffer, encoder hoặc các đối tượng được cấp phát/giải phóng thường xuyên. Lưu ý: Pool có thể xóa nội dung của nó bất cứ lúc nào trong quá trình GC, vì vậy chỉ lưu trữ các đối tượng tạm thời không có trạng thái quan trọng.

### #437. Sự khác biệt giữa go build -gcflags='-m' và -gcflags='-m -m' là gì?
**Mức độ:** `Senior`

Flag -m hiển thị các quyết định tối ưu hóa của trình biên dịch (inlining, escape analysis cơ bản), trong khi -m -m (hoặc -m=2) hiển thị thêm chi tiết bao gồm lý do chính xác vì sao một biến escape. Càng thêm nhiều -m thì độ chi tiết càng tăng. Dùng -m=2 để gỡ lỗi các cấp phát heap ngoài dự kiến.

### #438. Làm thế nào để so sánh hiệu năng của hai cách triển khai với benchstat?
**Mức độ:** `Senior`

benchstat là một công cụ so sánh kết quả benchmark theo thống kê. Chạy go test -bench=. -count=10 > old.txt cho phiên bản cũ, sửa mã, chạy lại vào new.txt, rồi benchstat old.txt new.txt hiển thị các khác biệt kèm kiểm định ý nghĩa thống kê. Điều này loại bỏ nhiễu và xác nhận xem việc tối ưu hóa có thực sự cải thiện hiệu năng hay không.

### #439. Garbage collector tác động đến hiệu năng như thế nào và làm thế nào để tinh chỉnh nó?
**Mức độ:** `Senior`

GC gây ra các khoảng dừng có thể ảnh hưởng đến độ trễ. Tinh chỉnh bằng GOGC (mặc định 100) để kiểm soát tần suất GC: GOGC=200 giảm tần suất nhưng tăng bộ nhớ, GOGC=50 giảm bộ nhớ nhưng tăng các khoảng dừng. Dùng GODEBUG=gctrace=1 để giám sát. Tối ưu hóa bằng cách giảm các cấp phát thay vì tinh chỉnh GC một cách quá mức.

### #440. Làm thế nào để tối ưu hóa các chuyển đổi lặp lại giữa string và []byte?
**Mức độ:** `Senior`

Các chuyển đổi string ↔ []byte cấp phát bộ nhớ vì string là bất biến. Tối ưu hóa bằng cách dùng strings.Builder để xây dựng string, bytes.Buffer để xây dựng []byte, và tránh các chuyển đổi trong các vòng lặp quan trọng. Đối với các chuyển đổi unsafe (không cấp phát), dùng package unsafe một cách thận trọng vì nó vi phạm tính bất biến của string.

### #441. Goroutine profiling là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

Goroutine profiling hiển thị số lượng và trạng thái của tất cả các goroutine đang hoạt động cùng stack trace của chúng. Truy cập qua /debug/pprof/goroutine hoặc pprof.Lookup("goroutine"). Dùng để gỡ lỗi goroutine leak (số lượng tăng dần), xác định các goroutine bị chặn hoặc hiểu các mẫu đồng thời. Số lượng goroutine cao có thể cho thấy một vấn đề về thiết kế.

### #442. Làm thế nào để dùng runtime/trace để phân tích hiệu năng đồng thời?
**Mức độ:** `Senior`

runtime/trace ghi lại một trace thực thi chi tiết bao gồm scheduling, goroutine, syscall và GC. Dùng trace.Start(file) và trace.Stop() để ghi lại, rồi go tool trace trace.out để trực quan hóa. Tracer cho thấy timeline thực thi của goroutine, xác định các tranh chấp scheduling và các giai đoạn CPU bị sử dụng dưới mức. Lý tưởng để gỡ lỗi các vấn đề đồng thời.

### #443. Cách tiếp cận tốt nhất để tối ưu hóa một chương trình Go chậm là gì?
**Mức độ:** `Senior`

Tối ưu hóa luôn bắt đầu bằng việc đo lường: profiling với pprof để xác định các bottleneck thực sự trước khi tối ưu hóa bất cứ điều gì. Sau đó áp dụng các tối ưu hóa có mục tiêu vào các hotspot đã xác định, đo tác động bằng benchmark, và lặp lại. Tối ưu hóa quá sớm mà không profiling thường dẫn đến tối ưu hóa sai phần của mã và làm phức tạp mã một cách không cần thiết.
