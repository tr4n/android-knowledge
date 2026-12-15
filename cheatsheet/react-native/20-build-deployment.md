# 20. Build & Deployment

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#388** (`Mid-level`) — Sự khác biệt chính giữa build Debug và build Release trong React Native là gì?
- **#389** (`Mid-level`) — Tệp nào chứa cấu hình build Android trong một dự án React Native?
- **#390** (`Mid-level`) — Làm thế nào để tạo tệp AAB (Android App Bundle) để phát hành lên Play Store?
- **#391** (`Mid-level`) — Vai trò của tệp Podfile trong một dự án React Native iOS là gì?
- **#392** (`Mid-level`) — Lệnh nào tạo bản build iOS Release từ terminal?
- **#393** (`Mid-level`) — Vai trò của provisioning profile trong quy trình ký iOS là gì?
- **#394** (`Mid-level`) — Làm thế nào để cấu hình ký tự động trong Xcode cho một dự án React Native?
- **#395** (`Mid-level`) — Sự khác biệt giữa TestFlight và phân phối Ad Hoc trên iOS là gì?
- **#396** (`Mid-level`) — Làm thế nào để cấu hình build variants (flavors) trên Android trong React Native?
- **#397** (`Mid-level`) — Vai trò của tệp keystore trong việc ký ứng dụng Android là gì?
- **#398** (`Mid-level`) — EAS Build là gì và nó có những lợi ích gì cho React Native?
- **#399** (`Mid-level`) — Làm thế nào để cấu hình biến môi trường cho các bản build khác nhau trong React Native?
- **#400** (`Mid-level`) — Sự khác biệt giữa versionCode và versionName trên Android là gì?
- **#401** (`Mid-level`) — Làm thế nào để gửi một ứng dụng lên Play Store qua dòng lệnh?
- **#402** (`Mid-level`) — Vai trò của ProGuard/R8 trong một bản build Android Release là gì?
- **#403** (`Mid-level`) — Làm thế nào để cấu hình file eas.json cho các build profile khác nhau?
- **#404** (`Mid-level`) — Làm thế nào để bật Hermes làm engine JavaScript trong một dự án React Native?
- **#405** (`Mid-level`) — Các bước để chuẩn bị một ứng dụng iOS cho việc gửi lên App Store là gì?
- **#406** (`Mid-level`) — Làm thế nào để cấu hình scheme trong Xcode để quản lý các môi trường khác nhau?
- **#407** (`Mid-level`) — Làm thế nào để khắc phục lỗi 'Unable to boot simulator' trong quá trình build iOS?

---

## Câu hỏi & Câu trả lời nhanh

### #388. Sự khác biệt chính giữa build Debug và build Release trong React Native là gì?
**Mức độ:** `Mid-level`

Build Debug bao gồm các công cụ phát triển như debugger, Hot Reload, và bundle JavaScript được phục vụ bởi Metro. Build Release được tối ưu hóa cho production: JavaScript được minify và đưa vào bundle của ứng dụng, các công cụ phát triển bị tắt, và các tối ưu hóa hiệu năng được kích hoạt (Hermes biên dịch sẵn, ProGuard trên Android).

### #389. Tệp nào chứa cấu hình build Android trong một dự án React Native?
**Mức độ:** `Mid-level`

Tệp android/app/build.gradle chứa cấu hình build Android chính: phiên bản ứng dụng, SDK đích, dependency, build variant, cấu hình ký, và tùy chọn ProGuard. Tệp android/build.gradle chứa các cấu hình toàn cục của dự án như phiên bản công cụ Gradle và repository.

### #390. Làm thế nào để tạo tệp AAB (Android App Bundle) để phát hành lên Play Store?
**Mức độ:** `Mid-level`

Lệnh cd android && ./gradlew bundleRelease tạo một tệp AAB trong android/app/build/outputs/bundle/release/. Định dạng AAB là bắt buộc cho các ứng dụng mới trên Play Store kể từ năm 2021. Google Play sử dụng định dạng này để tạo các APK được tối ưu hóa theo cấu hình thiết bị, giảm đáng kể kích thước tải xuống cho người dùng.

### #391. Vai trò của tệp Podfile trong một dự án React Native iOS là gì?
**Mức độ:** `Mid-level`

Podfile định nghĩa các dependency CocoaPods cho dự án iOS, bao gồm các pod React Native và thư viện native của bên thứ ba. Nó chỉ định phiên bản iOS tối thiểu, cấu hình workspace, và các post-install script cần thiết cho React Native. Chạy pod install trong thư mục ios sẽ cài đặt các dependency và tạo tệp .xcworkspace.

### #392. Lệnh nào tạo bản build iOS Release từ terminal?
**Mức độ:** `Mid-level`

Lệnh xcodebuild với các tham số -workspace, -scheme, -configuration Release và archive tạo ra một bản build iOS phục vụ production. Để tạo tệp IPA có thể phân phối, sau đó hãy dùng xcodebuild -exportArchive. Ngoài ra, Xcode thông qua Product > Archive cung cấp giao diện đồ họa cho cùng quy trình này.

### #393. Vai trò của provisioning profile trong quy trình ký iOS là gì?
**Mức độ:** `Mid-level`

Một provisioning profile liên kết một App ID, một chứng chỉ nhà phát triển và một danh sách các thiết bị được cấp phép (cho development/ad-hoc). Nó định nghĩa các capabilities của ứng dụng (push notifications, Sign in with Apple, v.v.) và xác định cách ứng dụng có thể được phân phối. Các profile phân phối App Store không bao gồm danh sách thiết bị vì ứng dụng dành cho tất cả người dùng.

### #394. Làm thế nào để cấu hình ký tự động trong Xcode cho một dự án React Native?
**Mức độ:** `Mid-level`

Trong Xcode, bật Automatically manage signing trong tab Signing & Capabilities của target ứng dụng. Chọn nhóm nhà phát triển Apple liên kết với tài khoản. Xcode tự động tạo và quản lý các chứng chỉ, App ID và provisioning profile. Tùy chọn này đơn giản hóa việc phát triển, nhưng việc ký thủ công thường được ưu tiên cho các bản build CI/CD.

### #395. Sự khác biệt giữa TestFlight và phân phối Ad Hoc trên iOS là gì?
**Mức độ:** `Mid-level`

TestFlight cho phép phân phối các bản beta đến tối đa 10.000 người kiểm thử bên ngoài mà không cần đăng ký UDID của họ, với cập nhật tự động và hết hạn sau 90 ngày. Phân phối Ad Hoc yêu cầu đăng ký từng UDID trong provisioning profile (giới hạn 100 thiết bị mỗi năm), cần cài đặt thủ công và không có thời hạn hết hạn tự động.

### #396. Làm thế nào để cấu hình build variants (flavors) trên Android trong React Native?
**Mức độ:** `Mid-level`

Product flavors được cấu hình trong android/app/build.gradle bên trong khối productFlavors. Mỗi flavor có thể có applicationId, versionName, tài nguyên và cấu hình riêng. Khi kết hợp với các build types (debug/release), chúng tạo ra các variant như devDebug, prodRelease. Flavors cho phép quản lý nhiều môi trường (dev, staging, prod) trong cùng một dự án.

### #397. Vai trò của tệp keystore trong việc ký ứng dụng Android là gì?
**Mức độ:** `Mid-level`

Keystore là một tệp an toàn chứa các khóa riêng tư dùng để ký ứng dụng. Mỗi ứng dụng được phát hành trên Play Store phải được ký bằng cùng một khóa trong suốt vòng đời của nó. Mất keystore đồng nghĩa với việc không thể phát hành bản cập nhật nữa. Google Play App Signing cho phép ủy quyền quản lý khóa cho Google để tăng cường bảo mật.

### #398. EAS Build là gì và nó có những lợi ích gì cho React Native?
**Mức độ:** `Mid-level`

EAS Build (Expo Application Services) là một dịch vụ cloud biên dịch các ứng dụng React Native trên máy chủ của Expo. Nó loại bỏ nhu cầu cài đặt Xcode hay Android Studio cục bộ, tự động quản lý chứng chỉ ký, và hỗ trợ build cho cả trình giả lập lẫn thiết bị thật. EAS đơn giản hóa CI/CD và cho phép các nhóm không có Mac tạo bản build iOS.

### #399. Làm thế nào để cấu hình biến môi trường cho các bản build khác nhau trong React Native?
**Mức độ:** `Mid-level`

Thư viện react-native-config cho phép định nghĩa biến trong các tệp .env, .env.staging, .env.production. Các biến này có thể được truy cập qua Config.API_URL trong mã JavaScript và có thể được tiêm vào mã native. Đối với các bản build, dùng ENVFILE=.env.production npx react-native run-android sẽ chọn tệp phù hợp.

### #400. Sự khác biệt giữa versionCode và versionName trên Android là gì?
**Mức độ:** `Mid-level`

versionCode là một số nguyên tăng dần được Play Store sử dụng để xác định xem một phiên bản có mới hơn phiên bản khác hay không. Nó phải tăng lên sau mỗi lần phát hành. versionName là một chuỗi hiển thị cho người dùng (ví dụ: 1.2.3) thường tuân theo versioning ngữ nghĩa. Play Store sẽ từ chối các bản tải lên nếu versionCode không cao hơn phiên bản đã phát hành.

### #401. Làm thế nào để gửi một ứng dụng lên Play Store qua dòng lệnh?
**Mức độ:** `Mid-level`

Fastlane với plugin supply cho phép tự động gửi lên Play Store. Lệnh fastlane supply --aab app.aab --track production tải bundle lên. Cần cấu hình một tài khoản dịch vụ Google Cloud với quyền Play Console. EAS Submit cung cấp một giải pháp thay thế với eas submit -p android, cũng xử lý việc xác thực.

### #402. Vai trò của ProGuard/R8 trong một bản build Android Release là gì?
**Mức độ:** `Mid-level`

ProGuard (được thay thế bởi R8) là một công cụ tối ưu hóa giúp minify mã Java/Kotlin, loại bỏ mã không sử dụng (tree shaking) và làm rối tên lớp và phương thức. Điều này giảm kích thước APK và khiến việc reverse engineering khó hơn. Nó được bật mặc định trong Release thông qua minifyEnabled true trong build.gradle.

### #403. Làm thế nào để cấu hình file eas.json cho các build profile khác nhau?
**Mức độ:** `Mid-level`

File eas.json ở thư mục gốc của dự án định nghĩa các build profile của EAS. Mỗi profile (development, preview, production) có thể chỉ định cách phân phối (store, internal, simulator), biến môi trường, update channel và các tùy chọn build iOS/Android. Lệnh eas build --profile production sử dụng profile đã chỉ định.

### #404. Làm thế nào để bật Hermes làm engine JavaScript trong một dự án React Native?
**Mức độ:** `Mid-level`

Hermes được bật mặc định kể từ React Native 0.70. Với các phiên bản cũ hơn, hãy đặt hermesEnabled: true trong android/app/build.gradle và cài hermes-engine qua Podfile iOS. Hermes cải thiện hiệu năng khởi động nhờ biên dịch AOT JavaScript thành bytecode, giảm mức tiêu thụ bộ nhớ và kích thước ứng dụng.

### #405. Các bước để chuẩn bị một ứng dụng iOS cho việc gửi lên App Store là gì?
**Mức độ:** `Mid-level`

Chuẩn bị App Store Connect với metadata (screenshots, mô tả, danh mục), tạo bản build Archive được ký bằng App Store Distribution profile, rồi tải lên qua Xcode Organizer hoặc altool/Transporter. Cấu hình thông tin giá, export compliance và gửi để xét duyệt. Quy trình xét duyệt của Apple thường mất 24-48 giờ.

### #406. Làm thế nào để cấu hình scheme trong Xcode để quản lý các môi trường khác nhau?
**Mức độ:** `Mid-level`

Các scheme của Xcode cho phép định nghĩa các cấu hình build riêng biệt. Tạo các scheme (Dev, Staging, Prod) qua Product > Scheme > Manage Schemes. Mỗi scheme có thể dùng một cấu hình khác nhau với biến môi trường, các tệp Info.plist riêng và build settings cụ thể. Các scheme được kết hợp với các cấu hình Debug và Release.

### #407. Làm thế nào để khắc phục lỗi 'Unable to boot simulator' trong quá trình build iOS?
**Mức độ:** `Mid-level`

Lỗi này thường xảy ra khi simulator bị hỏng hoặc khi nhiều tiến trình cùng cố gắng truy cập nó. Các giải pháp bao gồm: đóng và mở lại Simulator, chạy xcrun simctl shutdown all rồi xcrun simctl erase all để đặt lại, hoặc xóa thư mục ~/Library/Developer/CoreSimulator/Devices. Cũng hãy kiểm tra Xcode được cấu hình đúng bằng xcode-select.
