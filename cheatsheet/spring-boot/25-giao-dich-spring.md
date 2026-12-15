# 25. Giao dịch Spring

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 30
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#556** (`Senior`) — Một phương thức @Transactional bên ngoài gọi một phương thức REQUIRED trên một bean khác. Phương thức này ném ra RuntimeException và phương thức bên ngoài bắt exception đó. Điều gì xảy ra khi phương thức bên ngoài trả về?
- **#557** (`Senior`) — Loại propagation mặc định cho @Transactional là gì?
- **#558** (`Senior`) — Điều gì xảy ra nếu một RuntimeException được ném ra trong một phương thức @Transactional?
- **#559** (`Senior`) — @Transactional được khai báo trên một lớp và, với các thiết lập khác, trên một trong các phương thức của lớp đó. Thiết lập nào được áp dụng cho phương thức này?
- **#560** (`Senior`) — Propagation.REQUIRES_NEW có hành vi như thế nào?
- **#561** (`Senior`) — Sự khác biệt giữa Propagation.REQUIRED và Propagation.SUPPORTS là gì?
- **#562** (`Senior`) — Propagation.MANDATORY làm gì?
- **#563** (`Senior`) — Hành vi của Propagation.NEVER là gì?
- **#564** (`Senior`) — Propagation.NOT_SUPPORTED hoạt động như thế nào?
- **#565** (`Senior`) — Propagation.NESTED là gì và nó hoạt động như thế nào?
- **#566** (`Senior`) — Mức isolation mặc định trong Spring là gì?
- **#567** (`Senior`) — READ_UNCOMMITTED có thể gây ra vấn đề đồng thời nào?
- **#568** (`Senior`) — Mức isolation READ_COMMITTED đảm bảo điều gì?
- **#569** (`Senior`) — Đặc điểm chính của mức REPEATABLE_READ là gì?
- **#570** (`Senior`) — Mức isolation nghiêm ngặt nhất là gì và tại sao nó hiếm khi được sử dụng?
- **#571** (`Senior`) — Làm thế nào để buộc rollback cho một checked exception với @Transactional?
- **#572** (`Senior`) — Thuộc tính noRollbackFor trong @Transactional dùng để làm gì?
- **#573** (`Senior`) — Lợi ích của việc đánh dấu một transaction là readOnly=true là gì?
- **#574** (`Senior`) — Tại sao @Transactional(timeout = 5) có thể không có tác dụng trên một phương thức?
- **#575** (`Senior`) — Cạm bẫy phổ biến nhất với @Transactional và self-invocation là gì?
- **#576** (`Senior`) — Sự khác biệt giữa quản lý transaction khai báo và lập trình là gì?
- **#577** (`Senior`) — Cách sử dụng TransactionTemplate cho quản lý lập trình như thế nào?
- **#578** (`Senior`) — Vai trò của PlatformTransactionManager trong Spring là gì?
- **#579** (`Senior`) — Theo mặc định, một @TransactionalEventListener chạy khi nào đối với một event được publish bên trong một transaction?
- **#580** (`Senior`) — Propagation.REQUIRES_NEW đặc biệt hữu ích trong trường hợp nào?
- **#581** (`Senior`) — Khi tải cao, các thread chạy phương thức REQUIRES_NEW bị treo dù chúng thao tác trên các bảng không liên quan. Nguyên nhân có khả năng là gì?
- **#582** (`Senior`) — Làm thế nào để buộc rollback thủ công trong một giao dịch ngay cả khi không có exception?
- **#583** (`Senior`) — Một phương thức @Transactional khởi chạy một tác vụ CompletableFuture.runAsync() để lưu dữ liệu. Tác vụ đó có tham gia vào giao dịch không?
- **#584** (`Senior`) — Với chế độ proxy mặc định của Spring, điều gì xảy ra khi một phương thức private được chú thích bằng @Transactional?
- **#585** (`Senior`) — Trong tình huống nào thì giao dịch phân tán với JTA là cần thiết?

---

## Câu hỏi & Câu trả lời nhanh

### #556. Một phương thức @Transactional bên ngoài gọi một phương thức REQUIRED trên một bean khác. Phương thức này ném ra RuntimeException và phương thức bên ngoài bắt exception đó. Điều gì xảy ra khi phương thức bên ngoài trả về?
**Mức độ:** `Senior`

Với REQUIRED, cả hai phương thức dùng chung một giao dịch vật lý. Khi exception thoát ra khỏi proxy bên trong, Spring đánh dấu giao dịch đó là rollback-only. Việc bắt exception ở phương thức bên ngoài không xóa dấu này, nên lần commit cuối cùng biến thành rollback và Spring ném ra UnexpectedRollbackException, nhờ đó phía gọi không bao giờ bị hiểu lầm rằng dữ liệu đã được lưu.

### #557. Loại propagation mặc định cho @Transactional là gì?
**Mức độ:** `Senior`

Propagation.REQUIRED là loại propagation mặc định. Với chiến lược này, Spring sẽ tham gia vào một giao dịch hiện có nếu có, hoặc tạo một giao dịch mới nếu không. Đây là hành vi phổ biến và trực quan nhất cho hầu hết các trường hợp sử dụng, đảm bảo luôn có một giao dịch hiện diện cho các thao tác cơ sở dữ liệu.

### #558. Điều gì xảy ra nếu một RuntimeException được ném ra trong một phương thức @Transactional?
**Mức độ:** `Senior`

Theo mặc định, Spring tự động rollback giao dịch khi một RuntimeException (hoặc Error) được ném ra. Điều này đảm bảo các thay đổi trên cơ sở dữ liệu được hoàn tác trong trường hợp xảy ra lỗi không mong muốn. Ngược lại, các checked exception (kế thừa từ Exception nhưng không phải RuntimeException) không kích hoạt rollback theo mặc định, trừ khi được chỉ định rõ ràng bằng rollbackFor.

### #559. @Transactional được khai báo trên một lớp và, với các thiết lập khác, trên một trong các phương thức của lớp đó. Thiết lập nào được áp dụng cho phương thức này?
**Mức độ:** `Senior`

Vị trí cụ thể nhất sẽ thắng: @Transactional ở cấp phương thức được ưu tiên hơn annotation ở cấp lớp đối với phương thức đó. Một pattern phổ biến là đặt readOnly = true trên lớp và một @Transactional đơn thuần trên các phương thức ghi. Lưu ý rằng annotation ở cấp lớp không áp dụng cho các phương thức kế thừa từ lớp cha.

### #560. Propagation.REQUIRES_NEW có hành vi như thế nào?
**Mức độ:** `Senior`

Propagation.REQUIRES_NEW luôn tạm dừng giao dịch hiện tại, nếu có, và bắt đầu một giao dịch vật lý độc lập. Giao dịch bên trong đó tự commit hoặc rollback riêng và có thể khai báo mức isolation, timeout và thiết lập read-only của riêng nó thay vì kế thừa từ giao dịch bên ngoài. Khi nó hoàn tất, Spring tiếp tục giao dịch đã bị tạm dừng.

### #561. Sự khác biệt giữa Propagation.REQUIRED và Propagation.SUPPORTS là gì?
**Mức độ:** `Senior`

REQUIRED luôn tạo một transaction nếu chưa có, đảm bảo rằng luôn tồn tại một transaction. Ngược lại, SUPPORTS thực thi trong transaction hiện có nếu có, nhưng thực thi không cần transaction nếu không có transaction nào đang hoạt động. SUPPORTS hữu ích cho các thao tác đọc có thể hoạt động dù có hay không có transaction, mang lại sự linh hoạt cao hơn nhưng ít đảm bảo về mặt transaction hơn.

### #562. Propagation.MANDATORY làm gì?
**Mức độ:** `Senior`

Propagation.MANDATORY yêu cầu phải có một transaction đang hoạt động trước khi phương thức được gọi. Nếu không có transaction nào tồn tại, Spring sẽ ném ra IllegalTransactionStateException. Chiến lược này hữu ích cho các phương thức bắt buộc phải thực thi trong ngữ cảnh của một transaction hiện có, đảm bảo chúng không bao giờ được gọi một cách độc lập mà không có transaction cha.

### #563. Hành vi của Propagation.NEVER là gì?
**Mức độ:** `Senior`

Propagation.NEVER đảm bảo phương thức luôn thực thi bên ngoài transaction. Nếu một transaction đã đang hoạt động khi được gọi, Spring sẽ ném ra IllegalTransactionStateException. Chiến lược này hữu ích cho các thao tác tuyệt đối không được tham gia vào transaction, chẳng hạn như một số thao tác đọc cache hoặc các lệnh gọi bên ngoài không hỗ trợ transaction.

### #564. Propagation.NOT_SUPPORTED hoạt động như thế nào?
**Mức độ:** `Senior`

Propagation.NOT_SUPPORTED tạm thời tạm dừng mọi transaction hiện có và thực thi phương thức bên ngoài mọi ngữ cảnh transaction. Khi phương thức hoàn tất, transaction bị tạm dừng sẽ được tiếp tục. Chiến lược này hữu ích cho các thao tác phải thực thi bên ngoài transaction (chẳng hạn như một số thao tác logging hoặc audit) trong khi được gọi từ một ngữ cảnh transaction mà không gây ra lỗi.

### #565. Propagation.NESTED là gì và nó hoạt động như thế nào?
**Mức độ:** `Senior`

Propagation.NESTED tạo một savepoint trong transaction hiện có (hoặc một transaction mới nếu chưa có). Khi rollback, chỉ những thay đổi được thực hiện kể từ savepoint mới bị hoàn tác, transaction cha không bị ảnh hưởng. Chiến lược này yêu cầu JDBC driver phải hỗ trợ savepoint. Nó hữu ích cho các thao tác có thể thất bại riêng lẻ mà không làm ảnh hưởng đến toàn bộ transaction cha.

### #566. Mức isolation mặc định trong Spring là gì?
**Mức độ:** `Senior`

Mặc định của Spring là Isolation.DEFAULT, giữ nguyên mức isolation mà cơ sở dữ liệu đang được cấu hình. PostgreSQL mặc định là READ_COMMITTED, còn MySQL InnoDB mặc định là REPEATABLE_READ. Chỉ nên đặt mức isolation một cách tường minh khi một use case cần đảm bảo mạnh hơn hoặc yếu hơn.

### #567. READ_UNCOMMITTED có thể gây ra vấn đề đồng thời nào?
**Mức độ:** `Senior`

READ_UNCOMMITTED, mức isolation thấp nhất, cho phép dirty reads, nghĩa là đọc dữ liệu chưa commit từ các transaction khác. Nếu một transaction đọc dữ liệu được sửa đổi bởi một transaction khác mà sau đó thực hiện rollback, dữ liệu đã đọc sẽ không chính xác. Mức này mang lại hiệu năng tốt nhất nhưng không đảm bảo tính nhất quán của dữ liệu, hiếm khi được dùng trong production ngoại trừ các thao tác reporting mang tính ước lượng.

### #568. Mức isolation READ_COMMITTED đảm bảo điều gì?
**Mức độ:** `Senior`

READ_COMMITTED đảm bảo rằng một transaction chỉ có thể đọc dữ liệu đã được commit bởi các transaction khác, do đó tránh được dirty reads. Đây là mức mặc định của hầu hết các cơ sở dữ liệu (PostgreSQL, Oracle, SQL Server). Nó mang lại sự cân bằng tốt giữa hiệu năng và tính nhất quán, nhưng vẫn cho phép non-repeatable reads và phantom reads. Đây là lựa chọn an toàn cho phần lớn ứng dụng.

### #569. Đặc điểm chính của mức REPEATABLE_READ là gì?
**Mức độ:** `Senior`

REPEATABLE_READ đảm bảo rằng nếu một transaction đọc một hàng, mọi lần đọc lại hàng đó trong transaction sẽ trả về các giá trị giống nhau, ngay cả khi các transaction khác đã sửa đổi và commit dữ liệu đó trong thời gian giữa. Điều này ngăn chặn non-repeatable reads. Tuy nhiên, phantom reads (các hàng mới được thêm bởi transaction khác) vẫn có thể xảy ra. Mức này là mặc định của MySQL InnoDB.

### #570. Mức isolation nghiêm ngặt nhất là gì và tại sao nó hiếm khi được sử dụng?
**Mức độ:** `Senior`

SERIALIZABLE là mức isolation nghiêm ngặt nhất, đảm bảo isolation hoàn toàn bằng cách tuần tự hóa các transaction như thể chúng được thực thi tuần tự. Nó ngăn chặn dirty reads, non-repeatable reads và phantom reads. Tuy nhiên, nó có tác động lớn đến hiệu năng và tính đồng thời vì yêu cầu locking trên diện rộng. Nó hiếm khi được sử dụng ngoại trừ các thao tác quan trọng đòi hỏi tính nhất quán tuyệt đối, chẳng hạn như một số thao tác tài chính.

### #571. Làm thế nào để buộc rollback cho một checked exception với @Transactional?
**Mức độ:** `Senior`

Theo mặc định, chỉ RuntimeException và Error kích hoạt rollback, nên một checked exception sẽ dẫn đến commit trừ khi nó được liệt kê trong rollbackFor, ví dụ rollbackFor = IOException.class. Kể từ Spring Framework 6.2, @EnableTransactionManagement(rollbackOn = ALL_EXCEPTIONS) thay đổi mặc định đó trên toàn cục, và tài liệu Spring khuyến nghị cách này trừ khi các checked exception được chủ ý để commit.

### #572. Thuộc tính noRollbackFor trong @Transactional dùng để làm gì?
**Mức độ:** `Senior`

Thuộc tính noRollbackFor ngăn rollback đối với các exception cụ thể, ngay cả khi chúng kế thừa từ RuntimeException. Điều này hữu ích cho các business exception biểu thị một trạng thái hợp lệ nhưng không phải bình thường, nơi các thay đổi một phần cần được giữ lại. Ví dụ, một ProductOutOfStockException có thể được xử lý mà không cần rollback trong khi vẫn ghi lại lần thử đặt hàng để phân tích.

### #573. Lợi ích của việc đánh dấu một transaction là readOnly=true là gì?
**Mức độ:** `Senior`

readOnly = true là một gợi ý cho hệ thống quản lý transaction, không phải một cơ chế bảo vệ: javadoc của Spring nói rằng nó không nhất thiết khiến các thao tác ghi thất bại. Với Hibernate, Spring đặt flush mode thành MANUAL, nên dirty checking trên các entity đã load bị bỏ qua, và cờ này được truyền xuống JDBC driver như một gợi ý. Việc định tuyến thao tác đọc đến replica không diễn ra tự động.

### #574. Tại sao @Transactional(timeout = 5) có thể không có tác dụng trên một phương thức?
**Mức độ:** `Senior`

Timeout, tính bằng giây, chỉ áp dụng cho REQUIRED hoặc REQUIRES_NEW khi chúng bắt đầu một transaction mới. Một phương thức tham gia vào transaction của phía gọi sẽ âm thầm nhận các thiết lập của phạm vi bên ngoài và bỏ qua timeout, mức isolation và cờ read-only của chính nó. Hãy đặt timeout trên phương thức mở transaction.

### #575. Cạm bẫy phổ biến nhất với @Transactional và self-invocation là gì?
**Mức độ:** `Senior`

Cạm bẫy self-invocation xảy ra khi một phương thức gọi một phương thức @Transactional khác trong cùng một class. AOP proxy không chặn các lời gọi nội bộ này, vì vậy các tham số transactional (@Transactional) của phương thức được gọi bị bỏ qua. Giải pháp: chuyển phương thức sang một bean khác hoặc sử dụng self-injection với @Lazy để lấy proxy. Đây là một lỗi phổ biến gây ra các bug khó phát hiện.

### #576. Sự khác biệt giữa quản lý transaction khai báo và lập trình là gì?
**Mức độ:** `Senior`

Quản lý khai báo sử dụng @Transactional và để Spring tự động quản lý transaction thông qua AOP, mang lại mã sạch hơn và dễ bảo trì hơn. Quản lý lập trình sử dụng TransactionTemplate hoặc PlatformTransactionManager để kiểm soát transaction một cách rõ ràng trong mã, mang lại tính linh hoạt và kiểm soát chi tiết hơn nhưng làm cho mã dài dòng hơn. Khai báo được khuyến nghị cho hầu hết các trường hợp, lập trình cho các kịch bản phức tạp.

### #577. Cách sử dụng TransactionTemplate cho quản lý lập trình như thế nào?
**Mức độ:** `Senior`

TransactionTemplate cung cấp một callback API để quản lý transaction theo kiểu lập trình. Inject TransactionTemplate như một dependency, sau đó dùng execute() với TransactionCallback cho các thao tác có giá trị trả về, hoặc executeWithoutResult() cho các thao tác không trả về. TransactionTemplate tự động xử lý commit và rollback dựa trên thành công hay thất bại. Cách này gọn gàng hơn so với việc dùng trực tiếp PlatformTransactionManager.

### #578. Vai trò của PlatformTransactionManager trong Spring là gì?
**Mức độ:** `Senior`

PlatformTransactionManager là lớp trừu tượng trung tâm của Spring để quản lý transaction. Nó cung cấp một API thống nhất để bắt đầu, commit và rollback transaction, độc lập với công nghệ nền tảng (JPA, JDBC, Hibernate, JTA). Spring cung cấp nhiều triển khai (JpaTransactionManager, DataSourceTransactionManager, JtaTransactionManager) tùy theo cấu hình. @Transactional và TransactionTemplate sử dụng manager này bên trong.

### #579. Theo mặc định, một @TransactionalEventListener chạy khi nào đối với một event được publish bên trong một transaction?
**Mức độ:** `Senior`

Phase mặc định là AFTER_COMMIT, nên listener chỉ chạy khi dữ liệu đã được lưu bền vững, phù hợp cho việc gửi email hoặc message. Các phase khác là BEFORE_COMMIT, AFTER_ROLLBACK và AFTER_COMPLETION. Nếu không có transaction nào đang chạy, listener hoàn toàn không được gọi trừ khi fallbackExecution được đặt thành true.

### #580. Propagation.REQUIRES_NEW đặc biệt hữu ích trong trường hợp nào?
**Mức độ:** `Senior`

REQUIRES_NEW là lý tưởng cho các thao tác audit, logging hoặc gửi thông báo phải được lưu lại ngay cả khi transaction chính thất bại. Ví dụ, ghi lại một lần đăng nhập thất bại, theo dõi một lỗi nghiêm trọng, hoặc lưu trạng thái trung gian trước một thao tác rủi ro. Transaction độc lập đảm bảo dữ liệu này được commit ngay cả khi transaction cha bị rollback.

### #581. Khi tải cao, các thread chạy phương thức REQUIRES_NEW bị treo dù chúng thao tác trên các bảng không liên quan. Nguyên nhân có khả năng là gì?
**Mức độ:** `Senior`

Với REQUIRES_NEW, giao dịch bên ngoài giữ kết nối của nó trong khi giao dịch bên trong cần một kết nối mới từ pool. Nếu số thread đang giữ giao dịch bên ngoài bằng kích thước pool, không thread nào lấy được kết nối cho giao dịch bên trong và tất cả đều bị chặn. Tài liệu của Spring khuyến nghị pool lớn hơn số thread đồng thời ít nhất một.

### #582. Làm thế nào để buộc rollback thủ công trong một giao dịch ngay cả khi không có exception?
**Mức độ:** `Senior`

Sử dụng TransactionAspectSupport.currentTransactionStatus().setRollbackOnly() để đánh dấu giao dịch hiện tại cần rollback mà không ném exception. Điều này cho phép rollback giao dịch vì lý do nghiệp vụ trong khi vẫn tiếp tục thực thi mã bình thường. Giao dịch sẽ được rollback tại thời điểm commit ngay cả khi không có exception nào được ném ra. Hữu ích cho các xác thực nghiệp vụ phức tạp khi việc ném exception không phù hợp.

### #583. Một phương thức @Transactional khởi chạy một tác vụ CompletableFuture.runAsync() để lưu dữ liệu. Tác vụ đó có tham gia vào giao dịch không?
**Mức độ:** `Senior`

PlatformTransactionManager gắn giao dịch và kết nối của nó với thread hiện tại, và javadoc của Spring nói rõ điều này không lan truyền sang các thread được khởi chạy bên trong phương thức. Tác vụ bất đồng bộ chạy mà không có giao dịch của phía gọi, nên các thao tác ghi của nó không được commit hay rollback cùng giao dịch đó. Hãy cho tác vụ một giao dịch riêng hoặc giữ công việc trên thread đang gọi.

### #584. Với chế độ proxy mặc định của Spring, điều gì xảy ra khi một phương thức private được chú thích bằng @Transactional?
**Mức độ:** `Senior`

Spring áp dụng @Transactional thông qua một proxy, vốn chỉ chặn các lời gọi đến từ bên ngoài và chỉ với những phương thức mà nó có thể override. Phương thức private không thỏa mãn điều kiện nào trong hai, nên annotation bị bỏ qua một cách âm thầm. Kể từ Spring Framework 6.0, các phương thức protected và package-private hoạt động được với proxy dựa trên lớp; cần dùng AspectJ weaving cho các phương thức private.

### #585. Trong tình huống nào thì giao dịch phân tán với JTA là cần thiết?
**Mức độ:** `Senior`

Giao dịch phân tán JTA (Java Transaction API) là cần thiết khi một giao dịch phải điều phối nhiều tài nguyên giao dịch khác nhau, chẳng hạn như hai cơ sở dữ liệu riêng biệt, hoặc một cơ sở dữ liệu và một hàng đợi tin nhắn JMS. JTA sử dụng giao thức two-phase commit (2PC) để đảm bảo tính nguyên tử toàn cục. Điều này phức tạp hơn và chậm hơn so với giao dịch cục bộ, vì vậy chỉ dùng khi thực sự cần thiết để đảm bảo tính nhất quán cross-resource.
