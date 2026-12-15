# 16. Cơ sở dữ liệu với TypeORM

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 30 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#314** (`Mid-level`) — Entity trong TypeORM là gì?
- **#315** (`Mid-level`) — Sử dụng decorator nào để đánh dấu một thuộc tính là cột trong TypeORM?
- **#316** (`Mid-level`) — Sự khác biệt giữa @PrimaryColumn() và @PrimaryGeneratedColumn() là gì?
- **#317** (`Mid-level`) — Làm thế nào để inject một repository TypeORM vào một service NestJS?
- **#318** (`Mid-level`) — Sử dụng decorator nào để định nghĩa một cột nullable trong TypeORM?
- **#319** (`Mid-level`) — Làm thế nào để tạo một index trên một cột trong TypeORM?
- **#320** (`Mid-level`) — Sử dụng phương thức nào của repository để lấy tất cả các entity?
- **#321** (`Mid-level`) — Làm thế nào để định nghĩa một giá trị mặc định cho một cột trong TypeORM?
- **#322** (`Mid-level`) — Sử dụng decorator nào để thêm các timestamp tự động (createdAt, updatedAt)?
- **#323** (`Mid-level`) — Làm thế nào để định nghĩa một mối quan hệ OneToMany giữa hai entity trong TypeORM?
- **#324** (`Mid-level`) — Sử dụng tùy chọn nào trong @ManyToOne() để tạo khóa ngoại cho phép giá trị NULL?
- **#325** (`Mid-level`) — Làm thế nào để tự động tải các quan hệ khi sử dụng truy vấn find()?
- **#326** (`Mid-level`) — Sự khác biệt giữa eager loading và lazy loading trong TypeORM là gì?
- **#327** (`Mid-level`) — Làm thế nào để định nghĩa một quan hệ ManyToMany với bảng nối tùy chỉnh trong TypeORM?
- **#328** (`Mid-level`) — Sử dụng lệnh CLI nào để tạo một migration TypeORM?
- **#329** (`Mid-level`) — Làm thế nào để chạy các migration đang chờ trong TypeORM?
- **#330** (`Mid-level`) — Tùy chọn synchronizeDatabase nào tuyệt đối phải tránh trong môi trường production?
- **#331** (`Mid-level`) — Làm thế nào để dùng QueryBuilder tạo một truy vấn có JOIN trong TypeORM?
- **#332** (`Mid-level`) — Phương thức QueryBuilder nào được dùng để lấy một kết quả duy nhất?
- **#333** (`Mid-level`) — Làm thế nào để phân trang kết quả với QueryBuilder trong TypeORM?
- **#334** (`Mid-level`) — Phương thức nào được dùng để lưu nhiều entity trong một transaction duy nhất?
- **#335** (`Mid-level`) — Làm thế nào để quản lý transaction thủ công với QueryRunner trong TypeORM?
- **#336** (`Mid-level`) — Tùy chọn cascade nào được dùng để tự động xóa các entity liên quan?
- **#337** (`Mid-level`) — Làm thế nào để triển khai soft delete trong TypeORM?
- **#338** (`Mid-level`) — Sự khác biệt giữa save() và insert() trong TypeORM là gì?
- **#339** (`Mid-level`) — Làm thế nào để tạo một custom repository trong TypeORM?
- **#340** (`Mid-level`) — Làm thế nào để tối ưu hiệu năng truy vấn N+1 trong TypeORM?
- **#341** (`Mid-level`) — Làm thế nào để bật logging truy vấn SQL trong TypeORM?
- **#342** (`Mid-level`) — Nên dùng tùy chọn nào trong @Column() để lưu một đối tượng JSON vào cơ sở dữ liệu?
- **#343** (`Mid-level`) — Làm thế nào để xử lý các quan hệ đa hình trong TypeORM?

---

## Câu hỏi & Câu trả lời nhanh

### #314. Entity trong TypeORM là gì?
**Mức độ:** `Mid-level`

Một Entity trong TypeORM là một class TypeScript được trang trí bằng @Entity() đại diện cho một bảng cơ sở dữ liệu. Mỗi instance của Entity tương ứng với một hàng trong bảng. Các thuộc tính của class được ánh xạ tự động đến các cột của bảng thông qua các decorator như @Column().

### #315. Sử dụng decorator nào để đánh dấu một thuộc tính là cột trong TypeORM?
**Mức độ:** `Mid-level`

Decorator @Column() chuyển đổi một thuộc tính của class thành một cột cơ sở dữ liệu. TypeORM tự động suy ra kiểu SQL từ kiểu TypeScript, nhưng cũng có thể chỉ định rõ ràng bằng @Column('varchar', { length: 255 }). Decorator này rất cần thiết cho tất cả các cột ngoại trừ primary key.

### #316. Sự khác biệt giữa @PrimaryColumn() và @PrimaryGeneratedColumn() là gì?
**Mức độ:** `Mid-level`

@PrimaryGeneratedColumn() tạo một primary key được tự động tăng bởi cơ sở dữ liệu, lý tưởng cho các định danh dạng số. @PrimaryColumn() định nghĩa một primary key mà giá trị phải được cung cấp thủ công, hữu ích cho các định danh UUID hoặc khóa kết hợp. Trong hầu hết các trường hợp, sử dụng @PrimaryGeneratedColumn() đơn giản và an toàn hơn.

### #317. Làm thế nào để inject một repository TypeORM vào một service NestJS?
**Mức độ:** `Mid-level`

Sử dụng @InjectRepository(Entity) trong constructor của service để inject một repository TypeORM. NestJS tự động xử lý việc tạo và inject repository nhờ TypeOrmModule.forFeature([Entity]) được khai báo trong module. Việc inject này cho phép truy cập các phương thức CRUD của repository mà không cần khởi tạo thủ công.

### #318. Sử dụng decorator nào để định nghĩa một cột nullable trong TypeORM?
**Mức độ:** `Mid-level`

Thêm tùy chọn { nullable: true } vào decorator @Column() sẽ tạo một cột chấp nhận các giá trị NULL. Theo mặc định, TypeORM tạo các cột NOT NULL ngoại trừ các khóa ngoại. Tùy chọn này hữu ích cho các trường tùy chọn như mô tả, ngày xóa hoặc metadata bổ sung.

### #319. Làm thế nào để tạo một index trên một cột trong TypeORM?
**Mức độ:** `Mid-level`

Sử dụng decorator @Index() phía trên thuộc tính sẽ tạo một index trên một cột để cải thiện hiệu năng truy vấn. TypeORM tự động tạo index trong quá trình migration. Có thể tạo các index tổng hợp bằng @Index(['col1', 'col2']) ở cấp lớp, hoặc các index duy nhất bằng @Index({ unique: true }).

### #320. Sử dụng phương thức nào của repository để lấy tất cả các entity?
**Mức độ:** `Mid-level`

Phương thức find() của repository trả về tất cả các entity của bảng dưới dạng mảng. Nó nhận các tùy chọn như where, order, take và skip để lọc và phân trang kết quả. Để lấy một entity duy nhất, sử dụng findOne() hoặc findOneBy(). Phương thức find() có hiệu năng tốt hơn findAndCount() khi không cần tổng số lượng.

### #321. Làm thế nào để định nghĩa một giá trị mặc định cho một cột trong TypeORM?
**Mức độ:** `Mid-level`

Sử dụng tùy chọn default trong @Column({ default: value }) định nghĩa một giá trị mặc định ở cấp cơ sở dữ liệu. Giá trị có thể là một hằng số, một hàm SQL như CURRENT_TIMESTAMP, hoặc một biểu thức. TypeORM áp dụng giá trị này khi chèn nếu không có giá trị nào được cung cấp, giúp tránh các giá trị NULL không mong muốn.

### #322. Sử dụng decorator nào để thêm các timestamp tự động (createdAt, updatedAt)?
**Mức độ:** `Mid-level`

Các decorator @CreateDateColumn() và @UpdateDateColumn() tự động thêm timestamp khi tạo và cập nhật một entity. TypeORM quản lý các cột này nội bộ mà không cần mã thủ công. @CreateDateColumn() được đặt một lần khi tạo, trong khi @UpdateDateColumn() được cập nhật mỗi khi entity bị thay đổi.

### #323. Làm thế nào để định nghĩa một mối quan hệ OneToMany giữa hai entity trong TypeORM?
**Mức độ:** `Mid-level`

Sử dụng @OneToMany(() => Child, child => child.parent) trên entity cha để định nghĩa một mối quan hệ một-nhiều. Tham số đầu tiên là một hàm trả về kiểu của entity đích, tham số thứ hai chỉ định thuộc tính nghịch đảo trong entity con. Mối quan hệ này phải đi kèm với một @ManyToOne() ở phía entity con để hoàn thiện liên kết hai chiều.

### #324. Sử dụng tùy chọn nào trong @ManyToOne() để tạo khóa ngoại cho phép giá trị NULL?
**Mức độ:** `Mid-level`

Thêm tùy chọn { nullable: true } vào @ManyToOne() tạo ra một khóa ngoại chấp nhận giá trị NULL. Mặc định, các quan hệ @ManyToOne tạo ra các cột NOT NULL để đảm bảo toàn vẹn tham chiếu. Tùy chọn này hữu ích cho các quan hệ tùy chọn như một bài viết không có danh mục hoặc một người dùng không có avatar.

### #325. Làm thế nào để tự động tải các quan hệ khi sử dụng truy vấn find()?
**Mức độ:** `Mid-level`

Sử dụng tùy chọn { relations: ['relation1', 'relation2'] } trong find() sẽ tự động tải các thực thể liên quan thông qua JOIN. Cách tiếp cận này đơn giản hơn QueryBuilder cho các trường hợp đơn giản, nhưng có thể gây ra vấn đề về hiệu năng với các quan hệ sâu. Đối với quan hệ lồng nhau, hãy dùng ký pháp dấu chấm như relations: ['user.profile', 'user.posts'].

### #326. Sự khác biệt giữa eager loading và lazy loading trong TypeORM là gì?
**Mức độ:** `Mid-level`

Eager loading tự động tải các quan hệ trong mỗi truy vấn thông qua { eager: true } trong decorator của quan hệ, trong khi lazy loading chỉ tải các quan hệ khi chúng được truy cập qua Promise. Eager loading giúp đơn giản hóa mã nhưng có thể gây ra chi phí phụ trội, còn lazy loading cung cấp nhiều quyền kiểm soát hơn nhưng yêu cầu sử dụng await để truy cập các quan hệ.

### #327. Làm thế nào để định nghĩa một quan hệ ManyToMany với bảng nối tùy chỉnh trong TypeORM?
**Mức độ:** `Mid-level`

Sử dụng @ManyToMany() với @JoinTable() ở phía sở hữu của quan hệ. @JoinTable() chấp nhận các tùy chọn như name cho tên bảng nối, và joinColumns/inverseJoinColumns để tùy chỉnh các cột. Đối với các cột bổ sung trong bảng nối, thay vào đó hãy tạo một thực thể trung gian rõ ràng với hai quan hệ @ManyToOne().

### #328. Sử dụng lệnh CLI nào để tạo một migration TypeORM?
**Mức độ:** `Mid-level`

Lệnh npm run typeorm migration:generate -- -n MigrationName so sánh các thực thể TypeORM với schema của cơ sở dữ liệu và tự động tạo một tệp migration với những thay đổi cần thiết. Cách tiếp cận này an toàn hơn việc viết thủ công vì nó tự động phát hiện việc thêm, sửa đổi và xóa các cột hoặc bảng.

### #329. Làm thế nào để chạy các migration đang chờ trong TypeORM?
**Mức độ:** `Mid-level`

Lệnh npm run typeorm migration:run thực thi tất cả các migration chưa được áp dụng theo thứ tự thời gian. TypeORM theo dõi các migration đã thực thi trong bảng migrations để tránh trùng lặp. Trong môi trường production, hãy dùng lệnh này trong CI/CD trước khi triển khai để đảm bảo cơ sở dữ liệu được đồng bộ với mã nguồn.

### #330. Tùy chọn synchronizeDatabase nào tuyệt đối phải tránh trong môi trường production?
**Mức độ:** `Mid-level`

Tùy chọn synchronize: true trong cấu hình TypeORM tự động đồng bộ schema cơ sở dữ liệu với các entity mỗi khi ứng dụng khởi động. Tùy chọn này tiện lợi khi phát triển nhưng nguy hiểm trong production vì nó có thể xóa dữ liệu hoặc bảng mà không cảnh báo. Trong production, luôn dùng migration để kiểm soát các thay đổi schema.

### #331. Làm thế nào để dùng QueryBuilder tạo một truy vấn có JOIN trong TypeORM?
**Mức độ:** `Mid-level`

QueryBuilder cho phép xây dựng các truy vấn SQL phức tạp với cú pháp mạch lạc. Dùng createQueryBuilder('alias').leftJoinAndSelect('alias.relation', 'relationAlias') để join các quan hệ và tải chúng. leftJoinAndSelect tải các entity, còn leftJoin chỉ thêm JOIN mà không tải. QueryBuilder cung cấp khả năng kiểm soát tốt hơn find() cho các truy vấn phức tạp với WHERE, ORDER BY và GROUP BY.

### #332. Phương thức QueryBuilder nào được dùng để lấy một kết quả duy nhất?
**Mức độ:** `Mid-level`

Phương thức getOne() trả về một entity duy nhất hoặc null nếu không tìm thấy kết quả. Nó tương đương với findOne() nhưng dành cho QueryBuilder. Để ném ngoại lệ khi entity không tồn tại, hãy dùng getOneOrFail() vốn ném ra EntityNotFoundError. getMany() trả về một mảng, trong khi getRawOne() trả về một đối tượng thô không ánh xạ tới entity.

### #333. Làm thế nào để phân trang kết quả với QueryBuilder trong TypeORM?
**Mức độ:** `Mid-level`

Dùng skip(offset) và take(limit) trên QueryBuilder để triển khai phân trang. skip() bỏ qua một số lượng kết quả, take() giới hạn số lượng trả về. Để lấy tổng số kết quả, hãy dùng getManyAndCount() vốn trả về một tuple [entities, total]. Cách tiếp cận này hiệu năng cao hơn so với việc tải tất cả entity rồi lọc trong bộ nhớ.

### #334. Phương thức nào được dùng để lưu nhiều entity trong một transaction duy nhất?
**Mức độ:** `Mid-level`

Phương thức save() của repository nhận một mảng entity và chèn hoặc cập nhật chúng theo lô. Để đảm bảo tính nguyên tử, hãy dùng QueryRunner với transaction() hoặc DataSource.transaction() để thực thi tất cả các thao tác trong một transaction. Nếu một thao tác thất bại, tất cả các thao tác còn lại sẽ được rollback tự động.

### #335. Làm thế nào để quản lý transaction thủ công với QueryRunner trong TypeORM?
**Mức độ:** `Mid-level`

Tạo một QueryRunner bằng dataSource.createQueryRunner(), sau đó dùng startTransaction(), commitTransaction() và rollbackTransaction() để kiểm soát transaction thủ công. Cách tiếp cận này cho phép kiểm soát chi tiết các transaction phức tạp với nhiều truy vấn. Luôn giải phóng QueryRunner bằng release() trong khối finally để tránh rò rỉ kết nối.

### #336. Tùy chọn cascade nào được dùng để tự động xóa các entity liên quan?
**Mức độ:** `Mid-level`

Tùy chọn cascade: ['remove'] trong quan hệ @OneToMany hoặc @ManyToMany sẽ tự động xóa các entity con khi entity cha bị xóa. Tùy chọn này đơn giản hóa việc quản lý phụ thuộc nhưng có thể gây ra việc xóa ngoài ý muốn. Để an toàn hơn, hãy dùng onDelete: 'CASCADE' ở cấp cơ sở dữ liệu hoặc quản lý việc xóa thủ công.

### #337. Làm thế nào để triển khai soft delete trong TypeORM?
**Mức độ:** `Mid-level`

Thêm một cột @DeleteDateColumn() lưu ngày xóa thay vì xóa vật lý dòng dữ liệu. TypeORM tự động lọc các entity đã soft-delete trong các truy vấn find(). Để bao gồm các entity đã xóa, hãy dùng withDeleted() trên QueryBuilder. Để khôi phục một entity, hãy dùng restore(id) từ repository. Cách tiếp cận này giữ lại lịch sử và cho phép kiểm toán.

### #338. Sự khác biệt giữa save() và insert() trong TypeORM là gì?
**Mức độ:** `Mid-level`

save() kiểm tra xem entity đã tồn tại chưa (qua khóa chính) và thực hiện INSERT hoặc UPDATE tương ứng, trong khi insert() luôn thực hiện INSERT mà không kiểm tra. save() linh hoạt hơn nhưng kém hiệu năng hơn vì nó thực thi thêm một truy vấn SELECT. Đối với việc chèn hàng loạt, nên ưu tiên insert() vì nó nhanh hơn và tránh các truy vấn không cần thiết.

### #339. Làm thế nào để tạo một custom repository trong TypeORM?
**Mức độ:** `Mid-level`

Kế thừa lớp Repository và thêm các phương thức tùy chỉnh để đóng gói logic truy vấn phức tạp. Sử dụng @EntityRepository(Entity) để trang trí lớp custom repository, sau đó inject nó qua @InjectRepository(CustomRepository) trong NestJS. Cách tiếp cận này cải thiện khả năng tái sử dụng và tách logic truy vấn khỏi service.

### #340. Làm thế nào để tối ưu hiệu năng truy vấn N+1 trong TypeORM?
**Mức độ:** `Mid-level`

Sử dụng leftJoinAndSelect() trong QueryBuilder hoặc tùy chọn relations trong find() để tải các quan hệ trong một JOIN duy nhất thay vì thực thi một truy vấn cho mỗi thực thể. Vấn đề N+1 xảy ra khi TypeORM tải các thực thể cha trước, rồi thực thi một truy vấn cho mỗi con. Đối với các trường hợp phức tạp, hãy dùng DataLoader hoặc triển khai một bộ nhớ đệm truy vấn.

### #341. Làm thế nào để bật logging truy vấn SQL trong TypeORM?
**Mức độ:** `Mid-level`

Thêm tùy chọn logging: true hoặc logging: ['query', 'error'] vào cấu hình TypeORM để hiển thị các truy vấn SQL trên console. Tùy chọn này hữu ích khi phát triển để debug và tối ưu hóa các truy vấn. Để logging chi tiết hơn, hãy dùng logging: ['query', 'error', 'schema', 'warn'] hoặc một logger tùy chỉnh. Trong môi trường production, nên dùng một logger có cấu trúc như Winston.

### #342. Nên dùng tùy chọn nào trong @Column() để lưu một đối tượng JSON vào cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Sử dụng @Column('json') hoặc @Column({ type: 'json' }) cho phép lưu các đối tượng JavaScript dưới dạng JSON trong cơ sở dữ liệu. TypeORM tự động serialize và deserialize các đối tượng. Cách tiếp cận này tiện lợi cho metadata linh hoạt nhưng nên tránh lưu các quan hệ phức tạp dưới dạng JSON. Đối với MySQL và PostgreSQL, hãy dùng type: 'jsonb' để có hiệu năng tốt hơn.

### #343. Làm thế nào để xử lý các quan hệ đa hình trong TypeORM?
**Mức độ:** `Mid-level`

TypeORM không hỗ trợ các quan hệ đa hình một cách native. Giải pháp được khuyến nghị là sử dụng mẫu Single Table Inheritance với @TableInheritance() và @ChildEntity(), hoặc tạo các bảng join riêng cho từng loại. Một lựa chọn khác là dùng các cột type và entityId để lưu loại và định danh, sau đó quản lý việc phân giải quan hệ một cách thủ công.
