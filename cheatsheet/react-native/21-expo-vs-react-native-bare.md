# 21. Expo vs React Native Bare

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#408** (`Mid-level`) — Sự khác biệt chính giữa Expo managed workflow và bare React Native workflow là gì?
- **#409** (`Mid-level`) — Ứng dụng Expo Go là gì và hạn chế chính của nó là gì?
- **#410** (`Mid-level`) — Mục đích của lệnh expo prebuild trong một dự án Expo là gì?
- **#411** (`Mid-level`) — Development build trong hệ sinh thái Expo là gì?
- **#412** (`Mid-level`) — config plugins được dùng để làm gì trong Expo?
- **#413** (`Mid-level`) — Sự khác biệt giữa EAS Build và build cục bộ với Xcode/Android Studio là gì?
- **#414** (`Mid-level`) — Expo Modules API là gì và nó giải quyết vấn đề gì?
- **#415** (`Mid-level`) — Khi nào nên sử dụng workflow bare thay vì Expo managed?
- **#416** (`Mid-level`) — EAS Update là gì và nó khác với bản cập nhật truyền thống qua app store như thế nào?
- **#417** (`Mid-level`) — Tệp cấu hình nào định nghĩa metadata và cài đặt của một ứng dụng Expo?
- **#418** (`Mid-level`) — Làm thế nào để thêm một quyền native (như camera) trong một dự án Expo managed?
- **#419** (`Mid-level`) — EAS Submit là gì và nó mang lại lợi ích gì?
- **#420** (`Mid-level`) — Làm thế nào để tạo một config plugin tùy chỉnh để sửa đổi cấu hình native iOS?
- **#421** (`Mid-level`) — Chiến lược được khuyến nghị để quản lý các thư mục native do prebuild tạo ra là gì?
- **#422** (`Mid-level`) — Fingerprint trong ngữ cảnh EAS Update là gì?
- **#423** (`Mid-level`) — Làm thế nào để sử dụng một thư viện có mã native tùy chỉnh trong một dự án Expo managed?
- **#424** (`Mid-level`) — Vai trò của tệp eas.json trong một dự án Expo là gì?
- **#425** (`Mid-level`) — Nên dùng lệnh nào để khởi tạo một dự án Expo mới với template mặc định?

---

## Câu hỏi & Câu trả lời nhanh

### #408. Sự khác biệt chính giữa Expo managed workflow và bare React Native workflow là gì?
**Mức độ:** `Mid-level`

Expo managed workflow trừu tượng hóa cấu hình native (ios/ và android/) và tự động xử lý các phụ thuộc native thông qua Expo Go hoặc EAS cloud build. Bare workflow phơi bày các thư mục native đầy đủ, cung cấp toàn quyền kiểm soát mã native nhưng yêu cầu cấu hình và bảo trì thủ công các dự án Xcode và Android Studio.

### #409. Ứng dụng Expo Go là gì và hạn chế chính của nó là gì?
**Mức độ:** `Mid-level`

Expo Go là một ứng dụng client có thể tải xuống từ App Store và Play Store, cho phép kiểm thử tức thì các dự án Expo mà không cần build native. Hạn chế chính của nó là chỉ hỗ trợ các native module có trong SDK Expo. Các thư viện có mã native tùy chỉnh không hoạt động trong Expo Go, do đó cần đến một development build tùy chỉnh thay thế.

### #410. Mục đích của lệnh expo prebuild trong một dự án Expo là gì?
**Mức độ:** `Mid-level`

Lệnh expo prebuild tạo ra các thư mục native ios/ và android/ từ cấu hình app.json/app.config.js và config plugins. Đây là khái niệm Continuous Native Generation (CNG): các thư mục native được tạo theo nhu cầu thay vì được duy trì thủ công. Điều này cho phép có một dự án managed với khả năng bare khi cần thiết.

### #411. Development build trong hệ sinh thái Expo là gì?
**Mức độ:** `Mid-level`

Một development build là phiên bản debug tùy chỉnh của ứng dụng có bao gồm expo-dev-client. Khác với Expo Go, nó chứa chính xác các native module của dự án, cho phép sử dụng các thư viện có mã native tùy chỉnh. Nó cung cấp những tính năng phát triển nhanh tương tự (Hot Reload, debugging) đồng thời hỗ trợ bất kỳ dependency native nào.

### #412. config plugins được dùng để làm gì trong Expo?
**Mức độ:** `Mid-level`

Config plugins tự động sửa đổi cấu hình native (Info.plist, AndroidManifest.xml, build.gradle, v.v.) trong quá trình thực thi prebuild. Chúng đóng gói các sửa đổi native cần thiết cho một tính năng (permissions, entitlements, cài đặt SDK) một cách khai báo trong app.config.js, tránh việc thay đổi thủ công các file native.

### #413. Sự khác biệt giữa EAS Build và build cục bộ với Xcode/Android Studio là gì?
**Mức độ:** `Mid-level`

EAS Build biên dịch ứng dụng trên các máy chủ đám mây của Expo, không yêu cầu Xcode hay Android Studio cục bộ. Các build có thể tái lập nhờ môi trường được chuẩn hóa. Build cục bộ yêu cầu cài đặt các công cụ native (macOS cho iOS) nhưng mang lại nhiều quyền kiểm soát hơn và tránh thời gian chờ hàng đợi của máy chủ đám mây.

### #414. Expo Modules API là gì và nó giải quyết vấn đề gì?
**Mức độ:** `Mid-level`

Expo Modules API là một framework hiện đại để tạo các module native React Native bằng Swift và Kotlin thay vì Objective-C và Java. Nó đơn giản hóa đáng kể việc tạo bridge native với API khai báo, quản lý bộ nhớ tự động và hỗ trợ các kiểu Swift/Kotlin hiện đại. Nó thay thế hệ thống bridge React Native cũ.

### #415. Khi nào nên sử dụng workflow bare thay vì Expo managed?
**Mức độ:** `Mid-level`

workflow bare được khuyến nghị khi ứng dụng yêu cầu các sửa đổi native rất cụ thể không được config plugins hỗ trợ, tích hợp với các SDK độc quyền phức tạp, hoặc kiểm soát toàn bộ quá trình build. Tuy nhiên, với những cải tiến của prebuild và config plugins, nhiều trường hợp sử dụng không còn cần workflow bare nữa.

### #416. EAS Update là gì và nó khác với bản cập nhật truyền thống qua app store như thế nào?
**Mức độ:** `Mid-level`

EAS Update cho phép đẩy các bản cập nhật JavaScript và asset trực tiếp đến người dùng mà không cần qua store (cập nhật over-the-air). Các bản cập nhật diễn ra tức thì, tránh được độ trễ xét duyệt của store. Tuy nhiên, chỉ có thể cập nhật mã JavaScript; các thay đổi mã native vẫn yêu cầu một bản build mới gửi lên store.

### #417. Tệp cấu hình nào định nghĩa metadata và cài đặt của một ứng dụng Expo?
**Mức độ:** `Mid-level`

Tệp app.json (hoặc app.config.js/ts cho cấu hình động) định nghĩa metadata của ứng dụng: tên, slug, phiên bản, biểu tượng, splash screen, quyền và plugin. app.config.js cho phép sử dụng biến môi trường và logic JavaScript cho cấu hình. Tệp này được prebuild đọc để tạo các dự án native.

### #418. Làm thế nào để thêm một quyền native (như camera) trong một dự án Expo managed?
**Mức độ:** `Mid-level`

Trong Expo managed, các quyền được cấu hình qua app.json/app.config.js trong các phần ios.infoPlist và android.permissions, hoặc thông qua config plugins do các package cung cấp (như expo-camera). config plugin tự động sửa đổi Info.plist và AndroidManifest.xml trong quá trình prebuild, mà không cần chỉnh sửa thủ công các tệp native.

### #419. EAS Submit là gì và nó mang lại lợi ích gì?
**Mức độ:** `Mid-level`

EAS Submit tự động hóa việc gửi build lên các store (App Store Connect và Google Play Console). Nó quản lý metadata, screenshot và credentials theo cách lập trình thông qua eas.json. Lợi ích chính là tự động hóa quy trình release trong một pipeline CI/CD, giảm lỗi thủ công và thời gian xuất bản.

### #420. Làm thế nào để tạo một config plugin tùy chỉnh để sửa đổi cấu hình native iOS?
**Mức độ:** `Mid-level`

Một config plugin tùy chỉnh là một hàm JavaScript sử dụng các API của @expo/config-plugins để sửa đổi các tệp native. Đối với iOS, dùng withInfoPlist, withEntitlementsPlist, withXcodeProject, v.v. Plugin nhận config Expo và trả về một config đã sửa đổi. Sau đó nó được tham chiếu trong mảng plugins của app.config.js.

### #421. Chiến lược được khuyến nghị để quản lý các thư mục native do prebuild tạo ra là gì?
**Mức độ:** `Mid-level`

Chiến lược được khuyến nghị là thêm ios/ và android/ vào .gitignore và tạo lại chúng trong mỗi lần build qua prebuild. Điều này đảm bảo các thư mục native luôn được đồng bộ với app.config.js và các plugin. Các sửa đổi native nên được thực hiện thông qua config plugins, không trực tiếp trong các thư mục. Cách tiếp cận này được gọi là Continuous Native Generation (CNG).

### #422. Fingerprint trong ngữ cảnh EAS Update là gì?
**Mức độ:** `Mid-level`

Fingerprint là một hash duy nhất biểu thị trạng thái của mã native của ứng dụng. EAS Update sử dụng nó để đảm bảo các bản cập nhật OTA tương thích với build đã cài đặt. Nếu mã native thay đổi (dependency native mới, config plugin được sửa đổi), fingerprint thay đổi và cần một build mới trước khi nhận được các update.

### #423. Làm thế nào để sử dụng một thư viện có mã native tùy chỉnh trong một dự án Expo managed?
**Mức độ:** `Mid-level`

Để sử dụng một thư viện có mã native tùy chỉnh, hãy tạo một development build thay vì dùng Expo Go. Cài đặt thư viện, chạy eas build --profile development để tạo một build bao gồm mã native, sau đó dùng development build đó để kiểm thử. Lý tưởng nhất là thư viện nên cung cấp một config plugin tương thích.

### #424. Vai trò của tệp eas.json trong một dự án Expo là gì?
**Mức độ:** `Mid-level`

Tệp eas.json cấu hình các profile build cho EAS Build và EAS Submit. Mỗi profile (development, preview, production) định nghĩa các tùy chọn build: phân phối (store, internal), nền tảng, credentials, biến môi trường. Nó cho phép có các cấu hình khác nhau cho phát triển, kiểm thử nội bộ và production mà không cần sửa đổi app.config.js.

### #425. Nên dùng lệnh nào để khởi tạo một dự án Expo mới với template mặc định?
**Mức độ:** `Mid-level`

Lệnh npx create-expo-app tạo một dự án Expo mới với cấu hình hiện đại được khuyến nghị. Nó khởi tạo một dự án với TypeScript, các tệp cấu hình Expo và cấu trúc thư mục chuẩn. Thêm --template để chọn một template cụ thể (blank, tabs, v.v.) hoặc dùng wizard tương tác mặc định.
