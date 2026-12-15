# 24. Android Security and Privacy

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#516** (`Senior`) — Sự khác biệt giữa ProGuard và R8 là gì?
- **#517** (`Senior`) — Làm rối mã nguồn có tác dụng gì?
- **#518** (`Senior`) — Android Keystore System là gì?
- **#519** (`Senior`) — Làm thế nào để triển khai xác thực sinh trắc học?
- **#520** (`Senior`) — Certificate Pinning là gì?
- **#521** (`Senior`) — Play Integrity API là gì và được sử dụng để làm gì?
- **#522** (`Senior`) — Google Play App Signing hoạt động như thế nào?
- **#523** (`Senior`) — Làm thế nào để bảo mật WebView?
- **#524** (`Senior`) — GDPR là gì và được sử dụng để làm gì?
- **#525** (`Senior`) — Làm thế nào để xử lý quyền một cách an toàn?
- **#526** (`Senior`) — SSL Pinning là gì?
- **#527** (`Senior`) — Làm thế nào để phát hiện thiết bị đã root hoặc ứng dụng đã bị sửa đổi?
- **#528** (`Senior`) — Làm thế nào để ngăn chặn SQL injection trong SQLite?
- **#529** (`Senior`) — android:allowBackup là gì và những rủi ro là gì?
- **#530** (`Senior`) — Những rủi ro của các component được export là gì?
- **#531** (`Senior`) — Những rủi ro khi sử dụng addJavascriptInterface trong WebView là gì?
- **#532** (`Senior`) — Sự khác biệt giữa Deep Links và App Links là gì?
- **#533** (`Senior`) — Các chiến lược làm rối mã cho API key là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #516. Sự khác biệt giữa ProGuard và R8 là gì?
**Mức độ:** `Senior`

R8 là phiên bản kế nhiệm của ProGuard, được tích hợp trực tiếp vào Android Gradle Plugin (từ phiên bản 3.4+). Nó kết hợp shrinking, làm rối mã và tối ưu hóa trong một bước duy nhất, giúp nhanh hơn và hiệu quả hơn. R8 tương thích ngược với các quy tắc ProGuard và được bật mặc định cho các bản build release.

### #517. Làm rối mã nguồn có tác dụng gì?
**Mức độ:** `Senior`

Làm rối mã nguồn đổi tên các lớp, phương thức và trường thành các tên ngắn, vô nghĩa (a, b, c) để khiến việc dịch ngược trở nên khó khăn hơn đáng kể. Nó cũng giúp giảm kích thước APK. Được cấu hình thông qua file proguard-rules.pro.

### #518. Android Keystore System là gì?
**Mức độ:** `Senior`

Android Keystore System lưu trữ các khóa mật mã một cách an toàn, trong phần cứng (TEE hoặc Secure Element) hoặc trong một container phần mềm tùy thuộc vào thiết bị. Các khóa được tạo ra không thể bị trích xuất, giúp tăng cường bảo mật. Sử dụng thông qua KeyStore.getInstance("AndroidKeyStore") với KeyGenerator hoặc KeyPairGenerator.

### #519. Làm thế nào để triển khai xác thực sinh trắc học?
**Mức độ:** `Senior`

Sử dụng API BiometricPrompt (androidx.biometric). Tạo một instance BiometricPrompt với callback, định nghĩa BiometricPrompt.PromptInfo với tiêu đề và mô tả, sau đó gọi authenticate(promptInfo). Hỗ trợ nhận dạng vân tay, khuôn mặt hoặc mống mắt. Xử lý các callback SUCCESS, ERROR và FAILED.

### #520. Certificate Pinning là gì?
**Mức độ:** `Senior`

Certificate Pinning là một kỹ thuật bảo mật xác minh rằng chứng chỉ SSL của máy chủ khớp chính xác với một chứng chỉ đã biết và đáng tin cậy. Điều này bảo vệ chống lại các cuộc tấn công man-in-the-middle ngay cả khi một tổ chức phát hành chứng chỉ bị xâm phạm.

### #521. Play Integrity API là gì và được sử dụng để làm gì?
**Mức độ:** `Senior`

Play Integrity API là phiên bản kế nhiệm hiện đại của SafetyNet. Nó giúp bảo vệ ứng dụng khỏi lạm dụng và môi trường bị xâm phạm. Nó kiểm tra tính toàn vẹn của thiết bị (root, bootloader đã mở khóa), tính toàn vẹn của ứng dụng (chưa bị sửa đổi, cài đặt từ Play Store) và tính toàn vẹn của người dùng (tài khoản đã xác thực). API trả về một token được mã hóa mà máy chủ có thể xác thực để cho phép hoặc từ chối hành động.

### #522. Google Play App Signing hoạt động như thế nào?
**Mức độ:** `Senior`

Với Play App Signing, Google lưu trữ và bảo vệ khóa ký production (app signing key). Nhà phát triển ký APK hoặc AAB bằng khóa upload tạm thời. Trước khi phân phối, Google tự động ký lại ứng dụng bằng khóa production. Điều này cải thiện bảo mật, cho phép xoay vòng khóa và tối ưu hóa việc phân phối APK.

### #523. Làm thế nào để bảo mật WebView?
**Mức độ:** `Senior`

Các phương pháp tốt nhất: 1) Vô hiệu hóa JavaScript nếu không cần thiết (setJavaScriptEnabled(false)), 2) Luôn xác thực các URL được tải, 3) Tránh sử dụng addJavascriptInterface (rủi ro XSS), 4) Bắt buộc HTTPS, 5) Vô hiệu hóa quyền truy cập file (setAllowFileAccess(false)), 6) Triển khai Content Security Policy.

### #524. GDPR là gì và được sử dụng để làm gì?
**Mức độ:** `Senior`

GDPR (Quy định chung về Bảo vệ Dữ liệu) là một quy định của châu Âu quản lý việc thu thập và xử lý dữ liệu cá nhân. Nó đảm bảo tính minh bạch, sự đồng ý rõ ràng, quyền được quên và bảo mật dữ liệu cho người dùng.

### #525. Làm thế nào để xử lý quyền một cách an toàn?
**Mức độ:** `Senior`

Các phương pháp tốt nhất bao gồm: 1) Chỉ yêu cầu các quyền thực sự cần thiết (nguyên tắc đặc quyền tối thiểu), 2) Yêu cầu vào thời điểm phù hợp và trong bối cảnh rõ ràng cho người dùng, 3) Giải thích lý do yêu cầu (shouldShowRequestPermissionRationale), 4) Kiểm tra quyền mỗi khi sử dụng (checkSelfPermission), 5) Xử lý từ chối một cách tinh tế mà không chặn trải nghiệm.

### #526. SSL Pinning là gì?
**Mức độ:** `Senior`

SSL Pinning (hay Certificate Pinning) là kỹ thuật bảo mật ràng buộc ứng dụng với một hoặc nhiều chứng chỉ hoặc khóa công khai cụ thể. Ngay cả khi kẻ tấn công có chứng chỉ hợp lệ được ký bởi tổ chức đáng tin cậy, kết nối sẽ bị từ chối nếu không khớp với chứng chỉ mong đợi. Điều này bảo vệ hiệu quả chống lại các cuộc tấn công Man-in-the-Middle (MITM). Trong môi trường phát triển, thường cần tạm thời bỏ qua cơ chế này. Các phương pháp tốt nhất: 1) chỉ vô hiệu hóa pinning trong bản build debug qua build variant, 2) sử dụng Network Security Config với debug-overrides để cho phép chứng chỉ khác, 3) thêm chứng chỉ phát triển tạm thời vào pin-set. Trong production, không bao giờ được vô hiệu hóa SSL Pinning.

### #527. Làm thế nào để phát hiện thiết bị đã root hoặc ứng dụng đã bị sửa đổi?
**Mức độ:** `Senior`

Để phát hiện thiết bị đã root: 1) Kiểm tra binary su trong đường dẫn hệ thống (/system/bin/su, /system/xbin/su), 2) Tìm ứng dụng root (Magisk, SuperSU), 3) Kiểm tra build tags (test-keys). Để phát hiện ứng dụng bị sửa đổi: 1) Xác minh chữ ký APK (PackageManager.getPackageInfo với GET_SIGNATURES), 2) Sử dụng Play Integrity API, 3) Tính checksum của các file quan trọng. Kết hợp nhiều kỹ thuật vì mỗi kỹ thuật có thể bị vượt qua riêng lẻ.

### #528. Làm thế nào để ngăn chặn SQL injection trong SQLite?
**Mức độ:** `Senior`

Sử dụng truy vấn tham số hóa với placeholder (?): db.query(table, columns, "id = ?", arrayOf(userId), ...) hoặc rawQuery("SELECT * FROM users WHERE id = ?", arrayOf(userId)). KHÔNG BAO GIỜ nối chuỗi. Room tự động tạo các truy vấn tham số hóa an toàn.

### #529. android:allowBackup là gì và những rủi ro là gì?
**Mức độ:** `Senior`

android:allowBackup="true" (mặc định trong AndroidManifest.xml) cho phép Google tự động sao lưu dữ liệu ứng dụng (SharedPreferences, cơ sở dữ liệu, file nội bộ). Rủi ro: nếu ứng dụng chứa dữ liệu nhạy cảm, chúng có thể bị trích xuất qua ADB backup (adb backup -apk com.app) hoặc khôi phục trên thiết bị khác. Giải pháp: allowBackup="false" cho ứng dụng nhạy cảm, hoặc android:fullBackupContent với các loại trừ có mục tiêu để bảo vệ các file cụ thể.

### #530. Những rủi ro của các component được export là gì?
**Mức độ:** `Senior`

Các component với android:exported="true" hoặc Intent filter có thể được truy cập bởi các ứng dụng khác. Rủi ro: 1) Rò rỉ dữ liệu qua Intent extras, 2) Hành động trái phép, 3) Intent spoofing. Bảo vệ: exported="false" nếu không cần thiết, xác thực dữ liệu Intent, xác minh người gọi (checkCallingPermission), sử dụng custom permission.

### #531. Những rủi ro khi sử dụng addJavascriptInterface trong WebView là gì?
**Mức độ:** `Senior`

addJavascriptInterface cho phép phơi bày các phương thức Java/Kotlin cho JavaScript được tải trong WebView. Điều này có thể dẫn đến các lỗ hổng bảo mật nghiêm trọng: 1) Tấn công XSS có thể thực thi mã native tùy ý, 2) Trên các phiên bản Android < 4.2, interface được phơi bày có thể cho phép truy cập dựa trên reflection đến các API nhạy cảm. Giải pháp: 1) Tránh sử dụng nếu có thể, 2) Luôn gắn annotation @JavascriptInterface cho các phương thức, 3) Xác thực tất cả đầu vào, 4) Chỉ tải nội dung HTTPS đáng tin cậy.

### #532. Sự khác biệt giữa Deep Links và App Links là gì?
**Mức độ:** `Senior`

Deep Links sử dụng scheme tùy chỉnh (ví dụ: myapp://) để mở ứng dụng từ một liên kết. Chúng không xác minh quyền sở hữu tên miền và thường hiển thị hộp thoại chọn ứng dụng. App Links (Android 6+) sử dụng liên kết HTTP/HTTPS gắn với tên miền đã xác minh thông qua file assetlinks.json được lưu trữ trên máy chủ. Điều này cho phép mở ứng dụng tự động mà không cần hộp thoại, cải thiện bảo mật và chứng minh quyền sở hữu tên miền.

### #533. Các chiến lược làm rối mã cho API key là gì?
**Mức độ:** `Senior`

API key không bao giờ nên được lưu trữ dưới dạng văn bản thuần trong mã nguồn. Các chiến lược bảo vệ: 1) NDK: lưu trữ khóa trong mã native (C/C++) để khiến việc dịch ngược khó hơn, 2) Mã hóa chuỗi: mã hóa khóa và chỉ giải mã khi runtime, 3) Backend proxy: không bao giờ phơi bày khóa trong ứng dụng và định tuyến yêu cầu qua backend proxy (an toàn nhất), 4) Chia khóa: chia khóa thành nhiều phần trong các file khác nhau, 5) BuildConfig + gradle.properties: inject khóa vào lúc build thay vì hardcode.
