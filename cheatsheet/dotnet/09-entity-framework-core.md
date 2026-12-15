# 09. Entity Framework Core

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#163** (`Mid-level`) — DbContext trong Entity Framework Core là gì?
- **#164** (`Mid-level`) — Vai trò của DbSet<T> trong Entity Framework Core là gì?
- **#165** (`Mid-level`) — Sự khác biệt giữa Add và AddRange trong Entity Framework Core là gì?
- **#166** (`Mid-level`) — Phương thức SaveChanges trong Entity Framework Core làm gì?
- **#167** (`Mid-level`) — Khi nào nên sử dụng ChangeTracker trong Entity Framework Core?
- **#168** (`Mid-level`) — Mục đích của phương thức OnModelCreating trong một DbContext là gì?
- **#169** (`Mid-level`) — Làm thế nào để cấu hình chuỗi kết nối của một DbContext trong ASP.NET Core?
- **#170** (`Mid-level`) — Hai lệnh chính để quản lý migrations EF Core là gì?
- **#171** (`Mid-level`) — Làm thế nào để thực hiện một truy vấn cơ bản với bộ lọc bằng LINQ to Entities?
- **#172** (`Mid-level`) — Mục đích của phương thức Include trong Entity Framework Core là gì?
- **#173** (`Mid-level`) — Sự khác biệt giữa Include và ThenInclude trong EF Core là gì?
- **#174** (`Mid-level`) — Sự khác biệt giữa FirstOrDefault và SingleOrDefault trong EF Core là gì?
- **#175** (`Mid-level`) — Trong trường hợp nào nên sử dụng AsNoTracking để tối ưu hóa hiệu năng?
- **#176** (`Mid-level`) — Khi nào nên sử dụng AsSplitQuery thay vì một truy vấn đơn trong EF Core?
- **#177** (`Mid-level`) — Khi nào một truy vấn LINQ được thực thi đối với cơ sở dữ liệu?
- **#178** (`Mid-level`) — Làm thế nào để cấu hình mối quan hệ One-to-Many trong EF Core?
- **#179** (`Mid-level`) — Làm thế nào để cấu hình mối quan hệ Many-to-Many trong EF Core 5+?
- **#180** (`Mid-level`) — Navigation property trong Entity Framework Core là gì?
- **#181** (`Mid-level`) — Hành vi cascade delete mặc định trong EF Core là gì?
- **#182** (`Mid-level`) — Sự khác biệt giữa foreign key tường minh và ngầm định trong EF Core là gì?
- **#183** (`Mid-level`) — Cách tiếp cận tốt nhất để quản lý migrations EF Core trong môi trường production là gì?
- **#184** (`Mid-level`) — Làm thế nào để hoàn tác migration cuối cùng chưa được áp dụng trong EF Core?
- **#185** (`Mid-level`) — Làm thế nào để cấu hình dữ liệu seed với migrations EF Core?
- **#186** (`Mid-level`) — Nên sử dụng service lifetime nào cho DbContext trong ASP.NET Core?
- **#187** (`Mid-level`) — Vấn đề N+1 queries là gì và làm thế nào để giải quyết nó trong EF Core?

---

## Câu hỏi & Câu trả lời nhanh

### #163. DbContext trong Entity Framework Core là gì?
**Mức độ:** `Mid-level`

DbContext là lớp trung tâm trong Entity Framework Core, đại diện cho một phiên làm việc với cơ sở dữ liệu. Nó cho phép cấu hình model, thực hiện các truy vấn LINQ trên các thực thể và lưu các thay đổi thông qua SaveChanges. Mỗi instance DbContext duy trì một bộ nhớ đệm thực thể và change tracking để tối ưu hóa các thao tác lưu trữ.

### #164. Vai trò của DbSet<T> trong Entity Framework Core là gì?
**Mức độ:** `Mid-level`

DbSet<T> đại diện cho một tập hợp các thực thể thuộc một kiểu cụ thể trong ngữ cảnh cơ sở dữ liệu. Nó cung cấp các thao tác CRUD (Create, Read, Update, Delete) và đóng vai trò là điểm truy cập cho các truy vấn LINQ. Mỗi DbSet thường tương ứng với một bảng trong cơ sở dữ liệu và cho phép thêm, xóa hoặc truy vấn các thực thể thuộc kiểu đó.

### #165. Sự khác biệt giữa Add và AddRange trong Entity Framework Core là gì?
**Mức độ:** `Mid-level`

Add thêm một thực thể duy nhất vào ngữ cảnh trong khi AddRange thêm nhiều thực thể trong một thao tác duy nhất. Vì lý do hiệu suất, nên dùng AddRange khi thêm nhiều thực thể vì nó giảm số lượng thao tác phát hiện thay đổi. Cả hai phương thức đều đánh dấu các thực thể với trạng thái Added cho đến khi SaveChanges được gọi.

### #166. Phương thức SaveChanges trong Entity Framework Core làm gì?
**Mức độ:** `Mid-level`

SaveChanges lưu tất cả các thay đổi đang chờ xử lý vào cơ sở dữ liệu trong một transaction. Nó phát hiện các thực thể được thêm, sửa đổi hoặc xóa trong ngữ cảnh và tạo ra các lệnh SQL phù hợp. Phương thức trả về số lượng thực thể bị ảnh hưởng. Đối với các thao tác bất đồng bộ, nên dùng SaveChangesAsync với CancellationToken.

### #167. Khi nào nên sử dụng ChangeTracker trong Entity Framework Core?
**Mức độ:** `Mid-level`

ChangeTracker cho phép kiểm tra và sửa đổi trạng thái của các thực thể được DbContext theo dõi. Nó hữu ích để chẩn đoán thực thể nào sẽ được lưu, kiểm tra các thuộc tính đã sửa đổi hoặc thay đổi trạng thái của thực thể theo cách thủ công. Nó cũng có thể được dùng để triển khai kiểm toán tự động bằng cách chặn các thay đổi trước SaveChanges.

### #168. Mục đích của phương thức OnModelCreating trong một DbContext là gì?
**Mức độ:** `Mid-level`

OnModelCreating là phương thức cấu hình model chính trong EF Core sử dụng Fluent API. Nó cho phép định nghĩa ánh xạ thực thể-bảng, các quan hệ, các ràng buộc, các chỉ mục và các giá trị mặc định. Phương thức này được gọi một lần trong quá trình tạo model và cho phép cấu hình chi tiết bổ sung hoặc ghi đè các quy ước và thuộc tính.

### #169. Làm thế nào để cấu hình chuỗi kết nối của một DbContext trong ASP.NET Core?
**Mức độ:** `Mid-level`

Chuỗi kết nối thường được lưu trong appsettings.json và được inject thông qua AddDbContext trong Program.cs. Phương thức này nhận một delegate DbContextOptionsBuilder cho phép chỉ định provider (UseSqlServer, UseNpgsql) và chuỗi kết nối được lấy từ IConfiguration. Điều này đảm bảo cấu hình được tách ra bên ngoài và an toàn.

### #170. Hai lệnh chính để quản lý migrations EF Core là gì?
**Mức độ:** `Mid-level`

Add-Migration tạo một migration mới dựa trên sự khác biệt giữa model hiện tại và migration cuối cùng. Update-Database áp dụng các migrations đang chờ vào cơ sở dữ liệu. Các lệnh này có sẵn thông qua Package Manager Console hoặc dotnet ef CLI. Việc xem lại mã được tạo ra trước khi áp dụng migrations vào production là rất quan trọng.

### #171. Làm thế nào để thực hiện một truy vấn cơ bản với bộ lọc bằng LINQ to Entities?
**Mức độ:** `Mid-level`

LINQ to Entities cho phép viết các truy vấn có kiểu trên DbSets bằng cú pháp LINQ. Phương thức Where lọc các thực thể dựa trên một predicate, Select chiếu kết quả và OrderBy sắp xếp. Các thao tác này được EF Core dịch sang SQL. Việc thực thi được hoãn lại cho đến khi materialize thông qua ToList, FirstOrDefault hoặc một vòng lặp.

### #172. Mục đích của phương thức Include trong Entity Framework Core là gì?
**Mức độ:** `Mid-level`

Include cho phép eager loading các thực thể liên quan trong một truy vấn duy nhất. Không có Include, các thuộc tính điều hướng vẫn null hoặc không được tải. Phương thức này tạo ra một SQL join để truy xuất dữ liệu liên quan cùng với thực thể chính, do đó tránh các truy vấn bổ sung khi truy cập các quan hệ.

### #173. Sự khác biệt giữa Include và ThenInclude trong EF Core là gì?
**Mức độ:** `Mid-level`

Include tải một thuộc tính điều hướng trực tiếp của thực thể chính. ThenInclude cho phép tải các thuộc tính điều hướng của các thực thể đã được include, cho phép tải sâu. Ví dụ, Include(o => o.Items).ThenInclude(i => i.Product) tải các Items của một đơn hàng rồi tải Product của mỗi Item.

### #174. Sự khác biệt giữa FirstOrDefault và SingleOrDefault trong EF Core là gì?
**Mức độ:** `Mid-level`

FirstOrDefault trả về phần tử khớp đầu tiên hoặc giá trị mặc định nếu không có kết quả. SingleOrDefault trả về phần tử khớp duy nhất hoặc giá trị mặc định, nhưng ném ra một exception nếu có nhiều phần tử khớp. Sử dụng SingleOrDefault khi mong đợi chính xác không hoặc một kết quả, và FirstOrDefault khi chỉ muốn phần tử đầu tiên trong số nhiều phần tử.

### #175. Trong trường hợp nào nên sử dụng AsNoTracking để tối ưu hóa hiệu năng?
**Mức độ:** `Mid-level`

AsNoTracking được khuyến nghị cho các truy vấn chỉ đọc khi không có kế hoạch sửa đổi thực thể. Không có change tracking, EF Core không duy trì các bản sao thực thể trong bộ nhớ, giảm tiêu thụ bộ nhớ và tăng tốc truy vấn. Điều này đặc biệt hữu ích cho các màn hình hiển thị, báo cáo hoặc các API chỉ đọc.

### #176. Khi nào nên sử dụng AsSplitQuery thay vì một truy vấn đơn trong EF Core?
**Mức độ:** `Mid-level`

AsSplitQuery chia một truy vấn có nhiều Include thành nhiều truy vấn SQL riêng biệt thay vì một truy vấn với joins. Điều này tránh việc bùng nổ Descartes của dữ liệu khi tải nhiều collection liên quan. Sử dụng khi nhiều joins tạo ra quá nhiều dữ liệu trùng lặp, đánh đổi bằng các truy vấn bổ sung tới cơ sở dữ liệu.

### #177. Khi nào một truy vấn LINQ được thực thi đối với cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Truy vấn LINQ sử dụng thực thi trì hoãn (deferred execution): chúng chỉ được thực thi trong quá trình materialization. Điều này xảy ra với ToList, ToArray, First, Single, Count, hoặc khi lặp với foreach. Cách tiếp cận này cho phép soạn truy vấn dần dần trước khi thực thi, tối ưu hóa các lần truy cập cơ sở dữ liệu.

### #178. Làm thế nào để cấu hình mối quan hệ One-to-Many trong EF Core?
**Mức độ:** `Mid-level`

Mối quan hệ One-to-Many được cấu hình thông qua các navigation property: một collection ở phía Many và một reference ở phía One. EF Core tự động phát hiện mối quan hệ theo quy ước (convention). Để cấu hình tường minh, sử dụng HasMany và WithOne trong OnModelCreating cho phép chỉ định foreign key và hành vi cascade delete.

### #179. Làm thế nào để cấu hình mối quan hệ Many-to-Many trong EF Core 5+?
**Mức độ:** `Mid-level`

Kể từ EF Core 5, các mối quan hệ Many-to-Many có thể được cấu hình đơn giản với các navigation collection ở cả hai phía. EF Core tự động tạo một bảng join ẩn. Để có bảng join với các thuộc tính bổ sung, hãy tạo một thực thể trung gian tường minh và cấu hình hai mối quan hệ One-to-Many tới thực thể đó.

### #180. Navigation property trong Entity Framework Core là gì?
**Mức độ:** `Mid-level`

Navigation property là một property trên một thực thể tham chiếu đến một hoặc nhiều thực thể liên quan. Nó cho phép điều hướng giữa các thực thể mà không cần thao tác trực tiếp với foreign key. Navigation property có thể là reference (mối quan hệ One) hoặc collection (mối quan hệ Many), và tạo điều kiện thuận lợi cho việc tải và duyệt object graph.

### #181. Hành vi cascade delete mặc định trong EF Core là gì?
**Mức độ:** `Mid-level`

Theo mặc định, EF Core cấu hình các mối quan hệ bắt buộc (non-nullable) với DeleteBehavior.Cascade, làm xóa các thực thể phụ thuộc khi thực thể chính bị xóa. Đối với các mối quan hệ tùy chọn (nullable), hành vi mặc định là ClientSetNull, đặt foreign key thành null. Các hành vi này có thể được tùy chỉnh thông qua OnDelete trong cấu hình Fluent.

### #182. Sự khác biệt giữa foreign key tường minh và ngầm định trong EF Core là gì?
**Mức độ:** `Mid-level`

Foreign key tường minh là một property được khai báo trong thực thể (ví dụ: CategoryId), trong khi key ngầm định được EF Core tự động tạo dưới dạng shadow property mà không xuất hiện trong class model. Các key tường minh cho phép đặt giá trị trực tiếp mà không cần tải thực thể liên quan, điều này hữu ích cho hiệu năng và các thao tác chèn dữ liệu.

### #183. Cách tiếp cận tốt nhất để quản lý migrations EF Core trong môi trường production là gì?
**Mức độ:** `Mid-level`

Trong production, hãy tạo các script SQL bằng dotnet ef migrations script thay vì áp dụng migrations tự động. Điều này cho phép xem xét các thay đổi, tích hợp chúng vào quy trình triển khai được kiểm soát và duy trì lịch sử có thể kiểm toán. Tránh Database.Migrate khi khởi động ứng dụng trong production để ngăn các vấn đề về đồng thời.

### #184. Làm thế nào để hoàn tác migration cuối cùng chưa được áp dụng trong EF Core?
**Mức độ:** `Mid-level`

Lệnh Remove-Migration (hoặc dotnet ef migrations remove) xóa migration cuối cùng nếu nó chưa được áp dụng vào cơ sở dữ liệu. Nếu migration đã được áp dụng, trước tiên phải hoàn nguyên nó bằng Update-Database về một migration trước đó trước khi có thể xóa. Cách tiếp cận này duy trì tính nhất quán giữa mã và cơ sở dữ liệu.

### #185. Làm thế nào để cấu hình dữ liệu seed với migrations EF Core?
**Mức độ:** `Mid-level`

Dữ liệu seed được cấu hình bằng HasData trong OnModelCreating. EF Core tự động tạo các câu lệnh INSERT trong migrations. Các entity phải có giá trị primary key rõ ràng. Cách tiếp cận này lý tưởng cho dữ liệu tham chiếu tĩnh. Đối với dữ liệu động, nên sử dụng dịch vụ khởi tạo khi khởi động.

### #186. Nên sử dụng service lifetime nào cho DbContext trong ASP.NET Core?
**Mức độ:** `Mid-level`

lifetime được khuyến nghị cho DbContext là Scoped, tạo một instance cho mỗi yêu cầu HTTP. Điều này đảm bảo tất cả các thao tác trong một yêu cầu chia sẻ cùng một context và các entity được theo dõi của nó. Tránh Singleton vì DbContext không thread-safe, và Transient vì nó tạo nhiều instance làm mất change tracking giữa các thao tác.

### #187. Vấn đề N+1 queries là gì và làm thế nào để giải quyết nó trong EF Core?
**Mức độ:** `Mid-level`

Vấn đề N+1 xảy ra khi tải một entity rồi tải các quan hệ của nó trong một vòng lặp, tạo ra một truy vấn cho entity chính cộng với N truy vấn cho mỗi quan hệ. Giải pháp là sử dụng Include cho eager loading, tải tất cả dữ liệu trong một hoặc vài truy vấn. AsSplitQuery cũng có thể giúp bằng cách chia nhỏ một cách thông minh các tải phức tạp.
