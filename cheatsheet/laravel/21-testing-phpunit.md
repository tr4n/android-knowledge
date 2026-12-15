# 21. Testing & PHPUnit

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#411** (`Mid-level`) — PHPUnit là gì trong ngữ cảnh của Laravel?
- **#412** (`Mid-level`) — Lệnh Artisan nào chạy tất cả các test trong một ứng dụng Laravel?
- **#413** (`Mid-level`) — Trong một ứng dụng Laravel, các test được đặt mặc định ở thư mục nào?
- **#414** (`Mid-level`) — Sự khác biệt giữa test Unit và test Feature trong Laravel là gì?
- **#415** (`Mid-level`) — Lệnh Artisan nào tạo một test Feature mới trong Laravel?
- **#416** (`Mid-level`) — Phương thức assertion nào xác minh rằng một phản hồi HTTP có mã trạng thái 200?
- **#417** (`Mid-level`) — File cấu hình nào định nghĩa môi trường testing trong Laravel?
- **#418** (`Mid-level`) — Vai trò của trait RefreshDatabase trong các test Laravel là gì?
- **#419** (`Mid-level`) — Tại sao nên dùng factory thay vì tạo dữ liệu thủ công trong các test?
- **#420** (`Mid-level`) — Làm thế nào để tạo một instance model mà không lưu nó vào database bằng factory?
- **#421** (`Mid-level`) — Phương thức nào mô phỏng một request POST trong test Feature của Laravel?
- **#422** (`Mid-level`) — Làm thế nào để xác minh rằng một phản hồi JSON chứa một cấu trúc cụ thể trong một test?
- **#423** (`Mid-level`) — Làm thế nào để mô phỏng một người dùng đã xác thực trong test Feature của Laravel?
- **#424** (`Mid-level`) — Mục đích của Mail::fake() trong các test Laravel là gì?
- **#425** (`Mid-level`) — Làm thế nào để xác minh rằng một job đã được dispatch tới một queue trong test Laravel?
- **#426** (`Mid-level`) — Phương thức nào xác minh rằng một event đã được kích hoạt trong một test?
- **#427** (`Mid-level`) — Làm thế nào để kiểm thử việc tải lên file trong test Feature của Laravel?
- **#428** (`Mid-level`) — Assertion nào xác minh rằng database chứa một bản ghi cụ thể?
- **#429** (`Mid-level`) — Sự khác biệt giữa mock và fake trong ngữ cảnh testing Laravel là gì?
- **#430** (`Mid-level`) — Làm thế nào để sử dụng state trong một factory để tạo các biến thể model?
- **#431** (`Mid-level`) — Khi nào nên dùng withoutExceptionHandling() trong một test Feature?
- **#432** (`Mid-level`) — Làm thế nào để kiểm thử rằng một notification đã được gửi tới một người dùng cụ thể?
- **#433** (`Mid-level`) — Thực hành tốt nhất để tổ chức các test trong một dự án Laravel cỡ trung bình là gì?
- **#434** (`Mid-level`) — Làm thế nào để kiểm thử một dịch vụ bên ngoài một cách độc lập mà không thực hiện các request HTTP thật?

---

## Câu hỏi & Câu trả lời nhanh

### #411. PHPUnit là gì trong ngữ cảnh của Laravel?
**Mức độ:** `Mid-level`

PHPUnit là framework unit testing tiêu chuẩn cho PHP, được tích hợp sẵn vào Laravel. Nó cung cấp các assertion, annotation và cấu trúc cần thiết để viết và chạy các test tự động. Laravel mở rộng PHPUnit với các tính năng bổ sung như HTTP helper, database trait và các phương thức test riêng của framework để tạo thuận lợi cho việc testing ứng dụng web.

### #412. Lệnh Artisan nào chạy tất cả các test trong một ứng dụng Laravel?
**Mức độ:** `Mid-level`

Lệnh php artisan test chạy tất cả các test PHPUnit trong ứng dụng Laravel. Lệnh này sử dụng PHPUnit bên trong nhưng cung cấp đầu ra dễ đọc hơn và các tùy chọn bổ sung riêng cho Laravel. Cũng có thể sử dụng trực tiếp lệnh vendor/bin/phpunit để kiểm soát chi tiết hơn việc thực thi test.

### #413. Trong một ứng dụng Laravel, các test được đặt mặc định ở thư mục nào?
**Mức độ:** `Mid-level`

Các test nằm trong thư mục tests ở thư mục gốc của dự án Laravel. Thư mục này chứa hai thư mục con chính: Feature cho các test chức năng kiểm thử hành vi hoàn chỉnh, và Unit cho các unit test kiểm thử các lớp hoặc phương thức riêng lẻ. Cách tổ chức này tách biệt rõ ràng các loại test khác nhau và giúp bảo trì dễ dàng hơn.

### #414. Sự khác biệt giữa test Unit và test Feature trong Laravel là gì?
**Mức độ:** `Mid-level`

Unit test kiểm thử các lớp hoặc phương thức riêng lẻ mà không có các phụ thuộc bên ngoài như database hay toàn bộ framework. Feature test kiểm thử các chức năng hoàn chỉnh bằng cách mô phỏng các request HTTP và xác minh phản hồi, thường bao gồm cả tương tác với database. Unit test nhanh hơn nhưng Feature test xác thực hành vi end-to-end thực tế của ứng dụng.

### #415. Lệnh Artisan nào tạo một test Feature mới trong Laravel?
**Mức độ:** `Mid-level`

Lệnh php artisan make:test TênTest mặc định tạo một test Feature trong thư mục tests/Feature. Để tạo một test Unit, cần thêm tùy chọn --unit. Quy ước mặc định này phản ánh rằng các test Feature được sử dụng phổ biến hơn trong ứng dụng Laravel để kiểm thử hành vi người dùng và các endpoint API.

### #416. Phương thức assertion nào xác minh rằng một phản hồi HTTP có mã trạng thái 200?
**Mức độ:** `Mid-level`

Phương thức assertStatus(200) hoặc bí danh assertOk() của nó xác minh rằng một phản hồi HTTP có mã trạng thái 200. Laravel cung cấp nhiều phương thức assertion riêng cho phản hồi HTTP như assertCreated() cho 201, assertNotFound() cho 404, hoặc assertForbidden() cho 403. Các assertion này giúp test dễ đọc và biểu cảm hơn.

### #417. File cấu hình nào định nghĩa môi trường testing trong Laravel?
**Mức độ:** `Mid-level`

File phpunit.xml ở thư mục gốc dự án định nghĩa cấu hình môi trường test. Nó chỉ định các biến môi trường test, các thư mục cần quét để tìm test và các tùy chọn PHPUnit khác. Laravel thường sử dụng cơ sở dữ liệu SQLite trong bộ nhớ hoặc một database riêng cho test được định nghĩa thông qua các biến APP_ENV và DB_CONNECTION trong file này.

### #418. Vai trò của trait RefreshDatabase trong các test Laravel là gì?
**Mức độ:** `Mid-level`

Trait RefreshDatabase tự động migrate database test vào đầu mỗi test và sử dụng transaction để cô lập các test với nhau. Sau mỗi test, transaction được rollback để khôi phục trạng thái ban đầu. Điều này đảm bảo mỗi test chạy với một database sạch mà không ảnh hưởng đến các test khác, điều thiết yếu cho các test đáng tin cậy và có thể tái lập.

### #419. Tại sao nên dùng factory thay vì tạo dữ liệu thủ công trong các test?
**Mức độ:** `Mid-level`

Factory cho phép tạo dữ liệu test nhất quán và thực tế một cách nhanh chóng và dễ bảo trì. Chúng tập trung việc định nghĩa các thuộc tính mặc định của model, tránh lặp code trong mỗi test. Factory cũng hỗ trợ state để tạo các biến thể và relationship để tạo dữ liệu liên quan, giúp test dễ đọc và dễ bảo trì hơn.

### #420. Làm thế nào để tạo một instance model mà không lưu nó vào database bằng factory?
**Mức độ:** `Mid-level`

Phương thức make() trên một factory tạo một instance model trong bộ nhớ mà không chèn nó vào database. Điều này hữu ích để kiểm thử các hành vi không yêu cầu lưu trữ hoặc để chuẩn bị dữ liệu trước khi lưu có điều kiện. Ngược lại, phương thức create() lưu instance ngay lập tức vào database.

### #421. Phương thức nào mô phỏng một request POST trong test Feature của Laravel?
**Mức độ:** `Mid-level`

Phương thức post() từ trait MakesHttpRequests mô phỏng một request POST tới một URL nhất định với dữ liệu tùy chọn. Laravel cũng cung cấp các phương thức get(), put(), patch(), delete() và các phương thức khác để mô phỏng tất cả các loại request HTTP. Các phương thức này trả về một đối tượng TestResponse cho phép thực hiện assertion trên phản hồi.

### #422. Làm thế nào để xác minh rằng một phản hồi JSON chứa một cấu trúc cụ thể trong một test?
**Mức độ:** `Mid-level`

Phương thức assertJsonStructure() xác minh rằng phản hồi JSON chứa các key được chỉ định trong cấu trúc mong đợi, mà không kiểm tra giá trị. Để xác minh cả cấu trúc lẫn giá trị, hãy dùng assertJson() hoặc assertExactJson(). Các phương thức này rất quan trọng để kiểm thử REST API và đảm bảo định dạng phản hồi tuân thủ hợp đồng mong đợi.

### #423. Làm thế nào để mô phỏng một người dùng đã xác thực trong test Feature của Laravel?
**Mức độ:** `Mid-level`

Phương thức actingAs() mô phỏng việc xác thực người dùng trong suốt thời gian chạy test. Nó nhận một instance model User và tùy chọn một guard. Phương thức này được ưu tiên hơn so với việc thao tác session trực tiếp vì nó cấu hình đúng toàn bộ ngữ cảnh xác thực của Laravel, bao gồm cả middleware và gate.

### #424. Mục đích của Mail::fake() trong các test Laravel là gì?
**Mức độ:** `Mid-level`

Mail::fake() chặn tất cả các email sẽ được gửi trong quá trình test và lưu chúng trong bộ nhớ mà không thực sự gửi đi. Điều này cho phép xác minh rằng các email đúng được gửi với người nhận và nội dung phù hợp mà không phụ thuộc vào một mail server bên ngoài. Các assertion như assertSent(), assertNotSent() và assertQueued() sau đó xác thực các email đã bị chặn.

### #425. Làm thế nào để xác minh rằng một job đã được dispatch tới một queue trong test Laravel?
**Mức độ:** `Mid-level`

Queue::fake() chặn tất cả các job được dispatch trong quá trình test mà không thực thi chúng. Sau đó, Queue::assertPushed() cho phép xác minh rằng một job cụ thể đã được dispatch, với khả năng kiểm tra các tham số của nó qua một closure. Queue::assertNotPushed() xác minh rằng một job đã không được dispatch. Cách tiếp cận này cô lập test khỏi queue thực và xác thực hành vi dispatch.

### #426. Phương thức nào xác minh rằng một event đã được kích hoạt trong một test?
**Mức độ:** `Mid-level`

Event::fake() chặn tất cả các event và ngăn các listener của chúng thực thi. Event::assertDispatched() sau đó xác minh rằng một event cụ thể đã được kích hoạt, với khả năng xác thực dữ liệu của nó qua một closure. Kỹ thuật này cho phép kiểm thử rằng các hành động kích hoạt đúng các event mà không thực thi các side effect của listener.

### #427. Làm thế nào để kiểm thử việc tải lên file trong test Feature của Laravel?
**Mức độ:** `Mid-level`

Storage::fake() tạo một hệ thống file ảo trong bộ nhớ và UploadedFile::fake() tạo ra các file giả với các thuộc tính có thể tùy chỉnh như kích thước và kiểu MIME. Sự kết hợp này cho phép kiểm thử việc tải lên mà không tạo file thật trên đĩa. Storage::disk()->assertExists() sau đó xác minh rằng file đã được lưu trữ đúng cách.

### #428. Assertion nào xác minh rằng database chứa một bản ghi cụ thể?
**Mức độ:** `Mid-level`

Phương thức assertDatabaseHas() xác minh rằng một bảng chứa ít nhất một bản ghi khớp với các tiêu chí được chỉ định. Nó nhận tên bảng và một mảng các điều kiện. assertDatabaseMissing() xác minh sự vắng mặt của một bản ghi, và assertDatabaseCount() xác minh số lượng bản ghi. Các assertion này rất quan trọng để xác thực các thao tác lưu trữ.

### #429. Sự khác biệt giữa mock và fake trong ngữ cảnh testing Laravel là gì?
**Mức độ:** `Mid-level`

Mock là một test double xác minh các tương tác và mong đợi các lệnh gọi cụ thể với các tham số chính xác, sẽ thất bại nếu những kỳ vọng này không được đáp ứng. Fake là một triển khai đơn giản hóa hoạt động giống như dịch vụ thật nhưng trong bộ nhớ, như Mail::fake() hoặc Storage::fake(). Mock nghiêm ngặt hơn trong việc xác minh hành vi, fake thực tế hơn để mô phỏng các dịch vụ.

### #430. Làm thế nào để sử dụng state trong một factory để tạo các biến thể model?
**Mức độ:** `Mid-level`

State là các phương thức được định nghĩa trong một factory để sửa đổi các thuộc tính mặc định nhằm tạo các biến thể model. Ví dụ, một state suspended có thể đặt is_active thành false. Chúng được áp dụng với cú pháp User::factory()->suspended()->create(). State cho phép tái sử dụng các cấu hình chung mà không phải lặp lại code tạo trong mỗi test.

### #431. Khi nào nên dùng withoutExceptionHandling() trong một test Feature?
**Mức độ:** `Mid-level`

Phương thức withoutExceptionHandling() vô hiệu hóa exception handler của Laravel, cho phép các exception lan truyền trực tiếp trong test thay vì được chuyển thành phản hồi HTTP. Điều này hữu ích khi debug để xem stack trace thực của một lỗi. Trong thực tiễn test, thường tốt hơn nên để handler hoạt động và kiểm thử các phản hồi lỗi mong đợi.

### #432. Làm thế nào để kiểm thử rằng một notification đã được gửi tới một người dùng cụ thể?
**Mức độ:** `Mid-level`

Notification::fake() chặn tất cả các notification mà không gửi đi. Notification::assertSentTo() sau đó xác minh rằng một notification cụ thể đã được gửi tới một người dùng nhất định. Một closure có thể được truyền vào để xác minh dữ liệu của notification. Cách tiếp cận này cho phép kiểm thử hệ thống notification mà không cần các phụ thuộc bên ngoài như mail server hay dịch vụ SMS.

### #433. Thực hành tốt nhất để tổ chức các test trong một dự án Laravel cỡ trung bình là gì?
**Mức độ:** `Mid-level`

Các test nên được tổ chức phản ánh cấu trúc của ứng dụng, với các thư mục tương ứng với các miền chức năng. Feature test được nhóm theo chức năng hoặc resource API, unit test theo lớp được kiểm thử. Sử dụng tên lớp và phương thức mang tính mô tả cho phép hiểu nhanh điều gì đang được kiểm thử. Các trait dùng chung và các lớp cơ sở tùy chỉnh giúp tránh lặp lại.

### #434. Làm thế nào để kiểm thử một dịch vụ bên ngoài một cách độc lập mà không thực hiện các request HTTP thật?
**Mức độ:** `Mid-level`

Http::fake() cho phép mô phỏng các phản hồi của API bên ngoài mà không thực hiện các request thật. Có thể định nghĩa các phản hồi cụ thể theo URL hoặc sử dụng các chuỗi phản hồi. Http::assertSent() sau đó xác minh rằng các request đúng đã được thực hiện với các tham số phù hợp. Cách tiếp cận này đảm bảo các test nhanh, đáng tin cậy và độc lập với tính khả dụng của dịch vụ bên ngoài.
