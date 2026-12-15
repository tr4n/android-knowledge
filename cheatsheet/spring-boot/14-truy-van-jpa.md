# 14. Truy vấn JPA

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 30 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#277** (`Mid-level`) — JPQL là gì?
- **#278** (`Mid-level`) — Annotation nào cho phép thực thi một truy vấn JPQL hoặc SQL tùy chỉnh?
- **#279** (`Mid-level`) — Làm thế nào để liên kết một tham số phương thức với một @Query?
- **#280** (`Mid-level`) — Khác biệt chính giữa việc trả về Page và Slice từ một phương thức repository có phân trang là gì?
- **#281** (`Mid-level`) — Sự khác biệt chính giữa JPQL và SQL native là gì?
- **#282** (`Mid-level`) — Làm thế nào để thực thi một truy vấn SQL native với @Query?
- **#283** (`Mid-level`) — Annotation nào đặt trên một thực thể khai báo một truy vấn JPQL mà Spring Data JPA ghép với phương thức repository mang tên tương ứng?
- **#284** (`Mid-level`) — Làm thế nào để kiểm tra một người dùng với email cho trước có tồn tại hay không mà không tải thực thể?
- **#285** (`Mid-level`) — Làm thế nào để sắp xếp kết quả trong một query method bằng quy ước đặt tên?
- **#286** (`Mid-level`) — Từ khóa nào trong tên method cho phép tìm kiếm theo khoảng giá trị?
- **#287** (`Mid-level`) — Làm thế nào để tìm các thực thể có thuộc tính chứa một chuỗi con?
- **#288** (`Mid-level`) — API JPA nào cho phép xây dựng truy vấn theo cách lập trình?
- **#289** (`Mid-level`) — Interface Spring Data JPA nào cho phép sử dụng Criteria API một cách dễ dàng?
- **#290** (`Mid-level`) — Projection trong Spring Data JPA là gì?
- **#291** (`Mid-level`) — Làm thế nào để định nghĩa một projection interface-based?
- **#292** (`Mid-level`) — Sự khác biệt giữa projection interface và projection DTO là gì?
- **#293** (`Mid-level`) — Làm thế nào để sử dụng một DTO trong truy vấn JPQL tùy chỉnh?
- **#294** (`Mid-level`) — Từ khóa nào trong tên phương thức cho phép tìm kiếm trong một collection?
- **#295** (`Mid-level`) — Làm thế nào để giới hạn số lượng kết quả trong một query method?
- **#296** (`Mid-level`) — Annotation nào khiến Spring Data JPA thực thi một @Query dưới dạng UPDATE hoặc DELETE thay vì SELECT?
- **#297** (`Mid-level`) — Làm thế nào để kết hợp nhiều tiêu chí với OR trong tên phương thức?
- **#298** (`Mid-level`) — Vấn đề N+1 trong các truy vấn JPA là gì?
- **#299** (`Mid-level`) — Mệnh đề JPQL nào cho phép giải quyết vấn đề N+1?
- **#300** (`Mid-level`) — Khi nào nên dùng JOIN FETCH thay vì JOIN thông thường?
- **#301** (`Mid-level`) — Annotation nào cho phép định nghĩa các chiến lược fetch cho một truy vấn?
- **#302** (`Mid-level`) — Làm thế nào để tối ưu một truy vấn đếm các thực thể mà không tải chúng?
- **#303** (`Mid-level`) — Cách tiếp cận tốt nhất cho các truy vấn động phức tạp là gì?
- **#304** (`Mid-level`) — Query hints trong JPA là gì?
- **#305** (`Mid-level`) — Làm thế nào để bật read-only mode cho một truy vấn nhằm tối ưu hiệu năng?
- **#306** (`Mid-level`) — Với Hibernate 6 trở lên, điều gì xảy ra với các thực thể cha trùng lặp khi một truy vấn JPQL dùng JOIN FETCH trên một collection mà không có DISTINCT?

---

## Câu hỏi & Câu trả lời nhanh

### #277. JPQL là gì?
**Mức độ:** `Mid-level`

JPQL (Java Persistence Query Language) là một ngôn ngữ hướng đối tượng truy vấn các thực thể JPA thay vì các bảng cơ sở dữ liệu. Khác với SQL native, JPQL sử dụng tên lớp và tên thuộc tính, giúp duy trì sự trừu tượng hóa đối tượng và tạo điều kiện cho khả năng di chuyển giữa các hệ cơ sở dữ liệu khác nhau. Nên dùng JPQL theo mặc định trừ khi cần các tính năng SQL cụ thể.

### #278. Annotation nào cho phép thực thi một truy vấn JPQL hoặc SQL tùy chỉnh?
**Mức độ:** `Mid-level`

Annotation @Query cho phép định nghĩa các truy vấn tùy chỉnh trực tiếp trong các repository của Spring Data JPA. Theo mặc định nó có thể chứa JPQL, hoặc SQL native nếu thuộc tính nativeQuery được đặt là true. Annotation này mang lại sự linh hoạt hơn so với các query method suy ra từ tên phương thức, đặc biệt với các truy vấn phức tạp có join hoặc truy vấn con.

### #279. Làm thế nào để liên kết một tham số phương thức với một @Query?
**Mức độ:** `Mid-level`

@Param đặt cho tham số phương thức một tên rõ ràng mà placeholder :name trong @Query có thể tham chiếu tới, cách này bền vững hơn khi tái cấu trúc so với vị trí ?1. Có thể bỏ qua nó khi mã được biên dịch với cờ -parameters, vốn được Spring Boot parent POM và Gradle plugin cấu hình sẵn, nhưng @Param giúp việc liên kết luôn rõ ràng.

### #280. Khác biệt chính giữa việc trả về Page và Slice từ một phương thức repository có phân trang là gì?
**Mức độ:** `Mid-level`

Một Page biết tổng số phần tử và số trang, nên Spring Data chạy thêm một truy vấn đếm bên cạnh truy vấn lấy nội dung. Một Slice chỉ biết có tồn tại slice tiếp theo hay không: Spring Data lấy nhiều hơn một hàng so với số được yêu cầu, nhờ đó tránh được truy vấn đếm vốn có thể tốn kém trên các bảng lớn.

### #281. Sự khác biệt chính giữa JPQL và SQL native là gì?
**Mức độ:** `Mid-level`

JPQL thao tác trên các thực thể và thuộc tính của chúng, trong khi SQL native làm việc trực tiếp với các bảng và cột của cơ sở dữ liệu. Sự khác biệt cơ bản này giúp JPQL hưởng lợi từ khả năng di chuyển giữa các hệ cơ sở dữ liệu khác nhau và duy trì sự trừu tượng hóa hướng đối tượng. Ngược lại, SQL native cung cấp quyền truy cập đầy đủ vào các tính năng đặc thù của cơ sở dữ liệu như window function, CTE đệ quy hoặc các kiểu dữ liệu độc quyền.

### #282. Làm thế nào để thực thi một truy vấn SQL native với @Query?
**Mức độ:** `Mid-level`

Đặt nativeQuery = true yêu cầu Spring Data JPA coi chuỗi truy vấn là SQL native thay vì phân tích nó như JPQL. Annotation tổng hợp @NativeQuery là cách viết tắt cho cùng thiết lập này. SQL native mở ra các tính năng đặc thù của cơ sở dữ liệu nhưng gắn truy vấn với một cơ sở dữ liệu duy nhất và dùng tên bảng thay vì tên thực thể.

### #283. Annotation nào đặt trên một thực thể khai báo một truy vấn JPQL mà Spring Data JPA ghép với phương thức repository mang tên tương ứng?
**Mức độ:** `Mid-level`

@NamedQuery khai báo một truy vấn JPQL trên thực thể dưới một tên như User.findByEmail. Spring Data JPA tìm một named query có tên EntityName.methodName trước khi suy ra truy vấn từ tên phương thức. @NamedNativeQuery làm điều tương tự cho SQL native, còn @Query được đặt trực tiếp trên phương thức repository.

### #284. Làm thế nào để kiểm tra một người dùng với email cho trước có tồn tại hay không mà không tải thực thể?
**Mức độ:** `Mid-level`

Tiền tố exists khai báo một exists projection: Spring Data JPA suy ra một truy vấn chỉ kiểm tra xem có hàng nào khớp hay không và trả về một boolean thay vì một thực thể. Các biến thể find và get trả về thực thể User đầy đủ, nên chúng tải dữ liệu chỉ để kiểm tra xem có tồn tại một bản ghi hay không.

### #285. Làm thế nào để sắp xếp kết quả trong một query method bằng quy ước đặt tên?
**Mức độ:** `Mid-level`

Hậu tố OrderBy theo sau bởi tên thuộc tính cho phép chỉ định cách sắp xếp trực tiếp trong tên method. Có thể thêm Asc cho tăng dần hoặc Desc cho giảm dần sau tên thuộc tính. Nhiều thuộc tính sắp xếp có thể được nối với nhau. Ví dụ, findByStatusOrderByCreatedDateDesc sắp xếp theo ngày tạo giảm dần. Cách tiếp cận này đơn giản nhưng kém linh hoạt hơn so với việc dùng tham số Sort.

### #286. Từ khóa nào trong tên method cho phép tìm kiếm theo khoảng giá trị?
**Mức độ:** `Mid-level`

Từ khóa Between trong tên method tự động tạo một truy vấn với điều kiện khoảng. Nó yêu cầu hai tham số đại diện cho cận dưới và cận trên (bao gồm cả hai). Ví dụ, findBySalaryBetween(min, max) tạo ra mệnh đề WHERE salary BETWEEN :min AND :max. Cách tiếp cận này dễ đọc và ngắn gọn hơn so với việc kết hợp GreaterThanEqual và LessThanEqual.

### #287. Làm thế nào để tìm các thực thể có thuộc tính chứa một chuỗi con?
**Mức độ:** `Mid-level`

Từ khóa Containing trong tên method tạo ra một truy vấn JPQL với toán tử LIKE và các ký tự đại diện ở cả hai phía của tham số. Ví dụ, findByNameContaining tạo ra WHERE name LIKE :name với tham số được bao quanh bởi %. Cách tiếp cận này tương đương với StartingWith (chỉ tiền tố) và EndingWith (chỉ hậu tố). Hãy lưu ý đến hiệu năng trên các bảng lớn không có index phù hợp.

### #288. API JPA nào cho phép xây dựng truy vấn theo cách lập trình?
**Mức độ:** `Mid-level`

Criteria API cho phép xây dựng các truy vấn JPA theo cách lập trình và an toàn về kiểu bằng cách sử dụng các đối tượng Java thay vì chuỗi. Cách tiếp cận này đặc biệt hữu ích cho các truy vấn động khi tiêu chí lọc thay đổi tùy theo ngữ cảnh. Nó ngăn ngừa lỗi cú pháp tại thời điểm biên dịch và tạo điều kiện cho việc kết hợp các truy vấn phức tạp, nhưng dài dòng hơn JPQL đối với các trường hợp đơn giản.

### #289. Interface Spring Data JPA nào cho phép sử dụng Criteria API một cách dễ dàng?
**Mức độ:** `Mid-level`

Interface JpaSpecificationExecutor cho phép sử dụng các Specification với Criteria API một cách đơn giản hóa trong các repository Spring Data JPA. Mỗi Specification đóng gói một predicate có thể tái sử dụng và có thể được kết hợp với những cái khác thông qua các phép toán AND và OR. Cách tiếp cận này kết hợp sự linh hoạt của Criteria API với sự đơn giản của các repository Spring Data, giúp các truy vấn động dễ bảo trì hơn.

### #290. Projection trong Spring Data JPA là gì?
**Mức độ:** `Mid-level`

Một projection cho phép truy xuất chỉ một tập con thuộc tính của thực thể thay vì toàn bộ thực thể. Điều này tối ưu hóa hiệu năng bằng cách giảm lượng dữ liệu truyền từ cơ sở dữ liệu và tránh tải các liên kết không cần thiết. Spring Data JPA hỗ trợ nhiều loại projection: interface-based, class-based và projection động. Hãy dùng projection cho các endpoint REST trả về dữ liệu đơn giản hóa.

### #291. Làm thế nào để định nghĩa một projection interface-based?
**Mức độ:** `Mid-level`

projection interface-based được định nghĩa bằng cách tạo một interface có các getter cho những thuộc tính mong muốn. Spring Data JPA tự động sinh ra một proxy triển khai interface này từ kết quả truy vấn. Cách tiếp cận này type-safe, hỗ trợ projection lồng nhau thông qua các interface nested và có thể bao gồm biểu thức SpEL với @Value để tính toán. Hãy ưu tiên phương pháp này vì sự đơn giản và linh hoạt của nó.

### #292. Sự khác biệt giữa projection interface và projection DTO là gì?
**Mức độ:** `Mid-level`

projection interface sử dụng các proxy động do Spring Data tạo ra, trong khi projection DTO khởi tạo trực tiếp các lớp cụ thể. DTO yêu cầu một constructor với tất cả tham số theo đúng thứ tự của mệnh đề SELECT JPQL và cho hiệu năng tốt hơn vì không tạo proxy. projection interface linh hoạt hơn và hỗ trợ biểu thức SpEL, nhưng có một chút overhead về hiệu năng. Hãy chọn DTO cho các truy vấn tần suất cao.

### #293. Làm thế nào để sử dụng một DTO trong truy vấn JPQL tùy chỉnh?
**Mức độ:** `Mid-level`

Để sử dụng một DTO trong JPQL, phải dùng từ khóa NEW theo sau là tên đầy đủ định danh của lớp DTO trong mệnh đề SELECT. Constructor của DTO phải nhận các tham số đúng theo thứ tự của mệnh đề SELECT. Ví dụ: SELECT NEW com.example.UserDTO(u.id, u.name) FROM User u. Cách tiếp cận này có hiệu năng cao vì tránh được việc hydration đầy đủ thực thể và tạo proxy.

### #294. Từ khóa nào trong tên phương thức cho phép tìm kiếm trong một collection?
**Mức độ:** `Mid-level`

Từ khóa In trong tên phương thức sinh ra một truy vấn với mệnh đề SQL IN. Tham số của phương thức phải là một Collection hoặc mảng giá trị. Ví dụ, findByStatusIn(List statuses) sinh ra WHERE status IN :statuses. Cách tiếp cận này hiệu quả hơn so với thực hiện nhiều truy vấn với equals và giúp đơn giản hóa mã. Spring Data JPA tự động xử lý việc chuyển đổi tham số collection thành mệnh đề IN.

### #295. Làm thế nào để giới hạn số lượng kết quả trong một query method?
**Mức độ:** `Mid-level`

Các từ khóa First hoặc Top, tùy chọn theo sau là một con số, cho phép giới hạn kết quả trong tên phương thức. Ví dụ, findFirst10ByOrderByCreatedDateDesc lấy 10 kết quả đầu tiên được sắp xếp theo ngày. Nếu không chỉ định số nào, chỉ một kết quả được trả về. Cách tiếp cận này sinh ra mệnh đề LIMIT hoặc tương đương tùy theo hệ cơ sở dữ liệu được dùng. Lựa chọn thay thế: dùng tham số Pageable để linh hoạt hơn.

### #296. Annotation nào khiến Spring Data JPA thực thi một @Query dưới dạng UPDATE hoặc DELETE thay vì SELECT?
**Mức độ:** `Mid-level`

@Modifying khiến Spring Data JPA chạy @Query như một truy vấn cập nhật thay vì một truy vấn chọn dữ liệu. EntityManager không được tự động xóa sau đó, vì vậy hãy đặt clearAutomatically = true để tránh làm việc với các thực thể đã lỗi thời. Các phương thức truy vấn được khai báo mặc định không có giao dịch, nên phương thức cũng cần một giao dịch, ví dụ @Transactional.

### #297. Làm thế nào để kết hợp nhiều tiêu chí với OR trong tên phương thức?
**Mức độ:** `Mid-level`

Từ khóa Or giữa hai điều kiện trong tên phương thức tạo ra một mệnh đề WHERE với OR. Ví dụ, findByNameOrEmail(name, email) tạo ra WHERE name = :name OR email = :email. Có thể kết hợp với And cho các biểu thức phức tạp, lưu ý độ ưu tiên: And có độ ưu tiên cao hơn Or. Với các truy vấn rất phức tạp có nhiều tổ hợp logic, nên ưu tiên dùng @Query hoặc Specification.

### #298. Vấn đề N+1 trong các truy vấn JPA là gì?
**Mức độ:** `Mid-level`

Vấn đề N+1 xảy ra khi một truy vấn nạp N thực thể, rồi kích hoạt thêm N truy vấn nữa để nạp các liên kết lazy của chúng. Ví dụ, nạp 100 người dùng rồi truy cập địa chỉ của họ sẽ tạo ra tổng cộng 101 truy vấn. Vấn đề này làm giảm hiệu năng một cách đáng kể. Các giải pháp bao gồm JOIN FETCH trong JPQL, @EntityGraph, hoặc dùng projection. Bật spring.jpa.show-sql giúp phát hiện vấn đề này trong quá trình phát triển.

### #299. Mệnh đề JPQL nào cho phép giải quyết vấn đề N+1?
**Mức độ:** `Mid-level`

JOIN FETCH join liên kết và khởi tạo nó trong cùng một câu lệnh SQL, nên việc truy cập nó sau đó không kích hoạt thêm truy vấn nào. Ví dụ, SELECT u FROM User u JOIN FETCH u.orders nạp người dùng và đơn hàng của họ cùng lúc, trong khi một JOIN thông thường có thể lọc theo đơn hàng nhưng để collection lazy ở trạng thái chưa được khởi tạo.

### #300. Khi nào nên dùng JOIN FETCH thay vì JOIN thông thường?
**Mức độ:** `Mid-level`

Dùng JOIN FETCH khi cần truy cập dữ liệu của liên kết trong cùng một ngữ cảnh giao dịch để tránh các truy vấn lazy bổ sung. JOIN thông thường chỉ dùng để lọc hoặc sắp xếp theo liên kết mà không nạp nó. Ví dụ, để hiển thị một người dùng và đơn hàng của họ, hãy dùng JOIN FETCH. Để tìm những người dùng có ít nhất một đơn hàng mà không hiển thị các đơn hàng, một JOIN là đủ.

### #301. Annotation nào cho phép định nghĩa các chiến lược fetch cho một truy vấn?
**Mức độ:** `Mid-level`

Annotation @EntityGraph cho phép định nghĩa một cách khai báo những liên kết nào cần tải cho một truy vấn cụ thể mà không cần thay đổi các chiến lược fetch ở cấp thực thể. Nó nhận attributePaths để liệt kê các liên kết cần tải eagerly. Có hai loại: FETCH (chỉ tải eager các thuộc tính được chỉ định) và LOAD (tải các thuộc tính được chỉ định cộng với những thuộc tính đã eager). Cách tiếp cận này linh hoạt hơn JOIN FETCH khi tái sử dụng các graph có tên.

### #302. Làm thế nào để tối ưu một truy vấn đếm các thực thể mà không tải chúng?
**Mức độ:** `Mid-level`

Sử dụng truy vấn COUNT trực tiếp qua countBy hoặc @Query với SELECT COUNT giúp tránh tải các thực thể vào bộ nhớ. Khác với findAll().size() vốn hydrate tất cả thực thể trước khi đếm, COUNT thực thi ở cấp cơ sở dữ liệu và chỉ trả về một con số. Với các bảng lớn, chênh lệch hiệu năng là đáng kể. Spring Data tự động sinh các truy vấn COUNT cho các phương thức countBy.

### #303. Cách tiếp cận tốt nhất cho các truy vấn động phức tạp là gì?
**Mức độ:** `Mid-level`

Criteria API kết hợp với Specifications là cách tiếp cận tốt nhất cho các truy vấn động phức tạp khi tiêu chí lọc thay đổi. Giải pháp type-safe này tránh việc nối chuỗi JPQL vốn có thể gây ra SQL injection và lỗi cú pháp. Specifications có thể kết hợp và tái sử dụng, giúp dễ kiểm thử đơn vị. Với những trường hợp rất đơn giản, Query by Example có thể đủ, nhưng Specification mang lại nhiều quyền kiểm soát và tính linh hoạt hơn.

### #304. Query hints trong JPA là gì?
**Mức độ:** `Mid-level`

Query hints là các chỉ thị được cung cấp cho provider JPA nhằm tác động đến việc thực thi truy vấn mà không thay đổi JPQL. Chúng cho phép cấu hình cache, timeout, fetch size hoặc read-only mode. Hints mang tính đặc thù theo provider: Hibernate có các hints riêng khác với EclipseLink. Sử dụng @QueryHints với Spring Data JPA hoặc query.setHint() với EntityManager. Hints là tùy chọn và bị bỏ qua nếu không được hỗ trợ.

### #305. Làm thế nào để bật read-only mode cho một truy vấn nhằm tối ưu hiệu năng?
**Mức độ:** `Mid-level`

Query hint org.hibernate.readOnly tải kết quả dưới dạng thực thể chỉ đọc, còn @Transactional(readOnly = true) khiến Spring đặt flush mode của Hibernate thành MANUAL cho giao dịch. Trong cả hai trường hợp, Hibernate bỏ qua dirty checking trên những gì nó đã tải, giúp giảm đáng kể khối lượng xử lý CPU khi đọc lượng dữ liệu lớn.

### #306. Với Hibernate 6 trở lên, điều gì xảy ra với các thực thể cha trùng lặp khi một truy vấn JPQL dùng JOIN FETCH trên một collection mà không có DISTINCT?
**Mức độ:** `Mid-level`

Kể từ Hibernate 6, các thực thể cha trùng lặp sinh ra bởi một fetch join trên collection luôn được Hibernate lọc bỏ, nên không còn cần DISTINCT cho mục đích đó nữa. Khi DISTINCT được viết trong JPQL, nó được truyền xuống SQL. Ở Hibernate 5, cùng truy vấn đó trả về mỗi thực thể cha một lần cho mỗi hàng con.
