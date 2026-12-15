# 14. Firebase cho Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 23
- **Phân bố mức độ:** Junior: 0 | Mid-level: 23 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#339** (`Mid-level`) — Tệp cấu hình Firebase nào phải được đặt trong thư mục app/ của dự án Android?
- **#340** (`Mid-level`) — Làm thế nào để tạo tài khoản người dùng với email và mật khẩu trong Firebase Authentication?
- **#341** (`Mid-level`) — Làm thế nào để lấy người dùng hiện đang đăng nhập trong Firebase Auth?
- **#342** (`Mid-level`) — Cú pháp để thêm một tài liệu trong Cloud Firestore là gì?
- **#343** (`Mid-level`) — Phương thức Firestore nào cho phép chỉ cập nhật một số trường nhất định của tài liệu?
- **#344** (`Mid-level`) — Làm thế nào để lắng nghe các thay đổi thời gian thực của một tài liệu Firestore?
- **#345** (`Mid-level`) — Sự khác biệt chính giữa Firestore và Realtime Database là gì?
- **#346** (`Mid-level`) — Lớp nào cho phép nhận thông báo đẩy với Firebase Cloud Messaging (FCM)?
- **#347** (`Mid-level`) — Làm thế nào để lấy token FCM của thiết bị?
- **#348** (`Mid-level`) — Phương thức Firebase Analytics nào cho phép ghi lại một sự kiện tùy chỉnh?
- **#349** (`Mid-level`) — Dịch vụ Firebase nào cho phép tự động ghi lại và báo cáo sự cố?
- **#350** (`Mid-level`) — Làm thế nào để ghi lại một ngoại lệ không nghiêm trọng trong Crashlytics?
- **#351** (`Mid-level`) — Làm thế nào để tải lên tệp vào Firebase Storage?
- **#352** (`Mid-level`) — Firebase Remote Config cho phép bạn làm gì?
- **#353** (`Mid-level`) — Làm thế nào để lấy các giá trị Remote Config trong ứng dụng?
- **#354** (`Mid-level`) — Dịch vụ Firebase nào cho phép theo dõi hiệu suất ứng dụng (thời gian khởi động, yêu cầu mạng)?
- **#355** (`Mid-level`) — Phương thức Firestore nào cho phép truy vấn với bộ lọc?
- **#356** (`Mid-level`) — Làm thế nào để sắp xếp kết quả của một truy vấn Firestore?
- **#357** (`Mid-level`) — Phương thức để đăng xuất khỏi tài khoản Firebase Auth là gì?
- **#358** (`Mid-level`) — Làm thế nào để xóa một tài liệu trong Firestore?
- **#359** (`Mid-level`) — Làm thế nào để xác thực người dùng bằng Google Sign-In trong Firebase Auth?
- **#360** (`Mid-level`) — Làm thế nào để đăng ký thiết bị vào một topic FCM?
- **#361** (`Mid-level`) — Firestore Security Rule là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #339. Tệp cấu hình Firebase nào phải được đặt trong thư mục app/ của dự án Android?
**Mức độ:** `Mid-level`

File google-services.json chứa tất cả cấu hình Firebase (API keys, project ID, v.v.) và phải được đặt trong thư mục app/. File này được tạo từ bảng điều khiển Firebase khi thêm ứng dụng Android vào dự án Firebase.

### #340. Làm thế nào để tạo tài khoản người dùng với email và mật khẩu trong Firebase Authentication?
**Mức độ:** `Mid-level`

Phương thức createUserWithEmailAndPassword() của FirebaseAuth tạo một tài khoản người dùng mới với thông tin xác thực được cung cấp. Nó trả về một Task mà khi thành công chứa AuthResult với thông tin của người dùng đã tạo.

### #341. Làm thế nào để lấy người dùng hiện đang đăng nhập trong Firebase Auth?
**Mức độ:** `Mid-level`

Thuộc tính currentUser của FirebaseAuth trả về người dùng hiện đang đăng nhập dưới dạng đối tượng FirebaseUser, hoặc null nếu không có người dùng nào đăng nhập. Đối tượng này chứa thông tin như uid, email, displayName, photoUrl, v.v.

### #342. Cú pháp để thêm một tài liệu trong Cloud Firestore là gì?
**Mức độ:** `Mid-level`

Phương thức add() trên một collection Firestore thêm một tài liệu mới với ID được tạo tự động. Nó chấp nhận đối tượng Map hoặc POJO có annotation và trả về Task<DocumentReference> chứa tham chiếu của tài liệu đã tạo.

### #343. Phương thức Firestore nào cho phép chỉ cập nhật một số trường nhất định của tài liệu?
**Mức độ:** `Mid-level`

Phương thức update() chỉ sửa đổi các trường được chỉ định trong Map được cung cấp, mà không ảnh hưởng đến các trường khác của tài liệu. Để tạo hoặc ghi đè hoàn toàn một tài liệu, hãy dùng set() thay thế.

### #344. Làm thế nào để lắng nghe các thay đổi thời gian thực của một tài liệu Firestore?
**Mức độ:** `Mid-level`

Phương thức addSnapshotListener() lắng nghe các cập nhật thời gian thực của một tài liệu hoặc collection. Nó kích hoạt callback khi mỗi lần có thay đổi, cung cấp DocumentSnapshot hoặc QuerySnapshot với dữ liệu mới.

### #345. Sự khác biệt chính giữa Firestore và Realtime Database là gì?
**Mức độ:** `Mid-level`

Firestore được cấu trúc theo collection và tài liệu với các truy vấn nâng cao (where, orderBy, limit), trong khi Realtime Database là một cây JSON đơn giản. Firestore cung cấp khả năng mở rộng tốt hơn, truy vấn mạnh mẽ hơn và định giá dựa trên các thao tác thay vì băng thông.

### #346. Lớp nào cho phép nhận thông báo đẩy với Firebase Cloud Messaging (FCM)?
**Mức độ:** `Mid-level`

FirebaseMessagingService là một dịch vụ Android cần được mở rộng và khai báo trong Manifest. Nó cung cấp phương thức onMessageReceived() để xử lý các tin nhắn FCM nhận được khi ứng dụng ở trạng thái foreground.

### #347. Làm thế nào để lấy token FCM của thiết bị?
**Mức độ:** `Mid-level`

Thuộc tính token của FirebaseMessaging trả về token FCM duy nhất của thiết bị dưới dạng Task. Token này cần thiết để gửi thông báo có mục tiêu đến thiết bị cụ thể này.

### #348. Phương thức Firebase Analytics nào cho phép ghi lại một sự kiện tùy chỉnh?
**Mức độ:** `Mid-level`

Phương thức logEvent() ghi lại các sự kiện tùy chỉnh với tên và các tham số trong Bundle. Các sự kiện này xuất hiện trong bảng điều khiển Analytics và có thể được sử dụng để tạo đối tượng và phễu.

### #349. Dịch vụ Firebase nào cho phép tự động ghi lại và báo cáo sự cố?
**Mức độ:** `Mid-level`

Firebase Crashlytics tự động ghi lại các sự cố ứng dụng và các ngoại lệ chưa được xử lý. Nó cung cấp các báo cáo chi tiết với stack traces, thông tin thiết bị, log tùy chỉnh và thống kê tác động.

### #350. Làm thế nào để ghi lại một ngoại lệ không nghiêm trọng trong Crashlytics?
**Mức độ:** `Mid-level`

Phương thức recordException() ghi lại một ngoại lệ trong Crashlytics mà không làm crash ứng dụng. Điều này hữu ích để theo dõi các lỗi đã được xử lý có thể chỉ ra các vấn đề cần sửa chữa.

### #351. Làm thế nào để tải lên tệp vào Firebase Storage?
**Mức độ:** `Mid-level`

Phương thức putFile() trên StorageReference tải tệp từ URI cục bộ (hình ảnh, video, tài liệu) lên đường dẫn được chỉ định trong Firebase Storage. Nó trả về UploadTask để theo dõi tiến trình.

### #352. Firebase Remote Config cho phép bạn làm gì?
**Mức độ:** `Mid-level`

Firebase Remote Config cho phép sửa đổi các giá trị cấu hình ứng dụng từ xa mà không cần triển khai phiên bản mới. Bạn có thể bật/tắt các tính năng, thay đổi văn bản, màu sắc, ngưỡng, v.v. từ bảng điều khiển Firebase.

### #353. Làm thế nào để lấy các giá trị Remote Config trong ứng dụng?
**Mức độ:** `Mid-level`

Phương thức fetchAndActivate() tải xuống các giá trị mới nhất từ máy chủ Remote Config và kích hoạt chúng ngay lập tức. Sau đó bạn có thể truy cập các giá trị bằng getString(), getLong(), getBoolean(), v.v.

### #354. Dịch vụ Firebase nào cho phép theo dõi hiệu suất ứng dụng (thời gian khởi động, yêu cầu mạng)?
**Mức độ:** `Mid-level`

Firebase Performance Monitoring tự động theo dõi các chỉ số hiệu suất ứng dụng: thời gian khởi động, hiển thị màn hình, thời gian yêu cầu HTTP, và cho phép tạo các dấu vết tùy chỉnh để đo lường các thao tác cụ thể.

### #355. Phương thức Firestore nào cho phép truy vấn với bộ lọc?
**Mức độ:** `Mid-level`

Các phương thức whereEqualTo(), whereGreaterThan(), whereLessThan(), whereArrayContains(), v.v. lọc các tài liệu trong collection dựa trên một điều kiện. Bạn có thể nối nhiều where() cho các truy vấn phức tạp.

### #356. Làm thế nào để sắp xếp kết quả của một truy vấn Firestore?
**Mức độ:** `Mid-level`

Phương thức orderBy() sắp xếp tài liệu theo một trường được chỉ định, theo thứ tự tăng dần (ASCENDING) hoặc giảm dần (DESCENDING). Bạn có thể kết hợp orderBy() với where() và limit() cho các truy vấn phức tạp.

### #357. Phương thức để đăng xuất khỏi tài khoản Firebase Auth là gì?
**Mức độ:** `Mid-level`

Phương thức signOut() đăng xuất người dùng hiện tại khỏi Firebase Auth và đặt currentUser thành null. Điều quan trọng là xử lý giao diện người dùng phù hợp sau khi đăng xuất.

### #358. Làm thế nào để xóa một tài liệu trong Firestore?
**Mức độ:** `Mid-level`

Phương thức delete() trên DocumentReference xóa vĩnh viễn tài liệu. Thao tác này không thể hoàn tác. Để xóa các sub-collection, chúng phải được xóa thủ công.

### #359. Làm thế nào để xác thực người dùng bằng Google Sign-In trong Firebase Auth?
**Mức độ:** `Mid-level`

Sử dụng signInWithCredential() với GoogleAuthProvider.getCredential() được tạo từ token Google thu được qua Google Sign-In API. Phương thức này trả về Task<AuthResult> với người dùng Firebase đã tạo hoặc đăng nhập.

### #360. Làm thế nào để đăng ký thiết bị vào một topic FCM?
**Mức độ:** `Mid-level`

Phương thức subscribeToTopic() đăng ký thiết bị vào một topic FCM. Các tin nhắn gửi đến topic này sẽ được nhận bởi tất cả thiết bị đã đăng ký, cho phép thông báo nhóm mà không cần quản lý token riêng lẻ.

### #361. Firestore Security Rule là gì?
**Mức độ:** `Mid-level`

Security Rules là các quy tắc bảo mật phía máy chủ kiểm soát quyền truy cập vào các tài liệu Firestore. Chúng xác minh các điều kiện (auth, trường, v.v.) trước khi cho phép các thao tác read/write, ngăn chặn truy cập dữ liệu trái phép.
