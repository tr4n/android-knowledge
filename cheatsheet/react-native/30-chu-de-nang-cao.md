# 30. Chủ đề nâng cao

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#594** (`Senior`) — Lợi ích chính của code splitting trong một ứng dụng React Native là gì?
- **#595** (`Senior`) — Làm thế nào để triển khai lazy loading một component với React.lazy trong React Native?
- **#596** (`Senior`) — Worklet trong ngữ cảnh React Native Reanimated là gì?
- **#597** (`Senior`) — Trong React Native, ứng dụng chạy trên những thread chính nào?
- **#598** (`Senior`) — Sự khác biệt giữa useSharedValue và useState cho hoạt ảnh với Reanimated là gì?
- **#599** (`Senior`) — Làm thế nào để tạo một custom native view trong React Native cho iOS (Swift/Objective-C)?
- **#600** (`Senior`) — Tại sao multi-threading lại quan trọng đối với các thao tác nặng trong React Native?
- **#601** (`Senior`) — Chỉ thị nào đánh dấu một hàm là worklet trong React Native Reanimated?
- **#602** (`Senior`) — Làm thế nào để giao tiếp giữa thread JavaScript và một worklet trong Reanimated?
- **#603** (`Senior`) — Hạn chế chính của React.lazy trong React Native so với web là gì?
- **#604** (`Senior`) — Công cụ nào cho phép code splitting thực sự với các chunk riêng biệt trong React Native?
- **#605** (`Senior`) — Làm thế nào để tạo một custom native view cho Android trong React Native?
- **#606** (`Senior`) — useAnimatedStyle trong Reanimated là gì và khi nào nên dùng?
- **#607** (`Senior`) — Làm thế nào để triển khai lazy loading các route với React Navigation?
- **#608** (`Senior`) — JSI là gì và tại sao nó quan trọng đối với custom native view?
- **#609** (`Senior`) — Sự khác biệt giữa withTiming và withSpring trong Reanimated là gì?
- **#610** (`Senior`) — Làm thế nào để thực hiện các phép tính nặng mà không chặn thread JavaScript trong React Native?
- **#611** (`Senior`) — Sự khác biệt giữa requireNativeComponent và UIManager.getViewManagerConfig là gì?
- **#612** (`Senior`) — Làm thế nào để tối ưu hóa quá trình tải ban đầu của một ứng dụng React Native lớn?
- **#613** (`Senior`) — Làm thế nào để truyền sự kiện từ một custom native view sang JavaScript?
- **#614** (`Senior`) — useDerivedValue trong Reanimated là gì và khi nào nên dùng?
- **#615** (`Senior`) — Làm thế nào để triển khai một Fabric component (custom native view) trong kiến trúc mới của React Native?

---

## Câu hỏi & Câu trả lời nhanh

### #594. Lợi ích chính của code splitting trong một ứng dụng React Native là gì?
**Mức độ:** `Senior`

Code splitting giảm kích thước bundle ban đầu bằng cách chỉ tải mã cần thiết khi khởi động. Các module khác được tải theo nhu cầu, giúp cải thiện đáng kể thời gian khởi chạy ứng dụng. Điều này đặc biệt có lợi cho các ứng dụng lớn với nhiều tính năng.

### #595. Làm thế nào để triển khai lazy loading một component với React.lazy trong React Native?
**Mức độ:** `Senior`

React.lazy cho phép tải động một component bằng cách bọc nó với một hàm trả về một dynamic import. Sau đó component phải được bọc trong Suspense với một fallback để xử lý trạng thái tải. Cách tiếp cận này trì hoãn việc tải các component nặng cho đến khi chúng thực sự cần thiết.

### #596. Worklet trong ngữ cảnh React Native Reanimated là gì?
**Mức độ:** `Senior`

Worklet là một hàm JavaScript được thực thi trên thread UI native thay vì thread JavaScript chính. Điều này cho phép các hoạt ảnh mượt mà ở 60fps vì các phép tính hoạt ảnh không bị chặn bởi các thao tác JavaScript khác. Worklet được xác định bằng chỉ thị 'worklet' ở đầu hàm.

### #597. Trong React Native, ứng dụng chạy trên những thread chính nào?
**Mức độ:** `Senior`

React Native sử dụng ba thread chính: thread JavaScript thực thi mã React và logic nghiệp vụ, thread UI native xử lý render và tương tác người dùng, và thread Shadow tính toán layout Flexbox. Kiến trúc này cho phép tách biệt các mối quan tâm và ngăn chặn việc chặn thread UI.

### #598. Sự khác biệt giữa useSharedValue và useState cho hoạt ảnh với Reanimated là gì?
**Mức độ:** `Senior`

useSharedValue tạo ra một giá trị được chia sẻ giữa thread JavaScript và thread UI, cho phép hoạt ảnh đồng bộ mà không cần đi qua bridge. useState kích hoạt một lần re-render React sau mỗi thay đổi, đi qua bridge bất đồng bộ và gây giật. Do đó, useSharedValue là thiết yếu cho hoạt ảnh mượt mà.

### #599. Làm thế nào để tạo một custom native view trong React Native cho iOS (Swift/Objective-C)?
**Mức độ:** `Senior`

Để tạo một custom native view trên iOS, hãy tạo một lớp UIView native, rồi một ViewManager kế thừa từ RCTViewManager. ViewManager expose các thuộc tính qua RCT_EXPORT_VIEW_PROPERTY và được đăng ký bằng RCT_EXPORT_MODULE. Ở phía JavaScript, requireNativeComponent cho phép sử dụng view như một component React.

### #600. Tại sao multi-threading lại quan trọng đối với các thao tác nặng trong React Native?
**Mức độ:** `Senior`

Thread JavaScript của React Native là đơn luồng. Các thao tác nặng như xử lý ảnh hoặc tính toán phức tạp sẽ chặn thread này, gây đơ giao diện người dùng. Chuyển các thao tác này sang thread native hoặc worker giúp duy trì UI phản hồi nhanh và mượt mà.

### #601. Chỉ thị nào đánh dấu một hàm là worklet trong React Native Reanimated?
**Mức độ:** `Senior`

Chỉ thị 'worklet' đặt ở đầu thân hàm yêu cầu trình biên dịch Reanimated chuyển đổi hàm này để nó có thể chạy trên thread UI. Không có chỉ thị này, hàm vẫn nằm trên thread JavaScript và không hưởng lợi từ ưu điểm hiệu năng của worklet.

### #602. Làm thế nào để giao tiếp giữa thread JavaScript và một worklet trong Reanimated?
**Mức độ:** `Senior`

Hàm runOnJS cho phép thực thi một hàm JavaScript từ một worklet trên thread UI. Ngược lại, runOnUI cho phép thực thi một worklet từ thread JavaScript. Các hàm này xử lý việc serialize các đối số và giao tiếp giữa các thread một cách trong suốt.

### #603. Hạn chế chính của React.lazy trong React Native so với web là gì?
**Mức độ:** `Senior`

Không giống như web, nơi code splitting tạo ra các chunk riêng được tải theo nhu cầu, React Native gói toàn bộ mã JavaScript vào một tệp duy nhất khi build. React.lazy cải thiện thời gian parsing ban đầu nhưng không giảm tổng kích thước bundle được tải xuống. Để code splitting thực sự, cần các giải pháp như Re.Pack hoặc Metro inline requires.

### #604. Công cụ nào cho phép code splitting thực sự với các chunk riêng biệt trong React Native?
**Mức độ:** `Senior`

Re.Pack (trước đây là Haul) là một bundler thay thế cho Metro, hỗ trợ code splitting với việc tạo các chunk riêng được tải theo nhu cầu, giống như webpack làm cho web. Nó giảm đáng kể kích thước bundle ban đầu trong các ứng dụng lớn.

### #605. Làm thế nào để tạo một custom native view cho Android trong React Native?
**Mức độ:** `Senior`

Trên Android, hãy tạo một lớp View native bằng Java hoặc Kotlin, rồi một ViewManager kế thừa từ SimpleViewManager. ViewManager expose các thuộc tính qua @ReactProp và được đăng ký trong một ReactPackage được thêm vào getPackages() của MainApplication. Ở phía JS, requireNativeComponent cho phép sử dụng view.

### #606. useAnimatedStyle trong Reanimated là gì và khi nào nên dùng?
**Mức độ:** `Senior`

useAnimatedStyle là một hook trả về một style hoạt ảnh được tính toán trên thread UI. Nó nhận một hàm worklet tính toán style dựa trên shared values và trả về một đối tượng style. Style này được áp dụng mà không cần đi qua thread JavaScript, cho phép hoạt ảnh mượt mà ngay cả trong các thao tác JS nặng.

### #607. Làm thế nào để triển khai lazy loading các route với React Navigation?
**Mức độ:** `Senior`

React Navigation hỗ trợ lazy loading một cách tự nhiên. Theo mặc định, các màn hình chỉ được render ở lần truy cập đầu tiên. Prop lazy trên Tab.Navigator kiểm soát hành vi này. Để kiểm soát tinh tế hơn, dùng React.lazy với Suspense cho các component màn hình sẽ trì hoãn việc tải chúng cho đến khi điều hướng xảy ra.

### #608. JSI là gì và tại sao nó quan trọng đối với custom native view?
**Mức độ:** `Senior`

JSI (JavaScript Interface) là một API C++ cho phép JavaScript gọi trực tiếp mã native mà không cần đi qua bridge JSON bất đồng bộ. Đối với custom native view, JSI cho phép giao tiếp đồng bộ giữa JS và native, giảm độ trễ và cải thiện đáng kể hiệu năng tương tác và hoạt ảnh.

### #609. Sự khác biệt giữa withTiming và withSpring trong Reanimated là gì?
**Mức độ:** `Senior`

withTiming tạo một hoạt ảnh dựa trên thời gian với thời lượng cố định và đường cong easing có thể cấu hình. withSpring mô phỏng vật lý lò xo với các tham số khối lượng, độ cứng và giảm chấn, tạo ra các hoạt ảnh tự nhiên hơn có thời lượng thay đổi theo điều kiện ban đầu.

### #610. Làm thế nào để thực hiện các phép tính nặng mà không chặn thread JavaScript trong React Native?
**Mức độ:** `Senior`

Có nhiều cách tiếp cận: tạo một native module thực thi các phép tính trên thread native, dùng react-native-workers cho Web Workers, hoặc triển khai một Turbo Module với JSI cho các lệnh gọi đồng bộ hiệu năng cao. InteractionManager.runAfterInteractions cũng cho phép trì hoãn các phép tính sau các hoạt ảnh.

### #611. Sự khác biệt giữa requireNativeComponent và UIManager.getViewManagerConfig là gì?
**Mức độ:** `Senior`

requireNativeComponent tạo một component React có thể dùng trực tiếp trong JSX, tự động xử lý việc ánh xạ props sang native. UIManager.getViewManagerConfig trả về cấu hình thô của ViewManager native (lệnh, props khả dụng) và hữu ích cho việc introspection hoặc gọi lệnh native trực tiếp.

### #612. Làm thế nào để tối ưu hóa quá trình tải ban đầu của một ứng dụng React Native lớn?
**Mức độ:** `Senior`

Kết hợp nhiều kỹ thuật sẽ hiệu quả: dùng Hermes để parsing bytecode nhanh hơn, triển khai lazy loading các màn hình không quan trọng với React.lazy, trì hoãn khởi tạo các dịch vụ không thiết yếu với InteractionManager, và tối ưu hóa các import để tránh tải các module không dùng khi khởi động.

### #613. Làm thế nào để truyền sự kiện từ một custom native view sang JavaScript?
**Mức độ:** `Senior`

Trên iOS, dùng RCTDirectEventBlock hoặc RCTBubblingEventBlock trong ViewManager để khai báo các sự kiện. Trên Android, dùng ReactContext.getJSModule(RCTEventEmitter.class).receiveEvent() để gửi sự kiện. Ở phía JS, các sự kiện được nhận qua các props như onEventName trên component native.

### #614. useDerivedValue trong Reanimated là gì và khi nào nên dùng?
**Mức độ:** `Senior`

useDerivedValue tạo một shared value được tính tự động từ các shared values khác. Không giống useAnimatedStyle trả về một style, useDerivedValue trả về một giá trị thô có thể dùng trong các phép tính hoặc hoạt ảnh khác. Nó hữu ích để tạo chuỗi các giá trị phụ thuộc như các phép nội suy phức tạp.

### #615. Làm thế nào để triển khai một Fabric component (custom native view) trong kiến trúc mới của React Native?
**Mức độ:** `Senior`

Trong kiến trúc mới, một Fabric component yêu cầu: một đặc tả JavaScript với codegenNativeComponent, một ComponentDescriptor C++ cho layout, và một triển khai native (ShadowNode). Codegen tự động tạo binding từ spec JS. Cách tiếp cận này mang lại render đồng bộ và hiệu năng được cải thiện so với các ViewManager truyền thống.
