# 27. Database Integration

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#532** (`Senior`) — Sự khác biệt chính giữa SQLx và Diesel về việc kiểm tra query là gì?
- **#533** (`Senior`) — Trong SQLx, macro nào cho phép thực thi một query và tự động ánh xạ kết quả sang một struct Rust?
- **#534** (`Senior`) — Làm thế nào để cấu hình một connection pool với SQLx cho một ứng dụng PostgreSQL async?
- **#535** (`Senior`) — Trong Diesel, làm thế nào để định nghĩa một schema bảng nhằm kích hoạt các thao tác CRUD type-safe?
- **#536** (`Senior`) — Một struct phải triển khai trait Diesel nào để chèn dữ liệu vào một bảng?
- **#537** (`Senior`) — Làm thế nào để xử lý các transaction trong SQLx theo cách tiếp cận async?
- **#538** (`Senior`) — Lợi ích chính của việc kiểm tra query SQL tại compile-time trong SQLx là gì?
- **#539** (`Senior`) — Diesel xử lý các migration database như thế nào?
- **#540** (`Senior`) — Sự khác biệt giữa query! và query_as! trong SQLx là gì?
- **#541** (`Senior`) — Làm thế nào để xây dựng một query động với các bộ lọc tùy chọn trong Diesel?
- **#542** (`Senior`) — Vai trò của thư mục .sqlx trong một dự án sử dụng SQLx là gì?
- **#543** (`Senior`) — Làm thế nào để thực hiện một batch insert hiệu quả với SQLx?
- **#544** (`Senior`) — Diesel sử dụng cách tiếp cận nào cho các quan hệ giữa các bảng (one-to-many, many-to-many)?
- **#545** (`Senior`) — Làm thế nào để xử lý giá trị NULL trong SQLx khi ánh xạ sang các kiểu Rust?
- **#546** (`Senior`) — Vai trò của trait FromRow trong SQLx là gì?
- **#547** (`Senior`) — Làm thế nào để cấu hình connection pooling nhằm tối ưu hiệu năng trong một ứng dụng web Rust?
- **#548** (`Senior`) — Sự khác biệt giữa diesel::RunQueryDsl và diesel::LoadDsl là gì?
- **#549** (`Senior`) — Làm thế nào để triển khai một hệ thống retry cho các kết nối database với SQLx?
- **#550** (`Senior`) — Diesel xử lý các kiểu tùy chỉnh (custom types) cho việc ánh xạ với database như thế nào?
- **#551** (`Senior`) — Nên áp dụng chiến lược nào để kiểm thử mã sử dụng SQLx hoặc Diesel một cách cô lập?

---

## Câu hỏi & Câu trả lời nhanh

### #532. Sự khác biệt chính giữa SQLx và Diesel về việc kiểm tra query là gì?
**Mức độ:** `Senior`

SQLx thực hiện kiểm tra query tại compile-time bằng cách kết nối đến một database thực trong quá trình build. Diesel sử dụng một DSL (Domain-Specific Language) của Rust để xây dựng các query type-safe mà không cần kết nối database tại compile-time. Cả hai cách tiếp cận đều đảm bảo an toàn kiểu, nhưng SQLx cho phép viết raw SQL đã được kiểm tra, trong khi Diesel yêu cầu sử dụng API Rust của nó.

### #533. Trong SQLx, macro nào cho phép thực thi một query và tự động ánh xạ kết quả sang một struct Rust?
**Mức độ:** `Senior`

Macro query_as! của SQLx thực thi một query SQL và tự động ánh xạ kết quả sang một struct Rust được chỉ định. Macro này kiểm tra tại compile-time rằng các cột trả về khớp với các trường của struct, đảm bảo an toàn kiểu. Macro query! trả về một kiểu ẩn danh, trong khi query_scalar! được dùng để trích xuất một giá trị đơn.

### #534. Làm thế nào để cấu hình một connection pool với SQLx cho một ứng dụng PostgreSQL async?
**Mức độ:** `Senior`

SQLx sử dụng PgPoolOptions để cấu hình một connection pool PostgreSQL async. Phương thức max_connections xác định số kết nối tối đa, và connect tạo pool từ URL của database. Pool tự động quản lý việc lấy và giải phóng kết nối, đồng thời hỗ trợ timeout và retry có thể cấu hình.

### #535. Trong Diesel, làm thế nào để định nghĩa một schema bảng nhằm kích hoạt các thao tác CRUD type-safe?
**Mức độ:** `Senior`

Diesel sử dụng macro table! để định nghĩa schema của một bảng, thường nằm trong file schema.rs được tạo tự động bởi diesel print-schema. Macro này sinh ra các kiểu và phần triển khai cần thiết cho các query type-safe. Lệnh diesel migration run áp dụng các migration và cập nhật schema. Sau đó các cấu trúc dữ liệu có thể derive Queryable, Insertable và các trait Diesel khác.

### #536. Một struct phải triển khai trait Diesel nào để chèn dữ liệu vào một bảng?
**Mức độ:** `Senior`

Trait Insertable cho phép một struct Rust được chèn vào một bảng Diesel. Nó thường được derive bằng #[derive(Insertable)] và yêu cầu thuộc tính #[diesel(table_name = table_name)] để chỉ định bảng đích. Trait Queryable được dùng để đọc dữ liệu, AsChangeset cho các cập nhật, và Identifiable cho các thao tác yêu cầu khóa chính.

### #537. Làm thế nào để xử lý các transaction trong SQLx theo cách tiếp cận async?
**Mức độ:** `Senior`

SQLx cung cấp phương thức begin() trên một pool hoặc kết nối để bắt đầu một transaction async. Transaction sẽ tự động rollback nếu nó thoát khỏi scope mà không gọi commit(). Cách tiếp cận RAII này đảm bảo không có transaction nào còn mở khi xảy ra lỗi. Các thao tác trong transaction sử dụng tham chiếu mutable của transaction.

### #538. Lợi ích chính của việc kiểm tra query SQL tại compile-time trong SQLx là gì?
**Mức độ:** `Senior`

Việc kiểm tra tại compile-time của SQLx bắt được lỗi cú pháp SQL, tên cột không hợp lệ và sai lệch kiểu trước khi chương trình chạy. Điều này loại bỏ cả một loại bug mà nếu không sẽ chỉ được phát hiện trong production. Trình biên dịch cũng kiểm tra rằng các kiểu Rust khớp với các kiểu SQL được trả về.

### #539. Diesel xử lý các migration database như thế nào?
**Mức độ:** `Senior`

Diesel sử dụng một hệ thống migration với CLI diesel. Lệnh diesel migration generate tạo một thư mục chứa up.sql và down.sql. diesel migration run áp dụng các migration đang chờ và cập nhật schema.rs. diesel migration revert hoàn tác migration cuối cùng. Mỗi migration được đánh phiên bản bằng một timestamp để đảm bảo thứ tự thực thi.

### #540. Sự khác biệt giữa query! và query_as! trong SQLx là gì?
**Mức độ:** `Senior`

Macro query! trả về một kiểu ẩn danh được sinh tự động với các trường khớp với các cột SQL. Macro query_as! cho phép chỉ định một struct Rust hiện có để ánh xạ kết quả, mang lại nhiều kiểm soát hơn đối với kiểu trả về. Cả hai đều kiểm tra query tại compile-time, nhưng query_as! được ưa chuộng hơn cho các kiểu có thể tái sử dụng.

### #541. Làm thế nào để xây dựng một query động với các bộ lọc tùy chọn trong Diesel?
**Mức độ:** `Senior`

Diesel cho phép xây dựng query động bằng cách dùng into_boxed() để tạo một boxed query, sau đó thêm bộ lọc một cách có điều kiện bằng filter(). Cách tiếp cận idiomatic dùng if let hoặc match để thêm các mệnh đề WHERE dựa trên các tham số tùy chọn. Boxed query cho phép trả về các kiểu query khác nhau từ cùng một hàm.

### #542. Vai trò của thư mục .sqlx trong một dự án sử dụng SQLx là gì?
**Mức độ:** `Senior`

Thư mục .sqlx chứa metadata của các query SQL được cache bởi lệnh cargo sqlx prepare. Các file này cho phép kiểm tra query tại compile-time mà không cần kết nối database, điều thiết yếu cho các build CI/CD. Chế độ offline dùng các file này để xác thực kiểu và cú pháp của query.

### #543. Làm thế nào để thực hiện một batch insert hiệu quả với SQLx?
**Mức độ:** `Senior`

SQLx cho phép thực hiện batch insert hiệu quả bằng cách dùng QueryBuilder để xây dựng động một query INSERT với nhiều dòng VALUES. Cách tiếp cận này giảm số lần round-trip mạng so với các insert riêng lẻ. Với khối lượng rất lớn, nên chia dữ liệu thành các chunk để tránh giới hạn kích thước query.

### #544. Diesel sử dụng cách tiếp cận nào cho các quan hệ giữa các bảng (one-to-many, many-to-many)?
**Mức độ:** `Senior`

Diesel sử dụng trait BelongsTo và các association để mô hình hóa các quan hệ giữa các bảng. Macro belonging_to tải các entity liên quan. Đối với quan hệ many-to-many, cần một bảng join với hai quan hệ BelongsTo. Diesel không thực hiện lazy loading như các ORM truyền thống, mà ưu tiên các query tường minh vì hiệu năng.

### #545. Làm thế nào để xử lý giá trị NULL trong SQLx khi ánh xạ sang các kiểu Rust?
**Mức độ:** `Senior`

SQLx tự động ánh xạ các cột SQL nullable sang Option<T> trong Rust. Một cột có thể NULL phải tương ứng với một trường Option trong struct đích. Nếu một cột NOT NULL được ánh xạ sang Option, SQLx sẽ sinh ra lỗi biên dịch. Việc kiểm tra nullability này là một phần của quá trình xác thực tại compile-time.

### #546. Vai trò của trait FromRow trong SQLx là gì?
**Mức độ:** `Senior`

Trait FromRow chuyển một dòng kết quả SQL thành một struct Rust. Nó có thể được derive tự động bằng #[derive(FromRow)] cho việc ánh xạ đơn giản, hoặc triển khai thủ công cho các chuyển đổi phức tạp. Trait này được dùng bởi query_as! và các phương thức fetch để giải tuần tự hóa kết quả query.

### #547. Làm thế nào để cấu hình connection pooling nhằm tối ưu hiệu năng trong một ứng dụng web Rust?
**Mức độ:** `Senior`

Connection pooling nên được cấu hình với số kết nối phù hợp với khối lượng công việc. Một quy tắc phổ biến là pool_size = (core_count * 2) + disk_count. Các tham số quan trọng bao gồm max_connections, min_connections, max_lifetime, idle_timeout và acquire_timeout. Pool nên được chia sẻ qua Arc hoặc state của framework web để tránh tạo kết nối cho mỗi request.

### #548. Sự khác biệt giữa diesel::RunQueryDsl và diesel::LoadDsl là gì?
**Mức độ:** `Senior`

RunQueryDsl cung cấp các phương thức để thực thi các query làm thay đổi dữ liệu (execute cho INSERT/UPDATE/DELETE không trả về, get_result cho một kết quả đơn). LoadDsl cung cấp load để lấy nhiều kết quả và first để lấy kết quả đầu tiên. Các trait này được triển khai cho các kiểu query khác nhau dựa trên bản chất của chúng.

### #549. Làm thế nào để triển khai một hệ thống retry cho các kết nối database với SQLx?
**Mức độ:** `Senior`

Pool của SQLx hỗ trợ retry một cách native thông qua tùy chọn acquire_timeout và callback before_acquire. Đối với các chiến lược nâng cao hơn, kết hợp với các crate như backoff hoặc tokio-retry cho phép triển khai exponential backoff. Callback before_acquire có thể xác thực các kết nối trước khi sử dụng để phát hiện các kết nối đã chết.

### #550. Diesel xử lý các kiểu tùy chỉnh (custom types) cho việc ánh xạ với database như thế nào?
**Mức độ:** `Senior`

Diesel cho phép định nghĩa các kiểu tùy chỉnh bằng cách triển khai các trait ToSql và FromSql. Trait AsExpression cho phép sử dụng kiểu đó trong các biểu thức query. Đối với enum, Diesel cung cấp diesel_derives với các thuộc tính như #[diesel(sql_type = Text)]. Các kiểu tùy chỉnh cho phép ánh xạ các kiểu Rust phức tạp sang các biểu diễn SQL native.

### #551. Nên áp dụng chiến lược nào để kiểm thử mã sử dụng SQLx hoặc Diesel một cách cô lập?
**Mức độ:** `Senior`

Đối với kiểm thử tích hợp database, dùng một database test với các transaction rollback (mỗi test bắt đầu một transaction và được rollback khi test kết thúc). Đối với kiểm thử đơn vị, tạo các trait trừu tượng cho các thao tác database và mock các trait này. SQLx cũng hỗ trợ sqlx::test tạo các database tạm thời. Cách tiếp cận này đảm bảo sự cô lập giữa các test.
