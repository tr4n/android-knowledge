# 19. Testing Symfony

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#383** (`Mid-level`) — Framework kiểm thử mặc định được Symfony sử dụng là gì?
- **#384** (`Mid-level`) — Nên dùng lớp cơ sở nào để kiểm thử một service Symfony mà không cần nạp HTTP kernel?
- **#385** (`Mid-level`) — Làm thế nào để truy cập service container trong một kiểm thử kế thừa KernelTestCase?
- **#386** (`Mid-level`) — Nên dùng lớp nào để kiểm thử controller với mô phỏng yêu cầu HTTP?
- **#387** (`Mid-level`) — Làm thế nào để xác minh rằng một request HTTP trả về mã trạng thái 200 trong một functional test?
- **#388** (`Mid-level`) — Bundle nào cho phép tải fixtures kiểm thử cho cơ sở dữ liệu?
- **#389** (`Mid-level`) — Làm thế nào để cô lập các bài kiểm tra cơ sở dữ liệu để chúng không ảnh hưởng lẫn nhau?
- **#390** (`Mid-level`) — Phương thức nào cho phép mô phỏng một yêu cầu POST với biểu mẫu trong một bài kiểm tra chức năng?
- **#391** (`Mid-level`) — Làm thế nào để mock một service trong các bài kiểm tra Symfony mà không sửa đổi cấu hình toàn cục?
- **#392** (`Mid-level`) — Công cụ Symfony nào cho phép thực hiện kiểm tra E2E với trình duyệt thực?
- **#393** (`Mid-level`) — Làm thế nào để xác minh rằng một email đã được gửi trong một functional test của Symfony?
- **#394** (`Mid-level`) — Sự khác biệt giữa unit test và functional test trong ngữ cảnh Symfony là gì?
- **#395** (`Mid-level`) — Làm thế nào để tạo báo cáo độ phủ mã (code coverage) bằng PHPUnit trong một dự án Symfony?
- **#396** (`Mid-level`) — Làm thế nào để kiểm thử một service phụ thuộc vào một API bên ngoài mà không thực hiện các request HTTP thật?
- **#397** (`Mid-level`) — Làm thế nào để kiểm tra nội dung trang HTML trong một functional test bằng Crawler?
- **#398** (`Mid-level`) — Làm thế nào để kiểm thử một controller yêu cầu xác thực người dùng?
- **#399** (`Mid-level`) — Tệp cấu hình nào định nghĩa môi trường và các tùy chọn cho các bài kiểm thử PHPUnit?
- **#400** (`Mid-level`) — Làm thế nào để tổ chức các fixtures có phụ thuộc lẫn nhau trong DoctrineFixturesBundle?
- **#401** (`Mid-level`) — Làm thế nào để kiểm tra rằng một message đã được dispatch vào bus Messenger?
- **#402** (`Mid-level`) — Assertion nào xác minh rằng một redirect HTTP đã xảy ra trong một functional test?
- **#403** (`Mid-level`) — Làm thế nào để vô hiệu hóa kiểm tra CSRF trong các test nhằm đơn giản hóa việc gửi form?
- **#404** (`Mid-level`) — Phương pháp tốt nhất để quản lý cơ sở dữ liệu kiểm thử trong một dự án Symfony là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #383. Framework kiểm thử mặc định được Symfony sử dụng là gì?
**Mức độ:** `Mid-level`

PHPUnit là framework kiểm thử chính thức được tích hợp vào Symfony. Symfony cung cấp gói symfony/test-pack bao gồm PHPUnit và các lớp cơ sở như WebTestCase và KernelTestCase để giúp việc kiểm thử dễ dàng hơn. PHPUnit là tiêu chuẩn thực tế cho kiểm thử PHP và cung cấp một hệ sinh thái phong phú các assertion và tính năng.

### #384. Nên dùng lớp cơ sở nào để kiểm thử một service Symfony mà không cần nạp HTTP kernel?
**Mức độ:** `Mid-level`

KernelTestCase là lớp cơ sở cho các kiểm thử tích hợp cần truy cập service container mà không nạp tầng HTTP. Nó khởi động kernel Symfony và cho phép truy cập các service thông qua self::getContainer(). Nó nhẹ hơn WebTestCase vì không khởi tạo HTTP client.

### #385. Làm thế nào để truy cập service container trong một kiểm thử kế thừa KernelTestCase?
**Mức độ:** `Mid-level`

Trong Symfony 5.3+, phương thức tĩnh self::getContainer() là cách được khuyến nghị để truy cập container sau khi khởi động kernel bằng self::bootKernel(). Phương thức này trả về một test container biến tất cả service thành public để dễ kiểm thử hơn. Cú pháp cũ self::$container đã bị deprecated.

### #386. Nên dùng lớp nào để kiểm thử controller với mô phỏng yêu cầu HTTP?
**Mức độ:** `Mid-level`

WebTestCase kế thừa KernelTestCase và cung cấp một HTTP client để mô phỏng các yêu cầu tới ứng dụng. Nó cho phép kiểm thử controller từ đầu đến cuối bằng createClient() để có được một client có thể gửi yêu cầu GET, POST, v.v. Sau đó, crawler cho phép phân tích DOM của phản hồi.

### #387. Làm thế nào để xác minh rằng một request HTTP trả về mã trạng thái 200 trong một functional test?
**Mức độ:** `Mid-level`

Sau khi thực hiện một request với client, sử dụng assertResponseIsSuccessful() để xác minh rằng mã trạng thái nằm trong khoảng 2xx. Assertion này được cung cấp bởi WebTestCase và rõ ràng hơn việc kiểm tra mã trạng thái thủ công. Cũng có assertResponseStatusCodeSame(200) cho một mã cụ thể.

### #388. Bundle nào cho phép tải fixtures kiểm thử cho cơ sở dữ liệu?
**Mức độ:** `Mid-level`

DoctrineFixturesBundle là bundle chính thức để quản lý fixtures dữ liệu trong Symfony. Nó cho phép tạo các lớp fixture triển khai FixtureInterface và tải chúng thông qua lệnh doctrine:fixtures:load. Các fixtures này có thể được dùng để chuẩn bị một trạng thái cơ sở dữ liệu đã biết trước khi kiểm thử.

### #389. Làm thế nào để cô lập các bài kiểm tra cơ sở dữ liệu để chúng không ảnh hưởng lẫn nhau?
**Mức độ:** `Mid-level`

DAMADoctrineTestBundle bao bọc mỗi bài kiểm tra trong một transaction được rollback ở cuối, đảm bảo sự cô lập mà không cần tải lại fixture. Cách này nhanh hơn việc tạo lại cơ sở dữ liệu. Fixture được tải một lần khi bắt đầu bộ kiểm tra và mỗi bài kiểm tra tìm thấy trạng thái ban đầu nhờ rollback.

### #390. Phương thức nào cho phép mô phỏng một yêu cầu POST với biểu mẫu trong một bài kiểm tra chức năng?
**Mức độ:** `Mid-level`

Test client cho phép gửi biểu mẫu qua $client->submitForm(), nhận văn bản nút và giá trị các trường. Bạn cũng có thể dùng $crawler->selectButton()->form() để lấy biểu mẫu rồi $client->submit($form). Các phương thức này mô phỏng một lần gửi thực sự với đầy đủ các kiểm tra hợp lệ.

### #391. Làm thế nào để mock một service trong các bài kiểm tra Symfony mà không sửa đổi cấu hình toàn cục?
**Mức độ:** `Mid-level`

Kể từ Symfony 5.3, phương thức getContainer()->set() cho phép thay thế một service bằng mock trong container test. Cách tiếp cận này chỉ giới hạn trong bài kiểm tra hiện tại và không ảnh hưởng đến các bài kiểm tra khác. Bạn có thể dùng createMock() của PHPUnit để tạo mock rồi cấu hình nó bằng expects() và method().

### #392. Công cụ Symfony nào cho phép thực hiện kiểm tra E2E với trình duyệt thực?
**Mức độ:** `Mid-level`

Symfony Panther sử dụng ChromeDriver hoặc GeckoDriver để điều khiển trình duyệt thực (Chrome hoặc Firefox). Khác với WebTestCase mô phỏng các yêu cầu, Panther thực sự thực thi JavaScript và cho phép kiểm tra các ứng dụng có tương tác frontend phức tạp như SPA hoặc hoạt ảnh.

### #393. Làm thế nào để xác minh rằng một email đã được gửi trong một functional test của Symfony?
**Mức độ:** `Mid-level`

Symfony cung cấp các assertion chuyên dụng cho email thông qua trait MailerAssertionsTrait. Phương thức assertEmailCount() xác minh số lượng email đã gửi và getMailerMessages() trả về các email để kiểm tra chi tiết. Các assertion này hoạt động nhờ profiler chặn email trong môi trường kiểm thử.

### #394. Sự khác biệt giữa unit test và functional test trong ngữ cảnh Symfony là gì?
**Mức độ:** `Mid-level`

Unit test kiểm thử một lớp được cô lập với các phụ thuộc đã được mock, mà không khởi động kernel Symfony. Functional test sử dụng WebTestCase hoặc KernelTestCase để khởi động ứng dụng và kiểm thử hành vi thực tế với cơ sở dữ liệu, các service và các request HTTP. Functional test chậm hơn nhưng thực tế hơn.

### #395. Làm thế nào để tạo báo cáo độ phủ mã (code coverage) bằng PHPUnit trong một dự án Symfony?
**Mức độ:** `Mid-level`

PHPUnit có thể tạo báo cáo độ phủ bằng cách dùng tùy chọn --coverage-html cho một báo cáo HTML tương tác. Điều này yêu cầu Xdebug hoặc PCOV làm coverage driver. Tệp phpunit.xml.dist có thể cấu hình các thư mục cần đưa vào/loại trừ và ngưỡng độ phủ tối thiểu mong đợi.

### #396. Làm thế nào để kiểm thử một service phụ thuộc vào một API bên ngoài mà không thực hiện các request HTTP thật?
**Mức độ:** `Mid-level`

Component HttpClient của Symfony cung cấp MockHttpClient để mô phỏng các phản hồi HTTP. Bạn có thể tạo MockResponse với nội dung JSON mong đợi và inject chúng vào service đang được kiểm thử. Điều này cho phép kiểm thử hành vi của service với các phản hồi khác nhau (thành công, lỗi, timeout) mà không phụ thuộc vào API thật.

### #397. Làm thế nào để kiểm tra nội dung trang HTML trong một functional test bằng Crawler?
**Mức độ:** `Mid-level`

Crawler được trả về bởi $client->request() cho phép điều hướng DOM với các selector CSS hoặc XPath. Phương thức filter() nhận một selector CSS và trả về một Crawler mới. Sau đó bạn có thể dùng text(), html(), attr() để trích xuất nội dung hoặc count() để kiểm tra số lượng phần tử.

### #398. Làm thế nào để kiểm thử một controller yêu cầu xác thực người dùng?
**Mức độ:** `Mid-level`

WebTestCase cung cấp phương thức loginUser() để mô phỏng việc xác thực. Bạn truyền vào một đối tượng User (thường được tải từ fixtures) và firewall liên quan. Client sau đó giữ trạng thái xác thực cho tất cả các request tiếp theo. Cách này nhanh hơn việc mô phỏng một lần đăng nhập thực qua biểu mẫu.

### #399. Tệp cấu hình nào định nghĩa môi trường và các tùy chọn cho các bài kiểm thử PHPUnit?
**Mức độ:** `Mid-level`

Tệp phpunit.xml.dist ở thư mục gốc của dự án cấu hình PHPUnit cho Symfony. Nó định nghĩa môi trường (APP_ENV=test), bootstrap, các thư mục kiểm thử, các test suite và các tùy chọn coverage. Các nhà phát triển có thể tạo phpunit.xml để ghi đè cục bộ mà không sửa đổi tệp được quản lý phiên bản.

### #400. Làm thế nào để tổ chức các fixtures có phụ thuộc lẫn nhau trong DoctrineFixturesBundle?
**Mức độ:** `Mid-level`

DoctrineFixturesBundle cho phép quản lý các phụ thuộc thông qua interface DependentFixtureInterface. Phương thức getDependencies() trả về một mảng các lớp fixture phải được tải trước. Để chia sẻ tham chiếu giữa các fixtures, hãy sử dụng addReference() và getReference() qua ObjectManager.

### #401. Làm thế nào để kiểm tra rằng một message đã được dispatch vào bus Messenger?
**Mức độ:** `Mid-level`

Symfony cung cấp một transport 'in-memory' cho việc kiểm thử, lưu trữ các message đã dispatch mà không xử lý chúng. Bạn có thể truy cập các message qua service messenger.transport.async và dùng các assertion như assertCount() để xác minh số lượng message hoặc kiểm tra nội dung của chúng trực tiếp.

### #402. Assertion nào xác minh rằng một redirect HTTP đã xảy ra trong một functional test?
**Mức độ:** `Mid-level`

WebTestCase cung cấp assertResponseRedirects() để xác minh rằng response là một redirect (mã 3xx). Bạn có thể tùy chọn truyền URL mong đợi và mã trạng thái chính xác. Sau khi xác minh, bạn có thể dùng $client->followRedirect() để đi theo redirect và tiếp tục kiểm thử.

### #403. Làm thế nào để vô hiệu hóa kiểm tra CSRF trong các test nhằm đơn giản hóa việc gửi form?
**Mức độ:** `Mid-level`

Trong môi trường test, Symfony cho phép vô hiệu hóa bảo vệ CSRF qua cấu hình framework.test: true trong framework.yaml hoặc bằng cách đặt csrf_protection: false trong form.yaml. Tuy nhiên, nhìn chung tốt hơn là gửi form qua Crawler, vốn tự động xử lý các token CSRF.

### #404. Phương pháp tốt nhất để quản lý cơ sở dữ liệu kiểm thử trong một dự án Symfony là gì?
**Mức độ:** `Mid-level`

Sự kết hợp giữa DoctrineFixturesBundle và DAMADoctrineTestBundle là phương pháp tốt nhất. DoctrineFixturesBundle tải dữ liệu ban đầu một lần, sau đó DAMA bao bọc mỗi test trong một transaction được rollback ở cuối. Điều này đảm bảo sự cô lập của các test đồng thời tránh việc tải lại fixtures cho mỗi test, giúp cải thiện hiệu năng.
