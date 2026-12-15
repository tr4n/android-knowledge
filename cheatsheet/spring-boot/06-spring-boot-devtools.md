# 06. Spring Boot DevTools

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 15 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#97** (`Junior`) — Spring Boot DevTools là gì?
- **#98** (`Junior`) — Tính năng DevTools nào cho phép tự động làm mới trình duyệt?
- **#99** (`Junior`) — Làm thế nào để thêm Spring Boot DevTools vào một dự án Maven?
- **#100** (`Junior`) — Hành vi của DevTools trong môi trường production là gì?
- **#101** (`Junior`) — Lợi ích chính của automatic restart trong DevTools là gì?
- **#102** (`Junior`) — Sự khác biệt giữa restart và reload là gì?
- **#103** (`Junior`) — DevTools sửa đổi thuộc tính nào theo mặc định để cải thiện trải nghiệm của lập trình viên?
- **#104** (`Junior`) — Làm thế nào để buộc restart bằng trigger file?
- **#105** (`Junior`) — Điều gì kích hoạt automatic restart của DevTools?
- **#106** (`Junior`) — Tại sao để DevTools hoạt động trên máy chủ production là không an toàn?
- **#107** (`Junior`) — Làm thế nào để loại trừ một số tài nguyên khỏi restart tự động?
- **#108** (`Junior`) — Hỗ trợ remote của DevTools cho phép bạn làm gì?
- **#109** (`Junior`) — DevTools tự động kích hoạt cấu hình cơ sở dữ liệu nào?
- **#110** (`Junior`) — Làm thế nào để vô hiệu hóa DevTools mà không xóa dependency?
- **#111** (`Junior`) — Tại sao người dùng đã đăng nhập vẫn có thể giữ trạng thái đăng nhập sau một lần restart của DevTools?

---

## Câu hỏi & Câu trả lời nhanh

### #97. Spring Boot DevTools là gì?
**Mức độ:** `Junior`

DevTools là một dependency dùng trong quá trình phát triển, giúp khởi động lại ứng dụng khi classpath thay đổi và áp dụng các giá trị mặc định cho properties phù hợp với môi trường phát triển. Máy chủ LiveReload của nó bị tắt theo mặc định kể từ Spring Boot 4.0 và bị deprecated kể từ 4.1, nên automatic restart giờ là tính năng cốt lõi của nó.

### #98. Tính năng DevTools nào cho phép tự động làm mới trình duyệt?
**Mức độ:** `Junior`

LiveReload chạy một máy chủ nhúng, báo cho tiện ích mở rộng trình duyệt làm mới trang khi tài nguyên thay đổi. Kể từ Spring Boot 4.0, tính năng này bị tắt theo mặc định (đặt spring.devtools.livereload.enabled thành true để bật) và bị deprecated kể từ 4.1. Ngược lại, automatic restart tạo lại ngữ cảnh Spring.

### #99. Làm thế nào để thêm Spring Boot DevTools vào một dự án Maven?
**Mức độ:** `Junior`

Đánh dấu spring-boot-devtools là optional (optional đặt thành true) ngăn nó bị truyền sang các module phụ thuộc vào dự án của bạn. Optional không phải là một scope của Maven. Các archive được repackage bởi Spring Boot Maven plugin mặc định không bao gồm DevTools, còn với test scope thì DevTools sẽ không có mặt khi bạn chạy ứng dụng.

### #100. Hành vi của DevTools trong môi trường production là gì?
**Mức độ:** `Junior`

DevTools coi một ứng dụng được khởi chạy bằng java -jar, hoặc từ một classloader đặc biệt, là ứng dụng production và tự tắt. Các archive được repackage cũng mặc định không bao gồm nó. Đặt spring.devtools.add-properties thành false chỉ loại bỏ các giá trị mặc định cho properties dành cho phát triển; nó không tắt DevTools.

### #101. Lợi ích chính của automatic restart trong DevTools là gì?
**Mức độ:** `Junior`

Automatic restart chỉ loại bỏ restart classloader, nơi chứa các lớp của chính bạn, và giữ lại base classloader với các jar bên thứ ba đã được tải. Nhờ không phải tải lại các dependency, một lần khởi động lại nhanh hơn nhiều so với khởi động nguội.

### #102. Sự khác biệt giữa restart và reload là gì?
**Mức độ:** `Junior`

Restart (qua DevTools) khởi động lại Spring context bằng restart classloader, hủy và tạo lại toàn bộ Spring beans, trong khi reload (JVM Hot Swap tiêu chuẩn) thay thế bytecode của lớp mà không khởi động lại context, nhưng có những hạn chế nghiêm trọng (không thêm được phương thức, không thay đổi được chữ ký). DevTools restart đầy đủ và đáng tin cậy hơn JVM reload gốc, vì nó hỗ trợ tất cả các thay đổi cấu trúc (phương thức, trường, beans mới). DevTools restart vẫn nhanh hơn so với khởi động lại toàn bộ nhờ base classloader được giữ lại.

### #103. DevTools sửa đổi thuộc tính nào theo mặc định để cải thiện trải nghiệm của lập trình viên?
**Mức độ:** `Junior`

DevTools tự động vô hiệu hóa các template cache (Thymeleaf, Freemarker, Mustache, Groovy Templates) bằng cách đặt spring.thymeleaf.cache, spring.freemarker.cache, v.v. thành false. Việc vô hiệu hóa này cho phép thấy ngay các thay đổi template mà không cần khởi động lại, điều thiết yếu cho phát triển front-end. Ở môi trường production, các cache này vẫn được bật để đảm bảo hiệu năng. DevTools cũng áp dụng các developer defaults khác như kích hoạt console H2 và vô hiệu hóa một số tối ưu hóa nhất định.

### #104. Làm thế nào để buộc restart bằng trigger file?
**Mức độ:** `Junior`

Một trigger file (được định nghĩa qua spring.devtools.restart.trigger-file, ví dụ .reloadtrigger) cho phép kiểm soát thủ công thời điểm restart thay vì kích hoạt restart mỗi khi có thay đổi. Restart chỉ được kích hoạt khi trigger file bị sửa đổi (touch .reloadtrigger). Cách tiếp cận này hữu ích cho các IDE lưu liên tục hoặc để tránh các restart không mong muốn khi chỉnh sửa nhiều file. Kết hợp với spring.devtools.restart.poll-interval, điều này tối ưu hóa quy trình phát triển bằng cách gộp các thay đổi lại.

### #105. Điều gì kích hoạt automatic restart của DevTools?
**Mức độ:** `Junior`

DevTools theo dõi classpath, không phải các thư mục mã nguồn của bạn. Restart xảy ra khi một mục trong classpath thay đổi, vì vậy trong IntelliJ IDEA bạn phải build dự án, còn Eclipse biên dịch ngay khi lưu. Các file trong static, public hoặc templates bị loại trừ theo mặc định và không gây restart.

### #106. Tại sao để DevTools hoạt động trên máy chủ production là không an toàn?
**Mức độ:** `Junior`

DevTools đặt các giá trị mặc định cho phát triển như spring.web.error.include-stacktrace và spring.web.error.include-message thành always. Điều này tiện lợi khi chạy local, nhưng trên máy chủ nó làm lộ chi tiết nội bộ, tên lớp và thông điệp cho bất kỳ client nào. DevTools không thay đổi việc expose Actuator hay CSRF.

### #107. Làm thế nào để loại trừ một số tài nguyên khỏi restart tự động?
**Mức độ:** `Junior`

spring.devtools.restart.exclude nhận các path pattern như static/** và ngăn các thay đổi ở đó kích hoạt restart. Nó thay thế các loại trừ mặc định, nên additional-exclude là lựa chọn an toàn hơn khi bạn chỉ muốn thêm patterns. additional-paths làm điều ngược lại: nó thêm các thư mục cần theo dõi.

### #108. Hỗ trợ remote của DevTools cho phép bạn làm gì?
**Mức độ:** `Junior`

Khi spring.devtools.remote.secret được đặt, ứng dụng từ xa chấp nhận các cập nhật từ RemoteSpringApplication chạy trong IDE của bạn, vốn theo dõi classpath cục bộ, đẩy các tài nguyên đã thay đổi lên và restart ứng dụng. Chỉ dùng tính năng này trên mạng tin cậy hoặc qua HTTPS, không bao giờ dùng trong production; nó không hỗ trợ WebFlux.

### #109. DevTools tự động kích hoạt cấu hình cơ sở dữ liệu nào?
**Mức độ:** `Junior`

DevTools đặt spring.h2.console.enabled thành true, nên H2 console web có sẵn tại /h2-console khi H2 có trong classpath. Console này cho phép kiểm tra cơ sở dữ liệu trong bộ nhớ trong quá trình phát triển mà không cần công cụ bên ngoài. Khi không có DevTools, console vẫn tắt theo mặc định, giúp tránh để lộ nó ra ngoài.

### #110. Làm thế nào để vô hiệu hóa DevTools mà không xóa dependency?
**Mức độ:** `Junior`

System property spring.devtools.restart.enabled=false, truyền qua -D hoặc đặt trước SpringApplication.run, sẽ tắt DevTools. add-properties=false chỉ bỏ các giá trị mặc định cho phát triển và livereload.enabled=false chỉ dừng LiveReload, nên restart và các tính năng khác vẫn tiếp tục chạy.

### #111. Tại sao người dùng đã đăng nhập vẫn có thể giữ trạng thái đăng nhập sau một lần restart của DevTools?
**Mức độ:** `Junior`

Trong số các giá trị mặc định cho phát triển, DevTools đặt server.servlet.session.persistent thành true, nên dữ liệu session được lưu lại giữa các lần restart. Restart classloader bị loại bỏ và tạo lại, nên các đối tượng nằm trong bộ nhớ không tự tồn tại qua restart, và một session timeout dài hơn cũng không giúp được gì.
