# 31. Vòng đời ứng dụng & Thực thi nền

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#616** (`Mid-level`) — Ba trạng thái có thể được trả về bởi AppState.currentState trong React Native là gì?
- **#617** (`Mid-level`) — Phương thức nào nên được dùng để lắng nghe các thay đổi trạng thái ứng dụng với AppState?
- **#618** (`Mid-level`) — Trạng thái 'inactive' thường xảy ra khi nào trên iOS?
- **#619** (`Mid-level`) — Làm thế nào để triển khai đúng một listener AppState trong useEffect?
- **#620** (`Mid-level`) — Headless JS Task trong React Native là gì?
- **#621** (`Mid-level`) — Nên dùng hàm nào để đăng ký một Headless JS Task trên Android?
- **#622** (`Mid-level`) — Sự khác biệt chính giữa deep link và universal link là gì?
- **#623** (`Mid-level`) — Nên dùng module React Native nào để lấy URL khởi chạy ứng dụng từ một deep link?
- **#624** (`Mid-level`) — Tệp nào phải được cấu hình trên iOS để bật Universal Links?
- **#625** (`Mid-level`) — Tệp nào phải được cấu hình trên Android để bật App Links (tương đương Universal Links)?
- **#626** (`Mid-level`) — Tại sao phải xử lý cả Linking.getInitialURL() và Linking.addEventListener('url')?
- **#627** (`Mid-level`) — Thời gian thực thi tối đa điển hình của một Headless JS Task trên Android là bao lâu?
- **#628** (`Mid-level`) — Làm thế nào để phát hiện khi ứng dụng quay lại từ background sang foreground?
- **#629** (`Mid-level`) — Lợi thế chính của Universal Links so với deep links truyền thống là gì?
- **#630** (`Mid-level`) — Làm thế nào để cấu hình React Navigation xử lý deep links một cách tự động?
- **#631** (`Mid-level`) — Cách thực hành tốt nhất để lưu dữ liệu khi chuyển sang background là gì?
- **#632** (`Mid-level`) — Làm thế nào để khởi động một Headless JS Task từ mã native Android?
- **#633** (`Mid-level`) — Hạn chế nào của iOS ảnh hưởng đến việc thực thi mã JavaScript ở background?
- **#634** (`Mid-level`) — Làm thế nào để kiểm thử deep links trong quá trình phát triển trên simulator iOS?
- **#635** (`Mid-level`) — Cách tiếp cận tốt nhất để xử lý việc kết nối lại WebSocket sau khi trở về từ background là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #616. Ba trạng thái có thể được trả về bởi AppState.currentState trong React Native là gì?
**Mức độ:** `Mid-level`

AppState.currentState trả về một trong ba trạng thái: 'active' (ứng dụng ở foreground và có thể tương tác), 'background' (ứng dụng ở background nhưng có thể đang chạy) và 'inactive' (trạng thái chuyển tiếp trên iOS, ví dụ khi hiển thị chế độ xem đa nhiệm). Trên Android, trạng thái 'inactive' hiếm gặp vì quá trình chuyển đổi diễn ra trực tiếp giữa 'active' và 'background'.

### #617. Phương thức nào nên được dùng để lắng nghe các thay đổi trạng thái ứng dụng với AppState?
**Mức độ:** `Mid-level`

Phương thức AppState.addEventListener('change', callback) cho phép lắng nghe các thay đổi trạng thái ứng dụng. Callback nhận trạng thái mới ('active', 'background' hoặc 'inactive') làm tham số. Điều quan trọng là phải gỡ bỏ listener bằng phương thức remove() do addEventListener trả về trong quá trình cleanup để tránh rò rỉ bộ nhớ.

### #618. Trạng thái 'inactive' thường xảy ra khi nào trên iOS?
**Mức độ:** `Mid-level`

Trạng thái 'inactive' trên iOS xảy ra trong các chuyển tiếp ngắn: khi hiển thị control center, notification center, màn hình đa nhiệm (nhấn đúp Home), hoặc khi có cuộc gọi đến. Đây là trạng thái trung gian khi ứng dụng hiển thị nhưng không tương tác được. Trên Android, trạng thái này hiếm khi được quan sát vì quá trình chuyển tiếp giữa 'active' và 'background' diễn ra trực tiếp.

### #619. Làm thế nào để triển khai đúng một listener AppState trong useEffect?
**Mức độ:** `Mid-level`

Cách triển khai đúng là tạo subscription bằng addEventListener trong useEffect, sau đó trả về một hàm cleanup gọi subscription.remove(). Điều này đảm bảo listener được gỡ bỏ khi component unmount, tránh rò rỉ bộ nhớ và callback trên các component đã unmount.

### #620. Headless JS Task trong React Native là gì?
**Mức độ:** `Mid-level`

Một Headless JS Task cho phép chạy mã JavaScript ở chế độ nền trên Android ngay cả khi ứng dụng không hiển thị. Nó được kích hoạt bởi các sự kiện native như push notification hoặc tác vụ được lên lịch. Mã chạy mà không có giao diện người dùng và có thời gian giới hạn trước khi bị hệ thống kết thúc. Tính năng này không có sẵn natively trên iOS.

### #621. Nên dùng hàm nào để đăng ký một Headless JS Task trên Android?
**Mức độ:** `Mid-level`

AppRegistry.registerHeadlessTask(taskKey, taskProvider) cho phép đăng ký một Headless JS Task. taskKey là một định danh duy nhất được dùng để gọi task từ mã native của Android, và taskProvider là một hàm trả về hàm bất đồng bộ cần thực thi. Việc đăng ký phải được thực hiện ở cấp tệp index.js trước khi ứng dụng khởi động.

### #622. Sự khác biệt chính giữa deep link và universal link là gì?
**Mức độ:** `Mid-level`

Một deep link sử dụng lược đồ URL tùy chỉnh (myapp://path) và luôn mở ứng dụng nếu đã được cài đặt. Một universal link (iOS) hoặc App Link (Android) sử dụng tên miền HTTP/HTTPS đã được xác minh và có thể mở ứng dụng hoặc trang web tùy theo việc cài đặt. Universal/app link yêu cầu xác minh quyền sở hữu tên miền thông qua các tệp cấu hình được lưu trữ.

### #623. Nên dùng module React Native nào để lấy URL khởi chạy ứng dụng từ một deep link?
**Mức độ:** `Mid-level`

Module Linking của React Native cung cấp các phương thức cần thiết để xử lý deep link. Linking.getInitialURL() trả về một Promise với URL đã khởi chạy ứng dụng (null nếu khởi chạy bình thường). Linking.addEventListener('url', handler) lắng nghe các URL nhận được khi ứng dụng đang hoạt động. Cả hai trường hợp đều phải được xử lý để có trải nghiệm hoàn chỉnh.

### #624. Tệp nào phải được cấu hình trên iOS để bật Universal Links?
**Mức độ:** `Mid-level`

Để bật Universal Links trên iOS, phải cấu hình tệp apple-app-site-association (AASA) được lưu trữ trên tên miền ở thư mục gốc hoặc trong thư mục .well-known. Tệp JSON này phải được phục vụ không có phần mở rộng với content-type application/json. Nó chứa cấu hình các đường dẫn được phép và mã định danh ứng dụng. Associated Domains cũng phải được bật trong Xcode.

### #625. Tệp nào phải được cấu hình trên Android để bật App Links (tương đương Universal Links)?
**Mức độ:** `Mid-level`

Để bật App Links trên Android, phải cấu hình tệp assetlinks.json được lưu trữ trên tên miền trong thư mục .well-known. Tệp JSON này chứa mã định danh package và dấu vân tay SHA256 của chứng chỉ ký. Trong AndroidManifest.xml, intent-filters phải bao gồm android:autoVerify='true' để bật xác minh liên kết tự động.

### #626. Tại sao phải xử lý cả Linking.getInitialURL() và Linking.addEventListener('url')?
**Mức độ:** `Mid-level`

Hai trường hợp này bao gồm các kịch bản khác nhau. getInitialURL() lấy URL đã khởi chạy ứng dụng khi ứng dụng đã đóng (cold start). addEventListener('url') lắng nghe các URL nhận được khi ứng dụng đã hoạt động hoặc ở chế độ nền (warm start). Nếu không xử lý cả hai trường hợp, một số deep link sẽ bị bỏ qua tùy thuộc vào trạng thái ứng dụng khi nhận.

### #627. Thời gian thực thi tối đa điển hình của một Headless JS Task trên Android là bao lâu?
**Mức độ:** `Mid-level`

Một Headless JS Task thường có từ 30 giây đến vài phút để thực thi trước khi bị hệ thống chấm dứt. Giới hạn này thay đổi tùy theo phiên bản Android và các hạn chế tối ưu hóa pin (Doze mode). Đối với các tác vụ dài hơn, phải sử dụng Foreground Service với thông báo cố định, điều này đòi hỏi mã native Android bổ sung.

### #628. Làm thế nào để phát hiện khi ứng dụng quay lại từ background sang foreground?
**Mức độ:** `Mid-level`

Để phát hiện sự chuyển đổi này, hãy lưu trữ trạng thái trước đó bằng useRef và so sánh trong callback của AppState.addEventListener. Sự chuyển đổi xảy ra khi trạng thái thay đổi từ 'background' (hoặc 'inactive') sang 'active'. Việc phát hiện này cho phép làm mới dữ liệu, kết nối lại WebSockets hoặc xác thực lại người dùng nếu cần sau một khoảng thời gian ở background.

### #629. Lợi thế chính của Universal Links so với deep links truyền thống là gì?
**Mức độ:** `Mid-level`

Lợi thế chính của Universal Links là khả năng dự phòng mượt mà sang trang web nếu ứng dụng chưa được cài đặt. Với deep link truyền thống (myapp://), người dùng thấy lỗi nếu ứng dụng không tồn tại. Universal Links sử dụng HTTPS, vì vậy nếu ứng dụng không có mặt, trình duyệt chỉ đơn giản mở trang web tương ứng, mang lại trải nghiệm người dùng tốt hơn.

### #630. Làm thế nào để cấu hình React Navigation xử lý deep links một cách tự động?
**Mức độ:** `Mid-level`

React Navigation xử lý deep links thông qua prop linking của NavigationContainer. Cấu hình này chứa một đối tượng prefixes (các scheme và domain được chấp nhận) và config (ánh xạ URL tới screens). Thuộc tính screens định nghĩa hệ thống phân cấp điều hướng khớp với các đường dẫn URL. React Navigation tự động lắng nghe Linking và điều hướng tới screen phù hợp.

### #631. Cách thực hành tốt nhất để lưu dữ liệu khi chuyển sang background là gì?
**Mức độ:** `Mid-level`

Cách thực hành tốt nhất là lưu ngay dữ liệu quan trọng khi phát hiện chuyển sang background (trạng thái 'background' hoặc 'inactive'). Không nên chờ đợi vì hệ thống có thể chấm dứt ứng dụng bất cứ lúc nào khi ở background. Sử dụng AsyncStorage hoặc cơ sở dữ liệu cục bộ để lưu trữ dữ liệu quan trọng, và tránh các thao tác dài có thể không hoàn thành.

### #632. Làm thế nào để khởi động một Headless JS Task từ mã native Android?
**Mức độ:** `Mid-level`

Để khởi động một Headless JS Task từ Android, cần tạo một service tùy chỉnh kế thừa từ HeadlessJsTaskService, sau đó gọi context.startService() với một Intent chứa taskKey đã đăng ký ở phía JavaScript. Service khởi động engine JS nếu cần và thực thi task. Cách tiếp cận này được dùng cho push notifications, WorkManager hoặc các trigger native khác.

### #633. Hạn chế nào của iOS ảnh hưởng đến việc thực thi mã JavaScript ở background?
**Mức độ:** `Mid-level`

iOS hạn chế nghiêm ngặt việc thực thi ở background. Không giống Android, không có thứ gì tương đương trực tiếp với Headless JS. iOS chỉ cho phép thực thi ở background trong các trường hợp cụ thể: Background Fetch (giới hạn và do hệ thống kiểm soát), xử lý thông báo im lặng, tác vụ download/upload, và BGTaskScheduler cho các tác vụ theo lịch. Những tính năng này yêu cầu cấu hình native cụ thể.

### #634. Làm thế nào để kiểm thử deep links trong quá trình phát triển trên simulator iOS?
**Mức độ:** `Mid-level`

Để kiểm thử deep links trên simulator iOS, hãy dùng lệnh xcrun simctl openurl booted 'myapp://path/to/screen' từ terminal. Lệnh này gửi URL đến simulator đang hoạt động, nó xử lý như thể người dùng đã nhấp vào một liên kết. Đối với Universal Links, simulator yêu cầu cấu hình AASA hợp lệ có thể truy cập từ internet, điều này khiến việc kiểm thử cục bộ trở nên phức tạp.

### #635. Cách tiếp cận tốt nhất để xử lý việc kết nối lại WebSocket sau khi trở về từ background là gì?
**Mức độ:** `Mid-level`

Cách tiếp cận tốt nhất là kiểm tra trạng thái kết nối WebSocket khi chuyển sang 'active' và kết nối lại nếu cần. Các kết nối WebSocket thường bị hệ thống đóng ở background để tiết kiệm pin. Triển khai logic kết nối lại với exponential backoff giúp tránh làm quá tải máy chủ với nhiều lần thử nhanh.
