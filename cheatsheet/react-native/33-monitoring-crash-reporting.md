# 33. Monitoring & Crash Reporting

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#658** (`Senior`) — Vai trò chính của dịch vụ crash reporting trong một ứng dụng React Native là gì?
- **#659** (`Senior`) — Sự khác biệt cơ bản giữa Sentry và Firebase Crashlytics cho React Native là gì?
- **#660** (`Senior`) — Symbolication trong bối cảnh crash reporting của React Native là gì?
- **#661** (`Senior`) — Tại sao việc tải lên source map trong mỗi bản release React Native là điều thiết yếu?
- **#662** (`Senior`) — Breadcrumbs trong một hệ thống crash reporting là gì?
- **#663** (`Senior`) — Làm thế nào để cấu hình một React Error Boundary để ghi lại lỗi và gửi chúng đến Sentry?
- **#664** (`Senior`) — Sự khác biệt giữa captureException và captureMessage trong Sentry là gì?
- **#665** (`Senior`) — File dSYM là gì và tại sao nó quan trọng đối với crash reporting trên iOS?
- **#666** (`Senior`) — Các file ProGuard mapping được sử dụng như thế nào trong crash reporting trên Android?
- **#667** (`Senior`) — Performance monitoring (APM) là gì và những chỉ số nào thường được giám sát?
- **#668** (`Senior`) — Làm thế nào để thêm ngữ cảnh người dùng vào các báo cáo crash để tạo điều kiện cho việc debug?
- **#669** (`Senior`) — Thực hành tốt nhất để triển khai structured logging trong React Native là gì?
- **#670** (`Senior`) — Làm thế nào để cấu hình release tracking để liên kết các crash với một phiên bản ứng dụng cụ thể?
- **#671** (`Senior`) — Tại sao việc cấu hình sample rate cho performance monitoring lại quan trọng?
- **#672** (`Senior`) — Làm thế nào để tích hợp Firebase Crashlytics vào một dự án React Native Expo (với prebuild)?
- **#673** (`Senior`) — Sự khác biệt giữa một crash native và một lỗi JavaScript trong bối cảnh React Native là gì?
- **#674** (`Senior`) — Làm thế nào để cấu hình cảnh báo tự động khi phát hiện một sự hồi quy của crash rate?
- **#675** (`Senior`) — Chiến lược nào nên áp dụng cho việc monitoring lỗi trong môi trường staging và production?
- **#676** (`Senior`) — Làm thế nào để tự động hóa việc tải lên source map và dSYM trong một pipeline CI/CD?
- **#677** (`Senior`) — Làm thế nào để kết hợp analytics và crash reporting để phân tích tác động kinh doanh của các lỗi?

---

## Câu hỏi & Câu trả lời nhanh

### #658. Vai trò chính của dịch vụ crash reporting trong một ứng dụng React Native là gì?
**Mức độ:** `Senior`

Một dịch vụ crash reporting tự động ghi lại các lỗi không được xử lý (JavaScript và native) gây ra crash và gửi chúng đến một máy chủ tập trung để phân tích. Điều này cho phép các nhà phát triển phát hiện vấn đề trong production mà không cần chờ phản hồi của người dùng, ưu tiên các bản sửa lỗi dựa trên mức độ ảnh hưởng (số người dùng bị ảnh hưởng) và thu được các stack trace đã được symbolicate để xác định chính xác nguồn gốc của bug.

### #659. Sự khác biệt cơ bản giữa Sentry và Firebase Crashlytics cho React Native là gì?
**Mức độ:** `Senior`

Sentry là một nền tảng đa ngôn ngữ mã nguồn mở được thiết kế để ghi lại các lỗi JavaScript, crash native và các transaction hiệu suất trong một giao diện thống nhất. Firebase Crashlytics miễn phí nhưng chủ yếu tập trung vào các crash native iOS/Android với sự tích hợp chặt chẽ vào hệ sinh thái Google. Sentry cung cấp khả năng xử lý lỗi JavaScript và hỗ trợ breadcrumbs tốt hơn trong React Native, trong khi Crashlytics vượt trội trong việc phân tích các crash native thuần túy.

### #660. Symbolication trong bối cảnh crash reporting của React Native là gì?
**Mức độ:** `Senior`

Symbolication là quá trình chuyển đổi các địa chỉ bộ nhớ bị làm rối trong stack trace thành tên file, hàm và số dòng có thể đọc được. Trong production, mã JavaScript được minify và mã native được biên dịch, khiến stack trace không thể đọc được. Source map (JavaScript) và file dSYM (iOS) hoặc mapping file (Android) cho phép chuyển dịch các địa chỉ này thành thông tin hữu ích cho việc debug.

### #661. Tại sao việc tải lên source map trong mỗi bản release React Native là điều thiết yếu?
**Mức độ:** `Senior`

Source map là không thể thiếu để symbolicate các stack trace JavaScript. Nếu không có chúng, lỗi sẽ hiển thị tham chiếu đến mã đã minify (bundle.js:1:12345) vốn không thể sử dụng. Mỗi bản release tạo ra một bundle duy nhất với các offset khác nhau, vì vậy source map phải khớp chính xác với phiên bản đã triển khai. Các dịch vụ như Sentry tự động liên kết lỗi với phiên bản chính xác thông qua release tag.

### #662. Breadcrumbs trong một hệ thống crash reporting là gì?
**Mức độ:** `Senior`

Breadcrumbs là một dấu vết thời gian của các sự kiện xảy ra trước một crash hoặc lỗi. Chúng bao gồm các hành động của người dùng (điều hướng, nhấp chuột), các yêu cầu mạng, các thay đổi trạng thái và các log tùy chỉnh. Dấu vết kiểm toán này giúp tái hiện hành trình dẫn đến vấn đề. Các dịch vụ monitoring thường giới hạn số lượng breadcrumbs được lưu giữ (ví dụ: 100 cái cuối cùng) để tối ưu hóa bộ nhớ.

### #663. Làm thế nào để cấu hình một React Error Boundary để ghi lại lỗi và gửi chúng đến Sentry?
**Mức độ:** `Senior`

Một Error Boundary là một class component của React triển khai componentDidCatch và getDerivedStateFromError để chặn các lỗi trong cây component con. Trong componentDidCatch, bạn nên gọi Sentry.captureException(error) để gửi lỗi đến dịch vụ monitoring. Component sau đó có thể hiển thị một UI fallback thay vì làm crash toàn bộ ứng dụng. Lưu ý: Error Boundary không bắt được lỗi trong event handler hoặc mã bất đồng bộ.

### #664. Sự khác biệt giữa captureException và captureMessage trong Sentry là gì?
**Mức độ:** `Senior`

captureException được sử dụng để gửi các đối tượng Error với stack trace đầy đủ, lý tưởng cho các exception JavaScript hoặc native. captureMessage gửi một thông điệp văn bản đơn giản không có stack trace, hữu ích để báo cáo các tình huống bất thường không phải là lỗi kỹ thuật (ví dụ: cố gắng truy cập trái phép, xác thực thất bại). captureException cung cấp nhiều ngữ cảnh hơn để debug vì nó tự động bao gồm call stack.

### #665. File dSYM là gì và tại sao nó quan trọng đối với crash reporting trên iOS?
**Mức độ:** `Senior`

Một file dSYM (Debug Symbol) chứa thông tin debug cho các binary iOS đã được biên dịch. Trong quá trình biên dịch Release, Xcode loại bỏ thông tin này khỏi binary cuối cùng để giảm kích thước, nhưng giữ nó trong một file .dSYM riêng. File này là không thể thiếu để symbolicate các stack trace native của iOS: nếu không có nó, các crash chỉ hiển thị các địa chỉ bộ nhớ thập lục phân. Phải tải lên các dSYM với mỗi bản build để dịch vụ crash reporting có thể giải mã các báo cáo.

### #666. Các file ProGuard mapping được sử dụng như thế nào trong crash reporting trên Android?
**Mức độ:** `Senior`

ProGuard (hoặc R8) làm rối mã Java/Kotlin bằng cách đổi tên các class, method và biến thành các tên ngắn (a, b, c) để giảm kích thước APK và bảo vệ mã. File mapping.txt được tạo trong quá trình build chứa ánh xạ giữa các tên bị làm rối và tên gốc. Nếu không có file này, stack trace của Android hiển thị các tên không thể hiểu được. Mapping này phải được tải lên dịch vụ crash reporting cho mỗi bản release để có được các báo cáo có thể đọc được.

### #667. Performance monitoring (APM) là gì và những chỉ số nào thường được giám sát?
**Mức độ:** `Senior`

Application Performance Monitoring (APM) đo lường hiệu suất ứng dụng trong production để xác định các điểm nghẽn. Các chỉ số chính bao gồm: thời gian cold start, thời gian render màn hình (TTI - Time to Interactive), độ trễ của các yêu cầu API, frame rate và jank (frame bị bỏ), và mức sử dụng bộ nhớ. Sentry Performance và Firebase Performance Monitoring cho phép tạo các transaction tùy chỉnh để đo lường các thao tác cụ thể.

### #668. Làm thế nào để thêm ngữ cảnh người dùng vào các báo cáo crash để tạo điều kiện cho việc debug?
**Mức độ:** `Senior`

Ngữ cảnh người dùng làm phong phú các báo cáo crash bằng thông tin để xác định và tái hiện vấn đề. Với Sentry, sử dụng Sentry.setUser({ id, email, username }) sau khi xác thực. Bạn cũng có thể thêm các tag tùy chỉnh (Sentry.setTag) để lọc (gói đăng ký, feature flags) và các ngữ cảnh bổ sung (Sentry.setContext) cho dữ liệu có cấu trúc. Hãy cẩn thận không bao gồm dữ liệu nhạy cảm (mật khẩu, token) trong ngữ cảnh để tôn trọng quyền riêng tư.

### #669. Thực hành tốt nhất để triển khai structured logging trong React Native là gì?
**Mức độ:** `Senior`

Structured logging có nghĩa là phát ra các log ở định dạng có cấu trúc (JSON) thay vì văn bản tự do, giúp việc lọc và phân tích dễ dàng hơn. Thực hành được khuyến nghị là sử dụng một thư viện như react-native-logs hoặc tạo một wrapper xung quanh console với các level (debug, info, warn, error), metadata (timestamp, module, userId) và tích hợp với dịch vụ monitoring. Trong production, hãy lọc log theo level và chỉ gửi warn/error đến backend để tránh overhead.

### #670. Làm thế nào để cấu hình release tracking để liên kết các crash với một phiên bản ứng dụng cụ thể?
**Mức độ:** `Senior`

Release tracking cho phép liên kết mỗi crash với một phiên bản ứng dụng cụ thể để phân tích các hồi quy và tác động của việc triển khai. Khi khởi tạo Sentry, hãy cấu hình thuộc tính release với một định danh duy nhất kết hợp version và buildNumber (ví dụ: com.app@1.2.3+45). Giá trị này phải khớp chính xác với giá trị được sử dụng khi tải lên source map và dSYM. Dashboard sau đó cho phép lọc các issue theo release và trực quan hóa sự thay đổi của crash-free rate.

### #671. Tại sao việc cấu hình sample rate cho performance monitoring lại quan trọng?
**Mức độ:** `Senior`

Sample rate xác định tỷ lệ phần trăm các transaction hiệu suất được gửi đến máy chủ. Tỷ lệ 100% (1.0) trên một ứng dụng có lưu lượng cao tạo ra một khối lượng dữ liệu khổng lồ, làm tăng chi phí và có nguy cơ chạm đến giới hạn quota. Thực hành được khuyến nghị là bắt đầu với tỷ lệ thấp (0.1 đến 0.2, tức 10-20%) và điều chỉnh theo nhu cầu. Đối với các lỗi quan trọng, hãy giữ tỷ lệ cao (1.0), nhưng đối với các transaction hiệu suất, việc lấy mẫu là đủ để có được một góc nhìn đại diện.

### #672. Làm thế nào để tích hợp Firebase Crashlytics vào một dự án React Native Expo (với prebuild)?
**Mức độ:** `Senior`

Đối với Expo với prebuild, hãy sử dụng @react-native-firebase/crashlytics vốn cần mã native. Thêm package và cấu hình plugin trong app.config.js. Đặt các file GoogleService-Info.plist (iOS) và google-services.json (Android) vào dự án. Chạy expo prebuild để tạo các thư mục native. Firebase Crashlytics tự động ghi lại các crash native, nhưng đối với lỗi JavaScript, bạn phải gọi crashlytics().recordError() thủ công hoặc thông qua một Error Boundary.

### #673. Sự khác biệt giữa một crash native và một lỗi JavaScript trong bối cảnh React Native là gì?
**Mức độ:** `Senior`

Một crash native xảy ra trong mã iOS (Objective-C/Swift) hoặc Android (Java/Kotlin) và chấm dứt ngay lập tức tiến trình ứng dụng. Một lỗi JavaScript xảy ra trong runtime JS và có thể bị chặn bởi một Error Boundary hoặc một handler toàn cục (ErrorUtils.setGlobalHandler). Các crash native tạo ra các stack trace với địa chỉ bộ nhớ cần dSYM hoặc mapping file, trong khi các lỗi JS tạo ra các trace JavaScript cần source map.

### #674. Làm thế nào để cấu hình cảnh báo tự động khi phát hiện một sự hồi quy của crash rate?
**Mức độ:** `Senior`

Các dịch vụ như Sentry và Crashlytics cho phép cấu hình cảnh báo dựa trên quy tắc. Bạn có thể định nghĩa các ngưỡng (ví dụ: crash-free rate < 99.5%), các điều kiện tần suất (ví dụ: hơn 100 lần xuất hiện trong 1 giờ), hoặc các hồi quy so với bản release trước. Cảnh báo có thể được gửi qua email, Slack, PagerDuty hoặc webhook. Nên tạo các cảnh báo phân cấp: warning cho các ngưỡng thấp, critical cho các issue lớn ảnh hưởng đến nhiều người dùng.

### #675. Chiến lược nào nên áp dụng cho việc monitoring lỗi trong môi trường staging và production?
**Mức độ:** `Senior`

Nên cấu hình các dự án Sentry hoặc Firebase riêng cho mỗi môi trường, hoặc tối thiểu sử dụng trường environment trong quá trình khởi tạo. Ở staging, hãy bật sample rate cao và log chi tiết để phát hiện vấn đề trước production. Ở production, giảm sample rate cho các transaction hiệu suất nhưng giữ 100% cho các lỗi. Sử dụng các cảnh báo phân biệt: thoải mái hơn ở staging, nghiêm ngặt ở production. Dashboard theo từng môi trường giúp việc phân loại dễ dàng hơn.

### #676. Làm thế nào để tự động hóa việc tải lên source map và dSYM trong một pipeline CI/CD?
**Mức độ:** `Senior`

Tự động hóa việc tải lên là rất quan trọng để tránh các thiếu sót khiến các crash không thể đọc được. Đối với Sentry, hãy sử dụng @sentry/cli với các lệnh sentry-cli sourcemaps upload và sentry-cli upload-dif. Tích hợp các lệnh này sau khi build vào pipeline CI (GitHub Actions, Bitrise, Fastlane). Cấu hình các biến môi trường SENTRY_AUTH_TOKEN, SENTRY_ORG và SENTRY_PROJECT. Đối với Fastlane, plugin upload_symbols_to_crashlytics tự động hóa việc tải lên Firebase. Đánh phiên bản release identifier một cách nhất quán.

### #677. Làm thế nào để kết hợp analytics và crash reporting để phân tích tác động kinh doanh của các lỗi?
**Mức độ:** `Senior`

Việc tích hợp analytics-crash reporting định lượng tác động thực sự của các bug. Bằng cách thêm các định danh phiên được chia sẻ giữa hai hệ thống, các crash có thể được tương quan với hành trình người dùng và các chỉ số kinh doanh (chuyển đổi, giữ chân). Firebase cung cấp tích hợp native giữa Crashlytics và Analytics. Với Sentry, hãy sử dụng cùng một user ID để tương quan với Amplitude hoặc Mixpanel. Thêm các sự kiện analytics tùy chỉnh trước các thao tác quan trọng giúp xác định bước chính xác mà người dùng rời bỏ sau một lỗi.
