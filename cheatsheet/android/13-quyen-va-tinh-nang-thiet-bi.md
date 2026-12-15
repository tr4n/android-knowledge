# 13. Quyền và Tính năng Thiết bị

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 21 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#318** (`Mid-level`) — Sự khác biệt giữa quyền Normal và Dangerous là gì?
- **#319** (`Mid-level`) — Cách yêu cầu quyền runtime trong Android như thế nào?
- **#320** (`Mid-level`) — ActivityCompat.checkSelfPermission() được dùng để làm gì?
- **#321** (`Mid-level`) — Nhóm quyền (permission groups) là gì?
- **#322** (`Mid-level`) — shouldShowRequestPermissionRationale() được dùng để làm gì?
- **#323** (`Mid-level`) — Cách khai báo quyền trong Manifest như thế nào?
- **#324** (`Mid-level`) — Cách mở camera trong Android như thế nào?
- **#325** (`Mid-level`) — FusedLocationProviderClient là gì?
- **#326** (`Mid-level`) — Những quyền nào cần thiết cho vị trí?
- **#327** (`Mid-level`) — Cách truy cập cảm biến gia tốc trong Android như thế nào?
- **#328** (`Mid-level`) — Các loại cảm biến Android chính là gì?
- **#329** (`Mid-level`) — Cách sử dụng Bluetooth trong Android như thế nào?
- **#330** (`Mid-level`) — NFC là gì?
- **#331** (`Mid-level`) — Cách truy cập thông tin điện thoại (Telephony) như thế nào?
- **#332** (`Mid-level`) — Cách làm điện thoại rung như thế nào?
- **#333** (`Mid-level`) — Phải làm gì nếu người dùng từ chối vĩnh viễn một quyền ("Không hỏi lại")?
- **#334** (`Mid-level`) — Cách yêu cầu nhiều quyền cùng một lúc như thế nào?
- **#335** (`Mid-level`) — CameraX là gì?
- **#336** (`Mid-level`) — Cách nhận cập nhật vị trí liên tục như thế nào?
- **#337** (`Mid-level`) — Cần quyền gì để đọc danh bạ?
- **#338** (`Mid-level`) — Cách biết GPS có được bật trên thiết bị không?

---

## Câu hỏi & Câu trả lời nhanh

### #318. Sự khác biệt giữa quyền Normal và Dangerous là gì?
**Mức độ:** `Mid-level`

Quyền Normal được cấp tự động khi cài đặt (ví dụ: INTERNET, VIBRATE). Quyền Dangerous yêu cầu sự đồng ý rõ ràng của người dùng trong thời gian chạy kể từ Android 6.0 (ví dụ: CAMERA, LOCATION) vì chúng ảnh hưởng đến quyền riêng tư.

### #319. Cách yêu cầu quyền runtime trong Android như thế nào?
**Mức độ:** `Mid-level`

Trước tiên kiểm tra bằng checkSelfPermission(), sau đó yêu cầu bằng requestPermissions() hoặc Permission Launcher hiện đại (registerForActivityResult). Xử lý phản hồi trong onRequestPermissionsResult() hoặc trong callback của launcher.

### #320. ActivityCompat.checkSelfPermission() được dùng để làm gì?
**Mức độ:** `Mid-level`

Phương thức checkSelfPermission() kiểm tra xem quyền có đang được cấp hay không. Trả về PERMISSION_GRANTED nếu được cấp, PERMISSION_DENIED nếu không. Luôn kiểm tra trước khi sử dụng tính năng được bảo vệ bởi quyền.

### #321. Nhóm quyền (permission groups) là gì?
**Mức độ:** `Mid-level`

Các quyền được nhóm theo chức năng (LOCATION, CAMERA, v.v.). Trước đây, việc cấp một quyền trong nhóm có thể cấp các quyền khác; từ Android 10+, mỗi quyền phải được yêu cầu riêng lẻ.

### #322. shouldShowRequestPermissionRationale() được dùng để làm gì?
**Mức độ:** `Mid-level`

Phương thức này cho biết có nên hiển thị lý do bổ sung cho người dùng trước khi yêu cầu quyền hay không. Trả về true nếu người dùng đã từ chối trước đó (không chọn 'Không hỏi lại'). Hữu ích để giải thích tại sao cần quyền.

### #323. Cách khai báo quyền trong Manifest như thế nào?
**Mức độ:** `Mid-level`

Khai báo <uses-permission android:name="android.permission.PERMISSION_NAME" /> trong AndroidManifest.xml. Điều này bắt buộc cho tất cả các quyền; quyền Dangerous cũng cần yêu cầu runtime.

### #324. Cách mở camera trong Android như thế nào?
**Mức độ:** `Mid-level`

Dùng Intent với MediaStore.ACTION_IMAGE_CAPTURE cho ảnh đơn giản, hoặc Camera API / CameraX cho điều khiển nâng cao. Cần quyền CAMERA. Cách tiếp cận hiện đại dùng ActivityResultContracts.TakePicture().

### #325. FusedLocationProviderClient là gì?
**Mức độ:** `Mid-level`

FusedLocationProviderClient (Google Play Services) cung cấp vị trí tối ưu bằng cách kết hợp GPS, Wi-Fi và mạng di động. Thường tiết kiệm pin hơn LocationManager và được khuyến nghị để lấy vị trí.

### #326. Những quyền nào cần thiết cho vị trí?
**Mức độ:** `Mid-level`

ACCESS_COARSE_LOCATION cho vị trí gần đúng (mạng), ACCESS_FINE_LOCATION cho vị trí chính xác (GPS). Android 10+ thêm ACCESS_BACKGROUND_LOCATION cho sử dụng nền. Tất cả đều là quyền Dangerous.

### #327. Cách truy cập cảm biến gia tốc trong Android như thế nào?
**Mức độ:** `Mid-level`

Dùng SensorManager.getDefaultSensor(TYPE_ACCELEROMETER) rồi registerListener() để nhận sự kiện. Không cần quyền cho cảm biến gia tốc. Hủy đăng ký trong onPause() để tiết kiệm pin.

### #328. Các loại cảm biến Android chính là gì?
**Mức độ:** `Mid-level`

TYPE_ACCELEROMETER (gia tốc), TYPE_GYROSCOPE (xoay), TYPE_MAGNETIC_FIELD (la bàn), TYPE_LIGHT (độ sáng), TYPE_PROXIMITY (khoảng cách), TYPE_PRESSURE (áp suất khí quyển) — tất cả truy cập qua SensorManager.

### #329. Cách sử dụng Bluetooth trong Android như thế nào?
**Mức độ:** `Mid-level`

Dùng BluetoothAdapter để bật/tìm kiếm. Quyền cũ: BLUETOOTH, BLUETOOTH_ADMIN. Trên Android 12+, dùng BLUETOOTH_CONNECT / BLUETOOTH_SCAN. Dùng BluetoothDevice để kết nối với thiết bị.

### #330. NFC là gì?
**Mức độ:** `Mid-level`

NFC (Near Field Communication) cho phép giao tiếp không dây tầm ngắn. Dùng NfcAdapter để đọc/ghi thẻ NFC. Khai báo quyền NFC trong Manifest. Phát hiện thẻ bằng intent filters (NDEF_DISCOVERED, TAG_DISCOVERED).

### #331. Cách truy cập thông tin điện thoại (Telephony) như thế nào?
**Mức độ:** `Mid-level`

Dùng TelephonyManager để lấy thông tin mạng/nhà mạng/số điện thoại. Cần quyền READ_PHONE_STATE. Dùng SmsManager để gửi SMS (quyền SEND_SMS). PhoneStateListener cho phép lắng nghe thay đổi trạng thái.

### #332. Cách làm điện thoại rung như thế nào?
**Mức độ:** `Mid-level`

Dùng Vibrator (thiết bị cũ) hoặc VibratorManager (Android 12+). Lấy qua getSystemService(VIBRATOR_SERVICE). Khai báo quyền VIBRATE (Normal). Dùng vibrate(duration) hoặc kiểu rung.

### #333. Phải làm gì nếu người dùng từ chối vĩnh viễn một quyền ("Không hỏi lại")?
**Mức độ:** `Mid-level`

shouldShowRequestPermissionRationale() trả về false. Chuyển hướng người dùng đến cài đặt ứng dụng (Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS)) để cấp thủ công, và giải thích tại sao cần quyền.

### #334. Cách yêu cầu nhiều quyền cùng một lúc như thế nào?
**Mức độ:** `Mid-level`

Truyền một mảng quyền vào requestPermissions(). Người dùng sẽ thấy hộp thoại cho mỗi quyền. Kiểm tra kết quả trong onRequestPermissionsResult(), mỗi quyền có kết quả riêng trong grantResults.

### #335. CameraX là gì?
**Mức độ:** `Mid-level`

CameraX là thư viện camera Jetpack hiện đại, đơn giản hơn Camera2. Nó xử lý khả năng tương thích thiết bị và cung cấp các trường hợp sử dụng: Preview, ImageCapture, ImageAnalysis, VideoCapture. Được khuyến nghị cho các dự án mới.

### #336. Cách nhận cập nhật vị trí liên tục như thế nào?
**Mức độ:** `Mid-level`

Dùng requestLocationUpdates() trên FusedLocationProviderClient với LocationRequest (khoảng thời gian, độ ưu tiên). Cung cấp LocationCallback để nhận cập nhật. Đừng quên removeLocationUpdates() để dừng.

### #337. Cần quyền gì để đọc danh bạ?
**Mức độ:** `Mid-level`

READ_CONTACTS (Dangerous). Là một phần của nhóm CONTACTS cùng với WRITE_CONTACTS và GET_ACCOUNTS. Dùng ContentResolver với ContactsContract để truy cập danh bạ. Phải yêu cầu khi runtime từ Android 6.0.

### #338. Cách biết GPS có được bật trên thiết bị không?
**Mức độ:** `Mid-level`

Kiểm tra bằng LocationManager.isProviderEnabled(LocationManager.GPS_PROVIDER). Nếu tắt, yêu cầu người dùng bật qua Settings.ACTION_LOCATION_SOURCE_SETTINGS, hoặc dùng SettingsClient.checkLocationSettings() cho hộp thoại tích hợp.
