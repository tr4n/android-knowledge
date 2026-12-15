# 26. Async/await & Mẫu thiết kế

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 26
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#509** (`Senior`) — Vai trò chính của từ khóa 'await' trong một phương thức bất đồng bộ là gì?
- **#510** (`Senior`) — Tại sao nên tránh dùng async void ngoại trừ cho các event handler?
- **#511** (`Senior`) — Trong trường hợp sử dụng nào nên ưu tiên ValueTask<T> hơn Task<T>?
- **#512** (`Senior`) — Hạn chế quan trọng nào áp dụng cho ValueTask<T> so với Task<T>?
- **#513** (`Senior`) — Mục đích chính của ConfigureAwait(false) trong một thư viện .NET là gì?
- **#514** (`Senior`) — Tại sao ConfigureAwait(false) ít quan trọng hơn trong ASP.NET Core so với ASP.NET Framework?
- **#515** (`Senior`) — Phương pháp tốt nhất để truyền CancellationToken trong một phương thức bất đồng bộ là gì?
- **#516** (`Senior`) — Làm thế nào để triển khai một timeout với CancellationToken một cách chính xác?
- **#517** (`Senior`) — Trường hợp sử dụng chính của Task.WhenAll là gì?
- **#518** (`Senior`) — Trường hợp sử dụng chính của Task.WhenAny là gì?
- **#519** (`Senior`) — Làm thế nào để xử lý các ngoại lệ khi nhiều task thất bại trong Task.WhenAll?
- **#520** (`Senior`) — Điều gì xảy ra nếu một ngoại lệ trong Task bất đồng bộ không bao giờ được quan sát (await, Wait, Result)?
- **#521** (`Senior`) — Mẫu cổ điển nào gây ra deadlock với async/await trong WinForms hoặc WPF?
- **#522** (`Senior`) — Làm thế nào để phát hiện deadlock tiềm ẩn trong code async/await khi review code?
- **#523** (`Senior`) — Tại sao nên dùng SemaphoreSlim thay vì lock (Monitor) trong code async?
- **#524** (`Senior`) — Lợi ích chính của IAsyncEnumerable<T> được giới thiệu trong C# 8 là gì?
- **#525** (`Senior`) — Làm thế nào để truyền CancellationToken vào một phương thức trả về IAsyncEnumerable<T>?
- **#526** (`Senior`) — Lợi ích của Parallel.ForEachAsync được giới thiệu trong .NET 6 so với Task.WhenAll là gì?
- **#527** (`Senior`) — Trong những trường hợp nào ValueTask<T> sử dụng object pooling để tối ưu hiệu năng?
- **#528** (`Senior`) — Trong trường hợp sử dụng nào thì dùng Task.Run là phù hợp trong ứng dụng ASP.NET Core?
- **#529** (`Senior`) — Nên dùng chế độ thread safety nào cho Lazy<T> trong ứng dụng async ASP.NET Core?
- **#530** (`Senior`) — Vai trò chính của AsyncLocal<T> trong code bất đồng bộ là gì?
- **#531** (`Senior`) — Tại sao thường khuyến nghị dùng async/await thay vì ContinueWith?
- **#532** (`Senior`) — Mẫu async nào có thể gây rò rỉ bộ nhớ (memory leak) trong một ứng dụng chạy lâu dài?
- **#533** (`Senior`) — Làm thế nào để triển khai đúng mẫu fire-and-forget trong ASP.NET Core?
- **#534** (`Senior`) — Quy ước đặt tên nào được khuyến nghị cho các phương thức bất đồng bộ trong .NET?

---

## Câu hỏi & Câu trả lời nhanh

### #509. Vai trò chính của từ khóa 'await' trong một phương thức bất đồng bộ là gì?
**Mức độ:** `Senior`

Từ khóa await tạm dừng việc thực thi phương thức bất đồng bộ cho đến khi Task hoàn tất, đồng thời giải phóng thread gọi để nó có thể xử lý các tác vụ khác. Điều này tránh việc chặn thread và cải thiện khả năng mở rộng của ứng dụng. Khác với Task.Wait() hoặc Task.Result vốn chặn thread, await cho phép sử dụng hiệu quả tài nguyên thread pool.

### #510. Tại sao nên tránh dùng async void ngoại trừ cho các event handler?
**Mức độ:** `Senior`

Các phương thức async void không thể được await và các exception ném ra bên trong không thể được bắt bởi mã gọi, gây ra crash ứng dụng. Ngoài ra, không thể unit test phương thức async void vì không có Task để await. Các event handler là ngoại lệ vì chúng được framework gọi và không thể trả về Task.

### #511. Trong trường hợp sử dụng nào nên ưu tiên ValueTask<T> hơn Task<T>?
**Mức độ:** `Senior`

ValueTask là một value type giúp tránh cấp phát heap khi kết quả đã có sẵn một cách đồng bộ, chẳng hạn như trong cache. Điều này giảm áp lực lên garbage collector trong các kịch bản hiệu năng cao. Task luôn được cấp phát trên heap ngay cả khi kết quả là đồng bộ. Chỉ dùng ValueTask khi lợi ích hiệu năng có thể đo lường được, vì sử dụng sai có thể làm giảm hiệu năng.

### #512. Hạn chế quan trọng nào áp dụng cho ValueTask<T> so với Task<T>?
**Mức độ:** `Senior`

ValueTask chỉ nên được await một lần vì nó có thể dựa trên một đối tượng được pool sẽ được tái sử dụng sau khi dùng. Await nhiều lần có thể gây ra các lỗi khó phát hiện. Task có thể được await không giới hạn vì nó là một đối tượng heap bất biến. Nếu cần nhiều await, hãy chuyển ValueTask thành Task bằng AsTask(). Hạn chế này khiến ValueTask không phù hợp với các kịch bản như caching task.

### #513. Mục đích chính của ConfigureAwait(false) trong một thư viện .NET là gì?
**Mức độ:** `Senior`

ConfigureAwait(false) tránh việc bắt giữ và khôi phục SynchronizationContext ban đầu sau một await, giúp cải thiện hiệu năng và ngăn deadlock trong các thư viện. Trong ASP.NET Core không có SynchronizationContext nên tác động là tối thiểu, nhưng trong WinForms/WPF hoặc ASP.NET Framework, nó tránh việc quay lại UI thread hoặc HTTP context. Các thư viện luôn nên dùng ConfigureAwait(false) để tránh chi phí không cần thiết.

### #514. Tại sao ConfigureAwait(false) ít quan trọng hơn trong ASP.NET Core so với ASP.NET Framework?
**Mức độ:** `Senior`

ASP.NET Core không sử dụng SynchronizationContext theo mặc định, vì vậy continuation đã thực thi trên một thread tùy ý của thread pool. Do đó, ConfigureAwait(false) có tác động không đáng kể đến hiệu năng. Trong ASP.NET Framework, có một SynchronizationContext bắt giữ HTTP context, điều này có thể gây deadlock nếu một phương thức async chặn bằng Wait() hoặc Result. Tuy nhiên, các thư viện vẫn nên luôn dùng ConfigureAwait(false) để duy trì tương thích với tất cả các context.

### #515. Phương pháp tốt nhất để truyền CancellationToken trong một phương thức bất đồng bộ là gì?
**Mức độ:** `Senior`

CancellationToken nên được truyền dưới dạng tham số cuối cùng của phương thức và lan truyền đến tất cả các lệnh gọi bất đồng bộ nội bộ. Điều này cho phép hủy hợp tác theo tầng. Không bao giờ tạo CancellationTokenSource mới trừ khi để tạo một timeout được liên kết. Thường xuyên kiểm tra ThrowIfCancellationRequested() trong các vòng lặp dài. Các API ASP.NET Core tự động truyền HttpContext.RequestAborted dưới dạng CancellationToken.

### #516. Làm thế nào để triển khai một timeout với CancellationToken một cách chính xác?
**Mức độ:** `Senior`

Sử dụng CancellationTokenSource.CreateLinkedTokenSource() để kết hợp một token hiện có với một CancellationTokenSource(timeout) mới. Điều này cho phép hủy hoặc thủ công thông qua token gốc, hoặc tự động sau timeout. Kể từ .NET 6, hãy sử dụng phương thức WaitAsync(TimeSpan) trực tiếp trên Task. Không bao giờ sử dụng Task.Delay với CancellationToken làm timeout chính vì nó không giải phóng tài nguyên của Task gốc.

### #517. Trường hợp sử dụng chính của Task.WhenAll là gì?
**Mức độ:** `Senior`

Task.WhenAll cho phép chờ hoàn thành nhiều task độc lập song song và lấy tất cả kết quả trong một mảng. Nó tối ưu cho các hoạt động I/O độc lập như nhiều lệnh gọi HTTP. Nếu một Task thất bại, WhenAll vẫn chờ tất cả các task khác trước khi ném ra một AggregateException. Để lấy tất cả kết quả ngay cả khi có lỗi một phần, hãy sử dụng các kỹ thuật xử lý lỗi riêng lẻ.

### #518. Trường hợp sử dụng chính của Task.WhenAny là gì?
**Mức độ:** `Senior`

Task.WhenAny trả về ngay khi task đầu tiên hoàn thành (thành công hoặc thất bại), điều này hữu ích để triển khai timeout, retry với phản hồi nhanh nhất, hoặc xử lý kết quả khi chúng đến. Không giống WhenAll, WhenAny chỉ lấy một task đã hoàn thành và các task khác tiếp tục chạy ở chế độ nền trừ khi bị hủy rõ ràng. Thường được kết hợp với CancellationToken để hủy các task còn lại.

### #519. Làm thế nào để xử lý các ngoại lệ khi nhiều task thất bại trong Task.WhenAll?
**Mức độ:** `Senior`

Task.WhenAll ném ra một AggregateException chứa tất cả các ngoại lệ từ các task thất bại. Tuy nhiên, với await, chỉ ngoại lệ đầu tiên được ném lại. Để truy cập tất cả các ngoại lệ, không dùng await mà truy cập task.Exception.InnerExceptions. Ngoài ra, hãy bọc mỗi task trong một try-catch để xử lý lỗi riêng lẻ. Kể từ C# 10, hãy sử dụng pattern matching để xử lý các loại ngoại lệ khác nhau.

### #520. Điều gì xảy ra nếu một ngoại lệ trong Task bất đồng bộ không bao giờ được quan sát (await, Wait, Result)?
**Mức độ:** `Senior`

Trong .NET 4.5+, các ngoại lệ không được quan sát chỉ đơn giản bị bỏ qua và không còn làm ứng dụng sập theo mặc định. Chúng có sẵn thông qua TaskScheduler.UnobservedTaskException để logging. Đây là một thay đổi so với .NET 4.0 nơi nó gây ra sập. Tuy nhiên, đây là một thói quen xấu vì lỗi diễn ra âm thầm. Luôn quan sát task bằng await hoặc truy cập task.Exception. Chỉ sử dụng Task.Run với await hoặc ContinueWith.

### #521. Mẫu cổ điển nào gây ra deadlock với async/await trong WinForms hoặc WPF?
**Mức độ:** `Senior`

Gọi .Result hoặc .Wait() trên một Task bất đồng bộ từ thread UI sẽ chặn thread trong khi chờ hoàn thành. Tuy nhiên, phần tiếp tục sau await cố gắng quay lại thread UI (thông qua SynchronizationContext), vốn đang bị chặn, tạo ra một deadlock. Giải pháp: luôn dùng await thay vì .Result/.Wait(), hoặc dùng ConfigureAwait(false) trong mã thư viện. ASP.NET Core không có vấn đề này vì nó không có SynchronizationContext.

### #522. Làm thế nào để phát hiện deadlock tiềm ẩn trong code async/await khi review code?
**Mức độ:** `Senior`

Tìm các lệnh gọi blocking .Result, .Wait(), .GetAwaiter().GetResult() trên các Task bất đồng bộ, đặc biệt trong các ngữ cảnh có SynchronizationContext (UI, ASP.NET Framework). Kiểm tra việc thiếu ConfigureAwait(false) trong code thư viện. Phân tích các lock (lock, SemaphoreSlim) được dùng quanh code async. Sử dụng các Roslyn analyzer như AsyncFixer để tự động phát hiện các pattern này. Các công cụ profiling như dotTrace có thể xác định các thread bị chặn.

### #523. Tại sao nên dùng SemaphoreSlim thay vì lock (Monitor) trong code async?
**Mức độ:** `Senior`

Từ khóa lock không thể dùng với await vì nó dựa trên Monitor vốn không tương thích với các phương thức bất đồng bộ (lỗi biên dịch). SemaphoreSlim cung cấp WaitAsync() cho phép chờ bất đồng bộ mà không chặn thread. Dùng SemaphoreSlim(1,1) để mô phỏng một lock độc quyền. Luôn dùng try-finally để đảm bảo Release() ngay cả khi có exception. Với các tình huống đơn giản, hãy ưu tiên lock với code đồng bộ.

### #524. Lợi ích chính của IAsyncEnumerable<T> được giới thiệu trong C# 8 là gì?
**Mức độ:** `Senior`

IAsyncEnumerable cho phép stream dữ liệu bất đồng bộ khi nó đến mà không cần tải toàn bộ collection vào bộ nhớ. Dùng await foreach để tiêu thụ các phần tử. Lý tưởng cho các truy vấn cơ sở dữ liệu lớn (EF Core), đọc tệp lớn hoặc streaming dữ liệu API. Kết hợp với yield return, nó cho phép tạo phần tử theo kiểu lazy. Hỗ trợ CancellationToken qua ConfigureAwait. Hiệu quả về bộ nhớ hơn so với việc tải toàn bộ danh sách bằng ToListAsync().

### #525. Làm thế nào để truyền CancellationToken vào một phương thức trả về IAsyncEnumerable<T>?
**Mức độ:** `Senior`

Dùng attribute [EnumeratorCancellation] trên tham số CancellationToken của phương thức. Khi gọi với await foreach, truyền token qua .WithCancellation(token). Điều này cho phép hủy bỏ trong quá trình lặp bất đồng bộ. Nếu không có attribute này, trình biên dịch sẽ không liên kết token với GetAsyncEnumerator một cách chính xác. Luôn kiểm tra cancellationToken.ThrowIfCancellationRequested() trong các vòng lặp. Từ C# 9, đây là một phần của pattern async streams chuẩn.

### #526. Lợi ích của Parallel.ForEachAsync được giới thiệu trong .NET 6 so với Task.WhenAll là gì?
**Mức độ:** `Senior`

Parallel.ForEachAsync cho phép kiểm soát mức độ song song tối đa với ParallelOptions.MaxDegreeOfParallelism, tránh làm bão hòa tài nguyên hoặc các API bên ngoài. Task.WhenAll khởi chạy tất cả các task ngay lập tức mà không có giới hạn. Hỗ trợ CancellationToken một cách native. Hữu ích để xử lý các collection lớn với số lượng request đồng thời bị giới hạn. Kết hợp ưu điểm của Parallel.ForEach (kiểm soát song song) và async/await (không chặn).

### #527. Trong những trường hợp nào ValueTask<T> sử dụng object pooling để tối ưu hiệu năng?
**Mức độ:** `Senior`

ValueTask có thể dùng IValueTaskSource để pool các đối tượng tái sử dụng trong các tình huống hiệu năng rất cao như các thao tác I/O mạng với SocketAsyncEventArgs. Hầu hết thời gian, ValueTask là một struct bao bọc hoặc một kết quả đồng bộ (T) hoặc một Task. Pooling qua IValueTaskSource là một pattern nâng cao hiếm khi cần đến trừ khi trong các thư viện hệ thống cấp thấp. Với code ứng dụng thông thường, chỉ dùng ValueTask cho các đường đồng bộ phổ biến (cache hit).

### #528. Trong trường hợp sử dụng nào thì dùng Task.Run là phù hợp trong ứng dụng ASP.NET Core?
**Mức độ:** `Senior`

Task.Run chỉ phù hợp để chuyển công việc CPU-bound nặng (tính toán, xử lý ảnh) sang thread pool. Đừng bao giờ dùng Task.Run để bọc các lệnh gọi I/O bất đồng bộ (HttpClient, EF Core) vì điều đó lãng phí một thread. ASP.NET Core đã có sẵn một thread pool để xử lý các request HTTP. Với công việc CPU-bound nặng, hãy cân nhắc các background worker (BackgroundService) thay vì chặn một request HTTP. Task.Run phổ biến hơn trong các ứng dụng UI (WinForms/WPF).

### #529. Nên dùng chế độ thread safety nào cho Lazy<T> trong ứng dụng async ASP.NET Core?
**Mức độ:** `Senior`

Sử dụng LazyThreadSafetyMode.ExecutionAndPublication, đảm bảo chỉ một lần khởi tạo xảy ra ngay cả khi truy cập đồng thời. Đây là chế độ mặc định. PublicationOnly cho phép nhiều lần khởi tạo đồng thời nhưng chỉ công bố lần đầu tiên. None không cung cấp bảo vệ nào và có thể gây ra nhiều lần khởi tạo. Cảnh báo: Lazy<T> không thân thiện với async và có thể chặn thread nếu delegate khởi tạo dài. Đối với các kịch bản async, hãy cân nhắc SemaphoreSlim với lazy initialization thủ công.

### #530. Vai trò chính của AsyncLocal<T> trong code bất đồng bộ là gì?
**Mức độ:** `Senior`

AsyncLocal cho phép lưu trữ dữ liệu được tự động lan truyền qua các lệnh gọi async/await, ngay cả khi các continuation chuyển thread. Khác với ThreadLocal vốn gắn với thread vật lý, AsyncLocal theo dõi ngữ cảnh thực thi bất đồng bộ. Hữu ích cho việc tương quan log (trace ID), ngữ cảnh người dùng, hoặc thông tin culture. Các thay đổi trong ngữ cảnh con không lan truyền lên ngữ cảnh cha. Cần cân nhắc chi phí hiệu năng cho các kịch bản tần suất cao.

### #531. Tại sao thường khuyến nghị dùng async/await thay vì ContinueWith?
**Mức độ:** `Senior`

async/await cung cấp cú pháp đơn giản và dễ đọc hơn, tự động xử lý ngoại lệ qua try-catch tiêu chuẩn, và lan truyền SynchronizationContext đúng cách. ContinueWith yêu cầu xử lý thủ công TaskContinuationOptions, xử lý lỗi qua task.Exception, và có thể tạo ra các bug tinh vi với TaskScheduler. ContinueWith vẫn hữu ích cho các kịch bản nâng cao như phân nhánh có điều kiện dựa trên TaskStatus hoặc thực thi đảm bảo với TaskContinuationOptions.OnlyOnFaulted.

### #532. Mẫu async nào có thể gây rò rỉ bộ nhớ (memory leak) trong một ứng dụng chạy lâu dài?
**Mức độ:** `Senior`

Tạo các Task mà không await chúng hoặc lưu chúng trong một collection mà không bao giờ dọn dẹp sẽ gây rò rỉ bộ nhớ. Các closure bắt giữ các đối tượng lớn trong các lambda async không kết thúc sẽ giữ những đối tượng đó trong bộ nhớ. CancellationTokenSource không được dispose có thể tích lũy callback. Các event handler async không hủy đăng ký sẽ duy trì tham chiếu. Luôn await các task, dispose CancellationTokenSource, và hủy đăng ký các sự kiện trong Dispose/DisposeAsync.

### #533. Làm thế nào để triển khai đúng mẫu fire-and-forget trong ASP.NET Core?
**Mức độ:** `Senior`

Dùng IHostedService hoặc BackgroundService cho các tác vụ nền thay vì Task.Run không được await. Nếu thực sự cần thiết trong một yêu cầu HTTP, dùng IBackgroundTaskQueue để xếp hàng công việc và xử lý nó qua một BackgroundService. Không bao giờ khởi chạy các Task không await trong controller vì chúng có thể bị hủy khi tắt ứng dụng. Luôn ghi log các ngoại lệ từ các tác vụ fire-and-forget. Tránh mẫu này trừ khi thực sự cần thiết vì nó làm phức tạp việc debug và kiểm thử.

### #534. Quy ước đặt tên nào được khuyến nghị cho các phương thức bất đồng bộ trong .NET?
**Mức độ:** `Senior`

Theo hướng dẫn của Microsoft, các phương thức bất đồng bộ nên có hậu tố 'Async' (ví dụ: GetDataAsync, SaveAsync). Điều này cho phép nhận biết ngay rằng một phương thức là bất đồng bộ trong quá trình code review. Ngoại lệ: các event handler async (không phải OnClickAsync mà chỉ đơn giản là OnClick). Đối với interface, hãy định nghĩa cả overload sync và async nếu cần (Read/ReadAsync). Quy ước này cải thiện khả năng đọc và tránh nhầm lẫn giữa phiên bản sync và async của cùng một phương thức.
