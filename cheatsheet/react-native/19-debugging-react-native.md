# 19. Debugging React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#370** (`Mid-level`) — Vai trò chính của Metro trong một dự án React Native là gì?
- **#371** (`Mid-level`) — Lệnh nào mở menu phát triển trên trình giả lập Android?
- **#372** (`Mid-level`) — Flipper là gì và ưu điểm chính của nó cho việc debug React Native là gì?
- **#373** (`Mid-level`) — Sự khác biệt giữa console.log và console.warn trong React Native là gì?
- **#374** (`Mid-level`) — Làm thế nào để bật React DevTools nhằm kiểm tra cây phân cấp component của React Native?
- **#375** (`Mid-level`) — Plugin Flipper nào cho phép kiểm tra các yêu cầu mạng trong ứng dụng React Native?
- **#376** (`Mid-level`) — Remote Debugging là gì và những hạn chế của nó là gì?
- **#377** (`Mid-level`) — Làm thế nào để đặt breakpoint trong mã React Native với VS Code?
- **#378** (`Mid-level`) — Tùy chọn nào trong menu phát triển cho phép trực quan hóa các vùng re-render của component?
- **#379** (`Mid-level`) — Làm thế nào để khắc phục lỗi Metro 'Unable to resolve module' khi bundling?
- **#380** (`Mid-level`) — Công cụ nào cho phép profiling hiệu năng render của các component React Native?
- **#381** (`Mid-level`) — Làm thế nào để debug một crash native trên Android với Logcat?
- **#382** (`Mid-level`) — Sự khác biệt giữa Fast Refresh và Hot Module Replacement (HMR) cổ điển là gì?
- **#383** (`Mid-level`) — Làm thế nào để dùng Layout Inspector của Flipper để debug các vấn đề UI?
- **#384** (`Mid-level`) — Làm thế nào để xác định và khắc phục một memory leak trong ứng dụng React Native?
- **#385** (`Mid-level`) — Phương pháp tốt nhất để ghi log thông tin khi production React Native là gì?
- **#386** (`Mid-level`) — Làm thế nào để debug lỗi 'Invariant Violation' trong React Native?
- **#387** (`Mid-level`) — Làm thế nào để dùng debugger React Native mới được giới thiệu trong các phiên bản gần đây?

---

## Câu hỏi & Câu trả lời nhanh

### #370. Vai trò chính của Metro trong một dự án React Native là gì?
**Mức độ:** `Mid-level`

Metro là bundler JavaScript của React Native, biên dịch và đóng gói mã JavaScript thành một tệp duy nhất cho ứng dụng. Nó cũng xử lý Hot Module Replacement (HMR) khi phát triển, cho phép xem thay đổi ngay lập tức mà không cần khởi động lại ứng dụng. Metro chuyển đổi mã ES6+, TypeScript và JSX thành JavaScript tương thích với engine JavaScript của thiết bị.

### #371. Lệnh nào mở menu phát triển trên trình giả lập Android?
**Mức độ:** `Mid-level`

Trên trình giả lập Android, tổ hợp phím Ctrl+M (hoặc Cmd+M trên Mac) mở menu phát triển của React Native. Menu này cung cấp các tùy chọn như tải lại ứng dụng, bật Remote Debugging, kiểm tra phần tử với React DevTools và bật/tắt Performance Monitor. Trên thiết bị thật, lắc thiết bị cũng mở được menu này.

### #372. Flipper là gì và ưu điểm chính của nó cho việc debug React Native là gì?
**Mức độ:** `Mid-level`

Flipper là một nền tảng debug trên desktop do Meta phát triển, cho phép kiểm tra các ứng dụng React Native mà không cần bridge Chrome. Ưu điểm chính của nó là cung cấp một giao diện thống nhất để debug cả mã JavaScript lẫn mã native iOS/Android. Flipper hỗ trợ các plugin cho network inspector, log, layout inspector, cơ sở dữ liệu và cho phép thêm các plugin tùy chỉnh.

### #373. Sự khác biệt giữa console.log và console.warn trong React Native là gì?
**Mức độ:** `Mid-level`

console.log hiển thị thông báo trong console debug mà không có chỉ báo trực quan trong ứng dụng, trong khi console.warn hiển thị một banner màu vàng ở dưới cùng màn hình trong chế độ phát triển. Warning hữu ích để báo hiệu các vấn đề tiềm ẩn hoặc deprecation mà không chặn việc thực thi. console.error hiển thị banner màu đỏ và dành cho các lỗi nghiêm trọng. Khi production, các log này thường bị tắt vì lý do hiệu năng.

### #374. Làm thế nào để bật React DevTools nhằm kiểm tra cây phân cấp component của React Native?
**Mức độ:** `Mid-level`

React DevTools là một tiện ích mở rộng độc lập kết nối với ứng dụng React Native khi phát triển. Cài đặt nó qua npm (npx react-devtools) rồi bật nó từ menu phát triển của ứng dụng. Sau khi kết nối, React DevTools cho phép kiểm tra cây component, xem props và state của từng component, phát hiện các re-render không cần thiết và profiling hiệu năng render.

### #375. Plugin Flipper nào cho phép kiểm tra các yêu cầu mạng trong ứng dụng React Native?
**Mức độ:** `Mid-level`

Plugin Network trong Flipper cho phép kiểm tra tất cả các yêu cầu HTTP/HTTPS do ứng dụng React Native thực hiện. Nó hiển thị các yêu cầu gửi đi, phản hồi, header, body, thời gian phản hồi và status code. Đối với các yêu cầu fetch và axios, nó tự động chặn các lệnh gọi. Plugin này rất cần thiết để debug các vấn đề API, kiểm tra payload đã gửi và phân tích hiệu năng mạng.

### #376. Remote Debugging là gì và những hạn chế của nó là gì?
**Mức độ:** `Mid-level`

Remote Debugging cho phép chạy mã JavaScript trong trình duyệt Chrome thay vì engine JavaScript của thiết bị. Điều này cung cấp quyền truy cập vào Chrome DevTools cho breakpoint và profiling. Tuy nhiên, cách tiếp cận này có hạn chế: hiệu năng khác với thực thi native, một số API native có thể hành xử khác, và thời điểm của các thao tác bất đồng bộ có thể thay đổi. Từ React Native 0.73, debugger mới được khuyến nghị.

### #377. Làm thế nào để đặt breakpoint trong mã React Native với VS Code?
**Mức độ:** `Mid-level`

Để debug React Native với VS Code, hãy cài đặt tiện ích React Native Tools và cấu hình tệp launch.json. Sau đó, đặt breakpoint bằng cách nhấp vào lề bên trái số dòng. Khởi động debugger bằng F5 và chọn cấu hình React Native. Breakpoint sẽ được kích hoạt khi quá trình thực thi đi qua dòng đó. Cũng có thể dùng từ khóa debugger trong mã để buộc dừng.

### #378. Tùy chọn nào trong menu phát triển cho phép trực quan hóa các vùng re-render của component?
**Mức độ:** `Mid-level`

Tùy chọn Show Perf Monitor trong menu phát triển hiển thị một lớp phủ với FPS và thống kê bộ nhớ, nhưng để xem các vùng re-render, hãy bật Highlight Updates trong React DevTools. Tính năng này viền các component đang re-render bằng một khung màu, giúp xác định các re-render không cần thiết. Component càng re-render thường xuyên thì màu càng chuyển từ xanh sang đỏ.

### #379. Làm thế nào để khắc phục lỗi Metro 'Unable to resolve module' khi bundling?
**Mức độ:** `Mid-level`

Lỗi Unable to resolve module cho biết Metro không thể tìm thấy một module được import. Các giải pháp phổ biến là: kiểm tra package đã được cài trong node_modules, chạy lại npm install hoặc yarn, xóa cache Metro bằng npx react-native start --reset-cache, kiểm tra chính tả đường dẫn import và đảm bảo tệp tồn tại. Đối với module native, có thể cần pod install (iOS) hoặc rebuild.

### #380. Công cụ nào cho phép profiling hiệu năng render của các component React Native?
**Mức độ:** `Mid-level`

Profiler của React DevTools cho phép ghi lại một phiên render và phân tích thời gian dành cho mỗi component. Nó hiển thị một flamegraph cho thấy component nào đã được render, mỗi lần render mất bao lâu và tại sao component re-render (props changed, state changed, parent re-rendered). Điều này rất cần thiết để xác định các điểm nghẽn hiệu năng và tối ưu hóa các re-render không cần thiết.

### #381. Làm thế nào để debug một crash native trên Android với Logcat?
**Mức độ:** `Mid-level`

Logcat là công cụ ghi log của Android có thể truy cập qua Android Studio hoặc lệnh adb logcat. Để lọc log React Native, hãy dùng adb logcat *:S ReactNative:V ReactNativeJS:V. Các crash native hiển thị một stack trace với tên lớp và phương thức gây ra lỗi. Tìm các dòng chứa FATAL EXCEPTION hoặc lỗi Java để xác định nguyên nhân. Lọc theo package name giúp giảm nhiễu.

### #382. Sự khác biệt giữa Fast Refresh và Hot Module Replacement (HMR) cổ điển là gì?
**Mức độ:** `Mid-level`

Fast Refresh là một cải tiến so với HMR cổ điển, được giới thiệu trong React Native 0.61. Khác với HMR thường mất state cục bộ khi sửa đổi, Fast Refresh giữ lại state của các functional component có hooks. Nó xử lý lỗi cú pháp tốt hơn bằng cách hiển thị chúng mà không làm hỏng ứng dụng, và tự động khôi phục sau khi sửa. Fast Refresh cũng phân biệt giữa thay đổi component và thay đổi mã không phải React.

### #383. Làm thế nào để dùng Layout Inspector của Flipper để debug các vấn đề UI?
**Mức độ:** `Mid-level`

Layout Inspector của Flipper hiển thị toàn bộ cây view native (không chỉ các component React). Nó cho phép chọn một view và xem các thuộc tính của nó (kích thước, margin, padding, màu sắc), vị trí của nó trong cây phân cấp, và xác định các vấn đề layout như chồng lấn hoặc khoảng cách sai. Các thuộc tính cũng có thể được sửa đổi theo thời gian thực để thử nghiệm các chỉnh sửa mà không cần thay đổi mã.

### #384. Làm thế nào để xác định và khắc phục một memory leak trong ứng dụng React Native?
**Mức độ:** `Mid-level`

Để xác định memory leak, hãy dùng Performance Monitor để quan sát bộ nhớ tăng mà không giảm, hoặc các công cụ profiling native (Xcode Instruments cho iOS, Android Studio Profiler). Các nguyên nhân phổ biến là: listener không được gỡ trong cleanup của useEffect, subscription không được unsubscribe, timer không được clear, tham chiếu đến các component đã unmount. Giải pháp là triển khai đúng các hàm cleanup trong useEffect.

### #385. Phương pháp tốt nhất để ghi log thông tin khi production React Native là gì?
**Mức độ:** `Mid-level`

Khi production, console.log nên được tắt vì chúng ảnh hưởng đến hiệu năng và có thể làm lộ thông tin nhạy cảm. Hãy dùng một dịch vụ logging như Sentry, Bugsnag hoặc Firebase Crashlytics, ghi lại lỗi kèm context và stack trace. Cấu hình babel-plugin-transform-remove-console để tự động loại bỏ log khi production. Đối với các log cần thiết, hãy dùng mức log có thể cấu hình theo từng môi trường.

### #386. Làm thế nào để debug lỗi 'Invariant Violation' trong React Native?
**Mức độ:** `Mid-level`

Lỗi Invariant Violation cho thấy sự vi phạm các quy tắc nội bộ của React hoặc React Native. Các nguyên nhân thường gặp là: render một component không tồn tại, dùng hook sai cách (bên ngoài functional component), sửa đổi state trong khi render, hoặc component trả về undefined. Để debug, hãy đọc toàn bộ thông báo lỗi vốn thường chỉ ra nguyên nhân, kiểm tra stack trace để định vị tệp có vấn đề, và cô lập component bằng cách comment phần mã đáng ngờ.

### #387. Làm thế nào để dùng debugger React Native mới được giới thiệu trong các phiên bản gần đây?
**Mức độ:** `Mid-level`

Từ React Native 0.73, một debugger mới thay thế Remote Debugging của Chrome. Nó tự động khởi chạy bằng lệnh j trong terminal Metro hoặc từ menu phát triển. Debugger này dùng Chrome DevTools Protocol (CDP) nhưng chạy JavaScript trong Hermes trên thiết bị, tránh được các vấn đề về thời điểm của Remote Debugging. Nó hỗ trợ breakpoint, debug từng bước và kiểm tra biến mà không có các hạn chế về hiệu năng.
