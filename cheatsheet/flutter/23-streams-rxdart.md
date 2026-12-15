# 23. Streams & RxDart

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#442** (`Senior`) — Stream trong Dart là gì?
- **#443** (`Senior`) — Sự khác biệt giữa Single-subscription Stream và Broadcast Stream là gì?
- **#444** (`Senior`) — Làm thế nào để tạo một Stream đơn giản từ một danh sách giá trị trong Dart?
- **#445** (`Senior`) — Nên dùng phương thức nào để lắng nghe dữ liệu từ một Stream?
- **#446** (`Senior`) — Làm thế nào để chuyển đổi một Single-subscription Stream thành Broadcast Stream?
- **#447** (`Senior`) — Cú pháp nào cho phép tiêu thụ một Stream với async/await?
- **#448** (`Senior`) — Làm thế nào để xử lý lỗi khi lắng nghe một Stream bằng listen()?
- **#449** (`Senior`) — Tại sao việc hủy một StreamSubscription trong dispose() của StatefulWidget lại quan trọng?
- **#450** (`Senior`) — Vai trò của một StreamController trong Dart là gì?
- **#451** (`Senior`) — Sự khác biệt giữa StreamController() và StreamController.broadcast() là gì?
- **#452** (`Senior`) — Làm thế nào để thêm một giá trị vào StreamController?
- **#453** (`Senior`) — Nên dùng widget Flutter nào để hiển thị dữ liệu Stream trong giao diện?
- **#454** (`Senior`) — Các trạng thái ConnectionState khác nhau trong một StreamBuilder là gì?
- **#455** (`Senior`) — Làm thế nào để biến đổi các giá trị Stream bằng toán tử map()?
- **#456** (`Senior`) — Nên dùng toán tử nào để lọc các giá trị Stream dựa trên một điều kiện?
- **#457** (`Senior`) — Làm thế nào để xâu chuỗi nhiều toán tử biến đổi trên một Stream?
- **#458** (`Senior`) — rxdart là gì và nó mang lại lợi thế gì so với Stream gốc của Dart?
- **#459** (`Senior`) — BehaviorSubject trong rxdart là gì và khi nào nên dùng nó?
- **#460** (`Senior`) — Sự khác biệt giữa BehaviorSubject và ReplaySubject trong rxdart là gì?
- **#461** (`Senior`) — Nên dùng toán tử rxdart nào để trì hoãn việc phát ra cho đến khi người dùng ngừng gõ?
- **#462** (`Senior`) — Sự khác biệt giữa debounce và throttle trong rxdart là gì?
- **#463** (`Senior`) — Làm thế nào để kết hợp các giá trị mới nhất từ nhiều Stream với rxdart?
- **#464** (`Senior`) — Nên dùng toán tử nào để hủy một yêu cầu đang diễn ra khi có giá trị mới đến?
- **#465** (`Senior`) — Làm thế nào để dùng distinct() nhằm tránh các lần rebuild không cần thiết với StreamBuilder?

---

## Câu hỏi & Câu trả lời nhanh

### #442. Stream trong Dart là gì?
**Mức độ:** `Senior`

Stream là một chuỗi dữ liệu bất đồng bộ cho phép nhận các giá trị theo thời gian, khác với Future chỉ trả về một giá trị duy nhất. Stream đặc biệt hữu ích để xử lý các sự kiện người dùng, dữ liệu thời gian thực hoặc các luồng dữ liệu liên tục như WebSockets.

### #443. Sự khác biệt giữa Single-subscription Stream và Broadcast Stream là gì?
**Mức độ:** `Senior`

Single-subscription Stream chỉ có thể có một listener tại một thời điểm và giữ lại các sự kiện cho đến khi được lắng nghe. Broadcast Stream cho phép nhiều listener đồng thời nhưng không giữ lại các sự kiện trong quá khứ cho các subscriber mới. Lựa chọn phụ thuộc vào trường hợp sử dụng: file hoặc HTTP cho single, sự kiện UI cho broadcast.

### #444. Làm thế nào để tạo một Stream đơn giản từ một danh sách giá trị trong Dart?
**Mức độ:** `Senior`

Stream.fromIterable() tạo một Stream từ một collection có sẵn, phát ra từng phần tử một cách bất đồng bộ. Phương thức này lý tưởng để chuyển đổi dữ liệu đồng bộ thành luồng bất đồng bộ, ví dụ để mô phỏng dữ liệu hoặc để thống nhất mã với các nguồn dữ liệu khác.

### #445. Nên dùng phương thức nào để lắng nghe dữ liệu từ một Stream?
**Mức độ:** `Senior`

Phương thức listen() đăng ký vào một Stream và nhận dữ liệu thông qua một callback. Nó trả về một StreamSubscription cho phép kiểm soát đăng ký (pause, resume, cancel). Đây là phương thức cơ bản để tiêu thụ Stream; các cách tiếp cận khác (await for, StreamBuilder) đều dựa trên nó.

### #446. Làm thế nào để chuyển đổi một Single-subscription Stream thành Broadcast Stream?
**Mức độ:** `Senior`

Phương thức asBroadcastStream() biến đổi một Stream single-subscription thành broadcast, cho phép nhiều listener. Lưu ý: sau khi gọi, Stream ban đầu không thể được lắng nghe trực tiếp nữa. Việc chuyển đổi này hữu ích khi nhiều widget cần phản ứng với cùng các sự kiện.

### #447. Cú pháp nào cho phép tiêu thụ một Stream với async/await?
**Mức độ:** `Senior`

Vòng lặp await for cho phép tiêu thụ một Stream theo tuần tự bên trong một hàm async. Nó chờ từng giá trị của Stream và thực thi thân vòng lặp cho mỗi giá trị. Vòng lặp kết thúc khi Stream bị đóng hoặc khi xảy ra lỗi không được xử lý.

### #448. Làm thế nào để xử lý lỗi khi lắng nghe một Stream bằng listen()?
**Mức độ:** `Senior`

Phương thức listen() chấp nhận một tham số onError để xử lý các lỗi do Stream phát ra. Callback này nhận lỗi và tùy chọn nhận cả stack trace. Không có trình xử lý lỗi, một ngoại lệ không được xử lý có thể làm ứng dụng bị sập. Tham số cancelOnError kiểm soát việc đăng ký có bị hủy sau một lỗi hay không.

### #449. Tại sao việc hủy một StreamSubscription trong dispose() của StatefulWidget lại quan trọng?
**Mức độ:** `Senior`

Hủy các StreamSubscription trong dispose() ngăn rò rỉ bộ nhớ và tránh việc callback bị gọi trên một widget đã bị hủy, điều có thể gây ra lỗi setState() called after dispose. Đây là một thực hành thiết yếu trong Flutter để duy trì sự ổn định và hiệu suất của ứng dụng.

### #450. Vai trò của một StreamController trong Dart là gì?
**Mức độ:** `Senior`

StreamController là một lớp cho phép tạo và kiểm soát một Stream theo cách thủ công. Nó cung cấp một sink để thêm dữ liệu, lỗi và đóng Stream. Đây là công cụ chính để tạo các Stream tùy chỉnh và phơi bày các luồng dữ liệu trong kiến trúc reactive.

### #451. Sự khác biệt giữa StreamController() và StreamController.broadcast() là gì?
**Mức độ:** `Senior`

StreamController() tạo một controller single-subscription (một listener tại một thời điểm), trong khi StreamController.broadcast() tạo một controller cho phép nhiều listener đồng thời. Lựa chọn phụ thuộc vào trường hợp sử dụng: single cho dữ liệu tuần tự, broadcast cho các sự kiện được chia sẻ giữa nhiều widget.

### #452. Làm thế nào để thêm một giá trị vào StreamController?
**Mức độ:** `Senior`

Phương thức add() của StreamController cho phép phát ra một giá trị mới trên Stream. Bạn cũng có thể dùng sink.add() tương đương. Các listener đang hoạt động sẽ nhận giá trị này thông qua callback onData của chúng. Thêm giá trị sau close() gây ra lỗi.

### #453. Nên dùng widget Flutter nào để hiển thị dữ liệu Stream trong giao diện?
**Mức độ:** `Senior`

StreamBuilder là widget Flutter được thiết kế để tiêu thụ Stream và xây dựng lại UI mỗi khi có giá trị mới. Nó tự động xử lý việc đăng ký và hủy đăng ký Stream, đồng thời cung cấp một AsyncSnapshot chứa dữ liệu, trạng thái kết nối và các lỗi nếu có.

### #454. Các trạng thái ConnectionState khác nhau trong một StreamBuilder là gì?
**Mức độ:** `Senior`

ConnectionState có bốn giá trị: none (không có Stream), waiting (đang chờ giá trị đầu tiên), active (Stream đang hoạt động với dữ liệu), done (Stream đã hoàn tất). Quản lý các trạng thái này cho phép hiển thị chỉ báo tải, dữ liệu hoặc thông báo hoàn tất phù hợp.

### #455. Làm thế nào để biến đổi các giá trị Stream bằng toán tử map()?
**Mức độ:** `Senior`

Toán tử map() áp dụng một hàm biến đổi cho mỗi giá trị do Stream phát ra và trả về một Stream mới với các giá trị đã được biến đổi. Đây là một toán tử cơ bản để chuyển đổi kiểu dữ liệu hoặc định dạng giá trị trước khi hiển thị mà không sửa đổi Stream nguồn.

### #456. Nên dùng toán tử nào để lọc các giá trị Stream dựa trên một điều kiện?
**Mức độ:** `Senior`

Toán tử where() lọc các giá trị Stream bằng cách chỉ cho qua những giá trị thỏa mãn điều kiện của predicate. Nó trả về một Stream mới chỉ chứa các giá trị mà hàm trả về true. Đây là tương đương với filter() của các collection.

### #457. Làm thế nào để xâu chuỗi nhiều toán tử biến đổi trên một Stream?
**Mức độ:** `Senior`

Các toán tử Stream trả về các Stream mới, cho phép xâu chuỗi chúng bằng cách gọi các phương thức liên tiếp. Mỗi toán tử trong chuỗi xử lý đầu ra của toán tử trước đó. Cách tiếp cận trôi chảy này giúp dễ dàng xây dựng các pipeline biến đổi phức tạp trong khi vẫn duy trì khả năng đọc.

### #458. rxdart là gì và nó mang lại lợi thế gì so với Stream gốc của Dart?
**Mức độ:** `Senior`

rxdart là một thư viện mở rộng Stream của Dart với các toán tử reactive lấy cảm hứng từ ReactiveX. Nó cung cấp các Subject (BehaviorSubject, ReplaySubject), các toán tử nâng cao (debounce, throttle, switchMap, combineLatest) và đơn giản hóa lập trình reactive trong Flutter.

### #459. BehaviorSubject trong rxdart là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

BehaviorSubject là một StreamController đặc biệt giữ lại giá trị được phát ra cuối cùng và cung cấp ngay cho các subscriber mới. Nó yêu cầu một giá trị ban đầu hoặc seed. Nó lý tưởng để biểu diễn một trạng thái mà giá trị hiện tại luôn cần được biết, như một bộ đếm hoặc hồ sơ người dùng.

### #460. Sự khác biệt giữa BehaviorSubject và ReplaySubject trong rxdart là gì?
**Mức độ:** `Senior`

BehaviorSubject chỉ giữ lại giá trị được phát ra cuối cùng cho các subscriber mới. ReplaySubject có thể giữ lại một số lượng giá trị quá khứ có thể cấu hình (hoặc tất cả) và phát lại chúng cho các subscriber mới. ReplaySubject hữu ích khi lịch sử gần đây của các sự kiện là quan trọng.

### #461. Nên dùng toán tử rxdart nào để trì hoãn việc phát ra cho đến khi người dùng ngừng gõ?
**Mức độ:** `Senior`

Toán tử debounceTime() chờ một khoảng thời gian không hoạt động trước khi phát ra giá trị cuối cùng. Nó lý tưởng cho các ô tìm kiếm: thay vì gửi một yêu cầu cho mỗi lần gõ phím, hãy chờ đến khi người dùng gõ xong. Thường là độ trễ 300-500ms để có UX tốt.

### #462. Sự khác biệt giữa debounce và throttle trong rxdart là gì?
**Mức độ:** `Senior`

Debounce chờ luồng im lặng trong một khoảng trễ trước khi phát ra giá trị cuối cùng (lý tưởng cho tìm kiếm). Throttle phát ra giá trị đầu tiên rồi bỏ qua các giá trị tiếp theo trong một khoảng trễ (lý tưởng cho nhấp nút). Lựa chọn phụ thuộc vào việc bạn muốn giá trị cuối cùng hay giá trị đầu tiên của một loạt.

### #463. Làm thế nào để kết hợp các giá trị mới nhất từ nhiều Stream với rxdart?
**Mức độ:** `Senior`

Rx.combineLatest2() (hoặc combineLatest3, v.v.) kết hợp các giá trị mới nhất từ nhiều Stream và phát ra một giá trị mới mỗi khi bất kỳ Stream nguồn nào phát ra. Nó hữu ích để tạo các trạng thái dẫn xuất, như xác thực một biểu mẫu khi bất kỳ trường nào thay đổi.

### #464. Nên dùng toán tử nào để hủy một yêu cầu đang diễn ra khi có giá trị mới đến?
**Mức độ:** `Senior`

switchMap() hủy đăng ký vào Stream trước đó khi một giá trị nguồn mới đến. Nó thiết yếu cho tìm kiếm: nếu người dùng gõ một chữ cái mới, hãy hủy yêu cầu trước đó để tránh kết quả lỗi thời. Khác với flatMap vốn giữ tất cả các Stream hoạt động.

### #465. Làm thế nào để dùng distinct() nhằm tránh các lần rebuild không cần thiết với StreamBuilder?
**Mức độ:** `Senior`

Toán tử distinct() lọc các giá trị liên tiếp giống hệt nhau, tránh các lần phát ra và rebuild dư thừa. Đối với các đối tượng phức tạp, hãy cung cấp một equals callback hoặc triển khai operator== đúng cách. Nó rất quan trọng cho hiệu suất khi cùng một trạng thái có thể được phát ra nhiều lần liên tiếp.
