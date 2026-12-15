# 10. Room Database

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#247** (`Mid-level`) — Room trong Android là gì?
- **#248** (`Mid-level`) — 3 thành phần chính của Room là gì?
- **#249** (`Mid-level`) — Annotation @Entity trong Room dùng để làm gì?
- **#250** (`Mid-level`) — Làm thế nào để định nghĩa khóa chính trong Entity của Room?
- **#251** (`Mid-level`) — Annotation @ColumnInfo dùng để làm gì?
- **#252** (`Mid-level`) — DAO (Data Access Object) trong Room là gì?
- **#253** (`Mid-level`) — Làm thế nào để định nghĩa truy vấn đọc với @Query?
- **#254** (`Mid-level`) — Room xử lý tham số trong truy vấn @Query như thế nào?
- **#255** (`Mid-level`) — Sự khác biệt giữa @Insert, @Update và @Delete là gì?
- **#256** (`Mid-level`) — Làm thế nào để xử lý xung đột với @Insert?
- **#257** (`Mid-level`) — Làm thế nào để định nghĩa cơ sở dữ liệu Room?
- **#258** (`Mid-level`) — Làm thế nào để tạo instance cơ sở dữ liệu Room?
- **#259** (`Mid-level`) — Quan hệ @Embedded trong Room là gì?
- **#260** (`Mid-level`) — Làm thế nào để định nghĩa quan hệ One-to-Many trong Room?
- **#261** (`Mid-level`) — Làm thế nào để định nghĩa quan hệ Many-to-Many trong Room?
- **#262** (`Mid-level`) — Migration cơ sở dữ liệu trong Room là gì?
- **#263** (`Mid-level`) — Làm thế nào để triển khai migration trong Room?
- **#264** (`Mid-level`) — fallbackToDestructiveMigration() làm gì?
- **#265** (`Mid-level`) — TypeConverter trong Room là gì?
- **#266** (`Mid-level`) — Làm thế nào để sử dụng LiveData với Room?
- **#267** (`Mid-level`) — Làm thế nào để sử dụng Flow với Room?
- **#268** (`Mid-level`) — Tại sao các thao tác Room phải là bất đồng bộ?
- **#269** (`Mid-level`) — Làm thế nào để sử dụng coroutines với Room?
- **#270** (`Mid-level`) — Làm thế nào để bỏ qua trường trong Entity của Room?
- **#271** (`Mid-level`) — Làm thế nào để tạo chỉ mục trên cột trong Room?

---

## Câu hỏi & Câu trả lời nhanh

### #247. Room trong Android là gì?
**Mức độ:** `Mid-level`

Room là thư viện lưu trữ cung cấp lớp trừu tượng trên SQLite. Nó đơn giản hóa việc truy cập cơ sở dữ liệu bằng annotation và tạo mã để tránh boilerplate. Room là một phần của Android Jetpack.

### #248. 3 thành phần chính của Room là gì?
**Mức độ:** `Mid-level`

3 thành phần chính của Room là: 1) Entity (đại diện cho một bảng), 2) DAO (Data Access Object, chứa các truy vấn), 3) Database (lớp trừu tượng chứa cấu hình cơ sở dữ liệu và các DAO).

### #249. Annotation @Entity trong Room dùng để làm gì?
**Mức độ:** `Mid-level`

@Entity đánh dấu một lớp là bảng cơ sở dữ liệu. Mỗi trường trong lớp trở thành một cột. Mặc định, tên bảng là tên lớp, nhưng có thể tùy chỉnh bằng tableName.

### #250. Làm thế nào để định nghĩa khóa chính trong Entity của Room?
**Mức độ:** `Mid-level`

Sử dụng annotation @PrimaryKey trên trường sẽ làm khóa chính. Bạn có thể thêm autoGenerate = true để Room tự động tạo giá trị (auto-increment).

### #251. Annotation @ColumnInfo dùng để làm gì?
**Mức độ:** `Mid-level`

@ColumnInfo cho phép tùy chỉnh thuộc tính cột: tên cột (name), kiểu (typeAffinity), đánh chỉ mục (index). Không có @ColumnInfo, Room sử dụng tên trường làm tên cột.

### #252. DAO (Data Access Object) trong Room là gì?
**Mức độ:** `Mid-level`

DAO là một interface hoặc lớp trừu tượng được đánh dấu @Dao chứa các phương thức truy cập cơ sở dữ liệu. Room tự động tạo implementation. Đây là nơi định nghĩa truy vấn với @Query, @Insert, @Update, @Delete.

### #253. Làm thế nào để định nghĩa truy vấn đọc với @Query?
**Mức độ:** `Mid-level`

@Query cho phép viết các truy vấn SQL tùy chỉnh. Để đọc dữ liệu, viết truy vấn SELECT. Room tự động ánh xạ kết quả sang kiểu trả về. Ví dụ: @Query("SELECT * FROM users WHERE age > :minAge").

### #254. Room xử lý tham số trong truy vấn @Query như thế nào?
**Mức độ:** `Mid-level`

Tham số được truyền bằng ':' theo sau là tên tham số trong truy vấn SQL. Room tự động liên kết chúng với tham số phương thức cùng tên. Ví dụ: @Query("SELECT * FROM users WHERE id = :userId") fun getUser(userId: Int).

### #255. Sự khác biệt giữa @Insert, @Update và @Delete là gì?
**Mức độ:** `Mid-level`

@Insert chèn các entity mới, @Update sửa đổi các entity hiện có (dựa trên khóa chính), @Delete xóa các entity. Các annotation này tự động tạo SQL cần thiết mà không cần viết truy vấn.

### #256. Làm thế nào để xử lý xung đột với @Insert?
**Mức độ:** `Mid-level`

Bạn có thể chỉ định chiến lược xung đột với onConflict. Các tùy chọn là: REPLACE (thay thế dữ liệu hiện có), IGNORE (bỏ qua dữ liệu mới), ABORT (ném ngoại lệ). Ví dụ: @Insert(onConflict = OnConflictStrategy.REPLACE).

### #257. Làm thế nào để định nghĩa cơ sở dữ liệu Room?
**Mức độ:** `Mid-level`

Tạo một lớp trừu tượng kế thừa RoomDatabase, đánh dấu bằng @Database. Chỉ định các entity, version và khai báo các phương thức trừu tượng để lấy DAO. Ví dụ: @Database(entities = [User::class], version = 1).

### #258. Làm thế nào để tạo instance cơ sở dữ liệu Room?
**Mức độ:** `Mid-level`

Sử dụng Room.databaseBuilder() với context, lớp database và tên file. Thường được thực hiện trong singleton để chỉ có một instance duy nhất. Ví dụ: Room.databaseBuilder(context, AppDatabase::class.java, "database-name").build().

### #259. Quan hệ @Embedded trong Room là gì?
**Mức độ:** `Mid-level`

@Embedded cho phép bao gồm các trường từ một lớp vào bảng khác. Các trường của lớp embedded trở thành cột trong bảng cha. Hữu ích để nhóm các trường liên quan mà không cần tạo bảng riêng.

### #260. Làm thế nào để định nghĩa quan hệ One-to-Many trong Room?
**Mức độ:** `Mid-level`

@Relation được sử dụng trong lớp POJO chứa entity cha và danh sách entity con. Chỉ định parentColumn (khóa trong cha) và entityColumn (khóa ngoại trong con). Room tự động truy xuất dữ liệu liên quan.

### #261. Làm thế nào để định nghĩa quan hệ Many-to-Many trong Room?
**Mức độ:** `Mid-level`

Tạo một bảng nối (junction table) với khóa ngoại đến cả hai bảng. Sau đó sử dụng @Relation với junction để chỉ định bảng trung gian. Room tự động xử lý các truy vấn phức tạp.

### #262. Migration cơ sở dữ liệu trong Room là gì?
**Mức độ:** `Mid-level`

Migration cho phép sửa đổi schema cơ sở dữ liệu (thêm/xóa bảng hoặc cột) trong khi bảo toàn dữ liệu hiện có. Định nghĩa đối tượng Migration với phiên bản bắt đầu và kết thúc, cùng SQL migration.

### #263. Làm thế nào để triển khai migration trong Room?
**Mức độ:** `Mid-level`

Tạo đối tượng Migration với startVersion, endVersion và phương thức migrate(database) chứa SQL. Sau đó thêm vào builder bằng .addMigrations(). Room kiểm tra phiên bản và áp dụng các migration cần thiết.

### #264. fallbackToDestructiveMigration() làm gì?
**Mức độ:** `Mid-level`

Phương thức này yêu cầu Room xóa và tạo lại tất cả các bảng nếu không tìm thấy migration. Dữ liệu sẽ bị mất! Chỉ sử dụng trong quá trình phát triển hoặc khi việc mất dữ liệu có thể chấp nhận được.

### #265. TypeConverter trong Room là gì?
**Mức độ:** `Mid-level`

TypeConverter cho phép chuyển đổi các kiểu tùy chỉnh không được SQLite hỗ trợ (Date, List, v.v.) thành kiểu nguyên thủy. Đánh dấu các phương thức chuyển đổi bằng @TypeConverter và lớp bằng @TypeConverters.

### #266. Làm thế nào để sử dụng LiveData với Room?
**Mức độ:** `Mid-level`

Room hỗ trợ LiveData nguyên bản như kiểu trả về trong DAO. Các phương thức @Query có thể trả về LiveData<T>. Room tự động quan sát các thay đổi và cập nhật LiveData khi cơ sở dữ liệu thay đổi.

### #267. Làm thế nào để sử dụng Flow với Room?
**Mức độ:** `Mid-level`

Room hỗ trợ Kotlin Flow như kiểu trả về. Các phương thức @Query có thể trả về Flow<T>. Room tự động phát giá trị mới khi dữ liệu thay đổi. Flow được ưu tiên hơn LiveData trong các dự án Kotlin hiện đại.

### #268. Tại sao các thao tác Room phải là bất đồng bộ?
**Mức độ:** `Mid-level`

Các thao tác cơ sở dữ liệu có thể mất thời gian và sẽ chặn UI thread nếu thực hiện đồng bộ. Room cấm các thao tác đồng bộ trên UI thread và khuyến khích sử dụng coroutines, Flow hoặc LiveData.

### #269. Làm thế nào để sử dụng coroutines với Room?
**Mức độ:** `Mid-level`

Đánh dấu các phương thức DAO bằng 'suspend' để sử dụng trong coroutines. Room tự động quản lý việc thực thi trên thread phù hợp. Bạn cũng có thể trả về Flow để quan sát thay đổi một cách reactive.

### #270. Làm thế nào để bỏ qua trường trong Entity của Room?
**Mức độ:** `Mid-level`

Sử dụng annotation @Ignore trên trường mà bạn không muốn lưu trữ trong cơ sở dữ liệu. Trường này sẽ không được tạo thành cột và giá trị của nó sẽ không được lưu.

### #271. Làm thế nào để tạo chỉ mục trên cột trong Room?
**Mức độ:** `Mid-level`

Sử dụng tham số indices trong @Entity để tạo chỉ mục. Ví dụ: @Entity(indices = [Index(value = ["name"])]). Chỉ mục cải thiện hiệu suất truy vấn trên các cột này.
