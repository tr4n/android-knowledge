# 14. Native Modules & Bridge

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#274** (`Mid-level`) — Native module trong React Native là gì?
- **#275** (`Mid-level`) — Vai trò của bridge trong kiến trúc truyền thống của React Native là gì?
- **#276** (`Mid-level`) — Làm thế nào để cung cấp một phương thức native cho JavaScript trên iOS với kiến trúc cũ?
- **#277** (`Mid-level`) — Sử dụng annotation nào để cung cấp một phương thức native trên Android với kiến trúc cũ?
- **#278** (`Mid-level`) — JSI (JavaScript Interface) trong kiến trúc mới của React Native là gì?
- **#279** (`Mid-level`) — Turbo Module trong kiến trúc mới của React Native là gì?
- **#280** (`Mid-level`) — Làm thế nào để truy cập một native module từ mã JavaScript?
- **#281** (`Mid-level`) — Lợi ích chính của lazy loading trong Turbo Modules là gì?
- **#282** (`Mid-level`) — Làm thế nào để gửi một sự kiện từ một native module đến JavaScript?
- **#283** (`Mid-level`) — Vai trò của Codegen trong kiến trúc mới của React Native là gì?
- **#284** (`Mid-level`) — Làm thế nào để trả về một giá trị từ native module đến JavaScript với kiến trúc cũ?
- **#285** (`Mid-level`) — Tại sao các lời gọi đồng bộ có thể thực hiện với JSI nhưng không thể với bridge?
- **#286** (`Mid-level`) — Làm thế nào để tích hợp một SDK native của bên thứ ba (ví dụ: Firebase, Stripe) vào ứng dụng React Native?
- **#287** (`Mid-level`) — Sự khác biệt giữa native module và native UI component là gì?
- **#288** (`Mid-level`) — Làm thế nào để xử lý lỗi trong một native module với Promises?
- **#289** (`Mid-level`) — Vấn đề hiệu năng chính của bridge trong kiến trúc cũ là gì?
- **#290** (`Mid-level`) — Làm thế nào để tạo một Turbo Module tương thích với kiến trúc mới?
- **#291** (`Mid-level`) — Cần chỉ định tệp nào để định nghĩa interface của một Turbo Module?
- **#292** (`Mid-level`) — Làm thế nào để kiểm tra một thư viện bên thứ ba có hỗ trợ kiến trúc mới của React Native hay không?
- **#293** (`Mid-level`) — JSI mang lại lợi thế gì cho các thư viện animation như Reanimated?

---

## Câu hỏi & Câu trả lời nhanh

### #274. Native module trong React Native là gì?
**Mức độ:** `Mid-level`

Native module là một đoạn mã được viết bằng ngôn ngữ native (Objective-C/Swift cho iOS, Java/Kotlin cho Android) nhằm cung cấp các chức năng cho mã JavaScript. Điều này cho phép truy cập các API native không có sẵn trực tiếp trong React Native, chẳng hạn như cảm biến sinh trắc học hoặc Bluetooth.

### #275. Vai trò của bridge trong kiến trúc truyền thống của React Native là gì?
**Mức độ:** `Mid-level`

Bridge là cơ chế giao tiếp giữa thread JavaScript và các thread native trong kiến trúc truyền thống. Nó tuần tự hóa dữ liệu thành JSON để truyền bất đồng bộ giữa hai môi trường. Giao tiếp bất đồng bộ này có thể gây độ trễ cho các thao tác diễn ra thường xuyên.

### #276. Làm thế nào để cung cấp một phương thức native cho JavaScript trên iOS với kiến trúc cũ?
**Mức độ:** `Mid-level`

Trên iOS với kiến trúc cũ, bạn cần tạo một class kế thừa NSObject và triển khai protocol RCTBridgeModule. Macro RCT_EXPORT_MODULE() đăng ký module, còn RCT_EXPORT_METHOD() cung cấp từng phương thức cho JavaScript. Các macro này tạo ra mã bridging cần thiết.

### #277. Sử dụng annotation nào để cung cấp một phương thức native trên Android với kiến trúc cũ?
**Mức độ:** `Mid-level`

Trên Android với kiến trúc cũ, class phải kế thừa ReactContextBaseJavaModule và annotation @ReactMethod phải được đặt trên mỗi phương thức cần cung cấp cho JavaScript. Phương thức getName() trả về tên được sử dụng ở phía JavaScript để truy cập module.

### #278. JSI (JavaScript Interface) trong kiến trúc mới của React Native là gì?
**Mức độ:** `Mid-level`

JSI là một lớp trừu tượng cho phép mã C++ tương tác trực tiếp với engine JavaScript mà không cần đi qua bridge. Điều này loại bỏ việc tuần tự hóa JSON và cho phép các lời gọi đồng bộ, cải thiện đáng kể hiệu năng cho các thao tác thường xuyên như animation.

### #279. Turbo Module trong kiến trúc mới của React Native là gì?
**Mức độ:** `Mid-level`

Turbo Modules là thế hệ native modules mới sử dụng JSI để giao tiếp đồng bộ với JavaScript. Chúng hỗ trợ lazy loading (tải theo nhu cầu), sinh mã có kiểu thông qua Codegen, và mang lại hiệu năng tốt hơn so với các module truyền thống dựa trên bridge.

### #280. Làm thế nào để truy cập một native module từ mã JavaScript?
**Mức độ:** `Mid-level`

Các native modules có thể được truy cập thông qua NativeModules được import từ react-native. Tên sử dụng tương ứng với tên do getName() trả về trên Android hoặc được định nghĩa bởi RCT_EXPORT_MODULE() trên iOS. Sau đó bạn có thể gọi các phương thức được cung cấp như các phương thức JavaScript thông thường.

### #281. Lợi ích chính của lazy loading trong Turbo Modules là gì?
**Mức độ:** `Mid-level`

Lazy loading cho phép Turbo Modules chỉ được tải khi thực sự được sử dụng, chứ không phải khi khởi động ứng dụng. Điều này giảm đáng kể thời gian khởi động ban đầu, đặc biệt với các ứng dụng có nhiều module native mà một số không cần ngay lập tức.

### #282. Làm thế nào để gửi một sự kiện từ một native module đến JavaScript?
**Mức độ:** `Mid-level`

Để gửi sự kiện từ native đến JavaScript, sử dụng RCTEventEmitter trên iOS hoặc RCTDeviceEventEmitter trên Android. Ở phía JavaScript, bạn đăng ký các sự kiện qua NativeEventEmitter được tạo với module native. Điều này hữu ích cho các callback bất đồng bộ và thông báo sự kiện hệ thống.

### #283. Vai trò của Codegen trong kiến trúc mới của React Native là gì?
**Mức độ:** `Mid-level`

Codegen tự động sinh mã C++ có kiểu từ các đặc tả JavaScript/TypeScript. Điều này đảm bảo tính nhất quán về kiểu giữa JavaScript và mã native, loại bỏ lỗi kiểu lúc chạy, và cải thiện tự động hoàn thành của IDE. Mã được sinh ra đóng vai trò là interface giữa JSI và các triển khai native.

### #284. Làm thế nào để trả về một giá trị từ native module đến JavaScript với kiến trúc cũ?
**Mức độ:** `Mid-level`

Với kiến trúc cũ dựa trên bridge, các lời gọi là bất đồng bộ. Callbacks hoặc Promises được dùng để trả về giá trị. Trên iOS, dùng RCTPromiseResolveBlock/RCTPromiseRejectBlock, còn trên Android, dùng Promise làm tham số của phương thức được chú thích @ReactMethod.

### #285. Tại sao các lời gọi đồng bộ có thể thực hiện với JSI nhưng không thể với bridge?
**Mức độ:** `Mid-level`

Bridge sử dụng một hàng đợi thông điệp JSON bất đồng bộ giữa các thread riêng biệt, đòi hỏi giao tiếp không chặn. JSI cho phép mã C++ truy cập trực tiếp các đối tượng JavaScript trong bộ nhớ chia sẻ, loại bỏ việc tuần tự hóa và cho phép các lời gọi hàm trực tiếp và đồng bộ.

### #286. Làm thế nào để tích hợp một SDK native của bên thứ ba (ví dụ: Firebase, Stripe) vào ứng dụng React Native?
**Mức độ:** `Mid-level`

Việc tích hợp thường được thực hiện qua một thư viện wrapper React Native có sẵn (react-native-firebase, @stripe/stripe-react-native). Nếu không có, hãy tạo một native module tùy chỉnh bao bọc SDK. Với Expo, các config plugins có thể tự động hóa việc tích hợp native.

### #287. Sự khác biệt giữa native module và native UI component là gì?
**Mức độ:** `Mid-level`

Một native module cung cấp các chức năng và phương thức cho JavaScript (truy cập cảm biến, tính toán, v.v.) mà không render trực quan. Một native UI component (ViewManager) bao bọc một view native (ví dụ: MapView, VideoPlayer) để hiển thị nó trong cây React. Cả hai đều dùng bridge nhưng phục vụ các trường hợp sử dụng khác nhau.

### #288. Làm thế nào để xử lý lỗi trong một native module với Promises?
**Mức độ:** `Mid-level`

Để reject một Promise từ mã native, dùng RCTPromiseRejectBlock trên iOS với một mã lỗi, thông điệp và NSError tùy chọn. Trên Android, gọi promise.reject() với một mã, thông điệp và Throwable tùy chọn. Ở phía JavaScript, các lỗi này được bắt trong trình xử lý catch của Promise.

### #289. Vấn đề hiệu năng chính của bridge trong kiến trúc cũ là gì?
**Mức độ:** `Mid-level`

Bridge tuần tự hóa tất cả dữ liệu thành JSON cho mỗi lần giao tiếp giữa JavaScript và native. Việc tuần tự hóa/giải tuần tự hóa này tốn nhiều CPU, đặc biệt với các thao tác thường xuyên như animation hoặc cử chỉ. Đó là lý do JSI loại bỏ nút thắt cổ chai này bằng các lời gọi trực tiếp.

### #290. Làm thế nào để tạo một Turbo Module tương thích với kiến trúc mới?
**Mức độ:** `Mid-level`

Để tạo một Turbo Module, hãy định nghĩa một spec TypeScript/Flow mô tả interface của module, sau đó dùng Codegen để sinh mã C++ cho interface. Triển khai native kế thừa từ class được sinh ra và triển khai các phương thức đã định nghĩa. Module sau đó được đăng ký qua TurboModuleRegistry.

### #291. Cần chỉ định tệp nào để định nghĩa interface của một Turbo Module?
**Mức độ:** `Mid-level`

Interface của một Turbo Module được định nghĩa trong một tệp spec có tên Native[ModuleName].ts (hoặc .js với Flow). Tệp này khai báo các kiểu của phương thức và thuộc tính của module với TurboModuleRegistry. Codegen sử dụng tệp này để sinh mã C++ interface tương ứng.

### #292. Làm thế nào để kiểm tra một thư viện bên thứ ba có hỗ trợ kiến trúc mới của React Native hay không?
**Mức độ:** `Mid-level`

Kiểm tra tài liệu của thư viện, tệp package.json về sự hiện diện của codegenConfig, hoặc React Native Directory cho biết tính tương thích. Các thư viện tương thích thường cung cấp Turbo Modules và Fabric Components thay vì các module bridge cũ.

### #293. JSI mang lại lợi thế gì cho các thư viện animation như Reanimated?
**Mức độ:** `Mid-level`

JSI cho phép Reanimated chạy các animation trực tiếp trên thread UI native một cách đồng bộ, mà không cần đi qua bridge JavaScript. Các worklet (hàm animation) được biên dịch và thực thi bằng native, cho phép animation mượt mà ở 60/120 FPS ngay cả khi có các thao tác JavaScript nặng.
