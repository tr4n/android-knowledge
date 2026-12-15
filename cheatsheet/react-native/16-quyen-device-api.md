# 16. Quyền & Device API

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#312** (`Mid-level`) — Thư viện nào được sử dụng phổ biến nhất để quản lý quyền trong React Native?
- **#313** (`Mid-level`) — Các trạng thái có thể được trả về bởi hàm check() của react-native-permissions là gì?
- **#314** (`Mid-level`) — Sự khác biệt giữa check() và request() trong react-native-permissions là gì?
- **#315** (`Mid-level`) — Làm thế nào để chuyển hướng người dùng đến phần cài đặt ứng dụng để thay đổi một quyền đã bị từ chối?
- **#316** (`Mid-level`) — Trên iOS, các quyền nên được khai báo trong tệp nào?
- **#317** (`Mid-level`) — Làm thế nào để khai báo quyền camera trên Android với react-native-permissions?
- **#318** (`Mid-level`) — Sự khác biệt giữa quyền vị trí 'when in use' và 'always' là gì?
- **#319** (`Mid-level`) — Trạng thái LIMITED có ý nghĩa gì đối với một quyền trên iOS?
- **#320** (`Mid-level`) — Làm thế nào để xử lý đúng cách trường hợp một quyền ở trạng thái BLOCKED?
- **#321** (`Mid-level`) — Thư viện nào được khuyến nghị để truy cập geolocation trong React Native?
- **#322** (`Mid-level`) — Làm thế nào để truy cập danh bạ của người dùng trong React Native?
- **#323** (`Mid-level`) — Tại sao việc giải thích cho người dùng lý do cần một quyền trước khi yêu cầu nó lại quan trọng?
- **#324** (`Mid-level`) — Làm thế nào để kiểm tra xem thông báo có được cho phép trong React Native không?
- **#325** (`Mid-level`) — Điểm đặc biệt của các quyền trên Android 13 (API 33) trở lên là gì?
- **#326** (`Mid-level`) — Làm thế nào để cấu hình react-native-permissions nhằm giảm kích thước bundle trên iOS?
- **#327** (`Mid-level`) — Trên một số thiết bị Android, ngoài CAMERA thì cần quyền bổ sung nào để truy cập camera?
- **#328** (`Mid-level`) — Làm thế nào để yêu cầu nhiều quyền cùng một lúc với react-native-permissions?
- **#329** (`Mid-level`) — Đâu là cách làm tốt nhất để xử lý quyền ở cấp độ kiến trúc ứng dụng?
- **#330** (`Mid-level`) — Làm thế nào để xử lý trường hợp người dùng quay lại ứng dụng sau khi thay đổi quyền trong phần cài đặt hệ thống?
- **#331** (`Mid-level`) — Sự khác biệt giữa PERMISSIONS.IOS và PERMISSIONS.ANDROID trong react-native-permissions là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #312. Thư viện nào được sử dụng phổ biến nhất để quản lý quyền trong React Native?
**Mức độ:** `Mid-level`

react-native-permissions là thư viện tiêu chuẩn để quản lý quyền trên iOS và Android. Nó cung cấp một API hợp nhất để yêu cầu và kiểm tra các quyền như camera, geolocation hoặc danh bạ, đồng thời xử lý sự khác biệt giữa các nền tảng một cách minh bạch.

### #313. Các trạng thái có thể được trả về bởi hàm check() của react-native-permissions là gì?
**Mức độ:** `Mid-level`

Hàm check() trả về một trong các trạng thái sau: UNAVAILABLE (tính năng không khả dụng trên thiết bị), DENIED (quyền chưa được yêu cầu hoặc bị từ chối nhưng vẫn có thể yêu cầu lại), LIMITED (iOS 14+ cho quyền truy cập một phần), GRANTED (quyền đã được cấp), hoặc BLOCKED (quyền bị từ chối vĩnh viễn, cần vào phần cài đặt).

### #314. Sự khác biệt giữa check() và request() trong react-native-permissions là gì?
**Mức độ:** `Mid-level`

check() chỉ kiểm tra trạng thái quyền hiện tại mà không cần tương tác của người dùng, trong khi request() kiểm tra trạng thái rồi hiển thị hộp thoại hệ thống nếu quyền chưa được yêu cầu. Nên gọi check() trước để điều chỉnh UX trước khi dùng request().

### #315. Làm thế nào để chuyển hướng người dùng đến phần cài đặt ứng dụng để thay đổi một quyền đã bị từ chối?
**Mức độ:** `Mid-level`

Hàm openSettings() của react-native-permissions trực tiếp mở trang cài đặt ứng dụng nơi người dùng có thể thay đổi quyền. Cách tiếp cận này là cần thiết khi một quyền ở trạng thái BLOCKED, vì hộp thoại hệ thống không thể hiển thị lại sau khi bị từ chối vĩnh viễn.

### #316. Trên iOS, các quyền nên được khai báo trong tệp nào?
**Mức độ:** `Mid-level`

Trên iOS, các quyền phải được khai báo trong tệp Info.plist với các khóa thích hợp (NSCameraUsageDescription, NSLocationWhenInUseUsageDescription, v.v.). Mỗi khóa phải bao gồm một thông điệp giải thích lý do ứng dụng cần quyền này, thông điệp đó sẽ được hiển thị cho người dùng trong hộp thoại.

### #317. Làm thế nào để khai báo quyền camera trên Android với react-native-permissions?
**Mức độ:** `Mid-level`

Trên Android, các quyền phải được thêm vào AndroidManifest.xml. Đối với camera, bạn cần thêm dòng uses-permission với android.permission.CAMERA. Android phân biệt quyền thông thường (được cấp tự động) với quyền nguy hiểm (yêu cầu xác nhận của người dùng) như camera.

### #318. Sự khác biệt giữa quyền vị trí 'when in use' và 'always' là gì?
**Mức độ:** `Mid-level`

Quyền 'when in use' chỉ cho phép truy cập vị trí khi ứng dụng ở phía trước, trong khi 'always' cho phép truy cập ở chế độ nền. Apple và Google khuyến nghị yêu cầu 'when in use' trước, sau đó yêu cầu 'always' nếu thực sự cần thiết, vì người dùng dè dặt hơn trong việc cấp quyền truy cập vĩnh viễn.

### #319. Trạng thái LIMITED có ý nghĩa gì đối với một quyền trên iOS?
**Mức độ:** `Mid-level`

Trạng thái LIMITED, được giới thiệu cùng iOS 14, cho biết người dùng đã cấp quyền truy cập một phần. Ví dụ, đối với thư viện ảnh, người dùng có thể chọn chỉ cấp quyền truy cập một số ảnh cụ thể thay vì toàn bộ thư viện. Trạng thái này không tồn tại trên Android vốn không cung cấp mức độ chi tiết này.

### #320. Làm thế nào để xử lý đúng cách trường hợp một quyền ở trạng thái BLOCKED?
**Mức độ:** `Mid-level`

Khi một quyền ở trạng thái BLOCKED, không thể hiển thị lại hộp thoại hệ thống. Cách làm tốt nhất là giải thích cho người dùng lý do quyền này cần thiết thông qua một giao diện tùy chỉnh, sau đó cung cấp một nút mở phần cài đặt ứng dụng bằng openSettings() để họ có thể thay đổi thủ công.

### #321. Thư viện nào được khuyến nghị để truy cập geolocation trong React Native?
**Mức độ:** `Mid-level`

react-native-geolocation-service là thư viện được khuyến nghị vì nó cung cấp độ chính xác và độ tin cậy tốt hơn API Geolocation cơ bản. Nó hỗ trợ callback vị trí liên tục, cấu hình độ chính xác mong muốn, và xử lý đúng các timeout và lỗi trên cả hai nền tảng.

### #322. Làm thế nào để truy cập danh bạ của người dùng trong React Native?
**Mức độ:** `Mid-level`

Thư viện react-native-contacts cho phép đọc, tạo, sửa và xóa danh bạ. Nó yêu cầu quyền READ_CONTACTS (và WRITE_CONTACTS nếu sửa đổi) trên Android, và NSContactsUsageDescription trong Info.plist trên iOS. Việc truy cập trả về một mảng các đối tượng chứa thông tin danh bạ.

### #323. Tại sao việc giải thích cho người dùng lý do cần một quyền trước khi yêu cầu nó lại quan trọng?
**Mức độ:** `Mid-level`

Hiển thị màn hình giải thích trước khi yêu cầu của hệ thống làm tăng đáng kể tỷ lệ chấp nhận quyền. Người dùng hiểu được bối cảnh và giá trị gia tăng, giảm rủi ro bị từ chối. Ngoài ra, nếu người dùng từ chối rồi chặn, sẽ rất khó để yêu cầu lại. Cách làm này được Apple và Google khuyến nghị.

### #324. Làm thế nào để kiểm tra xem thông báo có được cho phép trong React Native không?
**Mức độ:** `Mid-level`

Với react-native-permissions, dùng check(PERMISSIONS.IOS.NOTIFICATIONS) trên iOS hoặc checkNotifications() trả về thông tin chi tiết bao gồm trạng thái và các thiết lập (alert, badge, sound). Trên Android 13+, bạn cũng cần yêu cầu POST_NOTIFICATIONS. Thông báo rất quan trọng đối với sự tương tác của người dùng.

### #325. Điểm đặc biệt của các quyền trên Android 13 (API 33) trở lên là gì?
**Mức độ:** `Mid-level`

Android 13 đã giới thiệu quyền POST_NOTIFICATIONS cho thông báo, vốn trước đây được cấp tự động. Nó cũng tách các quyền media (READ_MEDIA_IMAGES, READ_MEDIA_VIDEO, READ_MEDIA_AUDIO) thay vì READ_EXTERNAL_STORAGE. Những thay đổi này nhằm trao cho người dùng nhiều quyền kiểm soát hơn đối với dữ liệu của họ.

### #326. Làm thế nào để cấu hình react-native-permissions nhằm giảm kích thước bundle trên iOS?
**Mức độ:** `Mid-level`

react-native-permissions sử dụng một hệ thống handler trong Podfile của iOS. Theo mặc định, chỉ các quyền được cấu hình rõ ràng mới được bao gồm. Bạn cần thêm các handler mong muốn (như Permission-Camera, Permission-LocationWhenInUse) vào Podfile để tránh bao gồm mã không sử dụng và giảm kích thước ứng dụng.

### #327. Trên một số thiết bị Android, ngoài CAMERA thì cần quyền bổ sung nào để truy cập camera?
**Mức độ:** `Mid-level`

Trên một số thiết bị Android, đặc biệt là của các nhà sản xuất cụ thể, quyền RECORD_AUDIO có thể được yêu cầu ngay cả khi chỉ chụp ảnh nếu camera được cấu hình để ghi đồng thời. Ngoài ra, để lưu ảnh, có thể cần WRITE_EXTERNAL_STORAGE (hoặc READ_MEDIA_IMAGES trên Android 13+).

### #328. Làm thế nào để yêu cầu nhiều quyền cùng một lúc với react-native-permissions?
**Mức độ:** `Mid-level`

Hàm requestMultiple() cho phép yêu cầu nhiều quyền cùng lúc. Nó nhận một mảng các quyền và trả về một đối tượng chứa trạng thái của từng quyền. Điều này tránh việc nối tiếp nhiều hộp thoại hệ thống, nhưng lưu ý rằng trên iOS, một số quyền luôn được hệ thống yêu cầu riêng lẻ.

### #329. Đâu là cách làm tốt nhất để xử lý quyền ở cấp độ kiến trúc ứng dụng?
**Mức độ:** `Mid-level`

Nên tạo một service hoặc hook tập trung để quản lý quyền (ví dụ: usePermissions). Service này đóng gói logic kiểm tra, yêu cầu và quản lý trạng thái. Điều này cho phép tái sử dụng mã, tập trung hóa thông báo lỗi và duy trì UX nhất quán trên toàn ứng dụng.

### #330. Làm thế nào để xử lý trường hợp người dùng quay lại ứng dụng sau khi thay đổi quyền trong phần cài đặt hệ thống?
**Mức độ:** `Mid-level`

Bạn cần kiểm tra lại các quyền khi ứng dụng quay lại phía trước bằng cách sử dụng AppState. Việc lắng nghe thay đổi trạng thái 'active' cho phép phát hiện sự quay lại và gọi lại check() để cập nhật trạng thái cục bộ. Điều này đảm bảo giao diện luôn phản ánh trạng thái quyền thực tế sau khi thay đổi trong cài đặt.

### #331. Sự khác biệt giữa PERMISSIONS.IOS và PERMISSIONS.ANDROID trong react-native-permissions là gì?
**Mức độ:** `Mid-level`

PERMISSIONS.IOS và PERMISSIONS.ANDROID chứa các hằng số đặc thù cho từng nền tảng. Mỗi quyền có một khóa khác nhau tùy theo hệ điều hành (ví dụ: PERMISSIONS.IOS.CAMERA so với PERMISSIONS.ANDROID.CAMERA). Bạn cần dùng Platform.OS để chọn đúng quyền hoặc dùng các helper của thư viện xử lý logic này một cách tự động.
