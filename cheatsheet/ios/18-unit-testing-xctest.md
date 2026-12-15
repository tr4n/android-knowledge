# 18. Unit Testing & XCTest

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#346** (`Mid-level`) — Xác định vai trò chính của framework XCTest trong phát triển iOS
- **#347** (`Mid-level`) — Mô tả cấu trúc cơ bản của một lớp test XCTestCase
- **#348** (`Mid-level`) — Giải thích mục đích của các phương thức vòng đời setUp và tearDown
- **#349** (`Mid-level`) — Xác định hàm XCTAssert để kiểm tra sự bằng nhau giữa hai giá trị
- **#350** (`Mid-level`) — Nhận biết vai trò của XCTAssertTrue và XCTAssertFalse
- **#351** (`Mid-level`) — Mô tả mục đích của XCTAssertNil
- **#352** (`Mid-level`) — Xác định phương pháp để kiểm thử các hàm ném ra lỗi
- **#353** (`Mid-level`) — Giải thích cách kiểm thử code bất đồng bộ với XCTestExpectation
- **#354** (`Mid-level`) — Xác định kỹ thuật để mô phỏng hành vi của một dependency trong kiểm thử
- **#355** (`Mid-level`) — Xác định mục tiêu chính của việc đo code coverage
- **#356** (`Mid-level`) — Phân tích tác động của phương pháp TDD đến quy trình phát triển
- **#357** (`Mid-level`) — Nhận biết vai trò của continuous integration trong kiểm thử
- **#358** (`Mid-level`) — Đánh giá tình huống phù hợp để sử dụng performance test
- **#359** (`Mid-level`) — Phân biệt trách nhiệm giữa spy và mock trong kiểm thử
- **#360** (`Mid-level`) — Phân tích các thực hành tốt nhất để cấu trúc tên test
- **#361** (`Mid-level`) — Áp dụng nguyên tắc cô lập để đảm bảo tính độc lập của test
- **#362** (`Mid-level`) — Đánh giá lợi ích của việc kiểm thử các edge case và đường dẫn lỗi
- **#363** (`Mid-level`) — Xác định chiến lược để refactor code test
- **#364** (`Mid-level`) — Nhận biết các cạm bẫy phổ biến khi tạo test
- **#365** (`Mid-level`) — Phân tích mối quan hệ giữa chất lượng test và khả năng bảo trì của code

---

## Câu hỏi & Câu trả lời nhanh

### #346. Xác định vai trò chính của framework XCTest trong phát triển iOS
**Mức độ:** `Mid-level`

XCTest cung cấp các công cụ thiết yếu để tạo, tổ chức và thực thi unit test bên trong Xcode. Framework tích hợp này cho phép xác thực hành vi của code và phát hiện regression trong quá trình phát triển, đảm bảo chất lượng và độ tin cậy của ứng dụng iOS.

### #347. Mô tả cấu trúc cơ bản của một lớp test XCTestCase
**Mức độ:** `Mid-level`

Một lớp test phải kế thừa từ XCTestCase để tận dụng tất cả công cụ kiểm thử mà framework cung cấp. Nó chứa các phương thức setUp và tearDown để chuẩn bị và dọn dẹp môi trường, cùng với các phương thức testXxx để xác thực hành vi của code được kiểm thử.

### #348. Giải thích mục đích của các phương thức vòng đời setUp và tearDown
**Mức độ:** `Mid-level`

Phương thức setUp chạy trước mỗi test để thiết lập các điều kiện ban đầu và tạo các instance cần thiết. Phương thức tearDown dọn dẹp sau đó bằng cách giải phóng tài nguyên và đặt lại trạng thái. Chu trình này đảm bảo tính độc lập giữa các test và ngăn ngừa side effect.

### #349. Xác định hàm XCTAssert để kiểm tra sự bằng nhau giữa hai giá trị
**Mức độ:** `Mid-level`

XCTAssertEqual so sánh hai giá trị và làm test thất bại nếu chúng không bằng nhau. Hàm này áp dụng cho các kiểu tuân thủ Equatable và tạo ra thông báo lỗi chi tiết khi thất bại, giúp việc debug và xác định vấn đề dễ dàng hơn.

### #350. Nhận biết vai trò của XCTAssertTrue và XCTAssertFalse
**Mức độ:** `Mid-level`

XCTAssertTrue xác thực rằng một điều kiện là đúng, trong khi XCTAssertFalse xác thực rằng nó sai. Các hàm này cho phép kiểm tra trực tiếp các điều kiện boolean mà không cần so sánh bằng nhau, đơn giản hóa việc xác minh các predicate logic trong unit test.

### #351. Mô tả mục đích của XCTAssertNil
**Mức độ:** `Mid-level`

XCTAssertNil xác minh rằng một giá trị optional là nil, làm test thất bại nếu nó chứa một giá trị. Hàm này cho phép xác thực rằng một số thao tác tạo ra nil đúng cách, chẳng hạn như các trường hợp lỗi hoặc điều kiện đặc biệt khi mong đợi không có giá trị.

### #352. Xác định phương pháp để kiểm thử các hàm ném ra lỗi
**Mức độ:** `Mid-level`

XCTAssertThrowsError bắt và xác thực các lỗi do code ném ra. Hàm này nhận một closure được kỳ vọng ném ra một lỗi cụ thể và thất bại nếu lỗi không được ném ra hoặc nếu một lỗi khác được phát sinh, đảm bảo việc xử lý lỗi đúng cách.

### #353. Giải thích cách kiểm thử code bất đồng bộ với XCTestExpectation
**Mức độ:** `Mid-level`

XCTestExpectation cho phép tạo các expectation phải được thỏa mãn trước khi test hoàn tất. Tạo một expectation, thêm nó vào test, thực thi code bất đồng bộ và gọi fulfill() khi điều kiện được đáp ứng. Phương thức waitForExpectations chờ tất cả các expectation được thỏa mãn hoặc timeout.

### #354. Xác định kỹ thuật để mô phỏng hành vi của một dependency trong kiểm thử
**Mức độ:** `Mid-level`

Các đối tượng mock và stub mô phỏng hành vi của dependency mà không sử dụng các triển khai thực. Một mock ghi lại các tương tác, một stub cung cấp các phản hồi định trước. Những test double này cô lập unit được kiểm thử và làm cho các test nhanh hơn, mang tính xác định và độc lập với các dịch vụ bên ngoài.

### #355. Xác định mục tiêu chính của việc đo code coverage
**Mức độ:** `Mid-level`

Code coverage đo tỷ lệ phần trăm các dòng, nhánh và đường thực thi được bởi các test. Nó giúp xác định các vùng chưa được kiểm thử và các rủi ro tiềm ẩn. Mặc dù coverage không đảm bảo chất lượng test, nhưng nó là một chỉ số hữu ích để đánh giá tính đầy đủ và hiệu quả của bộ test.

### #356. Phân tích tác động của phương pháp TDD đến quy trình phát triển
**Mức độ:** `Mid-level`

Test-Driven Development yêu cầu viết các test trước code production. Cách tiếp cận này buộc phải làm rõ các yêu cầu, cải thiện thiết kế code và thúc đẩy khả năng bảo trì. Lập trình viên viết một test thất bại, triển khai vừa đủ code để vượt qua nó, rồi refactor. Điều này tạo ra một chu trình ngắn và lặp lại.

### #357. Nhận biết vai trò của continuous integration trong kiểm thử
**Mức độ:** `Mid-level`

Continuous integration tự động hóa việc thực thi test trên mỗi commit hoặc pull request, đảm bảo code được tích hợp vượt qua tất cả các test. Điều này phát hiện regression nhanh chóng, đảm bảo chất lượng code đã commit và cho phép triển khai một cách tự tin. Các pipeline CI/CD điều phối việc biên dịch, kiểm thử và triển khai.

### #358. Đánh giá tình huống phù hợp để sử dụng performance test
**Mức độ:** `Mid-level`

Performance test đo thời gian thực thi của các thao tác quan trọng và xác thực rằng chúng nằm trong các ngưỡng chấp nhận được. Chúng phát hiện sự suy giảm hiệu năng do thay đổi code gây ra. XCTest cho phép thiết lập một baseline và làm test thất bại nếu hiệu năng suy giảm vượt quá các giới hạn đã định nghĩa.

### #359. Phân biệt trách nhiệm giữa spy và mock trong kiểm thử
**Mức độ:** `Mid-level`

Một spy ghi lại các lệnh gọi được thực hiện nhưng vẫn để triển khai thực thực thi, xác thực rằng các tương tác được kỳ vọng đã xảy ra. Một mock mô phỏng hoàn toàn hành vi mà không thực thi code thực. Spy cho phép xác minh các side effect thực tế, trong khi mock cô lập hoàn toàn thành phần được kiểm thử.

### #360. Phân tích các thực hành tốt nhất để cấu trúc tên test
**Mức độ:** `Mid-level`

Tên test phải mô tả rõ ràng những gì được kiểm thử và hành vi mong đợi. Quy ước phổ biến là Given-When-Then hoặc TênLớp_ĐiềuKiệnĐượcKiểmThử_HànhVi. Tên rõ ràng giúp việc bảo trì dễ dàng hơn, hiểu nhanh ý định và xác định nhanh các test thất bại trong quá trình debug.

### #361. Áp dụng nguyên tắc cô lập để đảm bảo tính độc lập của test
**Mức độ:** `Mid-level`

Mỗi test phải có thể thực thi độc lập mà không phụ thuộc vào thứ tự hoặc trạng thái của các test khác. Sử dụng setUp và tearDown để khởi tạo và dọn dẹp trạng thái, tránh các biến toàn cục dùng chung, và sử dụng mock để cô lập các dependency bên ngoài. Sự cô lập làm cho test bền vững hơn và dễ bảo trì hơn.

### #362. Đánh giá lợi ích của việc kiểm thử các edge case và đường dẫn lỗi
**Mức độ:** `Mid-level`

Kiểm thử các edge case (giá trị zero, danh sách rỗng, giá trị rất lớn) và đường dẫn lỗi (exception, nil optional) làm lộ ra các bug không xuất hiện trong các trường hợp bình thường. Những test này cải thiện độ bền vững bằng cách bao phủ các hành vi không mong đợi. Các edge case thường gây ra crash hoặc hành vi khó lường trong production.

### #363. Xác định chiến lược để refactor code test
**Mức độ:** `Mid-level`

Code test phải có khả năng bảo trì và tuân theo cùng các tiêu chuẩn chất lượng như code production. Loại bỏ trùng lặp bằng cách tạo các helper method hoặc factory method, sử dụng data builder cho dữ liệu phức tạp và tổ chức các test một cách logic. Việc refactor test giảm bảo trì và giúp dễ dàng thêm các trường hợp mới.

### #364. Nhận biết các cạm bẫy phổ biến khi tạo test
**Mức độ:** `Mid-level`

Các cạm bẫy phổ biến bao gồm các test dễ vỡ phụ thuộc vào triển khai, các test flaky thất bại ngẫu nhiên, các bộ test quá chậm và việc tối ưu hóa quá mức coverage. Tránh kiểm thử các chi tiết nội bộ, mock các dependency bên ngoài, cô lập các test và tập trung vào kiểm thử hành vi quan sát được thay vì triển khai.

### #365. Phân tích mối quan hệ giữa chất lượng test và khả năng bảo trì của code
**Mức độ:** `Mid-level`

Các test chất lượng đóng vai trò như tài liệu sống về hành vi mong đợi và tạo điều kiện cho việc refactor trong tương lai. Chúng nắm bắt các quyết định thiết kế và cho phép sửa đổi code một cách tự tin. Các test kém tạo ra nợ kỹ thuật bằng cách làm chậm quá trình phát triển. Việc đầu tư vào các test rõ ràng và cô lập nhanh chóng được đền đáp bằng cách giảm bug và tăng tốc sự phát triển.
