# 24. Memory Management & GC

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#463** (`Senior`) — Garbage Collector (GC) trong .NET là gì?
- **#464** (`Senior`) — Ba thế hệ của Garbage Collector trong .NET là gì?
- **#465** (`Senior`) — Large Object Heap (LOH) trong .NET là gì?
- **#466** (`Senior`) — Vai trò của pattern IDisposable trong .NET là gì?
- **#467** (`Senior`) — Câu lệnh using trong C# làm gì?
- **#468** (`Senior`) — Finalizer trong C# là gì?
- **#469** (`Senior`) — Khi nào Garbage Collector kích hoạt một đợt thu gom trong .NET?
- **#470** (`Senior`) — Sự khác biệt giữa một đợt thu gom Gen0 và một đợt thu gom Gen2 đầy đủ (full GC) là gì?
- **#471** (`Senior`) — Chế độ Server GC và Workstation GC trong .NET là gì?
- **#472** (`Senior`) — GC.SuppressFinalize(this) làm gì trong mẫu IDisposable?
- **#473** (`Senior`) — Rò rỉ bộ nhớ (memory leak) trong .NET có quản lý là gì?
- **#474** (`Senior`) — Làm thế nào để phát hiện rò rỉ bộ nhớ trong .NET?
- **#475** (`Senior`) — Tại sao bạn nên tránh gọi GC.Collect() thủ công trong mã production?
- **#476** (`Senior`) — Việc thăng cấp đối tượng trong .NET (Gen0 → Gen1 → Gen2) có nghĩa là gì?
- **#477** (`Senior`) — Nén heap (heap compaction) trong .NET là gì?
- **#478** (`Senior`) — Các event handler chưa hủy đăng ký có tác động gì đến bộ nhớ trong .NET?
- **#479** (`Senior`) — using declaration (C# 8+) không có dấu ngoặc nhọn cho phép điều gì?
- **#480** (`Senior`) — Root đối với Garbage Collector trong .NET là gì?
- **#481** (`Senior`) — Closure (lambda bắt biến) có tác động gì đến bộ nhớ trong .NET?
- **#482** (`Senior`) — Làm thế nào để tối ưu hóa việc sử dụng bộ nhớ cho các mảng lớn (byte[], v.v.) trong .NET?
- **#483** (`Senior`) — Phương thức GC.KeepAlive(object) làm gì trong .NET?
- **#484** (`Senior`) — Các timer (System.Timers.Timer, System.Threading.Timer) có thể gây rò rỉ bộ nhớ trong .NET như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #463. Garbage Collector (GC) trong .NET là gì?
**Mức độ:** `Senior`

Garbage Collector là một cơ chế quản lý bộ nhớ tự động giải phóng các đối tượng không còn được sử dụng trên managed heap. Nó chạy tự động ở chế độ nền để ngăn rò rỉ bộ nhớ, khác với C/C++ nơi bộ nhớ phải được giải phóng thủ công. GC phân tích các tham chiếu đối tượng và thu hồi những đối tượng không còn truy cập được từ root của ứng dụng.

### #464. Ba thế hệ của Garbage Collector trong .NET là gì?
**Mức độ:** `Senior`

GC của .NET sử dụng ba thế hệ: Gen0 (đối tượng mới, tồn tại ngắn, được thu gom thường xuyên), Gen1 (đối tượng có tuổi thọ trung bình, vùng đệm giữa Gen0 và Gen2) và Gen2 (đối tượng tồn tại lâu, ít khi được thu gom vì tốn kém). Hệ thống theo thế hệ này tối ưu hiệu năng bằng cách thu gom trước các đối tượng ngắn hạn (Gen0) chiếm 80-90% số đối tượng, đồng thời tránh quét thường xuyên các đối tượng bền vững (Gen2).

### #465. Large Object Heap (LOH) trong .NET là gì?
**Mức độ:** `Senior`

Large Object Heap là một vùng bộ nhớ riêng dành cho các đối tượng từ 85 KB trở lên, về mặt logic thuộc Gen2. Khác với heap tiêu chuẩn được nén (compaction) thường xuyên, LOH KHÔNG được nén theo mặc định để tránh chi phí sao chép các đối tượng lớn. Điều này có thể gây phân mảnh bộ nhớ. Kể từ .NET 4.5.1, việc nén LOH có thể được bật thủ công bằng GCSettings.LargeObjectHeapCompactionMode.

### #466. Vai trò của pattern IDisposable trong .NET là gì?
**Mức độ:** `Senior`

IDisposable cung cấp một cơ chế xác định để giải phóng các tài nguyên unmanaged (tệp, kết nối mạng, handle) ngay lập tức qua Dispose() mà không cần chờ GC. Pattern đầy đủ bao gồm Dispose(), một finalizer ~Classname() như một lưới an toàn, và một flag để ngăn việc giải phóng hai lần. Dispose() được gọi tường minh (object.Dispose()) hoặc ngầm định qua câu lệnh using để đảm bảo tài nguyên được giải phóng ngay cả khi có ngoại lệ.

### #467. Câu lệnh using trong C# làm gì?
**Mức độ:** `Senior`

Câu lệnh using đảm bảo gọi Dispose() tự động ở cuối khối, ngay cả khi một exception được ném ra. Nó được biên dịch thành try-finally, trong đó Dispose() được gọi trong finally. Kể từ C# 8, khai báo using (không có dấu ngoặc nhọn) đơn giản hóa cú pháp: đối tượng được dispose ở cuối scope bao quanh nó. Điều này ngăn rò rỉ tài nguyên không được quản lý (tệp, kết nối) do quên gọi Dispose().

### #468. Finalizer trong C# là gì?
**Mức độ:** `Senior`

Một finalizer (cú pháp ~ClassName()) là một phương thức đặc biệt được GC gọi trước khi hủy một đối tượng để dọn dẹp các tài nguyên không được quản lý. Nó hoạt động như một lưới an toàn nếu Dispose() chưa được gọi. Tuy nhiên, finalizer có chi phí đáng kể: các đối tượng có finalizer sống sót qua một đợt thu gom Gen0 vì chúng phải được thêm vào finalization queue. Pattern IDisposable đầy đủ sử dụng GC.SuppressFinalize(this) trong Dispose() để tránh gọi finalizer nếu các tài nguyên đã được giải phóng.

### #469. Khi nào Garbage Collector kích hoạt một đợt thu gom trong .NET?
**Mức độ:** `Senior`

GC kích hoạt một đợt thu gom tự động trong nhiều điều kiện: khi Gen0 đạt ngưỡng của nó (thường là vài MB, rất thường xuyên), khi bộ nhớ hệ thống trở nên thấp, hoặc một cách tường minh qua GC.Collect() (không khuyến khích trừ các trường hợp cụ thể như benchmark). GC tối ưu hóa các ngưỡng một cách động dựa trên các mẫu cấp phát. Các đợt thu gom Gen0 thường xuyên (mili giây), Gen1 hiếm (giây), và Gen2 rất hiếm (phút) vì tốn nhiều thời gian.

### #470. Sự khác biệt giữa một đợt thu gom Gen0 và một đợt thu gom Gen2 đầy đủ (full GC) là gì?
**Mức độ:** `Senior`

Một đợt thu gom Gen0 nhanh (< 1ms), chỉ quét các đối tượng trẻ (Gen0), và xảy ra thường xuyên vì Gen0 đầy nhanh. Một đợt thu gom Gen2 đầy đủ (full GC) chậm (10-100ms hoặc hơn), quét TẤT CẢ các thế hệ (Gen0 + Gen1 + Gen2 + LOH), và xảy ra hiếm. Full GC nén heap để chống phân mảnh bộ nhớ, điều này tốn kém nhưng cần thiết để ngăn phân mảnh dài hạn. Tỷ lệ điển hình là 100 đợt thu gom Gen0 cho 1 đợt thu gom Gen2.

### #471. Chế độ Server GC và Workstation GC trong .NET là gì?
**Mức độ:** `Senior`

Workstation GC sử dụng một heap duy nhất và một thread GC, được tối ưu cho ứng dụng desktop với độ trễ thấp. Server GC sử dụng nhiều heap (một cho mỗi CPU logic) và nhiều thread GC song song, được tối ưu cho throughput của các ứng dụng server ASP.NET Core với nhiều bộ nhớ và CPU. Server GC tiêu thụ nhiều bộ nhớ hơn nhưng thu gom nhanh hơn nhờ tính song song. Mặc định, ASP.NET Core sử dụng Server GC, có thể cấu hình qua <ServerGarbageCollection> trong .csproj.

### #472. GC.SuppressFinalize(this) làm gì trong mẫu IDisposable?
**Mức độ:** `Senior`

GC.SuppressFinalize(this) báo cho GC không gọi finalizer của đối tượng này, vì các tài nguyên đã được giải phóng trong Dispose(). Nếu không có lệnh gọi này, đối tượng sẽ sống sót qua một lần thu gom Gen0 để được thêm vào hàng đợi finalization, sau đó finalizer sẽ được gọi một cách không cần thiết (có khả năng giải phóng hai lần). Điều này tối ưu hiệu năng bằng cách tránh chi phí của finalizer khi Dispose() đã được gọi đúng cách.

### #473. Rò rỉ bộ nhớ (memory leak) trong .NET có quản lý là gì?
**Mức độ:** `Senior`

Rò rỉ bộ nhớ trong .NET xảy ra khi các đối tượng không còn được sử dụng nhưng vẫn được tham chiếu (có thể truy cập từ các root), khiến GC không thể thu gom chúng. Các nguyên nhân phổ biến bao gồm: event handler chưa hủy đăng ký, cache tĩnh không giới hạn, closure bắt giữ tham chiếu, timer chưa dispose, hoặc các đối tượng được thêm vào collection tĩnh. Khác với C/C++, đây không phải là bộ nhớ bị quên, mà là các tham chiếu không chủ ý giữ cho đối tượng tồn tại.

### #474. Làm thế nào để phát hiện rò rỉ bộ nhớ trong .NET?
**Mức độ:** `Senior`

Sử dụng các công cụ profiling bộ nhớ như dotMemory (JetBrains), Visual Studio Diagnostic Tools, hoặc PerfView. Phân tích các snapshot bộ nhớ để xác định những đối tượng sống sót bất thường qua các lần thu gom Gen2. Theo dõi các chỉ số: GC.GetTotalMemory(false), GC.CollectionCount(2) và Process.WorkingSet64 tăng liên tục. Tìm các nghi phạm điển hình: event handler, closure, cache tĩnh. Profiler hiển thị các retention path giải thích tại sao một đối tượng không được thu gom.

### #475. Tại sao bạn nên tránh gọi GC.Collect() thủ công trong mã production?
**Mức độ:** `Senior`

.NET GC được tối ưu hóa cao và quyết định thời điểm thu gom tốt nhất dựa trên các mẫu cấp phát và bộ nhớ khả dụng. Việc gọi GC.Collect() thủ công buộc một lần thu gom Gen2 đầy đủ (tốn kém), làm rối loạn các heuristic của GC, và có thể LÀM GIẢM hiệu năng thay vì cải thiện. Những trường hợp hợp lệ duy nhất là: sau một thay đổi trạng thái lớn một lần (đổi cấp độ trong game), hoặc trong các benchmark để so sánh các kịch bản với bộ nhớ tương đương.

### #476. Việc thăng cấp đối tượng trong .NET (Gen0 → Gen1 → Gen2) có nghĩa là gì?
**Mức độ:** `Senior`

Nếu một đối tượng sống sót qua một lần thu gom Gen0 (vẫn được tham chiếu), nó được thăng cấp lên Gen1. Nếu nó sống sót qua một lần thu gom Gen1, nó được thăng cấp lên Gen2. Các đối tượng Gen2 được coi là bền vững và chỉ được thu gom trong các lần thu gom Gen2 đầy đủ (hiếm). Việc thăng cấp giảm tần suất quét các đối tượng bền vững, tối ưu hiệu năng. Một đối tượng có thể ở lại Gen2 trong suốt vòng đời của ứng dụng nếu nó vẫn được tham chiếu (ví dụ: singleton).

### #477. Nén heap (heap compaction) trong .NET là gì?
**Mức độ:** `Senior`

Nén là quá trình GC sắp xếp lại các đối tượng còn sống vào vùng nhớ liền kề để loại bỏ các lỗ hổng (phân mảnh) do các đối tượng đã được thu hồi để lại. Điều này tối ưu hóa việc cấp phát trong tương lai (cấp phát bằng cách tăng con trỏ đơn giản) và cải thiện tính cục bộ không gian (cache CPU). Nén xảy ra sau các lần thu gom Gen1 và Gen2, nhưng mặc định KHÔNG xảy ra với Large Object Heap (chi phí quá cao). Đây là một trong những lý do khiến các lần thu gom Gen2 tốn kém.

### #478. Các event handler chưa hủy đăng ký có tác động gì đến bộ nhớ trong .NET?
**Mức độ:** `Senior`

Một event handler tạo ra một tham chiếu mạnh từ publisher (event source) đến subscriber. Nếu subscriber không còn được sử dụng nhưng vẫn đăng ký, publisher giữ nó sống, ngăn GC thu hồi nó (rò rỉ bộ nhớ). Ví dụ, một ViewModel đăng ký với một dịch vụ toàn cục sẽ không bao giờ bị thu hồi ngay cả khi trang bị đóng. Giải pháp: hủy đăng ký trong Dispose() bằng -= hoặc sử dụng WeakEventManager cho tham chiếu yếu.

### #479. using declaration (C# 8+) không có dấu ngoặc nhọn cho phép điều gì?
**Mức độ:** `Senior`

using declaration (cú pháp đơn giản hóa) tự động dispose đối tượng ở cuối phạm vi bao quanh (thường là cuối phương thức), mà không cần khối dấu ngoặc nhọn. Điều này giảm thụt lề và cải thiện khả năng đọc khi sử dụng nhiều tài nguyên IDisposable. Ví dụ: 'using var file = File.OpenRead(...)' thay vì 'using (var file = ...) { ... }'. Hành vi giống hệt nhau (try-finally), chỉ có cú pháp thay đổi.

### #480. Root đối với Garbage Collector trong .NET là gì?
**Mức độ:** `Senior`

Một root (GC root) là điểm khởi đầu cho phân tích tham chiếu của GC. Các root bao gồm: biến cục bộ trên stack của các thread đang hoạt động, thành viên tĩnh của lớp, GC handle (GCHandle.Alloc), và thanh ghi CPU. GC đánh dấu tất cả các đối tượng có thể truy cập từ các root này, sau đó thu hồi các đối tượng không được đánh dấu (không thể truy cập). Đây là thuật toán mark-and-sweep. Một đối tượng không có đường dẫn tham chiếu từ một root được coi là garbage và sẽ bị thu hồi.

### #481. Closure (lambda bắt biến) có tác động gì đến bộ nhớ trong .NET?
**Mức độ:** `Senior`

Một closure bắt các biến bên ngoài vào một lớp ẩn do trình biên dịch tạo ra, tạo các tham chiếu mạnh đến các biến đó. Nếu closure được lưu trữ (ví dụ: trong event handler, cache, hoặc Task), nó giữ sống TẤT CẢ các biến đã bắt, ngay cả khi chỉ một số được sử dụng. Điều này có thể gây rò rỉ bộ nhớ nếu closure tồn tại lâu hơn dự kiến. Giải pháp: giảm thiểu việc bắt biến (chỉ truyền các biến cần thiết làm tham số) hoặc sử dụng WeakReference.

### #482. Làm thế nào để tối ưu hóa việc sử dụng bộ nhớ cho các mảng lớn (byte[], v.v.) trong .NET?
**Mức độ:** `Senior`

Đối với các mảng lớn (≥ 85 KB), sử dụng ArrayPool<T>.Shared để thuê/trả lại các mảng có thể tái sử dụng thay vì cấp phát mảng mới. Điều này tránh việc cấp phát trên LOH (không được nén theo mặc định, gây phân mảnh) và giảm áp lực lên GC. Đối với xử lý không cấp phát, sử dụng Span<T> hoặc Memory<T> để thao tác trên các phân đoạn của bộ nhớ hiện có. Đối với các tình huống nâng cao, sử dụng bộ nhớ không được quản lý với Marshal.AllocHGlobal hoặc stackalloc (nếu kích thước hợp lý < 1KB).

### #483. Phương thức GC.KeepAlive(object) làm gì trong .NET?
**Mức độ:** `Senior`

GC.KeepAlive(obj) buộc GC coi đối tượng là còn sống cho đến điểm đó trong mã, ngăn việc thu gom quá sớm. Điều này rất quan trọng đối với các đối tượng có tài nguyên không được quản lý: nếu đối tượng không còn được tham chiếu sau lời gọi P/Invoke nhưng tài nguyên không được quản lý vẫn đang được sử dụng, finalizer có thể thực thi quá sớm và đóng tài nguyên. GC.KeepAlive đảm bảo đối tượng tồn tại cho đến khi kết thúc đoạn mã quan trọng. Chủ yếu được dùng với P/Invoke và SafeHandle.

### #484. Các timer (System.Timers.Timer, System.Threading.Timer) có thể gây rò rỉ bộ nhớ trong .NET như thế nào?
**Mức độ:** `Senior`

Các timer tạo ra tham chiếu mạnh đến các đối tượng được bắt giữ trong callback của chúng. Nếu một timer không được giải phóng (Stop() + Dispose()), nó tiếp tục chạy ở chế độ nền và giữ cho tất cả các đối tượng được bắt giữ trong callback của nó tồn tại, ngay cả khi đối tượng sở hữu không còn được sử dụng. Ví dụ, một ViewModel với một timer chưa được giải phóng sẽ không bao giờ bị thu gom. Giải pháp: luôn triển khai IDisposable và gọi timer.Dispose() để dừng timer và giải phóng các tham chiếu.
