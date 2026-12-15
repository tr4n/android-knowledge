# 08. Android Gradle

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 26 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#197** (`Junior`) — Gradle trong Android là gì?
- **#198** (`Junior`) — Sự khác biệt giữa build.gradle (Project) và build.gradle (Module: app) là gì?
- **#199** (`Junior`) — applicationId trong Android là gì?
- **#200** (`Junior`) — Sự khác biệt giữa versionCode và versionName là gì?
- **#201** (`Junior`) — minSdk trong Android là gì?
- **#202** (`Junior`) — targetSdk trong Android là gì?
- **#203** (`Junior`) — compileSdk trong Android là gì?
- **#204** (`Junior`) — Sự khác biệt giữa implementation và api trong dependencies của Gradle là gì?
- **#205** (`Junior`) — testImplementation được sử dụng để làm gì trong dependencies của Gradle?
- **#206** (`Junior`) — BuildType trong Gradle là gì?
- **#207** (`Junior`) — Product Flavor trong Gradle là gì?
- **#208** (`Junior`) — Build Variant trong Gradle là gì?
- **#209** (`Junior`) — Việc ký (signing) của một ứng dụng Android được sử dụng để làm gì?
- **#210** (`Junior`) — Làm thế nào để cấu hình signing trong build.gradle?
- **#211** (`Junior`) — ProGuard trong Android là gì?
- **#212** (`Junior`) — R8 trong Android là gì?
- **#213** (`Junior`) — File gradle.properties được sử dụng để làm gì?
- **#214** (`Junior`) — 'Sync Gradle' trong Android Studio là gì?
- **#215** (`Junior`) — Các dependency được tải xuống bởi Gradle được lưu trữ ở đâu?
- **#216** (`Junior`) — Làm thế nào để thêm một dependency trong Gradle?
- **#217** (`Junior`) — File settings.gradle là gì?
- **#218** (`Junior`) — Làm thế nào để bật ProGuard/R8 trong một build release?
- **#219** (`Junior`) — BuildConfig trong Android là gì?
- **#220** (`Junior`) — Làm thế nào để loại trừ một dependency truyền tải trong Gradle?
- **#221** (`Junior`) — Sự khác biệt giữa APK và AAB (Android App Bundle) là gì?
- **#222** (`Junior`) — Làm thế nào để tạo một APK release được ký từ Android Studio?

---

## Câu hỏi & Câu trả lời nhanh

### #197. Gradle trong Android là gì?
**Mức độ:** `Junior`

Gradle là hệ thống build chính thức của Android. Nó tự động hóa việc biên dịch mã, quản lý dependency, đóng gói thành APK/AAB, ký và chạy tests. Gradle sử dụng các script (build.gradle) được viết bằng Groovy hoặc Kotlin DSL. Đây là một công cụ linh hoạt và mạnh mẽ thay thế các hệ thống cũ hơn như Ant hoặc Maven.

### #198. Sự khác biệt giữa build.gradle (Project) và build.gradle (Module: app) là gì?
**Mức độ:** `Junior`

build.gradle (Project): cấu hình TOÀN CỤC cho tất cả các module dự án. Xác định repositories (Maven, Google), các phiên bản plugin Gradle Android, các dependency chung. build.gradle (Module: app): cấu hình CỤ THỂ cho module app. Xác định applicationId, versionCode, minSdk, targetSdk, dependencies của module. Một dự án có thể có nhiều module, mỗi module có build.gradle riêng.

### #199. applicationId trong Android là gì?
**Mức độ:** `Junior`

applicationId là định danh DUY NHẤT của ứng dụng trên Google Play Store và trên thiết bị. Định dạng: com.company.appname. Hai ứng dụng có cùng applicationId không thể cùng tồn tại. applicationId được định nghĩa trong build.gradle: android { defaultConfig { applicationId 'com.example.app' } }. Đừng nhầm lẫn với tên package của mã (có thể khác).

### #200. Sự khác biệt giữa versionCode và versionName là gì?
**Mức độ:** `Junior`

versionCode: số nguyên NỘI BỘ cho hệ thống Android. Được sử dụng để xác định xem phiên bản có mới hơn không (ví dụ: 1, 2, 3...). PHẢI tăng mỗi lần phát hành. versionName: chuỗi CÔNG KHAI hiển thị cho người dùng (ví dụ: '1.0.0', '2.1.3'). Có thể tuân theo Semantic Versioning. Play Store sử dụng versionCode để phát hiện các bản cập nhật, versionName để hiển thị.

### #201. minSdk trong Android là gì?
**Mức độ:** `Junior`

minSdk (minSdkVersion) là phiên bản TỐI THIỂU của Android cần thiết để cài đặt ứng dụng. Ví dụ: minSdk 21 = Android 5.0 Lollipop tối thiểu. Các thiết bị có phiên bản thấp hơn KHÔNG THỂ cài đặt ứng dụng từ Play Store. minSdk càng thấp = đối tượng càng rộng, nhưng càng ít API mới có sẵn. Sự đánh đổi cần được tìm dựa trên nhu cầu.

### #202. targetSdk trong Android là gì?
**Mức độ:** `Junior`

targetSdk (targetSdkVersion) chỉ ra phiên bản Android mà ứng dụng đã được KIỂM THỬ và TỐI ƯU. Ứng dụng được hưởng lợi từ các tính năng mới đến phiên bản này. Nếu targetSdk thấp hơn phiên bản thiết bị, Android áp dụng chế độ tương thích. Google Play yêu cầu targetSdk gần đây (thường là phiên bản mới nhất - 1 năm). Ví dụ: targetSdk 34 = Android 14.

### #203. compileSdk trong Android là gì?
**Mức độ:** `Junior`

compileSdk (compileSdkVersion) là phiên bản Android SDK được sử dụng để BIÊN DỊCH ứng dụng. Xác định các API nào có sẵn trong quá trình phát triển. compileSdk phải >= targetSdk. Ví dụ: compileSdk 34 cho phép sử dụng các API Android 14 trong quá trình biên dịch. Việc thay đổi compileSdk không thay đổi hành vi runtime, không giống targetSdk.

### #204. Sự khác biệt giữa implementation và api trong dependencies của Gradle là gì?
**Mức độ:** `Junior`

implementation: dependency là PRIVATE đối với module. Các module khác không thể truy cập nó. Biên dịch nhanh hơn (biên dịch lại ít module hơn). Được KHUYẾN NGHỊ mặc định. api: dependency được PHƠI BÀY cho các module khác. Nếu module A sử dụng api cho LibX, module B phụ thuộc vào A có thể sử dụng LibX. Biên dịch chậm hơn. Chỉ sử dụng khi cần thiết (các thư viện được phơi bày trong API công khai).

### #205. testImplementation được sử dụng để làm gì trong dependencies của Gradle?
**Mức độ:** `Junior`

testImplementation thêm dependency CHỈ cho các test CỤC BỘ (src/test/). Dependency KHÔNG được bao gồm trong APK cuối. Được sử dụng cho JUnit, Mockito, v.v. Tương đương: androidTestImplementation cho instrumented tests (src/androidTest/). Lợi thế: giảm kích thước APK bằng cách loại trừ các thư viện test. Ví dụ: testImplementation 'junit:junit:4.13.2'.

### #206. BuildType trong Gradle là gì?
**Mức độ:** `Junior`

Một BuildType định nghĩa cách ứng dụng được XÂY DỰNG. Mặc định: debug và release. debug: cho phát triển, có logs, có thể debug, được ký bằng debug key. release: cho production, được tối ưu (ProGuard/R8), được ký bằng production key, không thể debug. Có thể tạo các BuildType tùy chỉnh. Cấu hình: buildTypes { debug { ... } release { ... } }. Mỗi BuildType có thể có các cấu hình khác nhau.

### #207. Product Flavor trong Gradle là gì?
**Mức độ:** `Junior`

Một Product Flavor tạo ra các PHIÊN BẢN khác nhau của ứng dụng từ cùng mã nguồn. Ví dụ: phiên bản miễn phí và trả phí, các máy chủ khác nhau (dev, staging, prod), các thương hiệu khác nhau. Mỗi flavor có thể có: applicationId khác nhau, tài nguyên khác nhau, mã cụ thể. Cấu hình: productFlavors { free { ... } paid { ... } }. Flavors kết hợp với BuildTypes (ví dụ: freeDebug, paidRelease).

### #208. Build Variant trong Gradle là gì?
**Mức độ:** `Junior`

Một Build Variant là sự KẾT HỢP của một BuildType và một Product Flavor. Ví dụ: nếu bạn có 2 flavor (free, paid) và 2 BuildType (debug, release), bạn có 4 variant: freeDebug, freeRelease, paidDebug, paidRelease. Mỗi variant tạo ra một APK khác nhau. Trong Android Studio, chọn variant đang hoạt động trong panel Build Variants.

### #209. Việc ký (signing) của một ứng dụng Android được sử dụng để làm gì?
**Mức độ:** `Junior`

Việc ký XÁC THỰC ứng dụng và nhà phát triển của nó. Mọi APK/AAB phải được ký bằng khóa mật mã. Debug: Android Studio tự động ký bằng debug key (không an toàn). Release: nhà phát triển phải tạo khóa production (keystore) và ký thủ công. Play Store xác minh chữ ký. Các bản cập nhật phải được ký bằng CÙNG khóa, nếu không không thể cập nhật.

### #210. Làm thế nào để cấu hình signing trong build.gradle?
**Mức độ:** `Junior`

Tạo một block signingConfigs trong android { }. Xác định storeFile (đường dẫn keystore), storePassword, keyAlias, keyPassword. Sau đó tham chiếu trong buildTypes. Ví dụ: android { signingConfigs { release { storeFile file('key.jks') } } buildTypes { release { signingConfig signingConfigs.release } } }. QUAN TRỌNG: không bao giờ commit mật khẩu vào Git, sử dụng gradle.properties hoặc các biến môi trường.

### #211. ProGuard trong Android là gì?
**Mức độ:** `Junior`

ProGuard là một công cụ TỐI ƯU HÓA, GIẢM KÍCH THƯỚC và LÀM RỐI mã trong quá trình build release. Tối ưu hóa: loại bỏ mã không sử dụng. Giảm kích thước: giảm kích thước APK. Làm rối: đổi tên các class/method (MyClass trở thành 'a') để khiến reverse engineering khó khăn. Cấu hình: proguard-rules.pro. Cảnh báo: có thể làm hỏng ứng dụng nếu cấu hình sai (reflection, serialization). Android sử dụng R8 mặc định (người kế nhiệm ProGuard).

### #212. R8 trong Android là gì?
**Mức độ:** `Junior`

R8 là người kế nhiệm của ProGuard, được sử dụng mặc định từ Android Studio 3.4. Nó kết hợp: shrinking (giảm mã), làm rối, tối ưu hóa và dexing (chuyển đổi sang DEX) trong MỘT công cụ. Nhanh hơn và hiệu quả hơn ProGuard. Hoạt động mặc định trong release. Cấu hình: cùng file proguard-rules.pro. Lợi thế: APK nhỏ hơn, biên dịch nhanh hơn, tối ưu hóa tốt hơn.

### #213. File gradle.properties được sử dụng để làm gì?
**Mức độ:** `Junior`

gradle.properties định nghĩa các THUỘC TÍNH toàn cục cho Gradle. Sử dụng: tùy chọn JVM (org.gradle.jvmargs=-Xmx2048m để tăng bộ nhớ), cờ Android (android.useAndroidX=true), secrets/API keys (không commit!), cấu hình dự án. Lợi thế: tập trung cấu hình, tránh hardcode giá trị, có thể là cục bộ (.gitignore) hoặc toàn cục. Ví dụ: API_KEY=khoa_cua_toi sau đó truy cập trong build.gradle.

### #214. 'Sync Gradle' trong Android Studio là gì?
**Mức độ:** `Junior`

Sync Gradle ĐỌC các file build.gradle và ĐỒNG BỘ HÓA dự án với cấu hình. Tải xuống các dependency bị thiếu, cập nhật IDE với các cấu hình mới, tạo các file cần thiết (R.java, BuildConfig). Thực hiện sau khi: sửa đổi build.gradle, thêm dependencies, thay đổi phiên bản. Phím tắt: nút 'Sync Now' xuất hiện hoặc File > Sync Project with Gradle Files.

### #215. Các dependency được tải xuống bởi Gradle được lưu trữ ở đâu?
**Mức độ:** `Junior`

Dependencies được lưu trữ trong GRADLE CACHE cục bộ: ~/.gradle/caches/ (Linux/Mac) hoặc C:\Users\username\.gradle\caches\ (Windows). Được chia sẻ giữa TẤT CẢ các dự án Android trên máy. Lợi thế: tải xuống một lần, tái sử dụng cho tất cả các dự án. Nếu có vấn đề, có thể xóa cache bằng './gradlew cleanBuildCache' hoặc xóa thủ công thư mục .gradle.

### #216. Làm thế nào để thêm một dependency trong Gradle?
**Mức độ:** `Junior`

Trong build.gradle (Module: app), thêm vào dependencies { }. Định dạng: implementation 'group:artifact:version'. Ví dụ: dependencies { implementation 'com.squareup.retrofit2:retrofit:2.9.0' }. Gradle tự động tải xuống thư viện từ Maven Central hoặc Google Maven. Sau khi thêm: Sync Gradle. Phím tắt Android Studio: Project Structure > Dependencies > + để tìm kiếm và thêm trực quan.

### #217. File settings.gradle là gì?
**Mức độ:** `Junior`

settings.gradle định nghĩa các MODULE nào là một phần của dự án. Chứa include ':app' để bao gồm module app. Nếu là dự án đa module, liệt kê tất cả các module: include ':app', ':library'. Cũng định nghĩa các repositories cho các plugin (pluginManagement). Đây là file đầu tiên được Gradle đọc trong quá trình build. Không có file này, Gradle không biết các module nào cần build.

### #218. Làm thế nào để bật ProGuard/R8 trong một build release?
**Mức độ:** `Junior`

Trong build.gradle (Module: app), trong buildTypes { release { } }, thêm: minifyEnabled true (kích hoạt R8/ProGuard), shrinkResources true (loại bỏ tài nguyên không sử dụng), proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'. Ví dụ đầy đủ: buildTypes { release { minifyEnabled true shrinkResources true proguardFiles ... } }. Debug thường KHÔNG sử dụng minification (quá chậm).

### #219. BuildConfig trong Android là gì?
**Mức độ:** `Junior`

BuildConfig là một class được TỰ ĐỘNG tạo bởi Gradle chứa các hằng số build. Chứa: DEBUG (true/false dựa trên buildType), APPLICATION_ID, VERSION_CODE, VERSION_NAME. Có thể thêm các trường tùy chỉnh: buildConfigField 'String', 'API_URL', '"https://api.example.com"'. Truy cập: BuildConfig.DEBUG, BuildConfig.API_URL. Hữu ích để có các cấu hình khác nhau theo variant (URLs khác nhau debug/release).

### #220. Làm thế nào để loại trừ một dependency truyền tải trong Gradle?
**Mức độ:** `Junior`

Sử dụng exclude trong khai báo dependency. Ví dụ: implementation('com.example:library:1.0') { exclude group: 'com.unwanted', module: 'module' }. Một dependency truyền tải là một dependency của dependency của bạn (A phụ thuộc vào B mà phụ thuộc vào C, C là truyền tải). Lý do để loại trừ: xung đột phiên bản, dependency không cần thiết, sử dụng thay thế. Thay thế toàn cục: configurations.all { exclude }.

### #221. Sự khác biệt giữa APK và AAB (Android App Bundle) là gì?
**Mức độ:** `Junior`

APK (Android Package): định dạng CUỐI CÙNG có thể cài đặt trực tiếp trên thiết bị. Chứa TẤT CẢ mã và tài nguyên cho tất cả các cấu hình (ngôn ngữ, mật độ). Kích thước lớn hơn. AAB (Android App Bundle): định dạng TRUNG GIAN được tải lên Play Store. Google tạo ra các APK ĐƯỢC TỐI ƯU cho từng thiết bị (chỉ mã và tài nguyên cần thiết). Kích thước tải xuống giảm (~35% trung bình). Play Store yêu cầu AAB từ tháng 8 năm 2021.

### #222. Làm thế nào để tạo một APK release được ký từ Android Studio?
**Mức độ:** `Junior`

Build > Generate Signed Bundle / APK > APK. Chọn hoặc tạo keystore (file .jks), nhập mật khẩu, chọn build variant (release), chọn chữ ký V1/V2. Android Studio tạo APK được ký trong app/release/. Tùy chọn CLI: ./gradlew assembleRelease (nếu signing được cấu hình trong build.gradle). Đối với AAB: Build > Generate Signed Bundle / APB > Android App Bundle.
