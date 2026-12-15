# 17. Push Notifications

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#332** (`Mid-level`) — Sự khác biệt cơ bản giữa push notification và thông báo cục bộ là gì?
- **#333** (`Mid-level`) — Firebase Cloud Messaging (FCM) là gì?
- **#334** (`Mid-level`) — APNs (Apple Push Notification service) là gì?
- **#335** (`Mid-level`) — Thư viện nào được khuyến nghị để triển khai push notification với Firebase trong React Native?
- **#336** (`Mid-level`) — FCM token (device token) là gì và được dùng để làm gì?
- **#337** (`Mid-level`) — Làm thế nào để lấy FCM token trong ứng dụng React Native bằng @react-native-firebase/messaging?
- **#338** (`Mid-level`) — Cần yêu cầu quyền nào trên iOS trước khi có thể nhận push notification?
- **#339** (`Mid-level`) — Sự khác biệt giữa các loại tin nhắn FCM 'notification' và 'data' là gì?
- **#340** (`Mid-level`) — Làm thế nào để lắng nghe các thông báo nhận được khi ứng dụng ở foreground?
- **#341** (`Mid-level`) — Làm thế nào để xử lý các thông báo nhận được khi ứng dụng ở nền hoặc đã bị tắt?
- **#342** (`Mid-level`) — FCM Topics là gì và được dùng để làm gì?
- **#343** (`Mid-level`) — Thư viện nào cho phép hiển thị thông báo cục bộ với khả năng kiểm soát nâng cao trong React Native?
- **#344** (`Mid-level`) — Notification Channel trên Android là gì và tại sao nó bắt buộc kể từ Android 8?
- **#345** (`Mid-level`) — Làm thế nào để phát hiện ứng dụng được mở bằng cách nhấp vào một thông báo?
- **#346** (`Mid-level`) — Tệp cấu hình iOS nào cần thiết để bật push notification với APNs?
- **#347** (`Mid-level`) — Làm thế nào để lên lịch một thông báo cục bộ để hiển thị vào ngày và giờ cụ thể?
- **#348** (`Mid-level`) — Đâu là cách thực hành tốt nhất để xử lý việc làm mới FCM token?
- **#349** (`Mid-level`) — Làm thế nào để kiểm thử push notification khi phát triển trên trình giả lập iOS?

---

## Câu hỏi & Câu trả lời nhanh

### #332. Sự khác biệt cơ bản giữa push notification và thông báo cục bộ là gì?
**Mức độ:** `Mid-level`

Push notification được gửi từ máy chủ từ xa thông qua các dịch vụ như FCM hoặc APNs, trong khi thông báo cục bộ được tạo trực tiếp bởi ứng dụng trên thiết bị mà không cần kết nối mạng. Thông báo cục bộ hữu ích cho lời nhắc, báo thức hoặc các sự kiện được lên lịch cục bộ.

### #333. Firebase Cloud Messaging (FCM) là gì?
**Mức độ:** `Mid-level`

FCM là dịch vụ của Google để gửi push notification miễn phí trên Android và iOS. Nó thay thế Google Cloud Messaging (GCM) cũ và cho phép gửi tin nhắn đến từng thiết bị, nhóm hoặc topic. FCM tự động xử lý kết nối và việc gửi tin nhắn.

### #334. APNs (Apple Push Notification service) là gì?
**Mức độ:** `Mid-level`

APNs là dịch vụ chính thức của Apple để gửi push notification đến các thiết bị iOS, iPadOS, watchOS, tvOS và macOS. Không như FCM có thể nhắm trực tiếp đến iOS, các thông báo trên thiết bị Apple bắt buộc phải đi qua APNs. FCM sử dụng APNs ở phía sau để gửi thông báo trên iOS.

### #335. Thư viện nào được khuyến nghị để triển khai push notification với Firebase trong React Native?
**Mức độ:** `Mid-level`

@react-native-firebase/messaging là thư viện chính thức và toàn diện nhất để tích hợp FCM trong React Native. Nó là một phần của bộ react-native-firebase, cung cấp các module riêng cho từng dịch vụ Firebase. Cách tiếp cận theo dạng module này cho phép chỉ bao gồm các tính năng cần thiết.

### #336. FCM token (device token) là gì và được dùng để làm gì?
**Mức độ:** `Mid-level`

FCM token là một định danh duy nhất được tạo ra cho mỗi lần cài đặt ứng dụng trên một thiết bị. Nó cho phép máy chủ gửi thông báo đến một thiết bị cụ thể. Token này có thể thay đổi nếu người dùng gỡ và cài lại ứng dụng, hoặc nếu dữ liệu ứng dụng bị xóa. Việc lưu trữ nó ở phía máy chủ là điều thiết yếu.

### #337. Làm thế nào để lấy FCM token trong ứng dụng React Native bằng @react-native-firebase/messaging?
**Mức độ:** `Mid-level`

Phương thức messaging().getToken() trả về một Promise chứa FCM token của thiết bị. Nên gọi phương thức này khi khởi động ứng dụng và lắng nghe các thay đổi token qua onTokenRefresh để giữ token luôn cập nhật trên máy chủ backend.

### #338. Cần yêu cầu quyền nào trên iOS trước khi có thể nhận push notification?
**Mức độ:** `Mid-level`

Trên iOS, bạn bắt buộc phải yêu cầu quyền rõ ràng từ người dùng trước khi gửi thông báo. Việc này được thực hiện qua messaging().requestPermission() trả về trạng thái cấp quyền. Android 12 trở về trước không cần quyền này, nhưng Android 13+ (API 33) yêu cầu POST_NOTIFICATIONS.

### #339. Sự khác biệt giữa các loại tin nhắn FCM 'notification' và 'data' là gì?
**Mức độ:** `Mid-level`

Tin nhắn 'notification' được hệ thống hiển thị tự động khi ứng dụng ở nền, trong khi tin nhắn 'data' luôn được ứng dụng xử lý và không tự động hiển thị gì cả. Để kiểm soát hoàn toàn việc hiển thị và hành vi, hãy dùng tin nhắn 'data-only' và xử lý hiển thị thủ công.

### #340. Làm thế nào để lắng nghe các thông báo nhận được khi ứng dụng ở foreground?
**Mức độ:** `Mid-level`

Phương thức messaging().onMessage() cho phép lắng nghe các tin nhắn FCM khi ứng dụng ở foreground. Mặc định, thông báo không tự động hiển thị ở foreground. Bạn cần dùng một thư viện như notifee hoặc react-native-push-notification để hiển thị thủ công một thông báo cục bộ.

### #341. Làm thế nào để xử lý các thông báo nhận được khi ứng dụng ở nền hoặc đã bị tắt?
**Mức độ:** `Mid-level`

Phương thức messaging().setBackgroundMessageHandler() phải được đăng ký ở cấp gốc của ứng dụng (index.js) để xử lý các tin nhắn nền. Hàm này chạy trong ngữ cảnh headless JS mà không có quyền truy cập giao diện. Nó phải trả về một Promise và tránh các thao tác kéo dài để không bị hệ thống chấm dứt.

### #342. FCM Topics là gì và được dùng để làm gì?
**Mức độ:** `Mid-level`

FCM Topics cho phép gửi thông báo đến một nhóm thiết bị đã đăng ký một chủ đề cụ thể mà không cần quản lý từng token riêng lẻ. Ví dụ, topic 'promo' cho các ưu đãi hoặc 'news' cho tin tức. Người dùng có thể đăng ký/hủy đăng ký qua messaging().subscribeToTopic() và unsubscribeFromTopic().

### #343. Thư viện nào cho phép hiển thị thông báo cục bộ với khả năng kiểm soát nâng cao trong React Native?
**Mức độ:** `Mid-level`

Notifee (trước đây là @notifee/react-native) là thư viện được khuyến nghị cho thông báo cục bộ với các tính năng nâng cao: channel Android, hành động tương tác, kiểu tùy chỉnh, scheduling. Nó được duy trì bởi nhóm Invertase (những người tạo ra react-native-firebase) và tích hợp hoàn hảo với FCM.

### #344. Notification Channel trên Android là gì và tại sao nó bắt buộc kể từ Android 8?
**Mức độ:** `Mid-level`

Notification Channels (API 26+) cho phép người dùng kiểm soát thông báo theo danh mục: bật/tắt, thay đổi âm thanh, rung hoặc mức độ quan trọng. Mỗi thông báo phải được liên kết với một channel. Nếu không có channel được định nghĩa, thông báo sẽ không hiển thị trên Android 8+. Chúng cải thiện trải nghiệm người dùng.

### #345. Làm thế nào để phát hiện ứng dụng được mở bằng cách nhấp vào một thông báo?
**Mức độ:** `Mid-level`

Phương thức messaging().getInitialNotification() trả về thông báo đã khởi chạy ứng dụng nếu ứng dụng đã bị đóng. Đối với các thông báo được nhấp khi ứng dụng ở nền, hãy dùng messaging().onNotificationOpenedApp(). Các phương thức này cho phép điều hướng đến màn hình phù hợp dựa trên nội dung thông báo.

### #346. Tệp cấu hình iOS nào cần thiết để bật push notification với APNs?
**Mức độ:** `Mid-level`

Đối với iOS, bạn cần bật capability 'Push Notifications' trong Xcode (tệp .entitlements) và cấu hình một chứng chỉ APNs hoặc khóa xác thực APNs (.p8) trong Firebase console. Tệp GoogleService-Info.plist cũng phải có. Nếu không có các cấu hình này, thông báo sẽ không hoạt động trên các thiết bị iOS.

### #347. Làm thế nào để lên lịch một thông báo cục bộ để hiển thị vào ngày và giờ cụ thể?
**Mức độ:** `Mid-level`

Với Notifee, hãy dùng notifee.createTriggerNotification() với một trigger loại TimestampTrigger chứa ngày mong muốn. Bạn cũng có thể dùng IntervalTrigger cho các thông báo lặp lại. Nhờ báo thức hệ thống, hệ thống tự động xử lý việc hiển thị ngay cả khi ứng dụng đã đóng.

### #348. Đâu là cách thực hành tốt nhất để xử lý việc làm mới FCM token?
**Mức độ:** `Mid-level`

FCM token có thể thay đổi trong nhiều trường hợp: cài đặt lại, khôi phục trên thiết bị mới, xóa dữ liệu. Bạn phải lắng nghe messaging().onTokenRefresh() và cập nhật token trên máy chủ backend mỗi khi có thay đổi. Nếu không cập nhật, thông báo sẽ không còn được gửi đến người dùng.

### #349. Làm thế nào để kiểm thử push notification khi phát triển trên trình giả lập iOS?
**Mức độ:** `Mid-level`

Kể từ Xcode 11.4, bạn có thể kiểm thử push trên trình giả lập iOS bằng cách kéo một tệp .apns vào trình giả lập hoặc qua lệnh xcrun simctl push. Để kiểm thử đầy đủ với FCM, vẫn cần một thiết bị thật. Trên Android, trình giả lập có Google Play Services cho phép kiểm thử FCM trực tiếp.
