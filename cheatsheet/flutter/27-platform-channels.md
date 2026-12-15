# 27. Platform Channels

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#542** (`Senior`) — Platform Channel trong Flutter là gì?
- **#543** (`Senior`) — Sự khác biệt chính giữa MethodChannel và EventChannel là gì?
- **#544** (`Senior`) — Codec nào được dùng mặc định để tuần tự hóa dữ liệu trong một MethodChannel?
- **#545** (`Senior`) — Làm thế nào để định nghĩa một tên duy nhất cho một Platform Channel?
- **#546** (`Senior`) — Các lệnh gọi MethodChannel được nhận trên thread nào ở phía native Android?
- **#547** (`Senior`) — Làm thế nào để xử lý lỗi trong một lệnh gọi MethodChannel ở phía Dart?
- **#548** (`Senior`) — Làm thế nào để triển khai một EventChannel trên iOS với Swift?
- **#549** (`Senior`) — Những kiểu dữ liệu nào có thể được truyền một cách native qua Platform Channel mà không cần chuyển đổi thủ công?
- **#550** (`Senior`) — Làm thế nào để gọi một method native từ Dart kèm theo các đối số?
- **#551** (`Senior`) — Làm thế nào để phản hồi một lệnh gọi method trên Android với Kotlin?
- **#552** (`Senior`) — BasicMessageChannel là gì và khi nào nên dùng nó?
- **#553** (`Senior`) — Làm thế nào để gọi code Dart từ code native (gọi ngược)?
- **#554** (`Senior`) — Dart FFI (Foreign Function Interface) là gì?
- **#555** (`Senior`) — Ưu điểm chính của FFI so với Platform Channels truyền thống là gì?
- **#556** (`Senior`) — Làm thế nào để cấu trúc một plugin Flutter sử dụng Platform Channels?
- **#557** (`Senior`) — Làm thế nào để kiểm thử đơn vị cho code sử dụng Platform Channels?
- **#558** (`Senior`) — Làm thế nào để quản lý vòng đời của một EventChannel trên Android?
- **#559** (`Senior`) — Pigeon là gì và nó giải quyết vấn đề gì?
- **#560** (`Senior`) — Làm thế nào để truy cập FlutterEngine nhằm cấu hình Platform Channels trong một ứng dụng Android?
- **#561** (`Senior`) — Thực hành tốt nhất để xử lý các thao tác dài trong một MethodCallHandler ở phía native là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #542. Platform Channel trong Flutter là gì?
**Mức độ:** `Senior`

Platform Channel là cơ chế giao tiếp hai chiều giữa code Dart của Flutter và code native của nền tảng (Android/iOS). Nó cho phép gọi các API native không có sẵn trong Flutter, chẳng hạn như truy cập cảm biến phần cứng, dùng SDK native hoặc tích hợp code legacy. Việc giao tiếp dùng mã hóa nhị phân chuẩn để truyền các thông điệp bất đồng bộ giữa hai môi trường.

### #543. Sự khác biệt chính giữa MethodChannel và EventChannel là gì?
**Mức độ:** `Senior`

MethodChannel cho phép các lệnh gọi method một lần với một phản hồi duy nhất (mẫu request/response), lý tưởng cho các thao tác như lấy mức pin hoặc thực thi một hàm native. EventChannel cho phép nhận luồng dữ liệu liên tục từ code native dưới dạng Dart Stream, hoàn hảo cho các sự kiện lặp lại như cập nhật GPS, đọc cảm biến hoặc thông báo hệ thống.

### #544. Codec nào được dùng mặc định để tuần tự hóa dữ liệu trong một MethodChannel?
**Mức độ:** `Senior`

StandardMethodCodec là codec mặc định được MethodChannel sử dụng. Nó dùng StandardMessageCodec để mã hóa và giải mã các giá trị trao đổi giữa Dart và code native. Codec này hỗ trợ các kiểu nguyên thủy (null, bool, int, double, String), list và map. Với các nhu cầu cụ thể, có thể tạo codec tùy chỉnh hoặc dùng JSONMethodCodec để tuần tự hóa JSON.

### #545. Làm thế nào để định nghĩa một tên duy nhất cho một Platform Channel?
**Mức độ:** `Senior`

Tên của một Platform Channel phải là duy nhất trong ứng dụng và thường tuân theo quy ước đặt tên đảo ngược kiểu package Java (com.example.app/channelName). Tên giống nhau này phải được dùng ở cả phía Dart lẫn phía native để thiết lập giao tiếp. Tên không khớp giữa hai phía sẽ ngăn mọi giao tiếp và gây ra các lỗi âm thầm.

### #546. Các lệnh gọi MethodChannel được nhận trên thread nào ở phía native Android?
**Mức độ:** `Senior`

Trên Android, các lệnh gọi MethodChannel được nhận trên main thread (UI thread). Điều này có nghĩa là các thao tác kéo dài hoặc gây chặn phải được chuyển sang background thread để tránh chặn giao diện người dùng. Nên dùng Kotlin coroutines hoặc Java AsyncTask/Executors cho các thao tác nặng, sau đó trả kết quả về trên main thread.

### #547. Làm thế nào để xử lý lỗi trong một lệnh gọi MethodChannel ở phía Dart?
**Mức độ:** `Senior`

Lỗi của MethodChannel được lan truyền dưới dạng PlatformException ở phía Dart. Cần dùng khối try-catch để bắt ngoại lệ này, vốn chứa mã lỗi, thông điệp và chi tiết tùy chọn. Ở phía native, lỗi được báo hiệu qua result.error() với cùng các tham số này. Cách xử lý tường minh này giúp phân biệt lỗi nghiệp vụ với lỗi giao tiếp.

### #548. Làm thế nào để triển khai một EventChannel trên iOS với Swift?
**Mức độ:** `Senior`

Để triển khai một EventChannel trên iOS, cần tạo một lớp tuân theo giao thức FlutterStreamHandler. Lớp này phải triển khai hai method: onListen (được gọi khi Dart đăng ký vào stream, nơi lưu FlutterEventSink để phát ra sự kiện) và onCancel (được gọi khi hủy đăng ký, để giải phóng tài nguyên). Sau đó EventChannel được đăng ký trong AppDelegate hoặc FlutterPlugin.

### #549. Những kiểu dữ liệu nào có thể được truyền một cách native qua Platform Channel mà không cần chuyển đổi thủ công?
**Mức độ:** `Senior`

StandardMessageCodec hỗ trợ một cách native: null, bool, int (32 bit trên Android, tùy ý trên iOS), double, String, Uint8List, Int32List, Int64List, Float64List, List và Map. Các đối tượng tùy chỉnh phải được chuyển thành Map hoặc các kiểu được hỗ trợ trước khi truyền. Các kiểu phức tạp như DateTime hoặc các lớp Dart tùy chỉnh cần tuần tự hóa thủ công.

### #550. Làm thế nào để gọi một method native từ Dart kèm theo các đối số?
**Mức độ:** `Senior`

Để gọi một method native kèm đối số, dùng method invokeMethod của MethodChannel, truyền vào tên method và một Map các đối số. Method này trả về một Future được resolve với giá trị trả về từ code native. Các đối số phải là kiểu được StandardMessageCodec hỗ trợ. Kiểu trả về có thể được chỉ định bằng invokeMethod<T> để định kiểu tường minh.

### #551. Làm thế nào để phản hồi một lệnh gọi method trên Android với Kotlin?
**Mức độ:** `Senior`

Ở phía Android với Kotlin, ta cấu hình một MethodChannel.setMethodCallHandler nhận một MethodCall (chứa method và arguments) và một Result. Để phản hồi, dùng result.success(data) khi thành công, result.error(code, message, details) khi có lỗi, hoặc result.notImplemented() nếu method không tồn tại. Result luôn phải được gọi đúng một lần cho mỗi lần invoke.

### #552. BasicMessageChannel là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

BasicMessageChannel là kênh dùng để trao đổi các thông điệp đơn giản mà không có cấu trúc request/response chính thức. Khác với MethodChannel, nó không áp đặt quy ước gọi method. Nó hữu ích để gửi dữ liệu thô, thông báo một chiều hoặc triển khai các giao thức tùy chỉnh. Có thể cấu hình một codec tùy chỉnh (StringCodec, BinaryCodec, JSONMessageCodec) tùy theo định dạng dữ liệu mong muốn.

### #553. Làm thế nào để gọi code Dart từ code native (gọi ngược)?
**Mức độ:** `Senior`

Để gọi Dart từ native, trước tiên cần cấu hình một handler ở phía Dart bằng setMethodCallHandler trên MethodChannel. Ở phía native, dùng method invokeMethod của channel (Android) hoặc invokeMethod của FlutterMethodChannel (iOS). Giao tiếp hai chiều này cho phép native gửi sự kiện hoặc yêu cầu thông tin từ code Dart, hữu ích cho các callback hoặc thông báo hệ thống.

### #554. Dart FFI (Foreign Function Interface) là gì?
**Mức độ:** `Senior`

Dart FFI là một tính năng cho phép gọi trực tiếp các hàm thư viện native C/C++ từ Dart mà không cần đi qua Platform Channels. FFI mang lại hiệu năng vượt trội vì nó tránh việc tuần tự hóa thông điệp và đi qua main thread. Nó lý tưởng cho các thao tác nặng về tính toán, tích hợp các thư viện C có sẵn hoặc các trường hợp cần độ trễ tối thiểu.

### #555. Ưu điểm chính của FFI so với Platform Channels truyền thống là gì?
**Mức độ:** `Senior`

Ưu điểm chính của FFI là hiệu năng đồng bộ mà không có chi phí tuần tự hóa. Platform Channels là bất đồng bộ và cần tuần tự hóa/giải tuần tự hóa dữ liệu qua main thread. FFI cho phép các lệnh gọi đồng bộ trực tiếp tới bộ nhớ chia sẻ, loại bỏ độ trễ giao tiếp. Điều này mang lại lợi ích đáng kể cho các thao tác thường xuyên hoặc xử lý lượng dữ liệu lớn.

### #556. Làm thế nào để cấu trúc một plugin Flutter sử dụng Platform Channels?
**Mức độ:** `Senior`

Một plugin Flutter federated bao gồm nhiều package: package chính (API Dart), package giao diện nền tảng (_platform_interface) định nghĩa hợp đồng, và các package triển khai theo từng nền tảng (_android, _ios, _web). Cấu trúc này cho phép triển khai độc lập theo từng nền tảng và giúp dễ bảo trì. Code native của Android nằm trong android/src và iOS nằm trong ios/Classes.

### #557. Làm thế nào để kiểm thử đơn vị cho code sử dụng Platform Channels?
**Mức độ:** `Senior`

Để kiểm thử code dùng Platform Channels, hãy dùng TestDefaultBinaryMessengerBinding để chặn bắt và mô phỏng phản hồi của channel. Method setMockMethodCallHandler cho phép định nghĩa các phản hồi giả lập cho mỗi lệnh gọi method. Ngoài ra, việc trừu tượng hóa truy cập channel sau một giao diện cho phép tiêm một mock vào các bài test mà không phụ thuộc vào framework test của Flutter.

### #558. Làm thế nào để quản lý vòng đời của một EventChannel trên Android?
**Mức độ:** `Senior`

Ở phía Android, hãy triển khai EventChannel.StreamHandler với onListen (được gọi khi Dart đăng ký, nhận EventSink để phát) và onCancel (được gọi khi hủy đăng ký, để dọn dẹp). Lưu EventSink vào một biến thể hiện để phát các sự kiện sau đó. Quản lý tài nguyên đúng cách trong onCancel để tránh rò rỉ bộ nhớ, đặc biệt là hủy các listener hoặc giải phóng các cảm biến.

### #559. Pigeon là gì và nó giải quyết vấn đề gì?
**Mức độ:** `Senior`

Pigeon là một công cụ chính thức của Flutter, tự động sinh code boilerplate cho Platform Channels từ một định nghĩa giao diện Dart. Nó loại bỏ các lỗi định kiểu giữa Dart và code native bằng cách sinh code type-safe cho Android (Java/Kotlin) và iOS (Objective-C/Swift). Pigeon đảm bảo tính nhất quán của chữ ký method và kiểu dữ liệu trên các nền tảng.

### #560. Làm thế nào để truy cập FlutterEngine nhằm cấu hình Platform Channels trong một ứng dụng Android?
**Mức độ:** `Senior`

Trong một ứng dụng Android với FlutterActivity, ghi đè configureFlutterEngine(FlutterEngine) để truy cập FlutterEngine. Việc đăng ký channel được thực hiện qua flutterEngine.dartExecutor.binaryMessenger. Với FlutterFragment, dùng cách tiếp cận tương tự. Với một FlutterEngine được làm nóng trước hoặc tùy chỉnh, hãy cấu hình nó trước khi gắn vào Activity và giữ một tham chiếu để đăng ký channel.

### #561. Thực hành tốt nhất để xử lý các thao tác dài trong một MethodCallHandler ở phía native là gì?
**Mức độ:** `Senior`

Các thao tác dài phải được chuyển sang background thread để tránh chặn main thread. Trên Android, dùng Kotlin coroutines (withContext(Dispatchers.IO)) hoặc một ExecutorService. Trên iOS, dùng DispatchQueue.global(). Kết quả phải được trả về trên main thread qua result.success() vì Flutter Engine chờ phản hồi trên thread này. Không bao giờ gọi result nhiều lần.
