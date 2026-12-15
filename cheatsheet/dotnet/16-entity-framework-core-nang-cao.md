# 16. Entity Framework Core nâng cao

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#306** (`Mid-level`) — Làm thế nào để thực thi một truy vấn raw SQL nhằm lấy các entity trong EF Core?
- **#307** (`Mid-level`) — Sự khác biệt giữa FromSqlRaw() và ExecuteSqlRaw() trong EF Core là gì?
- **#308** (`Mid-level`) — Làm thế nào để gọi một stored procedure trả về các entity trong EF Core?
- **#309** (`Mid-level`) — Vai trò của AsNoTracking() trong EF Core là gì?
- **#310** (`Mid-level`) — Khi nào nên sử dụng AsNoTrackingWithIdentityResolution() thay vì AsNoTracking()?
- **#311** (`Mid-level`) — Làm thế nào để bắt đầu một transaction thủ công trong EF Core?
- **#312** (`Mid-level`) — Hành vi mặc định của SaveChanges() đối với transaction là gì?
- **#313** (`Mid-level`) — Vấn đề cartesian explosion trong EF Core là gì?
- **#314** (`Mid-level`) — Làm thế nào để giải quyết vấn đề cartesian explosion trong EF Core?
- **#315** (`Mid-level`) — Nhược điểm tiềm ẩn của AsSplitQuery() là gì?
- **#316** (`Mid-level`) — Query tag được dùng để làm gì trong EF Core?
- **#317** (`Mid-level`) — Làm thế nào để dùng TagWith() để thêm một query tag trong EF Core?
- **#318** (`Mid-level`) — Interceptor trong EF Core là gì?
- **#319** (`Mid-level`) — Làm thế nào để triển khai một interceptor để thêm query hint một cách động trong EF Core?
- **#320** (`Mid-level`) — Sự khác biệt giữa eager loading với Include() và split query với AsSplitQuery() là gì?
- **#321** (`Mid-level`) — Làm thế nào để thực thi nhiều thao tác SaveChanges() trong một transaction duy nhất trong EF Core?
- **#322** (`Mid-level`) — Cách làm tốt nhất để vô hiệu hóa change tracking ở phạm vi toàn cục tại cấp DbContext là gì?
- **#323** (`Mid-level`) — Làm thế nào để tối ưu một truy vấn EF Core tải nhiều dữ liệu ở chế độ chỉ đọc?
- **#324** (`Mid-level`) — Mẫu compiled queries trong EF Core là gì và khi nào nên sử dụng nó?
- **#325** (`Mid-level`) — Làm thế nào để xử lý optimistic concurrency trong EF Core với một trường RowVersion?
- **#326** (`Mid-level`) — Global query filter trong EF Core là gì và trường hợp sử dụng chính của nó là gì?
- **#327** (`Mid-level`) — Làm thế nào để tạm thời tắt một global query filter cho một truy vấn cụ thể trong EF Core?
- **#328** (`Mid-level`) — Lợi ích của việc sử dụng ExecuteUpdate() và ExecuteDelete() trong EF Core thay vì tải rồi lưu là gì?
- **#329** (`Mid-level`) — Làm thế nào để tắt AutoDetectChangesEnabled nhằm cải thiện hiệu năng khi chèn hàng loạt trong EF Core?
- **#330** (`Mid-level`) — Chiến lược tốt nhất để xử lý các transaction phân tán trên nhiều DbContext trong EF Core là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #306. Làm thế nào để thực thi một truy vấn raw SQL nhằm lấy các entity trong EF Core?
**Mức độ:** `Mid-level`

Phương thức FromSql() hoặc FromSqlRaw() cho phép thực thi các truy vấn raw SQL trong khi trả về các entity được DbContext theo dõi. Điều này hữu ích trong các tình huống mà LINQ không thể biểu diễn truy vấn trực tiếp, chẳng hạn như gọi stored procedures hoặc các hàm trả về bảng. Kết quả sau đó có thể được kết hợp với LINQ để thêm bộ lọc hoặc bao gồm các quan hệ.

### #307. Sự khác biệt giữa FromSqlRaw() và ExecuteSqlRaw() trong EF Core là gì?
**Mức độ:** `Mid-level`

FromSqlRaw() được dùng để thực thi các truy vấn SELECT trả về các entity được theo dõi, cho phép kết hợp với LINQ. ExecuteSqlRaw() được dùng để thực thi các lệnh non-query (INSERT, UPDATE, DELETE) và trả về số hàng bị ảnh hưởng. FromSqlRaw() áp dụng cho một DbSet, trong khi ExecuteSqlRaw() áp dụng cho Database. Sự phân biệt này đảm bảo an toàn kiểu và tính nhất quán của mô hình.

### #308. Làm thế nào để gọi một stored procedure trả về các entity trong EF Core?
**Mức độ:** `Mid-level`

Sử dụng FromSqlRaw() hoặc Database.SqlQuery<T>() để gọi một stored procedure và ánh xạ kết quả sang các entity. Điều quan trọng là phải thêm AsEnumerable() sau lời gọi để ngăn EF Core cố gắng kết hợp trên kết quả của stored procedure, điều này sẽ gây ra lỗi cú pháp SQL. Các tham số có thể được truyền bằng cú pháp @p0, @p1 để ngăn chặn SQL injection.

### #309. Vai trò của AsNoTracking() trong EF Core là gì?
**Mức độ:** `Mid-level`

AsNoTracking() vô hiệu hóa change tracking cho một truy vấn, cải thiện hiệu năng chỉ đọc bằng cách tránh chi phí theo dõi thay đổi. Các entity được trả về không được thêm vào ChangeTracker, giảm mức sử dụng bộ nhớ và thời gian xử lý. Tối ưu hóa này lý tưởng cho các tình huống đọc hàng loạt hoặc các API chỉ đọc nơi các sửa đổi sẽ không bao giờ được lưu.

### #310. Khi nào nên sử dụng AsNoTrackingWithIdentityResolution() thay vì AsNoTracking()?
**Mức độ:** `Mid-level`

AsNoTrackingWithIdentityResolution() vô hiệu hóa tracking trong khi đảm bảo rằng các entity trùng lặp trong kết quả được biểu diễn bằng cùng một instance trong bộ nhớ, qua đó giải quyết vấn đề định danh. Điều này hữu ích khi kết quả chứa các quan hệ vòng hoặc các entity lặp lại, tránh tạo ra các instance riêng biệt cho cùng một entity. AsNoTracking() tiêu chuẩn có thể tạo nhiều instance cho cùng một entity chính, trong khi biến thể này duy trì tính duy nhất của tham chiếu.

### #311. Làm thế nào để bắt đầu một transaction thủ công trong EF Core?
**Mức độ:** `Mid-level`

Sử dụng Database.BeginTransaction() để bắt đầu một transaction thủ công, cho phép thực thi nhiều SaveChanges() trong cùng một transaction nguyên tử. Sau các thao tác, gọi Commit() để xác nhận hoặc Rollback() để hủy. Khối using đảm bảo transaction được giải phóng ngay cả khi xảy ra exception. Điều này rất cần thiết cho các thao tác phức tạp đòi hỏi kiểm soát transaction một cách rõ ràng.

### #312. Hành vi mặc định của SaveChanges() đối với transaction là gì?
**Mức độ:** `Mid-level`

SaveChanges() tự động bao tất cả các thay đổi trong một transaction ngầm định nếu không có transaction thủ công nào đang hoạt động. Nếu SaveChanges() thất bại, transaction sẽ được rollback và context được đặt lại để cho phép thử lại. Điều này đảm bảo tính nguyên tử của các thao tác: hoặc tất cả thay đổi được commit, hoặc không có thay đổi nào. Hành vi này ngăn chặn các trạng thái cơ sở dữ liệu không nhất quán mà không cần mã transaction tường minh.

### #313. Vấn đề cartesian explosion trong EF Core là gì?
**Mức độ:** `Mid-level`

Cartesian explosion xảy ra khi tải nhiều collection anh em (sibling) bằng Include(), tạo ra một tích Descartes trong SQL với nhiều JOIN ở cùng một cấp. Điều này nhân bản dữ liệu của thực thể chính cho mỗi tổ hợp các thực thể liên quan, làm tăng theo cấp số nhân lượng dữ liệu được truyền. Ví dụ, tải Blog cùng với Posts và Contributors tạo ra một hàng cho mỗi tổ hợp Post×Contributor, mặc dù Blog là duy nhất.

### #314. Làm thế nào để giải quyết vấn đề cartesian explosion trong EF Core?
**Mức độ:** `Mid-level`

Sử dụng AsSplitQuery() để chia truy vấn thành nhiều truy vấn SQL riêng biệt: một cho thực thể chính và một cho mỗi collection Include(). Điều này tránh nhiều JOIN ở cùng một cấp và loại bỏ sự trùng lặp dữ liệu. Mỗi collection được tải trong truy vấn riêng của nó, giảm đáng kể khối lượng dữ liệu được truyền trong khi vẫn duy trì eager loading. Giải pháp thay thế: sử dụng phép chiếu (projection) với Select() để chỉ tải dữ liệu cần thiết.

### #315. Nhược điểm tiềm ẩn của AsSplitQuery() là gì?
**Mức độ:** `Mid-level`

AsSplitQuery() có thể gây ra sự không nhất quán nếu dữ liệu bị thay đổi giữa các truy vấn SQL riêng biệt, vì không có transaction ngầm định bao trùm tất cả các truy vấn. Ngoài ra, nó làm tăng số lượng truy vấn đến cơ sở dữ liệu, điều này có thể ảnh hưởng đến hiệu năng nếu độ trễ mạng cao. Đối với dữ liệu quan trọng đòi hỏi tính nhất quán nghiêm ngặt, nên bao truy vấn trong một transaction thủ công bằng BeginTransaction().

### #316. Query tag được dùng để làm gì trong EF Core?
**Mức độ:** `Mid-level`

Query tag thêm các chú thích SQL vào các truy vấn được tạo thông qua TagWith(), giúp việc gỡ lỗi và phân tích hiệu năng trong log SQL trở nên dễ dàng. Chúng cho phép xác định nguồn gốc của truy vấn trong ứng dụng và có thể bị chặn bởi các interceptor để áp dụng các thay đổi động như query hint (OPTION ROBUST PLAN). Các tag xuất hiện trong các bản ghi vết của SQL Server Profiler và log ứng dụng, giúp liên kết truy vấn với mã nguồn.

### #317. Làm thế nào để dùng TagWith() để thêm một query tag trong EF Core?
**Mức độ:** `Mid-level`

Gọi TagWith() trên một truy vấn LINQ với một chú thích mô tả, chú thích này sẽ được chèn dưới dạng chú thích SQL trong truy vấn được tạo. Điều này cho phép dễ dàng xác định nguồn của truy vấn trong log và bản ghi vết SQL. Các tag có thể được phát hiện bởi interceptor để áp dụng các tối ưu hóa động như query hint. TagWith() có thể được nối chuỗi nhiều lần để thêm nhiều chú thích vào cùng một truy vấn.

### #318. Interceptor trong EF Core là gì?
**Mức độ:** `Mid-level`

Một interceptor cho phép chặn và sửa đổi hành vi của các thao tác EF Core như thực thi lệnh SQL, SaveChanges, hoặc tạo kết nối. Bằng cách kế thừa từ DbCommandInterceptor hoặc SaveChangesInterceptor, bạn có thể chèn logic tùy chỉnh trước/sau mỗi thao tác. Điều này hữu ích để thêm query hint, ghi log truy vấn, sửa đổi lệnh SQL một cách động, hoặc triển khai các mẫu như soft delete tự động.

### #319. Làm thế nào để triển khai một interceptor để thêm query hint một cách động trong EF Core?
**Mức độ:** `Mid-level`

Tạo một lớp kế thừa từ DbCommandInterceptor và ghi đè ReaderExecuting và ReaderExecutingAsync. Trong các phương thức này, kiểm tra xem CommandText có chứa một tag cụ thể hay không (qua TagWith), sau đó sửa đổi CommandText để thêm query hint SQL. Đăng ký interceptor trong OnConfiguring với optionsBuilder.AddInterceptors(new MyInterceptor()). Điều này cho phép chèn các tối ưu hóa SQL một cách động mà không cần sửa đổi các truy vấn LINQ.

### #320. Sự khác biệt giữa eager loading với Include() và split query với AsSplitQuery() là gì?
**Mức độ:** `Mid-level`

Include() không có AsSplitQuery() tải tất cả dữ liệu trong một truy vấn SQL duy nhất với các JOIN, có khả năng gây ra cartesian explosion đối với các collection cùng cấp. AsSplitQuery() chia việc tải thành nhiều truy vấn riêng biệt: một cho entity chính và một cho mỗi collection Include(), loại bỏ sự trùng lặp và tích Descartes. Cả hai đều là eager loading, nhưng AsSplitQuery() tối ưu hóa việc truyền dữ liệu với cái giá là nhiều truy vấn.

### #321. Làm thế nào để thực thi nhiều thao tác SaveChanges() trong một transaction duy nhất trong EF Core?
**Mức độ:** `Mid-level`

Sử dụng BeginTransaction() để tạo một transaction thủ công, sau đó gọi SaveChanges() nhiều lần trong phạm vi của transaction đó. Gọi Commit() ở cuối để xác nhận tất cả thay đổi hoặc Rollback() khi có lỗi. Khối using đảm bảo việc giải phóng transaction. Điều này cho phép gom nhiều đơn vị công việc nguyên tử vào một transaction duy nhất nhằm đảm bảo tính nhất quán, hữu ích cho các quy trình phức tạp có bước xác thực trung gian.

### #322. Cách làm tốt nhất để vô hiệu hóa change tracking ở phạm vi toàn cục tại cấp DbContext là gì?
**Mức độ:** `Mid-level`

Cấu hình ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking trong constructor của DbContext hoặc trong OnConfiguring. Điều này vô hiệu hóa tracking theo mặc định cho mọi truy vấn, tối ưu hiệu năng cho các kịch bản chỉ đọc. Các truy vấn riêng lẻ vẫn có thể bật tracking bằng AsTracking(). Cách tiếp cận này lý tưởng cho các API chỉ đọc hoặc dịch vụ báo cáo nơi các thay đổi không bao giờ được lưu.

### #323. Làm thế nào để tối ưu một truy vấn EF Core tải nhiều dữ liệu ở chế độ chỉ đọc?
**Mức độ:** `Mid-level`

Kết hợp AsNoTracking() để vô hiệu hóa change tracking, Select() để chỉ chiếu các cột cần thiết thay vì tải tất cả thuộc tính, và AsSplitQuery() nếu có nhiều collection được include để tránh cartesian explosion. Sự kết hợp này giảm đáng kể mức sử dụng bộ nhớ, thời gian xử lý và khối lượng dữ liệu được truyền. Đối với các tập dữ liệu rất lớn, hãy thêm AsAsyncEnumerable() với streaming để tránh tải tất cả vào bộ nhớ.

### #324. Mẫu compiled queries trong EF Core là gì và khi nào nên sử dụng nó?
**Mức độ:** `Mid-level`

EF.CompileQuery() hoặc EF.CompileAsyncQuery() biên dịch trước một truy vấn LINQ thành một delegate có thể tái sử dụng, tránh chi phí biên dịch lặp lại cho các truy vấn được thực thi thường xuyên. Truy vấn đã biên dịch được lưu dưới dạng Func<> hoặc Expression<> và có thể tái sử dụng với các tham số khác nhau. Điều này cải thiện hiệu năng cho các truy vấn quan trọng được thực thi hàng nghìn lần, giảm thời gian phân tích cú pháp và tạo SQL. Lý tưởng cho các API tần suất cao.

### #325. Làm thế nào để xử lý optimistic concurrency trong EF Core với một trường RowVersion?
**Mức độ:** `Mid-level`

Cấu hình một thuộc tính byte[] với thuộc tính [Timestamp] hoặc IsRowVersion() trong OnModelCreating. SQL Server tự động tạo một giá trị duy nhất mỗi khi có sửa đổi. Trong quá trình SaveChanges(), EF Core thêm một mệnh đề WHERE với RowVersion ban đầu. Nếu một transaction khác đã sửa đổi hàng đó, mệnh đề WHERE thất bại và DbUpdateConcurrencyException được ném ra, cho phép xử lý xung đột bằng cách đọc lại dữ liệu hoặc hợp nhất các sửa đổi.

### #326. Global query filter trong EF Core là gì và trường hợp sử dụng chính của nó là gì?
**Mức độ:** `Mid-level`

Global query filter là một biểu thức điều kiện LINQ được tự động áp dụng cho mọi truy vấn của một thực thể thông qua HasQueryFilter() trong OnModelCreating. Trường hợp sử dụng chính là soft delete: tự động lọc các thực thể có IsDeleted = true mà không cần thêm Where() ở khắp nơi. Các ứng dụng khác: multi-tenancy (lọc theo TenantId), dữ liệu lưu trữ, phân quyền. Các bộ lọc có thể được tắt tạm thời bằng IgnoreQueryFilters() để truy cập dữ liệu đã bị lọc.

### #327. Làm thế nào để tạm thời tắt một global query filter cho một truy vấn cụ thể trong EF Core?
**Mức độ:** `Mid-level`

Sử dụng IgnoreQueryFilters() trên truy vấn LINQ để tắt tất cả các global query filter được cấu hình qua HasQueryFilter(). Điều này cho phép truy cập dữ liệu thường bị lọc, như các thực thể soft-deleted hoặc dữ liệu multi-tenant của các khách hàng khác. Hữu ích cho các thao tác quản trị, kiểm toán hoặc khôi phục dữ liệu đã xóa. Việc tắt chỉ áp dụng cho truy vấn cụ thể, không ảnh hưởng đến các truy vấn khác của context.

### #328. Lợi ích của việc sử dụng ExecuteUpdate() và ExecuteDelete() trong EF Core thay vì tải rồi lưu là gì?
**Mức độ:** `Mid-level`

ExecuteUpdate() và ExecuteDelete() tạo ra các lệnh SQL UPDATE/DELETE trực tiếp mà không cần tải các thực thể vào bộ nhớ hay theo dõi thay đổi, cải thiện đáng kể hiệu năng cho các thao tác hàng loạt. Thay vì SELECT + UPDATE cho từng thực thể, một lệnh SQL duy nhất sửa đổi trực tiếp các hàng tương ứng. Lưu ý: các thao tác này không kích hoạt interceptor SaveChanges hay global query filter, và không tạo transaction ngầm định.

### #329. Làm thế nào để tắt AutoDetectChangesEnabled nhằm cải thiện hiệu năng khi chèn hàng loạt trong EF Core?
**Mức độ:** `Mid-level`

Tạm thời tắt ChangeTracker.AutoDetectChangesEnabled = false trong một khối try-finally trước vòng lặp thêm hàng loạt, rồi bật lại trong finally. Điều này tránh việc tự động phát hiện thay đổi ở mỗi lần Add(), giảm đáng kể overhead cho hàng nghìn thực thể. Gọi DetectChanges() thủ công trước SaveChanges() nếu cần. Tối ưu hóa này có thể giảm 90% thời gian chèn cho các bulk operations với hơn 1000 thực thể.

### #330. Chiến lược tốt nhất để xử lý các transaction phân tán trên nhiều DbContext trong EF Core là gì?
**Mức độ:** `Mid-level`

Sử dụng Database.BeginTransaction() trên DbContext đầu tiên, rồi gọi Database.UseTransaction(transaction) trên các DbContext khác để chia sẻ cùng một transaction nền tảng. Điều này đảm bảo tính nguyên tử của các thao tác trên nhiều context với một Commit/Rollback duy nhất. Phương án thay thế: dùng TransactionScope cho các transaction phân tán trên nhiều cơ sở dữ liệu, nhưng cách này yêu cầu MSDTC và có thể ảnh hưởng đến hiệu năng. Đối với microservices, ưu tiên mẫu Saga thay vì transaction phân tán.
