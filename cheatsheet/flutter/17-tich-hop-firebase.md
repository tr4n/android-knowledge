# 17. Tích hợp Firebase

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#332** (`Mid-level`) — Nên sử dụng package nào để khởi tạo Firebase trong ứng dụng Flutter?
- **#333** (`Mid-level`) — Firebase.initializeApp() nên được gọi ở đâu trong ứng dụng Flutter?
- **#334** (`Mid-level`) — Phương thức Firebase Auth nào cho phép lắng nghe các thay đổi trạng thái xác thực theo thời gian thực?
- **#335** (`Mid-level`) — Làm thế nào để tạo người dùng mới với email và mật khẩu trong Firebase Auth?
- **#336** (`Mid-level`) — Sự khác biệt giữa authStateChanges() và idTokenChanges() trong Firebase Auth là gì?
- **#337** (`Mid-level`) — Làm thế nào để truy xuất một document cụ thể từ Firestore?
- **#338** (`Mid-level`) — Nên sử dụng phương thức nào để lắng nghe các thay đổi của collection Firestore theo thời gian thực?
- **#339** (`Mid-level`) — Sự khác biệt giữa set() và update() trong Firestore là gì?
- **#340** (`Mid-level`) — Làm thế nào để thực hiện một truy vấn Firestore với nhiều điều kiện lọc?
- **#341** (`Mid-level`) — Lợi thế chính của Firebase Cloud Messaging (FCM) so với thông báo cục bộ là gì?
- **#342** (`Mid-level`) — Làm thế nào để lấy token FCM của một thiết bị để gửi thông báo có mục tiêu?
- **#343** (`Mid-level`) — Nên sử dụng phương thức nào để xử lý các thông báo FCM nhận được khi ứng dụng đang ở foreground?
- **#344** (`Mid-level`) — Làm thế nào để cấu hình Firebase Analytics nhằm theo dõi một sự kiện tùy chỉnh?
- **#345** (`Mid-level`) — Vai trò chính của Firebase Crashlytics trong một ứng dụng Flutter là gì?
- **#346** (`Mid-level`) — Làm thế nào để ghi lại một lỗi không nghiêm trọng trong Crashlytics để theo dõi?
- **#347** (`Mid-level`) — Làm thế nào để sử dụng Firebase Remote Config nhằm lấy các giá trị cấu hình từ xa?
- **#348** (`Mid-level`) — Lợi thế chính của Remote Config đối với feature flag so với các biến hardcode là gì?
- **#349** (`Mid-level`) — Làm thế nào để cấu hình lưu trữ ngoại tuyến cho Firestore trong một ứng dụng Flutter?

---

## Câu hỏi & Câu trả lời nhanh

### #332. Nên sử dụng package nào để khởi tạo Firebase trong ứng dụng Flutter?
**Mức độ:** `Mid-level`

Package firebase_core là package nền tảng cần thiết để khởi tạo Firebase trong Flutter. Nó phải được thêm vào như một dependency và Firebase.initializeApp() phải được gọi trước khi sử dụng bất kỳ dịch vụ Firebase nào khác. Tất cả các package Firebase khác (firebase_auth, cloud_firestore, v.v.) đều phụ thuộc vào firebase_core.

### #333. Firebase.initializeApp() nên được gọi ở đâu trong ứng dụng Flutter?
**Mức độ:** `Mid-level`

Firebase.initializeApp() phải được gọi trong hàm main() trước runApp(), cùng với WidgetsFlutterBinding.ensureInitialized() để đảm bảo các binding của Flutter đã sẵn sàng. Việc khởi tạo bất đồng bộ này là cần thiết vì Firebase thực hiện các thao tác native yêu cầu framework Flutter được khởi tạo hoàn toàn.

### #334. Phương thức Firebase Auth nào cho phép lắng nghe các thay đổi trạng thái xác thực theo thời gian thực?
**Mức độ:** `Mid-level`

authStateChanges() trả về một Stream<User?> phát ra sự kiện mỗi khi trạng thái xác thực thay đổi (đăng nhập, đăng xuất, làm mới token). Đây là phương thức được khuyến nghị để xử lý trạng thái xác thực theo hướng phản ứng trong ứng dụng, cho phép cập nhật UI tự động.

### #335. Làm thế nào để tạo người dùng mới với email và mật khẩu trong Firebase Auth?
**Mức độ:** `Mid-level`

Phương thức createUserWithEmailAndPassword() của FirebaseAuth.instance tạo một tài khoản người dùng mới với email và mật khẩu được cung cấp. Nó trả về một UserCredential chứa thông tin người dùng đã tạo. Phương thức này ném ra một exception nếu email đã được sử dụng hoặc nếu mật khẩu không đáp ứng tiêu chí bảo mật.

### #336. Sự khác biệt giữa authStateChanges() và idTokenChanges() trong Firebase Auth là gì?
**Mức độ:** `Mid-level`

authStateChanges() chỉ phát ra trên các sự kiện đăng nhập và đăng xuất, trong khi idTokenChanges() cũng phát ra khi token ID được làm mới (khoảng mỗi giờ) hoặc khi custom claims thay đổi. idTokenChanges() hữu ích cho các ứng dụng yêu cầu quyền dựa trên claims theo thời gian thực.

### #337. Làm thế nào để truy xuất một document cụ thể từ Firestore?
**Mức độ:** `Mid-level`

Để truy xuất một document, hãy sử dụng FirebaseFirestore.instance.collection('collectionName').doc('documentId').get(). Phương thức này trả về một Future<DocumentSnapshot> chứa dữ liệu của document. Nên kiểm tra snapshot.exists trước khi truy cập dữ liệu để tránh lỗi nếu document không tồn tại.

### #338. Nên sử dụng phương thức nào để lắng nghe các thay đổi của collection Firestore theo thời gian thực?
**Mức độ:** `Mid-level`

Phương thức snapshots() trả về một Stream<QuerySnapshot> phát ra trên mỗi lần sửa đổi collection (thêm, sửa, xóa document). Kết hợp với StreamBuilder, nó cho phép tạo các giao diện phản ứng tự động cập nhật. Mỗi snapshot chứa danh sách các thay đổi thông qua docChanges.

### #339. Sự khác biệt giữa set() và update() trong Firestore là gì?
**Mức độ:** `Mid-level`

set() thay thế hoàn toàn document (hoặc tạo mới nếu chưa tồn tại), trong khi update() chỉ sửa đổi các field được chỉ định và thất bại nếu document không tồn tại. Để có hành vi kết hợp, set() chấp nhận tùy chọn SetOptions(merge: true) hợp nhất dữ liệu mà không ghi đè các field không được chỉ định.

### #340. Làm thế nào để thực hiện một truy vấn Firestore với nhiều điều kiện lọc?
**Mức độ:** `Mid-level`

Các truy vấn Firestore hỗ trợ chuỗi các phương thức where() để thêm nhiều điều kiện. Tuy nhiên, các truy vấn phức hợp với toán tử bất đẳng thức trên các field khác nhau yêu cầu một composite index. Đối với các truy vấn phức tạp, hãy tạo index qua Firebase console hoặc sử dụng liên kết được cung cấp trong thông báo lỗi.

### #341. Lợi thế chính của Firebase Cloud Messaging (FCM) so với thông báo cục bộ là gì?
**Mức độ:** `Mid-level`

FCM cho phép gửi thông báo đẩy từ một máy chủ từ xa đến các thiết bị, ngay cả khi ứng dụng đã đóng hoặc đang ở chế độ nền. Thông báo cục bộ chỉ được tạo bởi chính ứng dụng. FCM rất cần thiết cho các tin nhắn thời gian thực, cảnh báo tiếp thị và các bản cập nhật quan trọng được khởi tạo từ phía máy chủ.

### #342. Làm thế nào để lấy token FCM của một thiết bị để gửi thông báo có mục tiêu?
**Mức độ:** `Mid-level`

FirebaseMessaging.instance.getToken() trả về token FCM duy nhất của thiết bị. Token này phải được lưu ở phía server để gửi thông báo có mục tiêu. Token có thể thay đổi (cài đặt lại, xóa dữ liệu), vì vậy cần lắng nghe onTokenRefresh để cập nhật server với token mới.

### #343. Nên sử dụng phương thức nào để xử lý các thông báo FCM nhận được khi ứng dụng đang ở foreground?
**Mức độ:** `Mid-level`

FirebaseMessaging.onMessage trả về một Stream<RemoteMessage> phát ra khi nhận được thông báo trong khi ứng dụng đang ở foreground. Theo mặc định, thông báo không hiển thị tự động ở foreground trên Android, cần một package như flutter_local_notifications để hiển thị chúng.

### #344. Làm thế nào để cấu hình Firebase Analytics nhằm theo dõi một sự kiện tùy chỉnh?
**Mức độ:** `Mid-level`

FirebaseAnalytics.instance.logEvent() cho phép ghi lại các sự kiện tùy chỉnh với một tên và các tham số tùy chọn. Tên sự kiện phải tuân theo một số quy ước (không có khoảng trắng, tối đa 40 ký tự). Các tham số cho phép thêm ngữ cảnh vào sự kiện để phân tích chi tiết hơn trong console Firebase.

### #345. Vai trò chính của Firebase Crashlytics trong một ứng dụng Flutter là gì?
**Mức độ:** `Mid-level`

Crashlytics tự động ghi lại các sự cố crash và lỗi không được xử lý, cung cấp các báo cáo chi tiết với stack trace, thông tin thiết bị và ngữ cảnh người dùng. Nó cho phép nhanh chóng xác định các vấn đề trong production, ưu tiên lỗi theo mức độ ảnh hưởng và theo dõi độ ổn định của ứng dụng bằng các chỉ số như tỷ lệ không crash.

### #346. Làm thế nào để ghi lại một lỗi không nghiêm trọng trong Crashlytics để theo dõi?
**Mức độ:** `Mid-level`

FirebaseCrashlytics.instance.recordError() cho phép ghi lại các lỗi không gây crash nhưng đáng được theo dõi. Bạn có thể truyền exception, stack trace và ngữ cảnh tùy chọn. Thuộc tính fatal: true cho biết một lỗi nghiêm trọng. Những lỗi này xuất hiện trong dashboard Crashlytics để phân tích.

### #347. Làm thế nào để sử dụng Firebase Remote Config nhằm lấy các giá trị cấu hình từ xa?
**Mức độ:** `Mid-level`

Remote Config cho phép sửa đổi hành vi của ứng dụng mà không cần phát hành mới. Sau setDefaults() cho các giá trị mặc định, fetchAndActivate() lấy các giá trị mới từ server. Các phương thức getString(), getBool(), getInt() truy cập các giá trị. Một bộ nhớ đệm giảm thiểu các lệnh gọi mạng với thời lượng có thể cấu hình.

### #348. Lợi thế chính của Remote Config đối với feature flag so với các biến hardcode là gì?
**Mức độ:** `Mid-level`

Remote Config cho phép bật hoặc tắt các tính năng mà không cần phát hành phiên bản ứng dụng mới. Điều này cho phép triển khai dần dần, kiểm thử A/B và khả năng nhanh chóng tắt một tính năng có vấn đề. Các thay đổi có hiệu lực ở lần fetch tiếp theo, thường là khi khởi động lại ứng dụng.

### #349. Làm thế nào để cấu hình lưu trữ ngoại tuyến cho Firestore trong một ứng dụng Flutter?
**Mức độ:** `Mid-level`

Lưu trữ ngoại tuyến được bật theo mặc định trong Firestore cho Flutter. Dữ liệu được tự động lưu vào bộ nhớ đệm cục bộ, cho phép đọc và ghi ngay cả khi không có kết nối. Các thao tác ghi được đồng bộ khi kết nối được khôi phục. Kích thước bộ nhớ đệm có thể được cấu hình qua FirebaseFirestore.instance.settings.
