# 18. Kiểm thử đơn vị

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#350** (`Mid-level`) — Package Dart nào cung cấp chức năng cốt lõi để viết unit test?
- **#351** (`Mid-level`) — Nên dùng hàm nào để nhóm nhiều test liên quan vào một suite hợp lý?
- **#352** (`Mid-level`) — Hàm setUp() được thực thi khi nào trong một nhóm test?
- **#353** (`Mid-level`) — Nên dùng matcher nào để kiểm tra rằng một giá trị bằng với giá trị mong đợi?
- **#354** (`Mid-level`) — Làm thế nào để kiểm tra rằng một hàm bất đồng bộ hoàn thành thành công trong một test?
- **#355** (`Mid-level`) — Nên dùng package nào để tạo mock trong các test Flutter?
- **#356** (`Mid-level`) — Làm thế nào để định nghĩa hành vi của một phương thức đã được mock với mockito?
- **#357** (`Mid-level`) — Làm thế nào để kiểm tra rằng một phương thức đã được mock được gọi đúng hai lần?
- **#358** (`Mid-level`) — Bước đầu tiên của chu trình TDD (Test-Driven Development) là gì?
- **#359** (`Mid-level`) — Làm thế nào để kiểm tra rằng một hàm ném ra một exception cụ thể?
- **#360** (`Mid-level`) — Làm thế nào để tạo mock với mockito kể từ phiên bản 5.0 sử dụng null safety?
- **#361** (`Mid-level`) — Nên dùng matcher nào để kiểm tra rằng một list chứa một phần tử cụ thể?
- **#362** (`Mid-level`) — Làm thế nào để stub một phương thức đã được mock trả về một Future?
- **#363** (`Mid-level`) — Nên chạy lệnh nào để tạo báo cáo độ phủ code của Flutter?
- **#364** (`Mid-level`) — Sự khác biệt chính giữa tearDown() và tearDownAll() là gì?
- **#365** (`Mid-level`) — Làm thế nào để dùng argument matcher để chấp nhận bất kỳ giá trị nào với mockito?
- **#366** (`Mid-level`) — Làm thế nào để chạy một tệp test cụ thể duy nhất với Flutter?
- **#367** (`Mid-level`) — TDD mang lại lợi thế chính nào so với các test được viết sau khi code?
- **#368** (`Mid-level`) — Làm thế nào để kiểm tra rằng một phương thức đã được mock chưa bao giờ được gọi?
- **#369** (`Mid-level`) — Nên dùng matcher nào để kiểm tra rằng một giá trị nằm trong một khoảng số?

---

## Câu hỏi & Câu trả lời nhanh

### #350. Package Dart nào cung cấp chức năng cốt lõi để viết unit test?
**Mức độ:** `Mid-level`

Package test là package Dart chính thức để viết unit test. Nó cung cấp các hàm test(), group(), setUp(), tearDown() và các matcher cho assertion. Package này được bao gồm trong dev_dependencies của mọi dự án Flutter và là nền tảng của mọi việc testing trong Dart.

### #351. Nên dùng hàm nào để nhóm nhiều test liên quan vào một suite hợp lý?
**Mức độ:** `Mid-level`

Hàm group() cho phép nhóm các test liên quan lại với nhau, cải thiện tổ chức và khả năng đọc. Mỗi nhóm có thể có setUp và tearDown riêng, và các nhóm có thể lồng nhau để tạo hệ thống phân cấp test. Điều này cải thiện cấu trúc và việc bảo trì các suite test.

### #352. Hàm setUp() được thực thi khi nào trong một nhóm test?
**Mức độ:** `Mid-level`

setUp() được thực thi trước mỗi test riêng lẻ trong nhóm. Điều này cho phép khởi tạo trạng thái cần thiết cho mỗi test, đảm bảo mỗi test bắt đầu ở trạng thái sạch và độc lập. Để khởi tạo một lần trước tất cả các test, hãy dùng setUpAll().

### #353. Nên dùng matcher nào để kiểm tra rằng một giá trị bằng với giá trị mong đợi?
**Mức độ:** `Mid-level`

Matcher equals() kiểm tra sự bằng nhau giữa hai giá trị bằng toán tử ==. Đây là matcher cơ bản nhất và được dùng phổ biến nhất trong test. Đối với các đối tượng tùy chỉnh, điều quan trọng là override đúng toán tử == và hashCode để matcher hoạt động chính xác.

### #354. Làm thế nào để kiểm tra rằng một hàm bất đồng bộ hoàn thành thành công trong một test?
**Mức độ:** `Mid-level`

Matcher completes kiểm tra rằng một Future hoàn thành mà không có lỗi. Nó chờ Future hoàn thành và thất bại nếu một exception được ném ra. Điều này đặc biệt hữu ích để kiểm tra các thao tác async khi bạn chỉ muốn xác minh chúng thực thi không lỗi, mà không nhất thiết phải kiểm tra giá trị trả về.

### #355. Nên dùng package nào để tạo mock trong các test Flutter?
**Mức độ:** `Mid-level`

mockito là package tiêu chuẩn để tạo mock trong Dart và Flutter. Nó cho phép tạo các đối tượng mô phỏng, định nghĩa hành vi với when() và kiểm tra các lệnh gọi với verify(). Kể từ phiên bản 5.0, mockito sử dụng việc sinh code với build_runner để tạo mock theo cách type-safe.

### #356. Làm thế nào để định nghĩa hành vi của một phương thức đã được mock với mockito?
**Mức độ:** `Mid-level`

Hàm when() cho phép stub hành vi của một phương thức đã được mock. Kết hợp với thenReturn() cho giá trị đồng bộ hoặc thenAnswer() cho Future, nó định nghĩa phương thức phải trả về gì khi được gọi. Điều này cho phép kiểm soát chính xác hành vi của các phụ thuộc trong test.

### #357. Làm thế nào để kiểm tra rằng một phương thức đã được mock được gọi đúng hai lần?
**Mức độ:** `Mid-level`

verify(mock.method()).called(2) kiểm tra rằng phương thức được gọi đúng 2 lần. mockito cung cấp nhiều tùy chọn kiểm tra: called(n) cho số lần chính xác, never cho không có lệnh gọi nào, và các matcher như atLeast() hoặc atMost() cho các kiểm tra linh hoạt hơn.

### #358. Bước đầu tiên của chu trình TDD (Test-Driven Development) là gì?
**Mức độ:** `Mid-level`

Chu trình TDD bắt đầu với Red: viết một test thất bại. Test này định nghĩa hành vi mong đợi trước khi viết code. Tiếp theo là Green: viết code tối thiểu để test vượt qua. Cuối cùng là Refactor: cải thiện code trong khi giữ các test ở trạng thái xanh. Chu trình này đảm bảo mọi tính năng được kiểm thử ngay từ khi được thiết kế.

### #359. Làm thế nào để kiểm tra rằng một hàm ném ra một exception cụ thể?
**Mức độ:** `Mid-level`

Matcher throwsA() kết hợp với isA<ExceptionType>() cho phép kiểm tra rằng một hàm ném ra một exception thuộc kiểu cụ thể. Đối với exception đồng bộ, dùng expect(() => function(), throwsA(isA<Exception>())). Đối với Future, cú pháp tương tự nhưng matcher tự động chờ hoàn thành.

### #360. Làm thế nào để tạo mock với mockito kể từ phiên bản 5.0 sử dụng null safety?
**Mức độ:** `Mid-level`

Kể từ mockito 5.0, việc tạo mock yêu cầu annotation @GenerateMocks trên một class hoặc hàm test, sau đó chạy build_runner để sinh code. Các mock được sinh ra với tiền tố Mock trước tên class. Cách tiếp cận này đảm bảo type safety với null safety của Dart.

### #361. Nên dùng matcher nào để kiểm tra rằng một list chứa một phần tử cụ thể?
**Mức độ:** `Mid-level`

Matcher contains() kiểm tra rằng một collection chứa một phần tử cụ thể. Để kiểm tra nhiều phần tử, dùng containsAll(). Để kiểm tra thứ tự, dùng containsAllInOrder(). Các matcher này hoạt động với List, Set và các Iterable khác, mang lại sự linh hoạt trong các assertion trên collection.

### #362. Làm thế nào để stub một phương thức đã được mock trả về một Future?
**Mức độ:** `Mid-level`

Để stub một phương thức bất đồng bộ, dùng thenAnswer() với một callback trả về Future. Cú pháp when(mock.asyncMethod()).thenAnswer((_) async => value) cho phép định nghĩa giá trị mà Future trả về. thenReturn() cũng có thể dùng với Future.value() cho các trường hợp đơn giản.

### #363. Nên chạy lệnh nào để tạo báo cáo độ phủ code của Flutter?
**Mức độ:** `Mid-level`

Lệnh flutter test --coverage chạy tất cả các test và tạo một tệp lcov.info trong thư mục coverage/. Tệp này sau đó có thể được chuyển đổi sang HTML bằng genhtml hoặc được phân tích bởi các công cụ CI/CD. Độ phủ code giúp xác định các phần code chưa được kiểm thử.

### #364. Sự khác biệt chính giữa tearDown() và tearDownAll() là gì?
**Mức độ:** `Mid-level`

tearDown() được thực thi sau mỗi test riêng lẻ để dọn dẹp trạng thái, trong khi tearDownAll() chỉ được thực thi một lần sau tất cả các test trong nhóm. Dùng tearDown() để giải phóng tài nguyên được tạo trong setUp(), và tearDownAll() cho các tài nguyên tốn kém được chia sẻ giữa các test như kết nối cơ sở dữ liệu.

### #365. Làm thế nào để dùng argument matcher để chấp nhận bất kỳ giá trị nào với mockito?
**Mức độ:** `Mid-level`

Matcher any cho phép chấp nhận bất kỳ giá trị nào cho một đối số trong khi stubbing hoặc kiểm tra. Đối với kiểu nullable, dùng any. Đối với kiểu non-nullable với null safety, dùng anyNamed('paramName') cho tham số có tên. Các matcher cho phép assertion linh hoạt trên các lệnh gọi phương thức.

### #366. Làm thế nào để chạy một tệp test cụ thể duy nhất với Flutter?
**Mức độ:** `Mid-level`

Lệnh flutter test theo sau là đường dẫn đến tệp test cho phép chỉ chạy tệp đó. Ví dụ flutter test test/unit/my_service_test.dart. Để chạy một test cụ thể trong một tệp, thêm --name với một mẫu regex của tên test.

### #367. TDD mang lại lợi thế chính nào so với các test được viết sau khi code?
**Mức độ:** `Mid-level`

TDD đảm bảo code có thể kiểm thử ngay từ thiết kế vì các test được viết trước. Điều này buộc phải suy nghĩ về các interface và phụ thuộc trước khi triển khai, thường tạo ra code được tách rời tốt hơn và mô-đun hóa hơn. Các test viết sau có thể bộc lộ code khó kiểm thử.

### #368. Làm thế nào để kiểm tra rằng một phương thức đã được mock chưa bao giờ được gọi?
**Mức độ:** `Mid-level`

verifyNever(mock.method()) kiểm tra rằng một phương thức chưa bao giờ được gọi trong quá trình test. Điều này hữu ích để đảm bảo một số đường dẫn code không được thực thi, ví dụ kiểm tra rằng một API không được gọi khi dữ liệu đã được cache. verifyNever thất bại nếu phương thức được gọi ít nhất một lần.

### #369. Nên dùng matcher nào để kiểm tra rằng một giá trị nằm trong một khoảng số?
**Mức độ:** `Mid-level`

Matcher inInclusiveRange(min, max) kiểm tra rằng một giá trị số nằm giữa min và max bao gồm cả hai đầu. Đối với khoảng không bao gồm hai đầu, dùng inExclusiveRange(). Các matcher này hữu ích để kiểm tra các phép tính mà kết quả chính xác có thể thay đổi đôi chút nhưng phải nằm trong giới hạn chấp nhận được.
