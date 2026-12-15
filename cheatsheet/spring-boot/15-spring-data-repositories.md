# 15. Spring Data Repositories

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#307** (`Mid-level`) — Sự khác biệt chính giữa JpaRepository và CrudRepository là gì?
- **#308** (`Mid-level`) — Vai trò của PagingAndSortingRepository trong hệ thống phân cấp repository là gì?
- **#309** (`Mid-level`) — Kể từ Spring Data 3.0, CrudRepository và PagingAndSortingRepository liên quan với nhau như thế nào?
- **#310** (`Mid-level`) — Phương thức JpaRepository nào cho phép đồng bộ hóa ngay lập tức các thay đổi với cơ sở dữ liệu?
- **#311** (`Mid-level`) — Trong trường hợp nào nên ưu tiên CrudRepository hơn JpaRepository?
- **#312** (`Mid-level`) — Cơ chế suy ra truy vấn (query derivation) trong Spring Data JPA hoạt động như thế nào?
- **#313** (`Mid-level`) — Phương thức findByNameAndAge được chuyển thành truy vấn SQL như thế nào?
- **#314** (`Mid-level`) — Phương thức findByAgeLessThan tạo ra toán tử SQL nào?
- **#315** (`Mid-level`) — Phương thức findByEmailContaining hoạt động như thế nào?
- **#316** (`Mid-level`) — Hạn chế chính của việc suy diễn truy vấn theo tên phương thức là gì?
- **#317** (`Mid-level`) — Cách sử dụng Pageable để phân trang kết quả truy vấn?
- **#318** (`Mid-level`) — Sự khác biệt giữa Page và Slice trong Spring Data JPA là gì?
- **#319** (`Mid-level`) — Một closed projection dựa trên interface mang lại gì trong repository Spring Data JPA?
- **#320** (`Mid-level`) — Làm thế nào để sắp xếp theo lastname tăng dần, rồi theo firstname giảm dần?
- **#321** (`Mid-level`) — Phương thức nào của Page trả về tổng số phần tử trên tất cả các trang?
- **#322** (`Mid-level`) — Vai trò của @Modifying trong một phương thức repository là gì?
- **#323** (`Mid-level`) — Tại sao một phương thức truy vấn @Modifying phải chạy bên trong một transaction?
- **#324** (`Mid-level`) — Mục đích của clearAutomatically trong @Modifying là gì?
- **#325** (`Mid-level`) — Sự khác biệt giữa delete() của JpaRepository và một truy vấn DELETE với @Modifying là gì?
- **#326** (`Mid-level`) — Làm thế nào để thêm một phương thức repository mà phần triển khai cần dùng trực tiếp EntityManager?
- **#327** (`Mid-level`) — Specifications được dùng để làm gì trong Spring Data JPA?
- **#328** (`Mid-level`) — Làm thế nào để bật việc sử dụng Specifications trong một repository?
- **#329** (`Mid-level`) — Lợi thế chính của Query by Example (QBE) là gì?
- **#330** (`Mid-level`) — @CreatedDate và @LastModifiedDate được dùng để làm gì trong Spring Data JPA?
- **#331** (`Mid-level`) — @EntityGraph(attributePaths = "orders") trên một phương thức repository có tác dụng gì?

---

## Câu hỏi & Câu trả lời nhanh

### #307. Sự khác biệt chính giữa JpaRepository và CrudRepository là gì?
**Mức độ:** `Mid-level`

JpaRepository xây dựng trên các contract CRUD, phân trang và sắp xếp chung, đồng thời bổ sung các phương thức đặc thù của JPA như flush(), saveAndFlush(), deleteAllInBatch() và getReferenceById(). CrudRepository chỉ cung cấp CRUD chung mà mọi store của Spring Data đều có, nên nó không biết gì về persistence context.

### #308. Vai trò của PagingAndSortingRepository trong hệ thống phân cấp repository là gì?
**Mức độ:** `Mid-level`

PagingAndSortingRepository khai báo findAll(Pageable), trả về một Page kèm metadata phân trang, và findAll(Sort), trả về toàn bộ kết quả theo thứ tự được yêu cầu. JpaRepository gộp các phương thức này cùng với CRUD và query by example, nên phần lớn repository JPA có được phân trang và sắp xếp chỉ bằng cách kế thừa nó.

### #309. Kể từ Spring Data 3.0, CrudRepository và PagingAndSortingRepository liên quan với nhau như thế nào?
**Mức độ:** `Mid-level`

Spring Data 3.0 đã tách hệ thống phân cấp: PagingAndSortingRepository giờ kế thừa Repository chứ không còn kế thừa CrudRepository, và các biến thể List (ListCrudRepository, ListPagingAndSortingRepository) trả về List thay vì Iterable. JpaRepository kế thừa cả hai biến thể List cùng với QueryByExampleExecutor. Chuỗi phân cấp đơn lẻ cũ là thứ mà các tutorial Spring Data 2.x vẫn còn trình bày.

### #310. Phương thức JpaRepository nào cho phép đồng bộ hóa ngay lập tức các thay đổi với cơ sở dữ liệu?
**Mức độ:** `Mid-level`

flush() đồng bộ hóa ngay lập tức persistence context với cơ sở dữ liệu, buộc các truy vấn SQL đang chờ phải thực thi. Điều này khác với save(), vốn có thể trì hoãn việc thực thi cho đến khi transaction được commit. saveAndFlush() kết hợp save() và flush() để lưu và đồng bộ hóa trong một thao tác. Hữu ích để kiểm tra các ràng buộc của cơ sở dữ liệu trước khi commit.

### #311. Trong trường hợp nào nên ưu tiên CrudRepository hơn JpaRepository?
**Mức độ:** `Mid-level`

CrudRepository được ưu tiên cho một repository tối giản chỉ cần các thao tác CRUD cơ bản, không có phân trang hoặc các tính năng JPA nâng cao. Điều này giảm bề mặt API được phơi bày và tránh các phụ thuộc không cần thiết. Tuy nhiên, trong thực tế JpaRepository thường được khuyến nghị vì nó mang lại nhiều linh hoạt hơn mà không tốn kém đáng kể. CrudRepository phù hợp với các module không dùng JPA hoặc nhu cầu rất đơn giản.

### #312. Cơ chế suy ra truy vấn (query derivation) trong Spring Data JPA hoạt động như thế nào?
**Mức độ:** `Mid-level`

Spring Data phân tích tên phương thức: một tiền tố như findBy, countBy hoặc deleteBy, sau đó là các tên thuộc tính được nối bằng các từ khóa như And, Or, LessThan hoặc Like. Từ đó nó xây dựng một truy vấn JPQL, rồi JPA provider chuyển truy vấn này thành SQL, nên các thao tác tra cứu đơn giản hoàn toàn không cần viết truy vấn thủ công.

### #313. Phương thức findByNameAndAge được chuyển thành truy vấn SQL như thế nào?
**Mức độ:** `Mid-level`

findByNameAndAge được chuyển thành SELECT * FROM entity WHERE name = ? AND age = ? bằng cách phân tích tên phương thức. Spring Data nhận diện 'findBy' là tiền tố truy vấn, sau đó 'Name' và 'Age' là các tên thuộc tính được liên kết bởi 'And'. Các tham số của phương thức được ánh xạ theo thứ tự tới các placeholder. Cơ chế suy ra này cũng hỗ trợ Or, LessThan, GreaterThan, Like, Between để xây dựng các truy vấn phức tạp hơn.

### #314. Phương thức findByAgeLessThan tạo ra toán tử SQL nào?
**Mức độ:** `Mid-level`

findByAgeLessThan tạo ra WHERE age < ? bằng cách dịch 'LessThan' thành toán tử SQL nhỏ hơn nghiêm ngặt. Các từ khóa khác có sẵn bao gồm LessThanEqual (<=), GreaterThan (>), GreaterThanEqual (>=), Between (BETWEEN), In (IN), NotIn (NOT IN). Các toán tử này cho phép tạo các truy vấn so sánh phức tạp mà không cần viết JPQL thủ công.

### #315. Phương thức findByEmailContaining hoạt động như thế nào?
**Mức độ:** `Mid-level`

Containing bao giá trị được bind bằng ký tự đại diện ở hai đầu, tạo ra LIKE '%value%', nên bất kỳ chuỗi con nào cũng khớp. StartingWith thêm % vào cuối giá trị còn EndingWith thêm vào đầu, trong khi Like để người gọi tự cung cấp mẫu. Với ba từ khóa đầu, các ký tự đại diện nằm trong đối số sẽ được escape và được khớp theo nghĩa đen.

### #316. Hạn chế chính của việc suy diễn truy vấn theo tên phương thức là gì?
**Mức độ:** `Mid-level`

Hạn chế chính là độ phức tạp tối đa được hỗ trợ: các truy vấn có nhiều điều kiện, phép nối phức tạp hoặc logic nghiệp vụ cụ thể trở nên không thể diễn đạt bằng tên phương thức. Đối với những trường hợp này, hãy dùng @Query với JPQL/SQL, Specifications hoặc Query by Example. Tên cũng trở nên rất dài và khó đọc với quá nhiều điều kiện (ví dụ: findByNameAndAgeGreaterThanAndCityInAndActiveTrue).

### #317. Cách sử dụng Pageable để phân trang kết quả truy vấn?
**Mức độ:** `Mid-level`

Pageable được truyền vào dưới dạng tham số của phương thức repository để bật phân trang tự động. Tạo một Pageable bằng PageRequest.of(pageNumber, pageSize) hoặc PageRequest.of(pageNumber, pageSize, Sort.by(...)). Spring Data tự động tạo các mệnh đề SQL LIMIT/OFFSET. Phương thức trả về Page<T> hoặc Slice<T> chứa kết quả đã phân trang và siêu dữ liệu (tổng số, số trang).

### #318. Sự khác biệt giữa Page và Slice trong Spring Data JPA là gì?
**Mức độ:** `Mid-level`

Page thực thi thêm một truy vấn COUNT để biết tổng số phần tử và trang, cho phép hiển thị phân trang đầy đủ. Slice chỉ kiểm tra xem có trang tiếp theo hay không (hasNext()) mà không đếm tổng số, mang lại hiệu năng tốt hơn. Dùng Slice cho cuộn vô hạn hoặc các bảng lớn nơi việc đếm tốn kém. Page phù hợp cho phân trang cổ điển có số trang.

### #319. Một closed projection dựa trên interface mang lại gì trong repository Spring Data JPA?
**Mức độ:** `Mid-level`

Closed projection là một interface mà mọi getter đều khớp với thuộc tính của entity. Spring Data biết mọi thuộc tính nó cần, nên nó giới hạn phần select vào các thuộc tính đó, thường thông qua một truy vấn Tuple, và dùng một proxy để bọc từng kết quả. Với open projection dùng @Value, nó không thể tối ưu hóa và phải tải toàn bộ entity.

### #320. Làm thế nào để sắp xếp theo lastname tăng dần, rồi theo firstname giảm dần?
**Mức độ:** `Mid-level`

Sort.Order.asc và Sort.Order.desc cho mỗi thuộc tính một chiều sắp xếp riêng, và Sort.by giữ chúng theo đúng thứ tự đã truyền vào, nên lastname là khóa sắp xếp chính. Gọi descending() trên một Sort đã kết hợp sẽ đảo chiều mọi Order, còn đặt firstname lên trước thì nó trở thành khóa chính thay cho lastname.

### #321. Phương thức nào của Page trả về tổng số phần tử trên tất cả các trang?
**Mức độ:** `Mid-level`

getTotalElements() trả về tổng số phần tử trên tất cả các trang (kết quả của COUNT). Điều này khác với getContent() chỉ trả về các phần tử của trang hiện tại, getSize() trả về kích thước trang được cấu hình, và getTotalPages() trả về tổng số trang. Các siêu dữ liệu này cho phép hiển thị thông tin phân trang đầy đủ (ví dụ: 'Trang 1 trên 5 - 87 kết quả').

### #322. Vai trò của @Modifying trong một phương thức repository là gì?
**Mức độ:** `Mid-level`

@Modifying cho Spring Data biết rằng @Query là một câu UPDATE hoặc DELETE, nên nó thực thi truy vấn như một truy vấn cập nhật thông qua executeUpdate() thay vì getResultList(). Nếu không có annotation này, câu lệnh hàng loạt sẽ được thực thi như một truy vấn select và lời gọi thất bại lúc runtime. Annotation này chỉ có tác dụng trên các phương thức @Query.

### #323. Tại sao một phương thức truy vấn @Modifying phải chạy bên trong một transaction?
**Mức độ:** `Mid-level`

Khác với các phương thức CRUD được kế thừa, các phương thức truy vấn tự khai báo mặc định không nhận cấu hình transaction nào từ Spring Data. Một câu UPDATE hoặc DELETE hàng loạt chạy qua executeUpdate() cần một transaction đang hoạt động, vì vậy hãy đặt @Transactional lên phương thức hoặc gọi nó từ một service có transaction.

### #324. Mục đích của clearAutomatically trong @Modifying là gì?
**Mức độ:** `Mid-level`

clearAutomatically=true xóa persistence context (EntityManager.clear()) sau khi thực thi truy vấn sửa đổi. Điều này tránh các vấn đề đồng bộ giữa các entity trong bộ nhớ và cơ sở dữ liệu được sửa đổi trực tiếp bởi UPDATE/DELETE. Nếu không có clear, các entity đã được tải trước khi sửa đổi sẽ không phản ánh các thay đổi. Hữu ích cho các cập nhật hàng loạt bỏ qua cache của JPA.

### #325. Sự khác biệt giữa delete() của JpaRepository và một truy vấn DELETE với @Modifying là gì?
**Mức độ:** `Mid-level`

delete() trước tiên tải entity bằng SELECT rồi thực thi DELETE, xử lý các cascade và callback của JPA (@PreRemove, @PostRemove). Một truy vấn DELETE với @Modifying thực thi trực tiếp DELETE FROM mà không tải entity, mang lại hiệu năng tốt hơn cho việc xóa hàng loạt nhưng bỏ qua các cascade và callback. delete() an toàn hơn cho việc xóa đơn lẻ, còn @Modifying DELETE hiệu quả hơn cho các thao tác hàng loạt.

### #326. Làm thế nào để thêm một phương thức repository mà phần triển khai cần dùng trực tiếp EntityManager?
**Mức độ:** `Mid-level`

Spring Data ghép repository từ các fragment: nó phát hiện lớp được đặt tên theo fragment interface kèm hậu tố Impl, và lớp đó là một Spring bean thông thường nên có thể inject EntityManager. Một phương thức default trong interface không có field nào được inject, còn tham số của @Query chỉ dùng để bind giá trị cho truy vấn.

### #327. Specifications được dùng để làm gì trong Spring Data JPA?
**Mức độ:** `Mid-level`

Specifications cho phép xây dựng các truy vấn động theo cách lập trình với JPA Criteria API. Chúng có thể tái sử dụng, kết hợp được (and, or, not) và type-safe. Dùng JpaSpecificationExecutor để bật Specifications trong một repository. Lý tưởng cho các bộ lọc tìm kiếm phức tạp khi tiêu chí thay đổi theo ngữ cảnh, tránh phải tạo hàng chục phương thức findBy khác nhau.

### #328. Làm thế nào để bật việc sử dụng Specifications trong một repository?
**Mức độ:** `Mid-level`

Hỗ trợ Specification đến từ JpaSpecificationExecutor, vốn không được JpaRepository kế thừa, nên repository phải khai báo nó bên cạnh JpaRepository. Interface này thêm các phương thức findAll, findOne, count và exists nhận một Specification. QueryByExampleExecutor và QuerydslPredicateExecutor phục vụ các kiểu truy vấn khác.

### #329. Lợi thế chính của Query by Example (QBE) là gì?
**Mức độ:** `Mid-level`

Query by Example cho phép tạo các truy vấn động chỉ bằng cách cung cấp một đối tượng mẫu với các trường đã điền. Spring Data tự động tạo truy vấn WHERE dựa trên các giá trị non-null trong đối tượng mẫu. Rất đơn giản để dùng cho các bộ lọc tìm kiếm cơ bản mà không cần viết Specifications hay suy diễn truy vấn. Bị giới hạn ở phép bằng (=) và LIKE, không hỗ trợ các phép so sánh phức tạp (>, <, BETWEEN).

### #330. @CreatedDate và @LastModifiedDate được dùng để làm gì trong Spring Data JPA?
**Mức độ:** `Mid-level`

@CreatedDate và @LastModifiedDate là một phần của JPA auditing để tự động theo dõi ngày tạo và sửa đổi của entity. Yêu cầu @EnableJpaAuditing trên một lớp @Configuration và @EntityListeners(AuditingEntityListener.class) trên entity. Spring Data tự động điền các trường này khi save(). Hữu ích cho lịch sử và debugging. @CreatedBy và @LastModifiedBy cũng tồn tại để theo dõi người dùng.

### #331. @EntityGraph(attributePaths = "orders") trên một phương thức repository có tác dụng gì?
**Mức độ:** `Mid-level`

attributePaths tạo một entity graph ad hoc cho phương thức đó, mặc định được dùng như một FETCH graph, nên orders được tải eager cùng với kết quả thay vì ở lần truy cập đầu tiên. Ở mọi nơi khác, mapping vẫn là LAZY, đó là lý do cách này được ưu tiên hơn việc chuyển association sang EAGER.
