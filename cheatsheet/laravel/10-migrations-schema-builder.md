# 10. Migrations & Schema Builder

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#189** (`Mid-level`) — Lệnh artisan nào cho phép tạo một migration mới?
- **#190** (`Mid-level`) — Phương thức nào của Schema Builder cho phép tạo một bảng mới?
- **#191** (`Mid-level`) — Nên dùng kiểu cột nào để lưu một định danh auto-increment UNSIGNED BIGINT?
- **#192** (`Mid-level`) — Phương thức nào cho phép thêm các cột created_at và updated_at vào một bảng?
- **#193** (`Mid-level`) — Lệnh artisan nào thực thi tất cả các migration đang chờ?
- **#194** (`Mid-level`) — Modifier nào làm cho một cột trở thành nullable trong migration?
- **#195** (`Mid-level`) — Tại sao nên dùng foreignId()->constrained() thay vì unsignedBigInteger() + foreign()?
- **#196** (`Mid-level`) — Sự khác biệt giữa migrate:rollback và migrate:reset là gì?
- **#197** (`Mid-level`) — Làm thế nào để tạo một unique index trên cột email trong migration?
- **#198** (`Mid-level`) — Phương thức nào cho phép xóa một bảng trong migration?
- **#199** (`Mid-level`) — Làm thế nào để tạo một quan hệ polymorphic với morphs() trong migration?
- **#200** (`Mid-level`) — Khi nào nên dùng modifier nullable() trên một cột foreign key?
- **#201** (`Mid-level`) — Lệnh artisan nào cho phép tạo một seeder?
- **#202** (`Mid-level`) — Làm thế nào để thực thi nhiều seeder theo một thứ tự cụ thể từ DatabaseSeeder?
- **#203** (`Mid-level`) — Làm thế nào để tạo một factory cho model User bằng lệnh artisan?
- **#204** (`Mid-level`) — Làm thế nào để hoàn tác 3 batch migration cuối cùng bằng migrate:rollback?
- **#205** (`Mid-level`) — Phương thức nào cho phép định nghĩa hành động ON DELETE CASCADE trên một foreign key?
- **#206** (`Mid-level`) — Làm thế nào để buộc thực thi seeder trong môi trường production mà không cần prompt xác nhận?
- **#207** (`Mid-level`) — Làm thế nào để tạo 50 user mỗi user có 3 post bằng cách dùng factory trong một seeder?
- **#208** (`Mid-level`) — Làm thế nào để điều kiện hóa việc thực thi migration bằng phương thức shouldRun()?

---

## Câu hỏi & Câu trả lời nhanh

### #189. Lệnh artisan nào cho phép tạo một migration mới?
**Mức độ:** `Mid-level`

Lệnh make:migration tạo một file migration mới trong thư mục database/migrations với timestamp tự động. Lệnh này nhận một tên migration mô tả và có thể dùng các tùy chọn --create hoặc --table để tự động sinh mã cơ bản. Việc dùng lệnh này đảm bảo cấu trúc chuẩn hóa và cách đặt tên migration nhất quán.

### #190. Phương thức nào của Schema Builder cho phép tạo một bảng mới?
**Mức độ:** `Mid-level`

Phương thức Schema::create() cho phép tạo một bảng mới trong cơ sở dữ liệu. Nó nhận hai tham số: tên bảng và một closure nhận một đối tượng Blueprint để định nghĩa các cột. Phương thức này được dùng trong phương thức up() của migration để tạo các cấu trúc dữ liệu mới.

### #191. Nên dùng kiểu cột nào để lưu một định danh auto-increment UNSIGNED BIGINT?
**Mức độ:** `Mid-level`

Phương thức id() tạo một cột UNSIGNED BIGINT auto-increment đóng vai trò là primary key. Đây là kiểu được khuyến nghị cho định danh kể từ Laravel 6, thay thế cho increments(). Phương thức này tự động cấu hình auto-increment và ràng buộc primary key, giúp đơn giản hóa việc định nghĩa bảng.

### #192. Phương thức nào cho phép thêm các cột created_at và updated_at vào một bảng?
**Mức độ:** `Mid-level`

Phương thức timestamps() tự động thêm hai cột TIMESTAMP nullable tên là created_at và updated_at. Các cột này được Eloquent quản lý tự động khi tạo và cập nhật bản ghi. Ngoài ra còn có timestampsTz() cho timestamp kèm timezone, hữu ích cho các ứng dụng quốc tế.

### #193. Lệnh artisan nào thực thi tất cả các migration đang chờ?
**Mức độ:** `Mid-level`

Lệnh migrate thực thi tất cả các migration chưa được chạy, theo thứ tự timestamp của file. Laravel duy trì một bảng migrations để theo dõi những migration nào đã được thực thi. Lệnh này an toàn và có thể chạy lại nhiều lần mà không có tác dụng phụ, vì nó bỏ qua các migration đã thực thi.

### #194. Modifier nào làm cho một cột trở thành nullable trong migration?
**Mức độ:** `Mid-level`

Modifier nullable() cho phép một cột chấp nhận giá trị NULL trong cơ sở dữ liệu. Theo mặc định, tất cả các cột Laravel đều là NOT NULL. Modifier này được nối sau định nghĩa kiểu cột và có thể kết hợp với các modifier khác như default(). Nó rất cần thiết cho các cột tùy chọn.

### #195. Tại sao nên dùng foreignId()->constrained() thay vì unsignedBigInteger() + foreign()?
**Mức độ:** `Mid-level`

Cú pháp foreignId()->constrained() ngắn gọn và theo quy ước hơn, nó tự động tạo cột UNSIGNED BIGINT và ràng buộc foreign key trong một dòng duy nhất. Laravel tự động suy ra tên bảng và cột được tham chiếu theo quy ước đặt tên. Cách tiếp cận này giảm lỗi và cải thiện khả năng đọc mã so với cú pháp dài dòng.

### #196. Sự khác biệt giữa migrate:rollback và migrate:reset là gì?
**Mức độ:** `Mid-level`

Lệnh migrate:rollback chỉ hoàn tác batch cuối cùng của các migration đã thực thi, trong khi migrate:reset hoàn tác TẤT CẢ các migration từ đầu. Rollback hữu ích để sửa một lỗi gần đây, còn reset được dùng để xây dựng lại hoàn toàn cơ sở dữ liệu. Bạn cũng có thể dùng migrate:refresh kết hợp reset + migrate trong một lệnh duy nhất.

### #197. Làm thế nào để tạo một unique index trên cột email trong migration?
**Mức độ:** `Mid-level`

Phương thức unique() được nối sau định nghĩa cột tạo ra một unique index ngăn chặn trùng lặp. Cách tiếp cận này ngắn gọn hơn việc định nghĩa index riêng với table->unique('email'). Unique index đảm bảo tính duy nhất ở cấp cơ sở dữ liệu, mang lại sự an toàn bổ sung so với chỉ kiểm tra ở cấp ứng dụng. Nó cũng cải thiện hiệu năng tìm kiếm trên cột này.

### #198. Phương thức nào cho phép xóa một bảng trong migration?
**Mức độ:** `Mid-level`

Phương thức Schema::dropIfExists() xóa một bảng nếu nó tồn tại, tránh lỗi nếu bảng không tồn tại. Cách tiếp cận này được ưu tiên hơn Schema::drop() vốn tạo ra lỗi nếu bảng không có. Phương thức dropIfExists() được dùng trong phương thức down() của migration để hoàn tác các thay đổi từ phương thức up(), đảm bảo khả năng đảo ngược an toàn.

### #199. Làm thế nào để tạo một quan hệ polymorphic với morphs() trong migration?
**Mức độ:** `Mid-level`

Phương thức morphs() tự động tạo hai cột cho quan hệ polymorphic: một cột _id (UNSIGNED BIGINT hoặc UUID) và một cột _type (VARCHAR) để lưu tên model. Ví dụ, morphs('taggable') tạo taggable_id và taggable_type. Phương thức này đơn giản hóa đáng kể việc tạo quan hệ polymorphic so với việc định nghĩa thủ công cả hai cột.

### #200. Khi nào nên dùng modifier nullable() trên một cột foreign key?
**Mức độ:** `Mid-level`

Modifier nullable() trên một foreign key nên được dùng khi quan hệ là tùy chọn, cho phép một bản ghi tồn tại mà không cần tham chiếu parent. Ví dụ, một post có thể có user_id nullable nếu các post có thể ẩn danh. Điều quan trọng là phải gọi nullable() TRƯỚC constrained() để Laravel sinh ràng buộc đúng cách. Nếu không có nullable(), cột sẽ là NOT NULL và luôn yêu cầu một giá trị.

### #201. Lệnh artisan nào cho phép tạo một seeder?
**Mức độ:** `Mid-level`

Lệnh make:seeder tạo một class seeder mới trong thư mục database/seeders. Seeder cho phép điền vào cơ sở dữ liệu với dữ liệu test hoặc dữ liệu ban đầu. Theo quy ước, seeder được đặt tên bằng tên model theo sau là Seeder (ví dụ: UserSeeder). Seeder có thể dùng factory để tạo dữ liệu thực tế với số lượng lớn.

### #202. Làm thế nào để thực thi nhiều seeder theo một thứ tự cụ thể từ DatabaseSeeder?
**Mức độ:** `Mid-level`

Phương thức call() trong DatabaseSeeder nhận một mảng các class seeder sẽ được thực thi theo thứ tự đã định nghĩa. Cách tiếp cận này cho phép tổ chức các seeder phức tạp và tôn trọng các phụ thuộc giữa các bảng (ví dụ: tạo users trước posts). Các seeder được thực thi tuần tự, đảm bảo các ràng buộc foreign key được tôn trọng.

### #203. Làm thế nào để tạo một factory cho model User bằng lệnh artisan?
**Mức độ:** `Mid-level`

Lệnh make:factory tạo một class factory mới trong thư mục database/factories. Factory dùng Faker để tạo dữ liệu ngẫu nhiên thực tế. Bạn cũng có thể tạo factory cùng lúc với model bằng make:model -f. Factory rất cần thiết cho việc kiểm thử và seeding dữ liệu, cho phép nhanh chóng tạo hàng trăm bản ghi đa dạng.

### #204. Làm thế nào để hoàn tác 3 batch migration cuối cùng bằng migrate:rollback?
**Mức độ:** `Mid-level`

Tùy chọn --step=3 với migrate:rollback hoàn tác 3 batch cuối cùng của các migration đã thực thi. Mỗi lần chạy migrate tạo một batch mới, cho phép kiểm soát rollback một cách chi tiết. Tùy chọn này hữu ích để hoàn tác nhiều lần triển khai liên tiếp mà không cần reset toàn bộ. Nếu không có --step, theo mặc định chỉ batch cuối cùng được hoàn tác.

### #205. Phương thức nào cho phép định nghĩa hành động ON DELETE CASCADE trên một foreign key?
**Mức độ:** `Mid-level`

Phương thức cascadeOnDelete() được nối sau constrained() cấu hình ràng buộc để tự động xóa các bản ghi con khi parent bị xóa. Ví dụ, xóa một user sẽ tự động xóa tất cả posts của họ. Các lựa chọn thay thế bao gồm nullOnDelete() (đặt khóa thành NULL) và restrictOnDelete() (ngăn xóa nếu còn bản ghi con). Lựa chọn phụ thuộc vào logic nghiệp vụ của ứng dụng.

### #206. Làm thế nào để buộc thực thi seeder trong môi trường production mà không cần prompt xác nhận?
**Mức độ:** `Mid-level`

Tùy chọn --force với db:seed cho phép bỏ qua prompt xác nhận tự động xuất hiện trong môi trường production. Laravel bảo vệ chống lại việc thực thi seeder vô tình trong production vì chúng có thể sửa đổi hoặc xóa dữ liệu. Tùy chọn này nên được dùng cẩn thận và chỉ khi việc thực thi trong production là có chủ đích (ví dụ: dữ liệu ban đầu, di chuyển dữ liệu).

### #207. Làm thế nào để tạo 50 user mỗi user có 3 post bằng cách dùng factory trong một seeder?
**Mức độ:** `Mid-level`

Phương thức factory()->count(50)->has(Post::factory()->count(3))->create() dùng các quan hệ Eloquent để tạo 50 user và 3 post mỗi user trong một biểu thức duy nhất. Bạn cũng có thể dùng hasPosts(3) nếu quan hệ posts() được định nghĩa trong model User. Cách tiếp cận này tự động xử lý foreign key và tôn trọng các ràng buộc cơ sở dữ liệu, giúp việc seeding hiệu quả và dễ bảo trì.

### #208. Làm thế nào để điều kiện hóa việc thực thi migration bằng phương thức shouldRun()?
**Mức độ:** `Mid-level`

Phương thức shouldRun() trong một migration trả về một boolean xác định liệu migration có nên được thực thi hay không. Trả về false sẽ bỏ qua migration mà không gây lỗi. Cách tiếp cận này hữu ích cho các migration có điều kiện dựa trên feature flag, môi trường, hoặc sự hiện diện của một số dữ liệu nhất định. Ví dụ, bạn có thể kiểm tra một feature flag với Laravel Pennant trước khi thêm một cột thử nghiệm.
