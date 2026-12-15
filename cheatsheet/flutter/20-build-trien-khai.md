# 20. Build & Triển khai

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#388** (`Mid-level`) — Lệnh nào tạo bản build release cho Android?
- **#389** (`Mid-level`) — Android App Bundle (.aab) là gì so với APK?
- **#390** (`Mid-level`) — Cấu hình phiên bản ứng dụng Flutter cho Android và iOS ở đâu?
- **#391** (`Mid-level`) — Flavors trong Flutter dùng để làm gì?
- **#392** (`Mid-level`) — Làm thế nào để chạy ứng dụng Flutter với một flavor cụ thể?
- **#393** (`Mid-level`) — Tệp nào chứa cấu hình ký cho bản build release Android?
- **#394** (`Mid-level`) — Làm thế nào để tạo keystore để ký ứng dụng Android?
- **#395** (`Mid-level`) — Lệnh nào tạo bản build iOS cho App Store?
- **#396** (`Mid-level`) — Sự khác biệt giữa các chế độ biên dịch debug, profile và release trong Flutter là gì?
- **#397** (`Mid-level`) — Làm thế nào để cấu hình các URL API khác nhau theo môi trường (dev/staging/prod)?
- **#398** (`Mid-level`) — Vai trò của tệp Podfile trong một dự án Flutter iOS là gì?
- **#399** (`Mid-level`) — Làm thế nào để bật obfuscation mã Dart trong bản build release?
- **#400** (`Mid-level`) — Cấu hình biểu tượng ứng dụng trong một dự án Flutter ở đâu?
- **#401** (`Mid-level`) — Làm thế nào để giảm kích thước bản build Android của Flutter?
- **#402** (`Mid-level`) — Công cụ nào tự động hóa việc triển khai iOS và Android?
- **#403** (`Mid-level`) — Làm thế nào để phân tích kích thước bản build Flutter nhằm xác định các phụ thuộc cồng kềnh?

---

## Câu hỏi & Câu trả lời nhanh

### #388. Lệnh nào tạo bản build release cho Android?
**Mức độ:** `Mid-level`

Lệnh flutter build apk --release tạo ra một APK được tối ưu cho production. Bản build này bật các tối ưu hóa biên dịch như tree shaking và minification mã Dart. Để phân phối trên Play Store, nên dùng flutter build appbundle --release để tạo Android App Bundle được tối ưu hơn.

### #389. Android App Bundle (.aab) là gì so với APK?
**Mức độ:** `Mid-level`

Android App Bundle là một định dạng phát hành cho phép Google Play tạo các APK được tối ưu cho từng cấu hình thiết bị. Play Store tạo các APK riêng dựa trên kiến trúc CPU, mật độ màn hình và ngôn ngữ, giúp giảm kích thước tải về trung bình 15-20% so với APK toàn cục.

### #390. Cấu hình phiên bản ứng dụng Flutter cho Android và iOS ở đâu?
**Mức độ:** `Mid-level`

Tệp pubspec.yaml tập trung phiên bản ứng dụng với định dạng version: 1.0.0+1, trong đó 1.0.0 là versionName (hiển thị cho người dùng) và +1 là versionCode/buildNumber (số nội bộ). Flutter tự động đồng bộ các giá trị này sang build.gradle cho Android và Info.plist cho iOS trong quá trình build.

### #391. Flavors trong Flutter dùng để làm gì?
**Mức độ:** `Mid-level`

Flavors cho phép tạo nhiều biến thể của cùng một ứng dụng với các cấu hình khác nhau (định danh ứng dụng, biểu tượng, tên, URL API). Điều này hữu ích để quản lý các môi trường (dev, staging, prod) hoặc các phiên bản (miễn phí, premium). Mỗi flavor có thể có tài nguyên, asset và cài đặt build riêng trong khi vẫn chia sẻ cùng một mã nguồn.

### #392. Làm thế nào để chạy ứng dụng Flutter với một flavor cụ thể?
**Mức độ:** `Mid-level`

Lệnh flutter run --flavor khởi chạy ứng dụng với một flavor cụ thể. Ví dụ, flutter run --flavor development khởi chạy biến thể development. Lệnh này phải được kết hợp với cấu hình flavor trong build.gradle cho Android và schemes/configurations trong Xcode cho iOS.

### #393. Tệp nào chứa cấu hình ký cho bản build release Android?
**Mức độ:** `Mid-level`

Cấu hình ký cho Android được thực hiện trong android/app/build.gradle thông qua khối signingConfigs. Tại đây định nghĩa keystore, mật khẩu của nó, alias khóa và mật khẩu khóa. Vì lý do bảo mật, các giá trị nhạy cảm nên được lưu trong tệp key.properties riêng (không commit) và tham chiếu qua biến.

### #394. Làm thế nào để tạo keystore để ký ứng dụng Android?
**Mức độ:** `Mid-level`

Lệnh keytool của Java cho phép tạo keystore với tùy chọn -genkey. Bạn phải chỉ định thuật toán (RSA), kích thước khóa (tối thiểu 2048 bit), thời hạn hiệu lực (khuyến nghị 10000 ngày cho Play Store) và alias. Keystore phải được bảo quản cẩn thận vì nó cần thiết cho tất cả các bản cập nhật ứng dụng trong tương lai.

### #395. Lệnh nào tạo bản build iOS cho App Store?
**Mức độ:** `Mid-level`

Lệnh flutter build ipa tạo ra một archive iOS sẵn sàng để phân phối trên App Store. Nó tạo tệp .ipa trong build/ios/ipa/. Lệnh này yêu cầu một máy Mac có Xcode được cấu hình, một chứng chỉ phân phối Apple hợp lệ và một provisioning profile App Store. Sau đó tệp có thể được tải lên qua Transporter hoặc Xcode.

### #396. Sự khác biệt giữa các chế độ biên dịch debug, profile và release trong Flutter là gì?
**Mức độ:** `Mid-level`

Debug bật hot reload, assertion và debugging nhưng không có tối ưu hóa. Profile bật các tối ưu hóa của release trong khi vẫn giữ thông tin profiling để phân tích hiệu năng bằng DevTools. Release áp dụng tất cả các tối ưu hóa (tree shaking, minification, biên dịch AOT) để có kích thước tối thiểu và hiệu năng tối đa trong production.

### #397. Làm thế nào để cấu hình các URL API khác nhau theo môi trường (dev/staging/prod)?
**Mức độ:** `Mid-level`

Tùy chọn --dart-define cho phép truyền các biến môi trường tại thời điểm biên dịch. Ví dụ, flutter run --dart-define=API_URL=https://api.dev.com. Các giá trị này có thể truy cập qua String.fromEnvironment hoặc bool.fromEnvironment trong mã Dart. Cách tiếp cận này được ưu tiên hơn các tệp cấu hình vì giá trị được nhúng tại thời điểm biên dịch.

### #398. Vai trò của tệp Podfile trong một dự án Flutter iOS là gì?
**Mức độ:** `Mid-level`

Podfile là tệp cấu hình của CocoaPods, trình quản lý phụ thuộc của iOS. Nó định nghĩa phiên bản iOS tối thiểu, các phụ thuộc native của plugin Flutter và các cấu hình build. Khi một plugin Flutter sử dụng mã native iOS, các phụ thuộc CocoaPods của nó được thêm tự động. Lệnh pod install cài đặt các phụ thuộc này.

### #399. Làm thế nào để bật obfuscation mã Dart trong bản build release?
**Mức độ:** `Mid-level`

Các cờ --obfuscate và --split-debug-info cho phép bật obfuscation. Obfuscation đổi tên các symbol để khiến mã khó dịch ngược hơn. Cờ --split-debug-info trích xuất thông tin debug ra một thư mục riêng, cần thiết để symbolize các stack trace trong khi vẫn giữ APK/IPA được obfuscate.

### #400. Cấu hình biểu tượng ứng dụng trong một dự án Flutter ở đâu?
**Mức độ:** `Mid-level`

Package flutter_launcher_icons giúp đơn giản hóa việc tạo biểu tượng cho tất cả nền tảng. Nó được cấu hình trong pubspec.yaml dưới khóa flutter_launcher_icons với đường dẫn đến ảnh nguồn. Lệnh flutter pub run flutter_launcher_icons tự động tạo tất cả các kích thước cần thiết cho Android (mipmap) và iOS (Assets.xcassets).

### #401. Làm thế nào để giảm kích thước bản build Android của Flutter?
**Mức độ:** `Mid-level`

Cờ --target-platform cho phép nhắm vào các kiến trúc cụ thể thay vì tất cả (arm64-v8a, armeabi-v7a, x86_64). Dùng --split-per-abi tạo một APK cho mỗi kiến trúc, giảm mỗi tệp khoảng 40%. App Bundle (.aab) còn hiệu quả hơn vì Play Store chỉ cung cấp mã cho kiến trúc của thiết bị.

### #402. Công cụ nào tự động hóa việc triển khai iOS và Android?
**Mức độ:** `Mid-level`

Fastlane là công cụ tiêu chuẩn để tự động hóa việc triển khai mobile. Nó quản lý chứng chỉ iOS, provisioning profile, build, ký và tải lên App Store Connect và Google Play Console. Các tệp Fastfile định nghĩa các lane (script) cho từng loại triển khai. Codemagic là một giải pháp cloud thay thế dành riêng cho Flutter.

### #403. Làm thế nào để phân tích kích thước bản build Flutter nhằm xác định các phụ thuộc cồng kềnh?
**Mức độ:** `Mid-level`

Cờ --analyze-size tạo ra một báo cáo chi tiết về thành phần của bản build. Nó tạo một tệp JSON có thể phân tích bằng DevTools, trực quan hóa kích thước của từng package, asset và mã. Phân tích này giúp xác định các phụ thuộc cồng kềnh cần tối ưu hoặc thay thế, và xác minh rằng tree shaking hoạt động đúng.
