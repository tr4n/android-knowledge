# 18. Kiểm thử đơn vị với JUnit & Mockito

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 30 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#377** (`Mid-level`) — JUnit Jupiter là gì?
- **#378** (`Mid-level`) — Làm thế nào để chạy một phương thức test JUnit Jupiter với nhiều giá trị đầu vào?
- **#379** (`Mid-level`) — Sự khác biệt giữa @BeforeEach và @BeforeAll là gì?
- **#380** (`Mid-level`) — Assertion nào kiểm tra sự bằng nhau giữa hai giá trị?
- **#381** (`Mid-level`) — Làm thế nào để xác minh rằng một exception được ném ra trong JUnit 5?
- **#382** (`Mid-level`) — Annotation @DisplayName dùng để làm gì?
- **#383** (`Mid-level`) — Annotation nào cho phép tạm thời vô hiệu hóa một test?
- **#384** (`Mid-level`) — Phương thức nào cho phép nhóm nhiều assertion lại với nhau?
- **#385** (`Mid-level`) — Làm thế nào để stub một phương thức static với Mockito?
- **#386** (`Mid-level`) — Mockito là gì?
- **#387** (`Mid-level`) — Annotation nào tạo một đối tượng mock với Mockito?
- **#388** (`Mid-level`) — Sự khác biệt giữa @Mock và @InjectMocks là gì?
- **#389** (`Mid-level`) — Làm thế nào để cấu hình hành vi của một mock với Mockito?
- **#390** (`Mid-level`) — Làm thế nào để xác minh rằng một phương thức được mock đã được gọi?
- **#391** (`Mid-level`) — Extension nào kích hoạt các annotation của Mockito trong JUnit 5?
- **#392** (`Mid-level`) — Làm thế nào để mô phỏng một exception với Mockito?
- **#393** (`Mid-level`) — ArgumentCaptor trong Mockito là gì?
- **#394** (`Mid-level`) — Với MockitoExtension, theo mặc định điều gì xảy ra khi một test stub một phương thức không bao giờ được gọi?
- **#395** (`Mid-level`) — Spy trong Mockito là gì?
- **#396** (`Mid-level`) — Làm thế nào để stub một phương thức void với Mockito?
- **#397** (`Mid-level`) — Sự khác biệt giữa mock và stub là gì?
- **#398** (`Mid-level`) — Làm thế nào để sử dụng matcher với Mockito?
- **#399** (`Mid-level`) — Trong một test Spring Boot 4, annotation nào thay thế một bean trong ngữ cảnh bằng một mock Mockito?
- **#400** (`Mid-level`) — Làm thế nào để xác minh thứ tự các lời gọi đến mock với Mockito?
- **#401** (`Mid-level`) — Code coverage là gì?
- **#402** (`Mid-level`) — Thực hành tốt nhất để đặt tên cho các phương thức test là gì?
- **#403** (`Mid-level`) — Cách được khuyến nghị để test logic của một phương thức private là gì?
- **#404** (`Mid-level`) — Sự khác biệt giữa unit test và integration test là gì?
- **#405** (`Mid-level`) — Làm thế nào để tránh trùng lặp mã trong các test?
- **#406** (`Mid-level`) — Thực hành tốt nhất cho các assertion trong một test là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #377. JUnit Jupiter là gì?
**Mức độ:** `Mid-level`

JUnit Jupiter là mô hình lập trình và mở rộng của JUnit 5 và JUnit 6: các annotation, assertion và Extension API dùng để viết test, cùng với engine chạy chúng trên JUnit Platform. Nó đã thay thế mô hình runner của JUnit 4 và hỗ trợ lambda, kiểm thử tham số hóa và kiểm thử lồng nhau.

### #378. Làm thế nào để chạy một phương thức test JUnit Jupiter với nhiều giá trị đầu vào?
**Mức độ:** `Mid-level`

@ParameterizedTest biến một phương thức thành một template chạy một lần cho mỗi bộ đối số, và cần khai báo ít nhất một nguồn như @ValueSource, @CsvSource hoặc @MethodSource để cung cấp các đối số đó. Một @Test thông thường không thể nhận các đối số này, còn @RepeatedTest chỉ chạy cùng một phương thức một số lần cố định thay vì truyền vào các đầu vào khác nhau.

### #379. Sự khác biệt giữa @BeforeEach và @BeforeAll là gì?
**Mức độ:** `Mid-level`

@BeforeEach chạy trước mỗi phương thức test để khởi tạo trạng thái sạch, trong khi @BeforeAll chạy một lần trước tất cả các test trong lớp. @BeforeEach lý tưởng để tạo mock hoặc đối tượng mới cho từng test, đảm bảo tính tách biệt. @BeforeAll yêu cầu một phương thức static và được dùng cho các khởi tạo tốn kém được chia sẻ giữa tất cả các test.

### #380. Assertion nào kiểm tra sự bằng nhau giữa hai giá trị?
**Mức độ:** `Mid-level`

assertEquals so sánh hai giá trị bằng cách dùng phương thức equals đối với các đối tượng, cho phép xác minh rằng kết quả mong đợi khớp với kết quả thực tế. Đối với các giá trị nguyên thủy, assertEquals thực hiện so sánh trực tiếp. Nên truyền giá trị mong đợi làm tham số đầu tiên và giá trị thực tế làm tham số thứ hai để có thông báo lỗi rõ ràng.

### #381. Làm thế nào để xác minh rằng một exception được ném ra trong JUnit 5?
**Mức độ:** `Mid-level`

assertThrows nhận kiểu exception mong đợi và một lambda có thể thực thi, xác minh rằng exception đã chỉ định thực sự được ném ra trong quá trình thực thi. Assertion này trả về exception đã bắt được, cho phép thực hiện thêm các kiểm tra trên thông điệp hoặc thuộc tính của nó. Hãy dùng assertThrows thay cho mẫu try-catch với fail cũ để có mã dễ đọc và biểu cảm hơn.

### #382. Annotation @DisplayName dùng để làm gì?
**Mức độ:** `Mid-level`

@DisplayName cho phép định nghĩa một tên tùy chỉnh, dễ đọc cho các test sẽ xuất hiện trong báo cáo thực thi, thay thế tên phương thức kỹ thuật. Annotation này cải thiện tài liệu của test bằng cách dùng ngôn ngữ tự nhiên mô tả hành vi được kiểm thử. Hãy dùng @DisplayName để tạo những tên test giàu ý nghĩa như "nên trả về lỗi 404 khi người dùng không tồn tại".

### #383. Annotation nào cho phép tạm thời vô hiệu hóa một test?
**Mức độ:** `Mid-level`

@Disabled vô hiệu hóa việc thực thi một test hoặc toàn bộ một lớp test, hữu ích để tạm thời bỏ qua các test bị hỏng hoặc đang được phát triển. Nên cung cấp lý do thông qua tham số value để ghi lại tại sao test bị vô hiệu hóa. Tránh để các test bị vô hiệu hóa trong thời gian dài, vì chúng thường cho thấy các vấn đề chưa được giải quyết trong mã.

### #384. Phương thức nào cho phép nhóm nhiều assertion lại với nhau?
**Mức độ:** `Mid-level`

assertAll thực thi tất cả các assertion được cung cấp và báo cáo mọi lỗi cùng một lúc, thay vì dừng lại ở assertion thất bại đầu tiên. Cách tiếp cận này mang lại khả năng quan sát tốt hơn về trạng thái đầy đủ của đối tượng được test và tránh phải chạy lại test nhiều lần để phát hiện tất cả các vấn đề. Sử dụng assertAll để kiểm tra nhiều thuộc tính của một đối tượng trong một test duy nhất.

### #385. Làm thế nào để stub một phương thức static với Mockito?
**Mức độ:** `Mid-level`

Từ Mockito 5, inline mock maker là mặc định, và Mockito.mockStatic() trả về một MockedStatic chỉ stub lớp đó trên thread hiện tại, thông qua các lời gọi như phương thức when() của nó. Việc đóng nó, thường bằng try-with-resources, sẽ khôi phục hành vi static thật; nếu để mở, mock vẫn tiếp tục hoạt động trên thread đó.

### #386. Mockito là gì?
**Mức độ:** `Mid-level`

Mockito là một framework mocking cho phép tạo các đối tượng giả lập để cô lập các đơn vị mã được test khỏi các phụ thuộc của chúng. Mockito giúp dễ dàng tạo các stub trả về những giá trị được định nghĩa trước và cho phép kiểm tra các tương tác giữa các đối tượng. Sử dụng Mockito để test logic nghiệp vụ mà không phụ thuộc vào các dịch vụ bên ngoài, cơ sở dữ liệu hoặc API của bên thứ ba.

### #387. Annotation nào tạo một đối tượng mock với Mockito?
**Mức độ:** `Mid-level`

@Mock yêu cầu Mockito tạo một mock của kiểu field, trả về các giá trị mặc định cho đến khi được stub. @InjectMocks tạo đối tượng được test, @Captor khai báo một ArgumentCaptor và @DoNotMock đánh dấu một kiểu không được phép mock. Các field có annotation giúp phần setup ngắn gọn, và tên field giúp nhận diện mock trong các thông báo lỗi.

### #388. Sự khác biệt giữa @Mock và @InjectMocks là gì?
**Mức độ:** `Mid-level`

@Mock tạo các đối tượng giả lập đại diện cho các phụ thuộc, trong khi @InjectMocks tạo một thể hiện thật của lớp được test và tự động inject các mock vào đó. @InjectMocks sử dụng inject qua constructor, setter hoặc field tùy thuộc vào cấu hình của lớp. Sử dụng @InjectMocks trên đối tượng cần test và @Mock trên tất cả các phụ thuộc của nó để có một unit test được cô lập.

### #389. Làm thế nào để cấu hình hành vi của một mock với Mockito?
**Mức độ:** `Mid-level`

when().thenReturn() xác định giá trị trả về của một phương thức được mock cho các tham số cụ thể, cho phép mô phỏng nhiều kịch bản khác nhau. Cú pháp fluent này chấp nhận các matcher như any() hoặc eq() để khớp linh hoạt. Dùng when().thenReturn() để stub các phương thức của dependency và kiểm soát chính xác bối cảnh thực thi của mã được kiểm thử.

### #390. Làm thế nào để xác minh rằng một phương thức được mock đã được gọi?
**Mức độ:** `Mid-level`

verify() kiểm tra rằng một phương thức đã được gọi trên một mock với các tham số cụ thể, cho phép xác thực các tương tác giữa các đối tượng. Việc xác minh này chấp nhận các bộ điều chỉnh như times(), never() hoặc atLeast() để kiểm soát chính xác. Dùng verify() để đảm bảo mã được kiểm thử gọi đúng các dependency của nó, bổ sung cho các assertion trên giá trị trả về.

### #391. Extension nào kích hoạt các annotation của Mockito trong JUnit 5?
**Mức độ:** `Mid-level`

@ExtendWith(MockitoExtension.class) kích hoạt việc tích hợp Mockito với JUnit 5, cho phép sử dụng các annotation @Mock và @InjectMocks. Extension này tự động khởi tạo các mock trước mỗi test và tránh phải gọi MockitoAnnotations.openMocks() thủ công. Thêm annotation này ở cấp lớp test để tận dụng việc tiêm mock tự động.

### #392. Làm thế nào để mô phỏng một exception với Mockito?
**Mức độ:** `Mid-level`

when().thenThrow() cấu hình một mock để ném ra một exception cụ thể khi một phương thức được gọi, cho phép kiểm thử việc xử lý lỗi. Cách tiếp cận này mô phỏng các điều kiện ngoại lệ khó tái tạo với các dependency thực. Dùng thenThrow() để xác thực rằng mã xử lý đúng các exception từ các dependency của nó, chẳng hạn như lỗi mạng hoặc vi phạm ràng buộc.

### #393. ArgumentCaptor trong Mockito là gì?
**Mức độ:** `Mid-level`

ArgumentCaptor bắt các đối số được truyền vào một phương thức được mock trong lúc nó được gọi, cho phép thực hiện các assertion chi tiết trên những giá trị này. Lớp này hữu ích khi mã được kiểm thử tạo ra các đối tượng phức tạp được truyền vào các dependency. Dùng ArgumentCaptor để xác thực rằng các tham số đúng được truyền đến các service, thay vì chỉ xác minh rằng phương thức đã được gọi.

### #394. Với MockitoExtension, theo mặc định điều gì xảy ra khi một test stub một phương thức không bao giờ được gọi?
**Mức độ:** `Mid-level`

MockitoExtension áp dụng strict stubs theo mặc định, nên một stubbing mà test không bao giờ dùng đến sẽ bị báo cáo dưới dạng UnnecessaryStubbingException và test thất bại. Điều này giúp phát hiện phần setup lỗi thời không còn khớp với mã. Khi một stub được cố ý để không dùng, hãy đánh dấu nó bằng lenient() hoặc nới lỏng mức độ strict bằng @MockitoSettings.

### #395. Spy trong Mockito là gì?
**Mức độ:** `Mid-level`

Spy là một lớp bao quanh một thể hiện thực, cho phép stub một số phương thức trong khi vẫn giữ hành vi gốc của các phương thức khác. Khác với mock không chứa logic nào, spy thực thi mã thật ngoại trừ các phương thức được stub một cách rõ ràng. Hãy dùng spy một cách dè dặt vì chúng gắn kết các bài test với cài đặt thực; ưu tiên mock để cách ly tốt hơn.

### #396. Làm thế nào để stub một phương thức void với Mockito?
**Mức độ:** `Mid-level`

doNothing().when() cấu hình một phương thức void không làm gì khi được gọi, điều này hữu ích để tránh các tác dụng phụ không mong muốn. Để ném ngoại lệ, hãy dùng doThrow().when() thay vì when().thenThrow() vốn không hoạt động với void. Cú pháp đảo ngược doX().when() này là cần thiết vì các phương thức void không trả về giá trị để truyền cho when().

### #397. Sự khác biệt giữa mock và stub là gì?
**Mức độ:** `Mid-level`

Stub cung cấp các phản hồi định nghĩa trước cho các lời gọi nhằm kiểm soát luồng thực thi, trong khi mock ghi lại các tương tác và cho phép kiểm tra nó đã được sử dụng như thế nào. Stub tập trung vào việc cung cấp dữ liệu, mock tập trung vào việc xác thực hành vi. Trong Mockito, bất kỳ đối tượng mock nào cũng có thể đóng vai trò stub thông qua when().thenReturn() và mock thông qua verify().

### #398. Làm thế nào để sử dụng matcher với Mockito?
**Mức độ:** `Mid-level`

Các matcher như any(), eq() và anyString() cho phép một stub hoặc một lần xác minh khớp đối số một cách linh hoạt. Nếu một đối số dùng matcher, thì mọi đối số trong lời gọi đó đều phải dùng matcher, vì vậy hãy bọc các giá trị cố định trong eq(); trộn lẫn giá trị thô và matcher sẽ khiến Mockito ném ra exception. Matcher hoạt động giống nhau trong when() và trong verify().

### #399. Trong một test Spring Boot 4, annotation nào thay thế một bean trong ngữ cảnh bằng một mock Mockito?
**Mức độ:** `Mid-level`

@MockitoBean, do Spring Framework cung cấp, tạo một mock Mockito và đăng ký nó vào ApplicationContext thay cho bean cùng kiểu. @MockBean đã bị deprecated từ Spring Boot 3.4 và bị loại bỏ trong 4.0. @MockitoSpyBean bao quanh bean thật thay vì thay thế nó, còn một @Mock thông thường không bao giờ đi vào ngữ cảnh.

### #400. Làm thế nào để xác minh thứ tự các lời gọi đến mock với Mockito?
**Mức độ:** `Mid-level`

InOrder cho phép xác minh rằng nhiều phương thức đã được gọi theo một thứ tự cụ thể, điều này quan trọng khi kiểm thử các luồng công việc hoặc máy trạng thái. Tạo một đối tượng InOrder bằng inOrder(), sau đó dùng inOrder.verify() cho từng lời gọi mong đợi theo thứ tự. Hãy dùng tính năng này một cách dè dặt vì nó gắn kết chặt chẽ các bài test với thứ tự thực thi, khiến mã khó bảo trì hơn.

### #401. Code coverage là gì?
**Mức độ:** `Mid-level`

Code coverage đo lường phần trăm các dòng, nhánh hoặc phương thức được thực thi bởi các test, giúp xác định mã chưa được kiểm thử. Các công cụ như JaCoCo tạo ra báo cáo chi tiết các phần mã được bao phủ và không được bao phủ. Hướng tới coverage cao là hữu ích nhưng chưa đủ: coverage 100% không đảm bảo không có bug, chất lượng của assertion quan trọng không kém số lượng mã được thực thi.

### #402. Thực hành tốt nhất để đặt tên cho các phương thức test là gì?
**Mức độ:** `Mid-level`

Tên test phải mô tả rõ ràng hành vi được kiểm thử và kết quả mong đợi, tuân theo các quy ước như methodName_scenario_expectedBehavior hoặc given_when_then. Một tên test tốt giúp tài liệu hóa mã và hỗ trợ chẩn đoán lỗi bằng cách xác định ngay trường hợp có vấn đề. Kết hợp tên phương thức mô tả với @DisplayName để tối đa hóa sự rõ ràng trong báo cáo test.

### #403. Cách được khuyến nghị để test logic của một phương thức private là gì?
**Mức độ:** `Mid-level`

Các phương thức private nói chung không nên được test trực tiếp vì chúng là chi tiết triển khai. Test các phương thức public sử dụng những phương thức private này đảm bảo hành vi private được bao phủ một cách gián tiếp. Nếu một phương thức private quá phức tạp đến mức không thể không test riêng, đó là dấu hiệu cho thấy nó nên được tách ra thành một class riêng với khả năng truy cập public.

### #404. Sự khác biệt giữa unit test và integration test là gì?
**Mức độ:** `Mid-level`

Một unit test cô lập một đơn vị mã duy nhất bằng cách mock tất cả các phụ thuộc của nó, kiểm tra logic một cách nhanh chóng và xác định. Một integration test kiểm tra rằng nhiều thành phần hoạt động đúng cùng nhau, với các phụ thuộc thực như cơ sở dữ liệu hoặc dịch vụ bên ngoài. Unit test nhanh hơn và dễ bảo trì hơn, trong khi integration test mang lại nhiều sự tin cậy hơn nhưng chậm hơn và dễ hỏng hơn.

### #405. Làm thế nào để tránh trùng lặp mã trong các test?
**Mức độ:** `Mid-level`

Trích xuất logic chung vào các phương thức private hoặc các lớp tiện ích giúp giảm trùng lặp và cải thiện khả năng bảo trì của test. Các phương thức @BeforeEach cho phép tách phần khởi tạo đối tượng lặp đi lặp lại. Hãy cẩn thận đừng trừu tượng hóa quá mức: một chút trùng lặp trong test là chấp nhận được nếu nó cải thiện khả năng đọc và tính độc lập của mỗi test.

### #406. Thực hành tốt nhất cho các assertion trong một test là gì?
**Mức độ:** `Mid-level`

Mỗi test nên có một mục tiêu rõ ràng và kiểm thử một hành vi duy nhất, với các assertion tập trung vào hành vi cụ thể đó. Quá nhiều assertion trong một test khiến việc xác định nguyên nhân của một lỗi trở nên khó khăn. Sử dụng assertAll để gộp nhiều assertion liên quan đến cùng một đối tượng, nhưng tránh kiểm thử các hành vi hoàn toàn khác nhau trong một test duy nhất.
