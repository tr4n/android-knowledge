# 18. Kiểm thử Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#357** (`Mid-level`) — Nên dùng lớp cơ sở nào để viết unit test trong Django?
- **#358** (`Mid-level`) — Sự khác biệt chính giữa TestCase và TransactionTestCase trong Django là gì?
- **#359** (`Mid-level`) — Làm thế nào để dùng Django test client để mô phỏng một request GET tới một view?
- **#360** (`Mid-level`) — Làm thế nào để nạp dữ liệu test định nghĩa sẵn trong Django bằng fixtures JSON?
- **#361** (`Mid-level`) — Ưu điểm chính của việc dùng Factory Boy so với fixtures JSON là gì?
- **#362** (`Mid-level`) — Làm thế nào để mô phỏng một người dùng đã xác thực trong test Django?
- **#363** (`Mid-level`) — Làm thế nào để sử dụng unittest.mock.patch để thay thế một hàm bên ngoài trong một bài test Django?
- **#364** (`Mid-level`) — Nên dùng lệnh nào để chạy tất cả các bài test của một ứng dụng Django cụ thể?
- **#365** (`Mid-level`) — Làm thế nào để xác minh rằng một view trả về đúng template trong một bài test Django?
- **#366** (`Mid-level`) — Nên dùng công cụ nào để đo độ bao phủ mã (code coverage) của các bài test Django?
- **#367** (`Mid-level`) — Làm thế nào để test một request POST với dữ liệu form trong Django?
- **#368** (`Mid-level`) — Nguyên tắc cơ bản của Test-Driven Development (TDD) là gì?
- **#369** (`Mid-level`) — Làm thế nào để tạo một factory với Factory Boy cho model User của Django?
- **#370** (`Mid-level`) — Làm thế nào để xác minh rằng một exception được ném ra trong một test Django?
- **#371** (`Mid-level`) — Phương thức setUp() trong một TestCase của Django dùng để làm gì?
- **#372** (`Mid-level`) — Làm thế nào để test một API Django REST Framework với test client?
- **#373** (`Mid-level`) — Làm thế nào để cấu hình một pipeline CI/CD để chạy các test Django tự động?
- **#374** (`Mid-level`) — Làm thế nào để sử dụng MagicMock để mô phỏng phản hồi của API bên ngoài trong một test?
- **#375** (`Mid-level`) — Sự khác biệt giữa build() và create() trong Factory Boy là gì?
- **#376** (`Mid-level`) — Làm thế nào để kiểm tra rằng một email đã được gửi đúng cách trong Django?
- **#377** (`Mid-level`) — Làm thế nào để sử dụng override_settings để thay đổi tạm thời một cấu hình trong một test?
- **#378** (`Mid-level`) — Làm thế nào để chạy các test Django song song nhằm cải thiện hiệu suất?

---

## Câu hỏi & Câu trả lời nhanh

### #357. Nên dùng lớp cơ sở nào để viết unit test trong Django?
**Mức độ:** `Mid-level`

django.test.TestCase là lớp cơ sở được khuyến nghị cho unit test trong Django. Nó kế thừa từ unittest.TestCase và bổ sung các tính năng riêng của Django như tự động bọc mỗi test trong một transaction cơ sở dữ liệu được rollback sau mỗi test, đảm bảo sự cô lập giữa các test.

### #358. Sự khác biệt chính giữa TestCase và TransactionTestCase trong Django là gì?
**Mức độ:** `Mid-level`

TestCase bọc các test trong một transaction nguyên tử được rollback ở cuối, nhanh hơn nhưng không cho phép kiểm thử các hành vi transaction thực sự. TransactionTestCase tạo lại cơ sở dữ liệu giữa mỗi test, cho phép kiểm thử commit và rollback tường minh, nhưng chậm hơn.

### #359. Làm thế nào để dùng Django test client để mô phỏng một request GET tới một view?
**Mức độ:** `Mid-level`

Django test client, được truy cập qua self.client trong một TestCase, cho phép mô phỏng các request HTTP. Phương thức self.client.get('/url/') mô phỏng một request GET và trả về một đối tượng Response chứa status_code, content và context của template dùng để render.

### #360. Làm thế nào để nạp dữ liệu test định nghĩa sẵn trong Django bằng fixtures JSON?
**Mức độ:** `Mid-level`

Fixtures của Django là các tệp JSON, YAML hoặc XML chứa dữ liệu đã được tuần tự hóa. Trong một TestCase, việc định nghĩa thuộc tính lớp fixtures = ['myfixture.json'] sẽ tự động nạp dữ liệu này trước mỗi test. Các tệp phải nằm trong thư mục fixtures/ của ứng dụng.

### #361. Ưu điểm chính của việc dùng Factory Boy so với fixtures JSON là gì?
**Mức độ:** `Mid-level`

Factory Boy cho phép tạo các đối tượng test theo cách lập trình và linh hoạt. Khác với fixtures JSON tĩnh, các factory có thể sinh dữ liệu động, tự động xử lý các quan hệ giữa các model, và dễ dàng tạo các biến thể đối tượng bằng traits và sequences.

### #362. Làm thế nào để mô phỏng một người dùng đã xác thực trong test Django?
**Mức độ:** `Mid-level`

Django test client cung cấp phương thức self.client.login(username='user', password='pass') để xác thực một người dùng. Ngoài ra, self.client.force_login(user) xác thực trực tiếp mà không kiểm tra mật khẩu, nhanh hơn và tiện lợi hơn cho việc test.

### #363. Làm thế nào để sử dụng unittest.mock.patch để thay thế một hàm bên ngoài trong một bài test Django?
**Mức độ:** `Mid-level`

Decorator @patch('myapp.views.external_function') tạm thời thay thế một hàm bằng một mock trong quá trình test. Bạn phải patch tại nơi hàm được sử dụng, không phải nơi nó được định nghĩa. Mock được truyền làm đối số cho phương thức test để cấu hình hành vi và xác minh các lần gọi.

### #364. Nên dùng lệnh nào để chạy tất cả các bài test của một ứng dụng Django cụ thể?
**Mức độ:** `Mid-level`

Lệnh python manage.py test myapp chạy tất cả các bài test trong ứng dụng myapp. Django tự động phát hiện các bài test trong các file test*.py. Bạn cũng có thể chỉ định một module (myapp.tests.test_views) hoặc một lớp test cụ thể.

### #365. Làm thế nào để xác minh rằng một view trả về đúng template trong một bài test Django?
**Mức độ:** `Mid-level`

Sau khi thực hiện một request bằng self.client.get(), sử dụng self.assertTemplateUsed(response, 'template_name.html') sẽ xác minh rằng template được chỉ định đã được dùng để render. Assertion này là đặc thù của Django và không tồn tại trong unittest tiêu chuẩn.

### #366. Nên dùng công cụ nào để đo độ bao phủ mã (code coverage) của các bài test Django?
**Mức độ:** `Mid-level`

Coverage.py là công cụ tiêu chuẩn để đo độ bao phủ mã trong Python. Dùng coverage run manage.py test rồi coverage report hoặc coverage html sẽ tạo ra báo cáo cho biết những dòng mã nào được các bài test bao phủ. Việc tích hợp với Django rất đơn giản và không cần cấu hình đặc biệt.

### #367. Làm thế nào để test một request POST với dữ liệu form trong Django?
**Mức độ:** `Mid-level`

Test client của Django chấp nhận một dictionary dữ liệu với self.client.post('/url/', data={'field': 'value'}). Đối với form có file, dùng format='multipart'. Client tự động xử lý content-type và mã hóa dữ liệu.

### #368. Nguyên tắc cơ bản của Test-Driven Development (TDD) là gì?
**Mức độ:** `Mid-level`

TDD tuân theo chu trình Red-Green-Refactor: trước tiên viết một bài test thất bại (Red), sau đó viết mã tối thiểu để nó vượt qua (Green), cuối cùng tái cấu trúc trong khi vẫn giữ test ở trạng thái xanh (Refactor). Chu trình lặp này đảm bảo mã luôn được test bao phủ.

### #369. Làm thế nào để tạo một factory với Factory Boy cho model User của Django?
**Mức độ:** `Mid-level`

Factory Boy sử dụng một lớp factory kế thừa từ factory.django.DjangoModelFactory. Lớp Meta định nghĩa model mục tiêu. Các thuộc tính của factory tương ứng với các field của model. Faker có thể tự động tạo dữ liệu thực tế thông qua factory.Faker('email').

### #370. Làm thế nào để xác minh rằng một exception được ném ra trong một test Django?
**Mức độ:** `Mid-level`

Sử dụng context manager self.assertRaises(ExceptionType) với một khối with sẽ xác minh rằng một exception cụ thể được ném ra. Bạn cũng có thể dùng assertRaisesMessage để kiểm tra thông báo của exception hoặc assertRaisesRegex cho một pattern regex.

### #371. Phương thức setUp() trong một TestCase của Django dùng để làm gì?
**Mức độ:** `Mid-level`

Phương thức setUp() được thực thi trước mỗi phương thức test trong lớp. Nó cho phép khởi tạo đối tượng, tạo dữ liệu test hoặc cấu hình trạng thái cần thiết. setUpClass() với @classmethod chỉ được thực thi một lần trước tất cả các test trong lớp.

### #372. Làm thế nào để test một API Django REST Framework với test client?
**Mức độ:** `Mid-level`

DRF cung cấp APIClient và APITestCase mở rộng các công cụ test của Django. APIClient hỗ trợ xác thực bằng token với credentials(), và các phương thức post() chấp nhận các đối tượng Python được tự động serialize thành JSON với format='json'.

### #373. Làm thế nào để cấu hình một pipeline CI/CD để chạy các test Django tự động?
**Mức độ:** `Mid-level`

Các dịch vụ CI/CD như GitHub Actions, GitLab CI hoặc Jenkins chạy test thông qua một file cấu hình. Workflow điển hình cài đặt các phụ thuộc, cấu hình cơ sở dữ liệu test, chạy python manage.py test và tạo báo cáo coverage. Secrets được quản lý thông qua các biến môi trường.

### #374. Làm thế nào để sử dụng MagicMock để mô phỏng phản hồi của API bên ngoài trong một test?
**Mức độ:** `Mid-level`

MagicMock cho phép định nghĩa return_value và side_effect để mô phỏng hành vi. Với @patch, mock thay thế lệnh gọi HTTP bên ngoài. Bạn có thể kiểm tra các lệnh gọi bằng assert_called_once_with() và cấu hình các phản hồi khác nhau dựa trên tham số.

### #375. Sự khác biệt giữa build() và create() trong Factory Boy là gì?
**Mức độ:** `Mid-level`

create() khởi tạo đối tượng VÀ lưu nó vào cơ sở dữ liệu, trong khi build() chỉ tạo instance trong bộ nhớ mà không lưu nó. Sử dụng build() cho các unit test không yêu cầu cơ sở dữ liệu giúp cải thiện đáng kể tốc độ thực thi.

### #376. Làm thế nào để kiểm tra rằng một email đã được gửi đúng cách trong Django?
**Mức độ:** `Mid-level`

Django cung cấp django.core.mail.outbox, nó lưu lại tất cả email được gửi trong quá trình test thay vì gửi thực sự. Bạn có thể kiểm tra len(mail.outbox), tiêu đề, người nhận và nội dung của từng email được lưu trong danh sách này.

### #377. Làm thế nào để sử dụng override_settings để thay đổi tạm thời một cấu hình trong một test?
**Mức độ:** `Mid-level`

Decorator @override_settings(SETTING_NAME=value) hoặc context manager with self.settings() cho phép thay đổi tạm thời các settings Django trong một test. Các giá trị gốc được tự động khôi phục sau test, đảm bảo tính cô lập.

### #378. Làm thế nào để chạy các test Django song song nhằm cải thiện hiệu suất?
**Mức độ:** `Mid-level`

Lệnh python manage.py test --parallel chạy các test trong nhiều tiến trình đồng thời. Mỗi tiến trình sử dụng cơ sở dữ liệu test riêng của nó. Số lượng worker có thể được chỉ định bằng --parallel=N. Điều này giảm đáng kể thời gian thực thi cho các bộ test lớn.
