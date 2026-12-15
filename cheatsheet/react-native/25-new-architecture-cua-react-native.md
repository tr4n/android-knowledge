# 25. New Architecture của React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#492** (`Senior`) — New Architecture của React Native là gì?
- **#493** (`Senior`) — JSI (JavaScript Interface) trong New Architecture là gì?
- **#494** (`Senior`) — Fabric trong New Architecture là gì?
- **#495** (`Senior`) — Turbo Modules trong New Architecture là gì?
- **#496** (`Senior`) — Codegen trong New Architecture là gì?
- **#497** (`Senior`) — Vấn đề chính của bridge trong kiến trúc React Native cũ là gì?
- **#498** (`Senior`) — Làm thế nào để bật New Architecture trong một ứng dụng React Native?
- **#499** (`Senior`) — Lợi ích chính của lazy loading trong Turbo Modules là gì?
- **#500** (`Senior`) — Cần loại file nào để định nghĩa một Turbo Module?
- **#501** (`Senior`) — Fabric cải thiện việc render component như thế nào so với kiến trúc cũ?
- **#502** (`Senior`) — Sự khác biệt giữa Host Objects và Host Functions trong JSI là gì?
- **#503** (`Senior`) — Làm thế nào để tạo một Fabric Component (component native mới)?
- **#504** (`Senior`) — Vai trò của TurboModuleRegistry trong New Architecture là gì?
- **#505** (`Senior`) — ShadowNode trong Fabric là gì?
- **#506** (`Senior`) — Làm thế nào để kiểm tra một thư viện bên thứ ba có tương thích với New Architecture hay không?
- **#507** (`Senior`) — Chế độ tương tác (interop layer) trong New Architecture là gì?
- **#508** (`Senior`) — Các sự kiện được xử lý khác biệt như thế nào trong Fabric so với kiến trúc cũ?
- **#509** (`Senior`) — Vai trò của Yoga trong New Architecture là gì?
- **#510** (`Senior`) — Làm thế nào để di chuyển một Native Module hiện có sang Turbo Module?
- **#511** (`Senior`) — Mối quan hệ giữa Hermes và New Architecture là gì?
- **#512** (`Senior`) — Codegen hỗ trợ những kiểu dữ liệu nào cho Turbo Modules?
- **#513** (`Senior`) — Concurrent rendering của React 18 tương tác với Fabric như thế nào?
- **#514** (`Senior`) — Những thách thức chính khi di chuyển sang New Architecture là gì?
- **#515** (`Senior`) — Có thể mong đợi những cải thiện hiệu năng nào từ New Architecture?

---

## Câu hỏi & Câu trả lời nhanh

### #492. New Architecture của React Native là gì?
**Mức độ:** `Senior`

New Architecture là một cuộc đại tu lớn của React Native được giới thiệu nhằm cải thiện hiệu năng và giao tiếp giữa JavaScript và mã native. Nó bao gồm ba thành phần chính: Fabric (hệ thống rendering mới), Turbo Modules (thay thế cho Native Modules) và JSI (JavaScript Interface) cho phép giao tiếp đồng bộ và trực tiếp giữa JS và native mà không cần thông qua bridge bất đồng bộ.

### #493. JSI (JavaScript Interface) trong New Architecture là gì?
**Mức độ:** `Senior`

JSI là một lớp trừu tượng nhẹ cho phép mã JavaScript tương tác trực tiếp với các đối tượng C++ mà không cần thông qua bridge JSON bất đồng bộ của kiến trúc cũ. Điều này cho phép các lời gọi đồng bộ, hiệu năng tốt hơn và khả năng phơi bày các hàm C++ trực tiếp tới runtime JavaScript. JSI là nền tảng để xây dựng Fabric và Turbo Modules.

### #494. Fabric trong New Architecture là gì?
**Mức độ:** `Senior`

Fabric là hệ thống rendering mới của React Native thay thế UIManager cũ. Nó sử dụng JSI để giao tiếp đồng bộ với thread UI native, cho phép concurrent rendering và cập nhật theo độ ưu tiên. Fabric cũng cho phép rendering phía native hiệu quả hơn, giảm số lần layout pass và hỗ trợ các tính năng mới như Suspense và transition của React 18+.

### #495. Turbo Modules trong New Architecture là gì?
**Mức độ:** `Senior`

Turbo Modules là sự kế thừa của Native Modules trong New Architecture. Chúng sử dụng JSI để cho phép gọi đồng bộ tới mã native, lazy loading các module và tự động tạo kiểu thông qua Codegen. Không như Native Modules cũ vốn tải tất cả module khi khởi động, Turbo Modules chỉ được tải khi sử dụng, giúp cải thiện thời gian khởi động.

### #496. Codegen trong New Architecture là gì?
**Mức độ:** `Senior`

Codegen là một công cụ tạo mã tự động tạo ra mã native có kiểu (Objective-C++, Java/Kotlin) từ các đặc tả JavaScript/TypeScript. Nó sử dụng các file spec (NativeMyModule.js) để tạo các interface native type-safe, loại bỏ lỗi kiểu tại ranh giới JS-native và cải thiện hiệu năng bằng cách tránh việc kiểm tra kiểu động lúc runtime.

### #497. Vấn đề chính của bridge trong kiến trúc React Native cũ là gì?
**Mức độ:** `Senior`

Bridge của kiến trúc cũ là bất đồng bộ và tuần tự hóa toàn bộ dữ liệu thành JSON để giao tiếp giữa JavaScript và mã native. Việc tuần tự hóa/giải tuần tự hóa liên tục này tạo ra nút thắt cổ chai, đặc biệt với các thao tác thường xuyên như hoạt ảnh hoặc cử chỉ. Ngoài ra, tính bất đồng bộ khiến không thể thực hiện các thao tác đồng bộ cần thiết cho một số tương tác UI mượt mà.

### #498. Làm thế nào để bật New Architecture trong một ứng dụng React Native?
**Mức độ:** `Senior`

Để bật New Architecture, bạn cần sửa đổi các file cấu hình native. Trên iOS, đặt RCT_NEW_ARCH_ENABLED=1 trong Podfile và chạy lại pod install. Trên Android, đặt newArchEnabled=true trong gradle.properties. Bắt đầu từ React Native 0.76, New Architecture được bật mặc định cho các dự án mới, khiến các bước thủ công này trở nên không cần thiết đối với ứng dụng mới.

### #499. Lợi ích chính của lazy loading trong Turbo Modules là gì?
**Mức độ:** `Senior`

Lazy loading của Turbo Modules cải thiện đáng kể thời gian khởi động của ứng dụng. Trong kiến trúc cũ, tất cả Native Modules đều được khởi tạo khi khởi chạy, kể cả những module không bao giờ được dùng. Với Turbo Modules, mỗi module chỉ được tải và khởi tạo trong lần gọi đầu tiên, giảm mức tiêu thụ bộ nhớ ban đầu và tăng tốc Time To Interactive (TTI).

### #500. Cần loại file nào để định nghĩa một Turbo Module?
**Mức độ:** `Senior`

Một Turbo Module yêu cầu một file đặc tả (spec file) có tên NativeMyModule.js hoặc NativeMyModule.ts. File này sử dụng TurboModuleRegistry và định nghĩa interface của module bằng Flow hoặc TypeScript. Sau đó Codegen dùng file này để tự động tạo mã native tương ứng (Objective-C++ cho iOS, Java/Kotlin cho Android), đảm bảo tính nhất quán về kiểu giữa JS và native.

### #501. Fabric cải thiện việc render component như thế nào so với kiến trúc cũ?
**Mức độ:** `Senior`

Fabric cải thiện việc render bằng cách cho phép giao tiếp đồng bộ với thread UI thông qua JSI, loại bỏ độ trễ của bridge bất đồng bộ. Nó hỗ trợ concurrent rendering của React 18+, cho phép ngắt và tiếp tục việc render dựa trên độ ưu tiên. Fabric cũng giảm số lần layout pass bằng cách tính toán phép đo ở phía native và cho phép cập nhật UI phản hồi nhanh hơn nhờ truy cập trực tiếp vào các view native.

### #502. Sự khác biệt giữa Host Objects và Host Functions trong JSI là gì?
**Mức độ:** `Senior`

Host Functions là các hàm C++ được phơi bày trực tiếp tới runtime JavaScript thông qua JSI, có thể gọi như các hàm JS thông thường. Host Objects là các đối tượng C++ phức tạp hơn có thể có thuộc tính và phương thức, cho phép tạo các API phong phú hơn. Host Objects có thể chứa nhiều Host Functions và duy trì state nội bộ, cung cấp một sự trừu tượng mạnh mẽ hơn cho các module native.

### #503. Làm thế nào để tạo một Fabric Component (component native mới)?
**Mức độ:** `Senior`

Để tạo một Fabric Component, bạn cần định nghĩa một file spec JavaScript với codegenNativeComponent, triển khai mã native tương ứng (ComponentDescriptor và ShadowNode trong C++), và tạo các ViewManager riêng cho từng nền tảng. Codegen tự động tạo một phần boilerplate. Component phải kế thừa các class Fabric phù hợp và triển khai các phương thức đo lường và render.

### #504. Vai trò của TurboModuleRegistry trong New Architecture là gì?
**Mức độ:** `Senior`

TurboModuleRegistry là API JavaScript để truy cập các Turbo Modules. Phương thức getEnforcing trả về module và ném lỗi nếu không khả dụng, trong khi get trả về null. Registry quản lý lazy loading bằng cách chỉ tải các module trong lần gọi đầu tiên tới getEnforcing. Nó cũng duy trì một cache các module đã tải để tránh khởi tạo nhiều lần.

### #505. ShadowNode trong Fabric là gì?
**Mức độ:** `Senior`

ShadowNode là một biểu diễn C++ nhẹ của một component React trong cây render của Fabric. Nó lưu trữ props, state cục bộ và thông tin layout (được Yoga tính toán). Các ShadowNode tạo thành một cây phản chiếu của cây React, cho phép Fabric tính toán layout và phát hiện thay đổi một cách hiệu quả trước khi lan truyền các cập nhật tới các view native thực tế.

### #506. Làm thế nào để kiểm tra một thư viện bên thứ ba có tương thích với New Architecture hay không?
**Mức độ:** `Senior`

Để kiểm tra tính tương thích, hãy tham khảo React Native Directory (reactnative.directory) liệt kê trạng thái New Architecture của từng thư viện. Đồng thời kiểm tra package.json của thư viện xem có các trường codegenConfig hoặc sự hiện diện của các file spec (Native*.js). Các thư viện thuần JS thường tương thích, trong khi các thư viện có mã native cần được cập nhật để hỗ trợ Turbo Modules và Fabric.

### #507. Chế độ tương tác (interop layer) trong New Architecture là gì?
**Mức độ:** `Senior`

Chế độ tương tác là một lớp tương thích cho phép các Native Modules và component cũ hoạt động với New Architecture mà không cần chỉnh sửa. Lớp này tự động bọc các module legacy để chúng có thể được gọi qua JSI. Điều này giúp việc di chuyển dần dần dễ dàng hơn bằng cách cho phép trộn lẫn mã cũ và mới, mặc dù hiệu năng không tối ưu đối với các module chưa được di chuyển.

### #508. Các sự kiện được xử lý khác biệt như thế nào trong Fabric so với kiến trúc cũ?
**Mức độ:** `Senior`

Trong Fabric, các sự kiện sử dụng hệ thống dispatch trực tiếp qua C++ thay vì đi qua bridge JSON. Sự kiện có thể đồng bộ hoặc bất đồng bộ tùy theo mức độ ưu tiên. Fabric cũng hỗ trợ batching sự kiện thông minh và cho phép các sự kiện có mức ưu tiên cao (như gestures) ngắt quá trình render đang diễn ra, cải thiện khả năng phản hồi của giao diện người dùng.

### #509. Vai trò của Yoga trong New Architecture là gì?
**Mức độ:** `Senior`

Yoga là engine layout đa nền tảng do Meta phát triển, triển khai Flexbox. Trong New Architecture, Yoga vẫn tiếp tục tính toán vị trí và kích thước của các component, nhưng tích hợp với Fabric trực tiếp hơn. Các phép tính layout giờ đây diễn ra đồng bộ ở phía C++, cho phép đo đạc chính xác hơn và render hiệu năng hơn mà không cần đi lại qua bridge.

### #510. Làm thế nào để di chuyển một Native Module hiện có sang Turbo Module?
**Mức độ:** `Senior`

Để di chuyển một Native Module sang Turbo Module, trước tiên hãy tạo một file spec TypeScript/Flow định nghĩa interface (NativeMyModule.ts). Sau đó cập nhật mã native để kế thừa các lớp Turbo Module phù hợp (TurboModule trên iOS, TurboReactPackage trên Android). Thêm codegenConfig vào package.json và chạy Codegen. Cuối cùng, cập nhật các import JavaScript để dùng TurboModuleRegistry thay vì NativeModules.

### #511. Mối quan hệ giữa Hermes và New Architecture là gì?
**Mức độ:** `Senior`

Hermes là engine JavaScript được tối ưu hóa cho React Native do Meta phát triển. Mặc dù Hermes và New Architecture là những cải tiến độc lập, chúng hoạt động đặc biệt tốt khi kết hợp. Hermes hỗ trợ JSI một cách native, cho phép giao tiếp hiệu quả với Turbo Modules và Fabric. Cả hai đều được bật mặc định trong React Native 0.76+ để đạt hiệu năng kết hợp tối ưu.

### #512. Codegen hỗ trợ những kiểu dữ liệu nào cho Turbo Modules?
**Mức độ:** `Senior`

Codegen hỗ trợ các kiểu nguyên thủy (string, number, boolean), các kiểu phức tạp (Object, Array), Promise cho bất đồng bộ, và callback. Nó cũng xử lý các kiểu nullable với hậu tố ? trong Flow hoặc | null trong TypeScript. Enum và discriminated union cũng được hỗ trợ. Codegen tự động tạo ra các chuyển đổi kiểu giữa JavaScript và mã native C++/Java/Kotlin/Objective-C++.

### #513. Concurrent rendering của React 18 tương tác với Fabric như thế nào?
**Mức độ:** `Senior`

Fabric được thiết kế để hỗ trợ concurrent rendering của React 18. Nó cho phép ngắt quá trình render các cây component có mức ưu tiên thấp để xử lý các cập nhật khẩn cấp (như input của người dùng). Fabric duy trì nhiều phiên bản của cây render song song và có thể chuyển đổi giữa chúng. Điều này kích hoạt các tính năng như Suspense, startTransition và các mức ưu tiên render trong React Native.

### #514. Những thách thức chính khi di chuyển sang New Architecture là gì?
**Mức độ:** `Senior`

Các thách thức chính bao gồm: khả năng tương thích của thư viện bên thứ ba (một số chưa hỗ trợ Turbo Modules/Fabric), nhu cầu viết lại các Native Modules tùy chỉnh thành Turbo Modules, đường cong học tập JSI và C++ đối với nhà phát triển, các lỗi tiềm ẩn trong các phiên bản đầu, và thời gian di chuyển đối với các codebase lớn. Interop layer giúp ích nhưng không đảm bảo hiệu năng tối ưu.

### #515. Có thể mong đợi những cải thiện hiệu năng nào từ New Architecture?
**Mức độ:** `Senior`

New Architecture mang lại nhiều lợi ích: thời gian khởi động giảm nhờ lazy loading của Turbo Modules (nhanh hơn tới 50%), tương tác UI mượt mà hơn nhờ giao tiếp đồng bộ JSI, khả năng phản hồi tốt hơn của animation và gesture mà không có độ trễ bridge, giảm bộ nhớ sử dụng nhờ loại bỏ serialize JSON, và hỗ trợ concurrent rendering cho các giao diện phản hồi nhanh hơn.
