# 20. Kiểm thử đơn vị & xUnit

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#393** (`Mid-level`) — xUnit là gì trong ngữ cảnh .NET?
- **#394** (`Mid-level`) — Sự khác biệt giữa [Fact] và [Theory] trong xUnit là gì?
- **#395** (`Mid-level`) — Cách sử dụng [InlineData] với [Theory] trong xUnit như thế nào?
- **#396** (`Mid-level`) — Lợi thế chính của Moq trong kiểm thử đơn vị .NET là gì?
- **#397** (`Mid-level`) — Cách cấu hình một mock với Moq để một phương thức trả về một giá trị cụ thể như thế nào?
- **#398** (`Mid-level`) — FluentAssertions cung cấp những gì so với các assertion xUnit cổ điển như Assert.Equal?
- **#399** (`Mid-level`) — Nguyên tắc cơ bản của TDD (Test-Driven Development) là gì?
- **#400** (`Mid-level`) — Làm thế nào để sử dụng IClassFixture trong xUnit để chia sẻ ngữ cảnh giữa nhiều test?
- **#401** (`Mid-level`) — Code coverage là gì và tại sao nó quan trọng?
- **#402** (`Mid-level`) — Làm thế nào để kiểm tra rằng một exception cụ thể được ném ra trong một test xUnit?
- **#403** (`Mid-level`) — Trong ngữ cảnh unit testing, AAA (Arrange-Act-Assert) có nghĩa là gì?
- **#404** (`Mid-level`) — Làm thế nào để xác minh rằng một phương thức của mock đã được gọi với Moq?
- **#405** (`Mid-level`) — Sự khác biệt giữa unit test và integration test là gì?
- **#406** (`Mid-level`) — Làm thế nào để kiểm thử mã bất đồng bộ với async/await trong xUnit?
- **#407** (`Mid-level`) — Lợi ích của việc sử dụng It.IsAny<T>() trong các setup của Moq là gì?
- **#408** (`Mid-level`) — Trong xUnit, tại sao mỗi test lại tạo một instance mới của test class?
- **#409** (`Mid-level`) — Làm thế nào để tổ chức nhiều bộ dữ liệu phức tạp cho các test [Theory] với xUnit?
- **#410** (`Mid-level`) — Sự khác biệt giữa MockBehavior.Strict và MockBehavior.Loose trong Moq là gì?
- **#411** (`Mid-level`) — Tại sao nên tránh dùng Assert.True/False để so sánh các giá trị trong test?
- **#412** (`Mid-level`) — Đâu là cách thực hành tốt nhất để test một phương thức phụ thuộc vào thời gian hiện tại (DateTime.Now)?

---

## Câu hỏi & Câu trả lời nhanh

### #393. xUnit là gì trong ngữ cảnh .NET?
**Mức độ:** `Mid-level`

xUnit là một framework kiểm thử đơn vị mã nguồn mở cho .NET, lấy cảm hứng từ JUnit và NUnit. Nó sử dụng các attribute như [Fact] cho các test đơn giản và [Theory] cho các test có tham số. xUnit khuyến khích các thực hành tốt như cô lập test (mỗi test tạo một instance lớp test mới) và tránh trạng thái chia sẻ thông qua các phương thức Setup/Teardown truyền thống.

### #394. Sự khác biệt giữa [Fact] và [Theory] trong xUnit là gì?
**Mức độ:** `Mid-level`

[Fact] đánh dấu một test đơn giản chạy một lần không có tham số, trong khi [Theory] đánh dấu một test có tham số chạy nhiều lần với các giá trị khác nhau được cung cấp qua [InlineData], [MemberData] hoặc [ClassData]. Sử dụng [Theory] tránh trùng lặp mã khi kiểm thử nhiều kịch bản tương tự với dữ liệu khác nhau.

### #395. Cách sử dụng [InlineData] với [Theory] trong xUnit như thế nào?
**Mức độ:** `Mid-level`

[InlineData] cung cấp dữ liệu trực tiếp trong attribute cho một test [Theory], cho phép cùng một test chạy với các giá trị khác nhau. Mỗi attribute [InlineData] đại diện cho một test case riêng biệt. Cách tiếp cận này lý tưởng để kiểm thử nhiều kịch bản đơn giản mà không cần tạo các lớp dữ liệu riêng, giảm mã boilerplate.

### #396. Lợi thế chính của Moq trong kiểm thử đơn vị .NET là gì?
**Mức độ:** `Mid-level`

Moq cho phép dễ dàng tạo các mock (đối tượng mô phỏng) để cô lập lớp được kiểm thử khỏi các phụ thuộc của nó. Điều này cho phép chỉ kiểm thử hành vi của lớp mục tiêu mà không phụ thuộc vào triển khai thực tế của các service bên ngoài (như cơ sở dữ liệu hoặc API). Moq sử dụng cú pháp fluent để cấu hình các hành vi mong đợi và xác minh các tương tác.

### #397. Cách cấu hình một mock với Moq để một phương thức trả về một giá trị cụ thể như thế nào?
**Mức độ:** `Mid-level`

Sử dụng Setup() với Returns() định nghĩa hành vi của mock. Ví dụ, để làm cho phương thức GetUserById trả về một người dùng cụ thể, dùng mockRepository.Setup(x => x.GetUserById(1)).Returns(fakeUser). Cách tiếp cận này cho phép kiểm soát chính xác các giá trị được trả về bởi các phụ thuộc mà không cần triển khai thực tế.

### #398. FluentAssertions cung cấp những gì so với các assertion xUnit cổ điển như Assert.Equal?
**Mức độ:** `Mid-level`

FluentAssertions cung cấp cú pháp dễ đọc và biểu cảm hơn với các phương thức chuỗi như result.Should().Be(expected). Thông báo lỗi cũng chi tiết và mang tính ngữ cảnh hơn, giúp việc gỡ lỗi dễ dàng hơn. Ví dụ, thay vì Assert.Equal(5, list.Count), ta dùng list.Should().HaveCount(5), cách này đọc tự nhiên hơn và tạo ra thông báo lỗi rõ ràng hơn khi thất bại.

### #399. Nguyên tắc cơ bản của TDD (Test-Driven Development) là gì?
**Mức độ:** `Mid-level`

TDD tuân theo chu trình Red-Green-Refactor: viết một test thất bại (Red), viết mã tối thiểu để test vượt qua (Green), sau đó cải thiện mã trong khi vẫn giữ các test ở trạng thái xanh (Refactor). Cách tiếp cận này đảm bảo mọi tính năng được kiểm thử ngay từ đầu, nâng cao chất lượng mã và giúp việc bảo trì dễ dàng hơn. TDD cũng khuyến khích thiết kế mô-đun hóa và dễ kiểm thử hơn.

### #400. Làm thế nào để sử dụng IClassFixture trong xUnit để chia sẻ ngữ cảnh giữa nhiều test?
**Mức độ:** `Mid-level`

IClassFixture cho phép tạo một ngữ cảnh chia sẻ chỉ được khởi tạo một lần cho toàn bộ lớp test. Lớp test triển khai IClassFixture và nhận instance của fixture thông qua constructor của nó. Điều này hữu ích để chia sẻ các tài nguyên tốn kém như kết nối cơ sở dữ liệu hoặc cấu hình phức tạp, đồng thời vẫn duy trì sự cô lập giữa các lớp test khác nhau.

### #401. Code coverage là gì và tại sao nó quan trọng?
**Mức độ:** `Mid-level`

Code coverage đo tỷ lệ phần trăm mã nguồn được thực thi trong quá trình kiểm thử. Nó được tính theo số dòng, nhánh hoặc phương thức được kiểm thử. Độ phủ cao (thường là 80%+) cho thấy phần lớn mã đã được kiểm thử, giảm rủi ro về các lỗi không được phát hiện. Tuy nhiên, độ phủ 100% không đảm bảo mã không có lỗi: chất lượng test quan trọng không kém số lượng.

### #402. Làm thế nào để kiểm tra rằng một exception cụ thể được ném ra trong một test xUnit?
**Mức độ:** `Mid-level`

Sử dụng Assert.Throws hoặc Assert.ThrowsAsync cho các phương thức bất đồng bộ. Ví dụ, Assert.Throws<ArgumentNullException>(() => service.Process(null)) kiểm tra rằng một ArgumentNullException được ném ra. Cách tiếp cận này kiểm thử các trường hợp lỗi và đảm bảo mã xử lý đúng các tình huống ngoại lệ. Thông báo lỗi cũng có thể được kiểm tra bằng ex.Message.

### #403. Trong ngữ cảnh unit testing, AAA (Arrange-Act-Assert) có nghĩa là gì?
**Mức độ:** `Mid-level`

AAA là một mẫu tổ chức kiểm thử: Arrange (chuẩn bị dữ liệu và mock), Act (thực thi phương thức được kiểm thử), Assert (xác minh kết quả). Cấu trúc này giúp các bài kiểm thử dễ đọc và dễ bảo trì hơn. Ví dụ: Arrange tạo các đối tượng cần thiết, Act gọi phương thức cần kiểm thử, Assert xác minh kết quả đáp ứng kỳ vọng. Một số người thêm Cleanup làm bước thứ tư tùy chọn.

### #404. Làm thế nào để xác minh rằng một phương thức của mock đã được gọi với Moq?
**Mức độ:** `Mid-level`

Sử dụng Verify() sau khi thực thi mã được kiểm thử sẽ xác minh các tương tác với mock. Ví dụ, mockRepository.Verify(x => x.Save(It.IsAny<User>()), Times.Once()) xác minh rằng Save đã được gọi đúng một lần với bất kỳ user nào. Điều này hữu ích để kiểm thử các tác dụng phụ và đảm bảo các phụ thuộc được sử dụng đúng cách, ngay cả khi chúng không trả về giá trị.

### #405. Sự khác biệt giữa unit test và integration test là gì?
**Mức độ:** `Mid-level`

Unit test kiểm thử một đơn vị mã duy nhất (phương thức, lớp) được cô lập khỏi các phụ thuộc bằng cách sử dụng mock. Nó nhanh, có tính xác định và tập trung vào logic nghiệp vụ. Integration test kiểm thử sự tương tác giữa nhiều thành phần (API + cơ sở dữ liệu + dịch vụ bên ngoài) trong môi trường gần giống production. Nó chậm hơn nhưng xác thực hành vi thực tế của hệ thống với các phụ thuộc thật.

### #406. Làm thế nào để kiểm thử mã bất đồng bộ với async/await trong xUnit?
**Mức độ:** `Mid-level`

Khai báo phương thức kiểm thử là async Task và sử dụng await khi gọi các phương thức bất đồng bộ. Ví dụ, một bài kiểm thử [Fact] public async Task TestAsync() có thể gọi await service.GetDataAsync(). xUnit tự động chờ Task hoàn thành. Điều quan trọng là luôn await các phương thức bất đồng bộ trong kiểm thử để tránh kết quả dương tính giả khi bài kiểm thử vượt qua trước khi mã bất đồng bộ hoàn thành.

### #407. Lợi ích của việc sử dụng It.IsAny<T>() trong các setup của Moq là gì?
**Mức độ:** `Mid-level`

It.IsAny<T>() cho phép khớp với bất kỳ giá trị nào của kiểu T mà không cần chỉ định giá trị chính xác. Điều này làm cho các bài kiểm thử ít dễ vỡ hơn và tập trung vào hành vi hơn là giá trị chính xác. Ví dụ, mockRepository.Setup(x => x.Save(It.IsAny<User>())).Returns(true) cấu hình mock trả về true bất kể user được truyền vào, cho phép kiểm thử logic mà không cần lo lắng về chi tiết của đối tượng User.

### #408. Trong xUnit, tại sao mỗi test lại tạo một instance mới của test class?
**Mức độ:** `Mid-level`

xUnit tạo một instance mới cho mỗi test để đảm bảo sự cô lập hoàn toàn giữa các test và tránh các tác dụng phụ do state dùng chung gây ra. Điều này loại bỏ các bug khó chẩn đoán khi một test thay đổi state và ảnh hưởng đến các test tiếp theo. Nếu cần một context dùng chung, hãy sử dụng IClassFixture hoặc ICollectionFixture một cách rõ ràng, làm cho ý định trở nên rõ ràng trong code.

### #409. Làm thế nào để tổ chức nhiều bộ dữ liệu phức tạp cho các test [Theory] với xUnit?
**Mức độ:** `Mid-level`

[MemberData] cho phép tham chiếu đến một thuộc tính hoặc phương thức tĩnh trả về IEnumerable<object[]> chứa dữ liệu test. Điều này phù hợp hơn [InlineData] đối với dữ liệu phức tạp hoặc nhiều. Ví dụ, [MemberData(nameof(GetTestCases))] tham chiếu đến phương thức GetTestCases trả về các bộ dữ liệu. Ngoài ra, [ClassData] cho phép tạo một lớp chuyên dụng triển khai IEnumerable<object[]> để tái sử dụng tốt hơn.

### #410. Sự khác biệt giữa MockBehavior.Strict và MockBehavior.Loose trong Moq là gì?
**Mức độ:** `Mid-level`

MockBehavior.Strict ném ra một exception nếu một phương thức chưa được cấu hình bị gọi, buộc phải định nghĩa rõ ràng tất cả các hành vi mong đợi. MockBehavior.Loose (mặc định) trả về các giá trị mặc định cho các phương thức chưa được cấu hình. Strict nghiêm ngặt hơn và phát hiện các lời gọi không mong đợi, nhưng có thể khiến các test dễ vỡ hơn. Loose linh hoạt hơn nhưng có thể che giấu các vấn đề nếu các phương thức bị gọi một cách không mong đợi.

### #411. Tại sao nên tránh dùng Assert.True/False để so sánh các giá trị trong test?
**Mức độ:** `Mid-level`

Assert.True(expected == actual) tạo ra các thông báo lỗi thiếu thông tin, không hiển thị các giá trị được so sánh. Việc dùng Assert.Equal(expected, actual) hoặc FluentAssertions cung cấp các thông báo lỗi chi tiết chỉ ra giá trị mong đợi và giá trị thực tế. Ví dụ, Assert.Equal hiển thị Expected: 5, Actual: 3, trong khi Assert.True chỉ hiển thị False. Các thông báo rõ ràng giúp tăng tốc việc debug và sửa các test bị lỗi.

### #412. Đâu là cách thực hành tốt nhất để test một phương thức phụ thuộc vào thời gian hiện tại (DateTime.Now)?
**Mức độ:** `Mid-level`

Tạo một abstraction IDateTimeProvider với phương thức GetNow() và inject nó qua dependency injection. Trong môi trường production, dùng một implementation trả về DateTime.Now. Trong test, dùng một mock trả về một ngày cố định được kiểm soát. Điều này khiến code có thể test được và mang tính xác định. Tránh dùng trực tiếp DateTime.Now trong code nghiệp vụ vì nó tạo ra các test không xác định, có thể thất bại ngẫu nhiên tùy theo thời điểm thực thi.
