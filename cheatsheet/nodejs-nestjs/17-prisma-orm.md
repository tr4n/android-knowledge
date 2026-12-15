# 17. Prisma ORM

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#344** (`Mid-level`) — Prisma là gì?
- **#345** (`Mid-level`) — Định nghĩa các model dữ liệu ở đâu trong một dự án Prisma?
- **#346** (`Mid-level`) — Lệnh nào tạo Prisma Client sau khi sửa đổi schema?
- **#347** (`Mid-level`) — Làm thế nào để định nghĩa một field bắt buộc trong model Prisma?
- **#348** (`Mid-level`) — Sự khác biệt giữa prisma migrate dev và prisma db push là gì?
- **#349** (`Mid-level`) — Làm thế nào để định nghĩa quan hệ one-to-many giữa User và Post trong Prisma?
- **#350** (`Mid-level`) — Làm thế nào để đánh dấu một field là khóa chính tự tăng trong Prisma?
- **#351** (`Mid-level`) — Phương thức Prisma nào tạo một bản ghi với các quan hệ lồng nhau?
- **#352** (`Mid-level`) — Làm thế nào để bao gồm các quan hệ trong một truy vấn Prisma?
- **#353** (`Mid-level`) — Làm thế nào để triển khai một transaction trong Prisma?
- **#354** (`Mid-level`) — Cú pháp để định nghĩa một field duy nhất trong Prisma là gì?
- **#355** (`Mid-level`) — Làm thế nào để thực thi raw SQL với Prisma?
- **#356** (`Mid-level`) — Sự khác biệt giữa findUnique và findFirst trong Prisma là gì?
- **#357** (`Mid-level`) — Làm thế nào để định nghĩa quan hệ many-to-many trong Prisma?
- **#358** (`Mid-level`) — Làm thế nào để định nghĩa giá trị mặc định cho một field DateTime trong Prisma?
- **#359** (`Mid-level`) — Tùy chọn Prisma nào đếm các bản ghi khớp với một điều kiện?
- **#360** (`Mid-level`) — Làm thế nào để xử lý phân trang trong Prisma?
- **#361** (`Mid-level`) — Vai trò của file .env trong một dự án Prisma là gì?
- **#362** (`Mid-level`) — Làm thế nào để định nghĩa một kiểu liệt kê (enum) trong Prisma?
- **#363** (`Mid-level`) — Phương pháp tốt nhất để quản lý instance PrismaClient trong NestJS là gì?
- **#364** (`Mid-level`) — Làm thế nào để xử lý hành động cascade khi xóa trong Prisma?
- **#365** (`Mid-level`) — Lệnh Prisma nào đồng bộ schema với một cơ sở dữ liệu hiện có?
- **#366** (`Mid-level`) — Làm thế nào để lọc kết quả với nhiều điều kiện trong Prisma?
- **#367** (`Mid-level`) — Sự khác biệt giữa update và upsert trong Prisma là gì?
- **#368** (`Mid-level`) — Làm thế nào để xử lý migration trong môi trường production với Prisma?

---

## Câu hỏi & Câu trả lời nhanh

### #344. Prisma là gì?
**Mức độ:** `Mid-level`

Prisma là một ORM (Object-Relational Mapping) thế hệ mới cho Node.js và TypeScript giúp đơn giản hóa việc truy cập cơ sở dữ liệu. Nó tạo ra một client type-safe từ Prisma schema, cung cấp tự động hoàn thành và kiểm tra kiểu lúc biên dịch. Khác với các ORM truyền thống như TypeORM hay Sequelize, Prisma sử dụng một file schema khai báo và tạo các migration một cách tự động.

### #345. Định nghĩa các model dữ liệu ở đâu trong một dự án Prisma?
**Mức độ:** `Mid-level`

Các model dữ liệu Prisma được định nghĩa trong file schema.prisma, là file cấu hình trung tâm. File này sử dụng Prisma Schema Language (PSL) để mô tả cấu trúc cơ sở dữ liệu. Prisma schema cũng chứa cấu hình generator (Prisma Client) và cấu hình datasource (kết nối cơ sở dữ liệu).

### #346. Lệnh nào tạo Prisma Client sau khi sửa đổi schema?
**Mức độ:** `Mid-level`

Lệnh prisma generate tạo lại Prisma Client dựa trên schema hiện tại. Thao tác này tạo hoặc cập nhật client type-safe trong node_modules/@prisma/client. Phải chạy lại lệnh này sau mỗi lần sửa đổi schema.prisma để các thay đổi được phản ánh trong mã TypeScript. Lệnh này tự động chạy sau npm install.

### #347. Làm thế nào để định nghĩa một field bắt buộc trong model Prisma?
**Mức độ:** `Mid-level`

Trong Prisma, một field mặc định là bắt buộc khi không có ký hiệu ? sau kiểu của nó. Dấu chấm hỏi làm cho field trở thành tùy chọn (nullable). Cú pháp này kiểm soát tính nullable trực tiếp trong schema, được phản ánh trong các kiểu TypeScript được tạo và các ràng buộc cơ sở dữ liệu.

### #348. Sự khác biệt giữa prisma migrate dev và prisma db push là gì?
**Mức độ:** `Mid-level`

prisma migrate dev tạo các file migration có phiên bản trong thư mục migrations, cho phép lịch sử đầy đủ và khả năng tái tạo các thay đổi trong môi trường production. prisma db push áp dụng thay đổi trực tiếp lên cơ sở dữ liệu mà không tạo migration, hữu ích cho việc tạo prototype nhanh nhưng rủi ro trong production vì có thể dẫn đến mất dữ liệu. migrate dev được khuyến nghị cho quy trình làm việc chuyên nghiệp có versioning.

### #349. Làm thế nào để định nghĩa quan hệ one-to-many giữa User và Post trong Prisma?
**Mức độ:** `Mid-level`

Một quan hệ one-to-many cần một field mảng ở phía cha (posts Post[]) và một field vô hướng với khóa ngoại ở phía con (authorId Int và author User). Decorator @relation có thể chỉ định tên các field. Quan hệ này cho phép một User có nhiều Post, trong khi mỗi Post thuộc về một User duy nhất. Prisma tự động quản lý các ràng buộc khóa ngoại.

### #350. Làm thế nào để đánh dấu một field là khóa chính tự tăng trong Prisma?
**Mức độ:** `Mid-level`

Để tạo khóa chính tự tăng, dùng id Int @id @default(autoincrement()). Decorator @id đánh dấu field là khóa chính, trong khi @default(autoincrement()) tự động tạo các giá trị tuần tự. Đối với PostgreSQL và MySQL, điều này tạo ra một cột SERIAL hoặc AUTO_INCREMENT. Thay vào đó, @default(uuid()) có thể được dùng cho định danh UUID.

### #351. Phương thức Prisma nào tạo một bản ghi với các quan hệ lồng nhau?
**Mức độ:** `Mid-level`

Phương thức create với tùy chọn create lồng nhau tạo các bản ghi liên quan trong một transaction duy nhất. Ví dụ, prisma.user.create với posts: { create: [...] } tạo một User và các Post liên quan đồng thời. Cách tiếp cận này tránh nhiều lần chèn riêng lẻ và đảm bảo tính toàn vẹn transaction. Prisma cũng hỗ trợ connect để liên kết với các bản ghi hiện có.

### #352. Làm thế nào để bao gồm các quan hệ trong một truy vấn Prisma?
**Mức độ:** `Mid-level`

Tùy chọn include tải các quan hệ liên quan trong khi truy vấn. Ví dụ, prisma.user.findMany({ include: { posts: true } }) trả về các User cùng với Post của họ. Đối với các quan hệ sâu hơn, include có thể được lồng nhau. Thay vào đó, select chọn rõ ràng các field cần trả về. Các tùy chọn này tránh được vấn đề N+1 vì Prisma tối ưu hóa các truy vấn SQL được tạo ra.

### #353. Làm thế nào để triển khai một transaction trong Prisma?
**Mức độ:** `Mid-level`

Prisma cung cấp prisma.$transaction để thực thi nhiều thao tác một cách nguyên tử. Có hai cú pháp: mảng các thao tác hoặc hàm tương tác. Cú pháp mảng thực thi tất cả thao tác song song rồi commit cùng nhau, trong khi hàm tương tác cho phép các thao tác tuần tự có điều kiện. Khi có lỗi, tất cả thay đổi được rollback. Điều này đảm bảo tính toàn vẹn dữ liệu trong các thao tác phức tạp.

### #354. Cú pháp để định nghĩa một field duy nhất trong Prisma là gì?
**Mức độ:** `Mid-level`

Decorator @unique sau một field tạo ra một ràng buộc duy nhất trong cơ sở dữ liệu. Điều này đảm bảo không thể có sự trùng lặp cho field đó. Đối với ràng buộc duy nhất kết hợp trên nhiều field, dùng @@unique([field1, field2]) ở cấp model. Prisma tự động tạo một index duy nhất và client kiểm tra tính duy nhất trong các thao tác create và update.

### #355. Làm thế nào để thực thi raw SQL với Prisma?
**Mức độ:** `Mid-level`

Prisma cung cấp prisma.$queryRaw và prisma.$executeRaw để thực thi SQL native. $queryRaw trả về kết quả (SELECT), trong khi $executeRaw thực thi không trả về (INSERT, UPDATE, DELETE). Dùng template literal với tham số có kiểu để ngăn SQL injection. Cách tiếp cận này hữu ích cho các truy vấn phức tạp không được client Prisma hỗ trợ hoặc để tối ưu hiệu năng quan trọng.

### #356. Sự khác biệt giữa findUnique và findFirst trong Prisma là gì?
**Mức độ:** `Mid-level`

findUnique yêu cầu một field được đánh dấu @unique hoặc @id và trả về một kết quả duy nhất hoặc null. Nó chỉ có thể tìm kiếm trên các field duy nhất và tạo ra một truy vấn được tối ưu hóa. findFirst trả về bản ghi đầu tiên khớp với tiêu chí bằng where, orderBy, v.v., nhưng có thể tìm kiếm trên bất kỳ field nào. findFirst linh hoạt hơn nhưng có thể kém hiệu năng hơn vì không đảm bảo tính duy nhất.

### #357. Làm thế nào để định nghĩa quan hệ many-to-many trong Prisma?
**Mức độ:** `Mid-level`

Prisma hỗ trợ hai cách tiếp cận cho quan hệ many-to-many: ngầm định với mảng ở cả hai phía (posts Post[] và categories Category[]), tự động tạo một bảng nối; hoặc tường minh với một model trung gian cho phép lưu trữ metadata bổ sung. Quan hệ ngầm định đơn giản hơn, trong khi tường minh cung cấp nhiều kiểm soát và linh hoạt hơn.

### #358. Làm thế nào để định nghĩa giá trị mặc định cho một field DateTime trong Prisma?
**Mức độ:** `Mid-level`

Để có timestamp tự động khi tạo, dùng createdAt DateTime @default(now()). Hàm now() tạo timestamp tại thời điểm chèn. Để tự động cập nhật mỗi khi sửa đổi, dùng updatedAt DateTime @updatedAt. Các mẫu này phổ biến cho việc kiểm toán bản ghi và cho phép theo dõi tự động mà không cần logic ứng dụng bổ sung.

### #359. Tùy chọn Prisma nào đếm các bản ghi khớp với một điều kiện?
**Mức độ:** `Mid-level`

Phương thức count trả về số bản ghi khớp với tiêu chí where. Ví dụ, prisma.user.count({ where: { active: true } }) đếm các user đang hoạt động. Phương thức này được tối ưu hóa và tạo ra một truy vấn SQL COUNT thay vì tải tất cả bản ghi. Đối với thống kê nâng cao hơn, dùng aggregate hoặc groupBy cho các thao tác như sum, avg, min, max.

### #360. Làm thế nào để xử lý phân trang trong Prisma?
**Mức độ:** `Mid-level`

Prisma cung cấp hai cách tiếp cận phân trang: offset-based với skip và take (vd: skip: 20, take: 10 cho trang 3), hoặc cursor-based với cursor để có hiệu năng tối ưu trên các bảng lớn. Phân trang cursor-based được khuyến nghị vì nó tránh các vấn đề về dữ liệu trùng lặp hoặc thiếu trong quá trình chèn đồng thời. Kết hợp với orderBy để đảm bảo thứ tự nhất quán.

### #361. Vai trò của file .env trong một dự án Prisma là gì?
**Mức độ:** `Mid-level`

File .env lưu trữ biến DATABASE_URL chứa chuỗi kết nối cơ sở dữ liệu. Prisma tự động tải file này để kết nối. Mẫu này tách cấu hình nhạy cảm khỏi mã nguồn, cho phép các cấu hình khác nhau theo môi trường (dev, staging, prod). Biến này được tham chiếu trong schema.prisma qua env('DATABASE_URL'). Không bao giờ commit .env vào Git.

### #362. Làm thế nào để định nghĩa một kiểu liệt kê (enum) trong Prisma?
**Mức độ:** `Mid-level`

Dùng từ khóa enum theo sau bởi các giá trị có thể có trong schema.prisma. Ví dụ, enum Role { USER ADMIN MODERATOR }. Enum tạo một kiểu native trong cơ sở dữ liệu (PostgreSQL, MySQL) và tạo một kiểu TypeScript tương ứng trong client. Điều này đảm bảo việc kiểm tra ở cả cấp cơ sở dữ liệu và mã, ngăn các giá trị không hợp lệ.

### #363. Phương pháp tốt nhất để quản lý instance PrismaClient trong NestJS là gì?
**Mức độ:** `Mid-level`

Tạo một PrismaService kế thừa PrismaClient và triển khai OnModuleInit để kết nối khi khởi động. Service này sau đó có thể được inject ở mọi nơi qua Dependency Injection. Sử dụng một instance singleton tránh các kết nối nhiều lần. Cũng triển khai OnModuleDestroy để đóng kết nối một cách sạch sẽ khi ứng dụng tắt. Mẫu này tuân theo kiến trúc NestJS và đảm bảo quản lý tài nguyên tối ưu.

### #364. Làm thế nào để xử lý hành động cascade khi xóa trong Prisma?
**Mức độ:** `Mid-level`

Dùng onDelete trong @relation để định nghĩa hành vi cascade. Các tùy chọn bao gồm Cascade (xóa các bản ghi liên quan), SetNull (đặt thành null), Restrict (ngăn xóa), SetDefault hoặc NoAction. Ví dụ, posts Post[] @relation(onDelete: Cascade) tự động xóa tất cả post của một user bị xóa. Lựa chọn phụ thuộc vào logic nghiệp vụ và tính toàn vẹn tham chiếu mong muốn.

### #365. Lệnh Prisma nào đồng bộ schema với một cơ sở dữ liệu hiện có?
**Mức độ:** `Mid-level`

Lệnh prisma db pull (trước đây là introspect) tạo một schema.prisma từ một cơ sở dữ liệu hiện có. Nó phân tích các bảng, cột, quan hệ, ràng buộc và kiểu để tạo định nghĩa Prisma tương ứng. Hữu ích khi di chuyển một dự án hiện có sang Prisma hoặc để đồng bộ sau khi sửa đổi cơ sở dữ liệu thủ công. Ngược lại là prisma db push áp dụng schema lên cơ sở dữ liệu.

### #366. Làm thế nào để lọc kết quả với nhiều điều kiện trong Prisma?
**Mức độ:** `Mid-level`

Prisma cung cấp các toán tử logic AND, OR, NOT trong where để kết hợp các điều kiện. Ví dụ, where: { AND: [{ age: { gte: 18 } }, { isActive: true }] } tìm các user đang hoạt động từ 18 tuổi trở lên. Các điều kiện ở cùng cấp được kết hợp ngầm bằng AND. Các toán tử so sánh bao gồm equals, not, in, notIn, lt, lte, gt, gte, contains, startsWith, endsWith cho các bộ lọc phức tạp.

### #367. Sự khác biệt giữa update và upsert trong Prisma là gì?
**Mức độ:** `Mid-level`

update sửa đổi một bản ghi hiện có và ném ra lỗi nếu nó không tồn tại. upsert (update or insert) thử cập nhật và tạo bản ghi nếu nó không tồn tại, trong một thao tác nguyên tử duy nhất. upsert yêu cầu where để xác định bản ghi, update để sửa đổi, và create để chèn. Cách tiếp cận này tránh race condition và đơn giản hóa logic đồng bộ dữ liệu.

### #368. Làm thế nào để xử lý migration trong môi trường production với Prisma?
**Mức độ:** `Mid-level`

Trong production, dùng prisma migrate deploy để áp dụng các migration đang chờ mà không tạo migration mới. Lệnh này chỉ thực thi các migration chưa được áp dụng từ thư mục migrations. Không bao giờ dùng migrate dev trong production vì nó có thể reset cơ sở dữ liệu. Tích hợp migrate deploy vào pipeline CI/CD trước khi triển khai ứng dụng. Luôn kiểm thử các migration trong staging trước khi đưa lên production.
