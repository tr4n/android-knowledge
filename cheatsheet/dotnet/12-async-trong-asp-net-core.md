# 12. Async trong ASP.NET Core

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#228** (`Mid-level`) — Tại sao nên dùng async/await trong controller action của ASP.NET Core?
- **#229** (`Mid-level`) — Điều gì xảy ra nếu một controller action trả về Task<IActionResult> mà không dùng async/await?
- **#230** (`Mid-level`) — Sự khác biệt giữa ToList() và ToListAsync() trong một controller action là gì?
- **#231** (`Mid-level`) — Vai trò của CancellationToken trong controller action là gì?
- **#232** (`Mid-level`) — Làm thế nào để lấy CancellationToken trong một controller action của ASP.NET Core?
- **#233** (`Mid-level`) — Lợi ích của việc trả về IAsyncEnumerable<T> thay vì Task<List<T>> trong một Web API là gì?
- **#234** (`Mid-level`) — Sử dụng cú pháp nào để trả về một IAsyncEnumerable<Product> trong một controller action?
- **#235** (`Mid-level`) — Làm thế nào để tiêu thụ một IAsyncEnumerable<T> trong một controller action?
- **#236** (`Mid-level`) — Streaming với IAsyncEnumerable đặc biệt hữu ích trong tình huống nào?
- **#237** (`Mid-level`) — Sự khác biệt giữa IActionFilter và IAsyncActionFilter là gì?
- **#238** (`Mid-level`) — Làm thế nào để gọi action tiếp theo trong OnActionExecutionAsync của một IAsyncActionFilter?
- **#239** (`Mid-level`) — Làm thế nào để triển khai timeout cho một thao tác bất đồng bộ trong một controller action?
- **#240** (`Mid-level`) — Làm thế nào để xử lý một TaskCanceledException trong một controller action async?
- **#241** (`Mid-level`) — Khi nào nên sử dụng Task.WhenAll trong một controller action?
- **#242** (`Mid-level`) — Có nên sử dụng ConfigureAwait(false) trong các controller action của ASP.NET Core không?
- **#243** (`Mid-level`) — Sự khác biệt giữa Task<T> và ValueTask<T> trong ASP.NET Core là gì?
- **#244** (`Mid-level`) — Làm thế nào để truyền CancellationToken vào một phương thức trả về IAsyncEnumerable<T>?
- **#245** (`Mid-level`) — Làm thế nào để stream một tệp lớn mà không tải toàn bộ nội dung vào bộ nhớ?
- **#246** (`Mid-level`) — Tại sao nên tránh song song hóa nhiều thao tác trên cùng một DbContext bằng Task.WhenAll?
- **#247** (`Mid-level`) — Trong trường hợp nào bạn nên tránh async/await trong một action của controller?

---

## Câu hỏi & Câu trả lời nhanh

### #228. Tại sao nên dùng async/await trong controller action của ASP.NET Core?
**Mức độ:** `Mid-level`

Việc dùng async/await trong controller giải phóng các thread của thread pool trong khi thực hiện các thao tác I/O (cơ sở dữ liệu, API bên ngoài). Điều này cải thiện khả năng mở rộng của server bằng cách cho phép thread xử lý các request khác trong lúc chờ. Nếu không có async, thread vẫn bị chặn và tiêu tốn tài nguyên không cần thiết, giới hạn số lượng request đồng thời.

### #229. Điều gì xảy ra nếu một controller action trả về Task<IActionResult> mà không dùng async/await?
**Mức độ:** `Mid-level`

Trả về Task<IActionResult> mà không dùng async/await vẫn hoạt động nếu bạn trả về trực tiếp một Task có sẵn (return dbContext.SaveChangesAsync();). Tuy nhiên, nếu không có từ khóa async, bạn không thể dùng await trong thân phương thức. Hầu hết thời gian, dùng async cho phép await nhiều thao tác bất đồng bộ và xử lý lỗi bằng try/catch.

### #230. Sự khác biệt giữa ToList() và ToListAsync() trong một controller action là gì?
**Mức độ:** `Mid-level`

ToList() là đồng bộ và chặn thread trong khi truy vấn cơ sở dữ liệu, làm hạn chế khả năng mở rộng. ToListAsync() là bất đồng bộ và giải phóng thread trong khi thực hiện I/O, cho phép server xử lý các request khác. Luôn dùng ToListAsync() trong controller để tối đa hóa số lượng request đồng thời được hỗ trợ.

### #231. Vai trò của CancellationToken trong controller action là gì?
**Mức độ:** `Mid-level`

CancellationToken cho phép hủy một thao tác bất đồng bộ khi client ngắt kết nối (đóng trình duyệt, timeout mạng). ASP.NET Core tự động cung cấp một token liên kết với HttpContext. Truyền token này vào các phương thức async (ToListAsync, SaveChangesAsync) cho phép dừng các thao tác I/O không cần thiết, tiết kiệm tài nguyên server.

### #232. Làm thế nào để lấy CancellationToken trong một controller action của ASP.NET Core?
**Mức độ:** `Mid-level`

ASP.NET Core tự động inject CancellationToken thông qua model binding nếu nó được thêm vào như một tham số của action. Không cần attribute đặc biệt. Framework phát hiện kiểu CancellationToken và cung cấp token liên kết với HttpContext.RequestAborted, được kích hoạt khi client hủy request.

### #233. Lợi ích của việc trả về IAsyncEnumerable<T> thay vì Task<List<T>> trong một Web API là gì?
**Mức độ:** `Mid-level`

IAsyncEnumerable<T> cho phép streaming kết quả: mỗi phần tử được serialize và gửi đến client ngay khi có sẵn, không cần chờ truy vấn kết thúc. Điều này giảm mức tiêu thụ bộ nhớ (không buffer toàn bộ collection) và cải thiện Time To First Byte (TTFB). Lý tưởng cho các collection lớn hoặc kết quả được tạo ra dần dần.

### #234. Sử dụng cú pháp nào để trả về một IAsyncEnumerable<Product> trong một controller action?
**Mức độ:** `Mid-level`

Sử dụng async IAsyncEnumerable<Product> làm chữ ký trả về (không phải Task<IAsyncEnumerable<Product>>). Trong thân hàm, dùng yield return cho mỗi phần tử thay vì return. Từ khóa yield trả về một phần tử và tạm dừng phương thức cho đến khi client yêu cầu phần tử tiếp theo. Yêu cầu C# 8.0 trở lên.

### #235. Làm thế nào để tiêu thụ một IAsyncEnumerable<T> trong một controller action?
**Mức độ:** `Mid-level`

Sử dụng cú pháp await foreach (var item in asyncEnumerable) để lặp qua từng phần tử async. Cú pháp này được giới thiệu trong C# 8.0 tự động await từng phần tử mà không chặn thread. Thay thế: gọi ToListAsync() để vật chất hóa toàn bộ collection trong bộ nhớ, nhưng điều này làm mất lợi thế streaming.

### #236. Streaming với IAsyncEnumerable đặc biệt hữu ích trong tình huống nào?
**Mức độ:** `Mid-level`

Streaming lý tưởng cho việc trả về các collection lớn (hàng nghìn bản ghi) mà việc chờ truy vấn kết thúc sẽ làm tăng độ trễ và mức tiêu thụ bộ nhớ. Cũng hữu ích cho các kết quả được tạo ra dần dần (báo cáo thời gian thực, log, xuất CSV lớn). Client bắt đầu nhận dữ liệu ngay lập tức, cải thiện trải nghiệm người dùng.

### #237. Sự khác biệt giữa IActionFilter và IAsyncActionFilter là gì?
**Mức độ:** `Mid-level`

IActionFilter cung cấp hai phương thức đồng bộ (OnActionExecuting, OnActionExecuted). IAsyncActionFilter cung cấp một phương thức async duy nhất OnActionExecutionAsync bao quanh việc thực thi action. Sử dụng IAsyncActionFilter nếu filter thực hiện các thao tác I/O (ghi log cơ sở dữ liệu, gọi API) để tránh chặn thread. Không bao giờ triển khai cả hai interface cùng lúc.

### #238. Làm thế nào để gọi action tiếp theo trong OnActionExecutionAsync của một IAsyncActionFilter?
**Mức độ:** `Mid-level`

Gọi await next() trong đó next là delegate ActionExecutionDelegate được truyền vào dưới dạng tham số. Lời gọi này thực thi action và trả về ActionExecutedContext. Mã trước await next() chạy trước action (tương đương OnActionExecuting), mã sau chạy sau action (tương đương OnActionExecuted). Nếu không gọi next(), action sẽ bị ngắt mạch (short-circuit).

### #239. Làm thế nào để triển khai timeout cho một thao tác bất đồng bộ trong một controller action?
**Mức độ:** `Mid-level`

Sử dụng CancellationTokenSource.CancelAfter(timeSpan) để tạo một token tự hủy sau một khoảng trễ. Kết hợp với token của request thông qua CancellationTokenSource.CreateLinkedTokenSource để hỗ trợ cả timeout lẫn việc hủy từ phía client. Truyền token kết hợp vào các phương thức async. Cách thay thế: Task.WhenAny với Task.Delay để timeout thủ công, nhưng CancelAfter đơn giản hơn.

### #240. Làm thế nào để xử lý một TaskCanceledException trong một controller action async?
**Mức độ:** `Mid-level`

TaskCanceledException được ném ra khi một thao tác async bị hủy thông qua CancellationToken. Xử lý bằng try/catch bao quanh các thao tác async. Kiểm tra cancellationToken.IsCancellationRequested trước khi tiếp tục xử lý. Trả về StatusCode 499 (Client Closed Request) hoặc ghi log và bỏ qua nếu việc hủy là dự kiến (client ngắt kết nối). Không trả về lỗi 500.

### #241. Khi nào nên sử dụng Task.WhenAll trong một controller action?
**Mức độ:** `Mid-level`

Task.WhenAll cho phép thực thi nhiều thao tác async độc lập song song (gọi nhiều API bên ngoài, các truy vấn cơ sở dữ liệu độc lập). Giảm độ trễ tổng thể bằng cách await tất cả các task đồng thời thay vì tuần tự. Lưu ý: hãy đảm bảo các thao tác không phụ thuộc lẫn nhau và xử lý exception bằng try/catch vì WhenAll gom các lỗi lại.

### #242. Có nên sử dụng ConfigureAwait(false) trong các controller action của ASP.NET Core không?
**Mức độ:** `Mid-level`

Không, ConfigureAwait(false) là vô ích trong ASP.NET Core. Framework này không sử dụng SynchronizationContext, nên mã sau await vốn đã chạy trên một thread pool mà không tốn chi phí đồng bộ. ConfigureAwait(false) từng cần thiết trong .NET Framework có SynchronizationContext (ứng dụng UI, ASP.NET cổ điển). Trong ASP.NET Core, nó không mang lại bất kỳ lợi ích hiệu năng nào.

### #243. Sự khác biệt giữa Task<T> và ValueTask<T> trong ASP.NET Core là gì?
**Mức độ:** `Mid-level`

ValueTask<T> là một struct giúp tránh cấp phát heap khi kết quả đã sẵn sàng (cache hit, thao tác đồng bộ nhanh). Task<T> là một class luôn cấp phát trên heap. Dùng ValueTask<T> cho các hot path nơi kết quả thường đồng bộ (cache, pooling). Lưu ý: khác với Task, ValueTask chỉ có thể được await một lần.

### #244. Làm thế nào để truyền CancellationToken vào một phương thức trả về IAsyncEnumerable<T>?
**Mức độ:** `Mid-level`

Sử dụng thuộc tính [EnumeratorCancellation] trên tham số CancellationToken của phương thức. Thuộc tính đặc biệt này cho phép trình biên dịch lan truyền token từ await foreach đến async iterator. Nếu không có thuộc tính này, token truyền vào tham số phương thức sẽ không được lan truyền đến GetAsyncEnumerator. Cách khác: truyền token thủ công vào GetAsyncEnumerator.

### #245. Làm thế nào để stream một tệp lớn mà không tải toàn bộ nội dung vào bộ nhớ?
**Mức độ:** `Mid-level`

Sử dụng FileStreamResult hoặc File(stream, contentType) với một FileStream được tạo bằng FileOptions.Asynchronous và FileOptions.SequentialScan. ASP.NET Core đọc và gửi tệp theo từng chunk mà không tải mọi thứ vào bộ nhớ. Cách khác: trả về IAsyncEnumerable<byte[]> và yield return các chunk, nhưng FileStreamResult được tối ưu cho tệp. Không bao giờ dùng File.ReadAllBytes cho tệp lớn.

### #246. Tại sao nên tránh song song hóa nhiều thao tác trên cùng một DbContext bằng Task.WhenAll?
**Mức độ:** `Mid-level`

DbContext không thread-safe và chỉ hỗ trợ một thao tác bất đồng bộ tại một thời điểm. Song song hóa bằng Task.WhenAll có thể gây ra InvalidOperationException hoặc hỏng dữ liệu. Nếu cần nhiều truy vấn, hãy thực thi tuần tự hoặc tạo nhiều instance DbContext (nhưng cẩn thận với scope trong DI). Cách khác: dùng AsSplitQuery() để tối ưu các truy vấn phức tạp.

### #247. Trong trường hợp nào bạn nên tránh async/await trong một action của controller?
**Mức độ:** `Mid-level`

Tránh async/await cho các thao tác hoàn toàn CPU-bound (tính toán, biến đổi trong bộ nhớ) không có I/O. Chi phí của async state machine là vô ích nếu không có thread nào được giải phóng trong quá trình xử lý. Đối với các thao tác đòi hỏi nhiều CPU, chỉ dùng Task.Run khi thực sự cần thiết (thao tác dài > 50ms), nếu không hãy để đồng bộ. Luôn dùng async cho I/O (cơ sở dữ liệu, tệp, mạng).
