# 25. Repository Pattern

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#497** (`Senior`) — Repository Pattern trong Laravel là gì?
- **#498** (`Senior`) — Repository Pattern mang lại giá trị lớn nhất trong tình huống nào?
- **#499** (`Senior`) — Trade-off chính của Repository Pattern là gì?
- **#500** (`Senior`) — Repository Pattern áp dụng nguyên tắc SOLID Dependency Inversion như thế nào?
- **#501** (`Senior`) — Lợi thế chính của Repository Pattern đối với việc kiểm thử là gì?
- **#502** (`Senior`) — Cấu trúc tối thiểu được khuyến nghị để triển khai một repository trong Laravel là gì?
- **#503** (`Senior`) — Sự khác biệt giữa Repository và Service Layer là gì?
- **#504** (`Senior`) — Khi nào KHÔNG nên sử dụng Repository Pattern?
- **#505** (`Senior`) — Làm thế nào để bind một interface repository với phần triển khai của nó trong một service provider?
- **#506** (`Senior`) — Một repository thường nên cung cấp những method nào?
- **#507** (`Senior`) — Làm thế nào để xử lý các relationship của Eloquent trong một repository?
- **#508** (`Senior`) — Làm thế nào để xử lý lỗi trong một repository?
- **#509** (`Senior`) — Quản lý các transaction cơ sở dữ liệu ở đâu khi sử dụng Repository Pattern?
- **#510** (`Senior`) — Làm thế nào để triển khai caching trong một repository?
- **#511** (`Senior`) — Bạn nên trả về các model Eloquent hay DTOs từ một repository?
- **#512** (`Senior`) — Làm thế nào để xử lý phân trang trong một repository?
- **#513** (`Senior`) — Criteria Pattern áp dụng cho repositories là gì?
- **#514** (`Senior`) — Một giải pháp thay thế hiện đại cho Repository Pattern trong Laravel là gì?
- **#515** (`Senior`) — Repository Pattern có ảnh hưởng đến hiệu suất không?
- **#516** (`Senior`) — Lời khuyên chính khi sử dụng Repository Pattern trong Laravel là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #497. Repository Pattern trong Laravel là gì?
**Mức độ:** `Senior`

Repository Pattern là một design pattern bổ sung một lớp trừu tượng giữa logic nghiệp vụ và lớp dữ liệu. Nó đóng gói logic truy cập dữ liệu trong các lớp chuyên dụng (repositories), cho phép tách biệt trách nhiệm và làm cho mã dễ kiểm thử hơn. Khác với việc dùng Eloquent trực tiếp trong controllers, repository tập trung hóa các truy vấn phức tạp và giúp dễ dàng thay đổi nguồn dữ liệu mà không ảnh hưởng đến phần còn lại của ứng dụng.

### #498. Repository Pattern mang lại giá trị lớn nhất trong tình huống nào?
**Mức độ:** `Senior`

Repository Pattern đặc biệt hữu ích trong các ứng dụng phức tạp với những truy vấn tinh vi và nhiều nguồn dữ liệu. Nó tỏa sáng trong các dự án doanh nghiệp nơi logic truy cập dữ liệu phức tạp, được tái sử dụng ở nhiều nơi, hoặc có khả năng thay đổi (ví dụ: di chuyển từ MySQL sang MongoDB). Đối với các CRUD đơn giản hoặc ứng dụng nhỏ, nó có thể trở thành sự thiết kế quá mức không cần thiết.

### #499. Trade-off chính của Repository Pattern là gì?
**Mức độ:** `Senior`

Trade-off chính là sự gia tăng độ phức tạp của mã và số lượng tệp cần bảo trì. Mỗi repository thêm ít nhất 2 tệp (interface + triển khai), điều này có thể nhanh chóng trở nên dài dòng trong các ứng dụng đơn giản. Laravel Eloquent vốn đã là một lớp trừu tượng mạnh mẽ giải quyết 80% các trường hợp sử dụng, và việc thêm một lớp bổ sung có thể làm chậm quá trình phát triển mà không mang lại lợi ích thực sự nếu các truy vấn vẫn đơn giản.

### #500. Repository Pattern áp dụng nguyên tắc SOLID Dependency Inversion như thế nào?
**Mức độ:** `Senior`

Repository Pattern áp dụng Dependency Inversion Principle bằng cách khiến controllers và services phụ thuộc vào interfaces (contracts) thay vì các triển khai cụ thể. Các lớp cấp cao (controllers) phụ thuộc vào các lớp trừu tượng (RepositoryInterface), chứ không phải chi tiết (EloquentRepository). Điều này cho phép thay đổi triển khai (ví dụ: chuyển từ Eloquent sang API bên ngoài) mà không cần sửa đổi controllers, chỉ cần bind một triển khai mới trong service provider.

### #501. Lợi thế chính của Repository Pattern đối với việc kiểm thử là gì?
**Mức độ:** `Senior`

Repository Pattern giúp việc kiểm thử trở nên dễ dàng hơn rất nhiều bằng cách cho phép mock các repositories một cách dễ dàng thông qua interfaces. Thay vì mock Eloquent (phức tạp với các query builders nối chuỗi), chúng ta có thể tạo một FakeRepository triển khai interface và trả về dữ liệu kiểm thử có thể dự đoán được. Điều này cho phép các unit test nhanh không cần cơ sở dữ liệu, và cô lập hoàn hảo logic nghiệp vụ khỏi tầng dữ liệu.

### #502. Cấu trúc tối thiểu được khuyến nghị để triển khai một repository trong Laravel là gì?
**Mức độ:** `Senior`

Cấu trúc tối thiểu được khuyến nghị bao gồm một interface (contract) định nghĩa các phương thức công khai, và một triển khai cụ thể inject model Eloquent. Interface nằm trong app/Contracts hoặc app/Repositories/Contracts, còn phần triển khai nằm trong app/Repositories. Việc binding interface→triển khai được thực hiện trong một service provider. Sự tách biệt này cho phép khả năng kiểm thử và tôn trọng Dependency Inversion Principle.

### #503. Sự khác biệt giữa Repository và Service Layer là gì?
**Mức độ:** `Senior`

Repository chỉ xử lý truy cập dữ liệu (truy vấn, lưu trữ), trong khi Service Layer chứa logic nghiệp vụ phức tạp có thể điều phối nhiều repository, quản lý transaction, gửi thông báo, v.v. Ví dụ, một UserRepository cung cấp findById(), nhưng một UserRegistrationService điều phối việc tạo người dùng, gửi email xác minh và tạo hồ sơ liên quan. Repository được sử dụng BỞI service.

### #504. Khi nào KHÔNG nên sử dụng Repository Pattern?
**Mức độ:** `Senior`

Tránh sử dụng Repository Pattern cho các CRUD đơn giản, prototype nhanh, hoặc các ứng dụng nhỏ nơi Eloquent là đủ. Nếu tất cả các phương thức của repository chỉ pass-through đến Eloquent (ví dụ findById() chỉ gọi Model::find()), đó là over-engineering không cần thiết. Ngoài ra, nếu nhóm không hiểu pattern này, việc áp đặt nó sẽ gây nhầm lẫn và làm chậm quá trình phát triển mà không mang lại lợi ích.

### #505. Làm thế nào để bind một interface repository với phần triển khai của nó trong một service provider?
**Mức độ:** `Senior`

Trong phương thức register() của service provider, dùng $this->app->bind(Interface::class, Implementation::class) cho binding tiêu chuẩn, hoặc $this->app->singleton() nếu repository có thể được chia sẻ giữa các request. Binding cho phép service container tự động phân giải interface và inject phần triển khai cụ thể khi một controller type-hint interface đó. Dùng bind() thay vì singleton() để tránh các vấn đề về trạng thái dùng chung giữa các request.

### #506. Một repository thường nên cung cấp những method nào?
**Mức độ:** `Senior`

Một repository nên cung cấp các method nghiệp vụ có ý nghĩa (getUsersByRole, findActiveUsers) thay vì các method CRUD chung chung. Tránh tạo một GenericRepository với tất cả các method Eloquent: điều này phá vỡ tính trừu tượng. Chỉ cung cấp những gì ứng dụng cần (find, create, update, delete cơ bản + các truy vấn nghiệp vụ cụ thể). Các method nên trả về collection, model hoặc DTO, không bao giờ trả về query builder của Eloquent.

### #507. Làm thế nào để xử lý các relationship của Eloquent trong một repository?
**Mức độ:** `Senior`

Các relationship của Eloquent có thể được sử dụng bình thường trong repository thông qua eager loading (with()) hoặc lazy loading. Repository có thể cung cấp các method như getUserWithPosts() thực hiện $this->model->with('posts')->find($id). Tránh trả về query builder thô: trả về kết quả trực tiếp. Repository cũng có thể nhận một tham số $relations để eager loading động, trong khi vẫn kiểm soát các quan hệ được phép.

### #508. Làm thế nào để xử lý lỗi trong một repository?
**Mức độ:** `Senior`

Repository nên để các exception của Eloquent (ModelNotFoundException) lan truyền lên hoặc bọc chúng trong các exception nghiệp vụ tùy chỉnh (UserNotFoundException extends Exception). Đừng bao giờ trả về null một cách âm thầm: sử dụng findOrFail() thay vì find() cho các trường hợp mà việc không có kết quả là một lỗi. Các exception nên được bắt ở Service Layer hoặc controller, không phải trong repository. Tránh các try-catch một cách hệ thống làm ẩn đi lỗi.

### #509. Quản lý các transaction cơ sở dữ liệu ở đâu khi sử dụng Repository Pattern?
**Mức độ:** `Senior`

Các transaction nên được quản lý trong Service Layer, không phải trong các repository. Service điều phối nhiều thao tác repository trong một transaction (DB::transaction()). Nếu mỗi repository quản lý transaction riêng của nó, ta sẽ mất tính nguyên tử giữa các thao tác. Ví dụ: UserRegistrationService bọc createUser() + createProfile() + sendEmail() trong một transaction, nhưng các repository riêng lẻ không có transaction nội bộ.

### #510. Làm thế nào để triển khai caching trong một repository?
**Mức độ:** `Senior`

Sử dụng decorator pattern: tạo một CachedUserRepository bao bọc UserRepository và thêm caching qua Cache::remember(). decorator triển khai cùng interface và ủy quyền cho repository thực nếu cache rỗng. Phương án thay thế: dùng trait CachesQueries trong repository. Tránh caching ở Service Layer: caching là mối quan tâm về persistence, do đó là trách nhiệm của repository.

### #511. Bạn nên trả về các model Eloquent hay DTOs từ một repository?
**Mức độ:** `Senior`

Cả hai cách tiếp cận đều hợp lệ tùy theo ngữ cảnh. Trả về các model Eloquent mang tính thực dụng và tận dụng hệ sinh thái Laravel (serialization JSON, relationships). Trả về DTOs (Data Transfer Objects) tách hoàn toàn khỏi Eloquent và cho phép thay đổi ORM mà không ảnh hưởng đến code nghiệp vụ, nhưng thêm boilerplate. Đối với hầu hết các ứng dụng Laravel, trả về model là đủ. Chỉ dùng DTOs khi thực sự cần tách rời hoàn toàn.

### #512. Làm thế nào để xử lý phân trang trong một repository?
**Mức độ:** `Senior`

Cung cấp một phương thức paginateUsers($perPage, $filters) trả về một LengthAwarePaginator của Eloquent. repository có thể nhận các tham số lọc và sắp xếp, rồi gọi $query->paginate($perPage). Trả về paginator trực tiếp cho phép sử dụng links() trong Blade. Phương án thay thế: tạo một PaginatedResult DTO nếu cần tách rời hoàn toàn, nhưng điều này thường là thiết kế quá mức đối với các ứng dụng Laravel tiêu chuẩn.

### #513. Criteria Pattern áp dụng cho repositories là gì?
**Mức độ:** `Senior`

Criteria Pattern cho phép xây dựng các truy vấn phức tạp bằng cách kết hợp các đối tượng Criteria có thể tái sử dụng (ActiveUsersCriteria, PremiumUsersCriteria). repository nhận một collection các criteria và áp dụng chúng tuần tự vào query builder. Điều này tránh sự gia tăng quá nhiều phương thức trong repository (getUsersActiveAndPremium, getUsersActivePremiumAndVerified, v.v.). Hữu ích cho các bộ lọc phức tạp và có thể kết hợp, nhưng có thể là thiết kế quá mức cho các trường hợp đơn giản.

### #514. Một giải pháp thay thế hiện đại cho Repository Pattern trong Laravel là gì?
**Mức độ:** `Senior`

Các Query Builders chuyên dụng (ví dụ: UserQueryBuilder extends Builder) cho phép thêm các phương thức nghiệp vụ trực tiếp vào query builder của Eloquent. Một giải pháp khác là Action pattern (các lớp đơn mục đích như CreateUserAction, UpdateUserAction) đóng gói logic nghiệp vụ mà không cần trừu tượng hóa dữ liệu. Những cách tiếp cận này thường thực dụng hơn và phù hợp với Laravel hơn so với Repository Pattern truyền thống, đồng thời giữ cho mã được tổ chức gọn gàng và dễ kiểm thử.

### #515. Repository Pattern có ảnh hưởng đến hiệu suất không?
**Mức độ:** `Senior`

Tác động đến hiệu suất là không đáng kể (vài microgiây cho việc resolve service container và gọi phương thức). Rủi ro hiệu suất thực sự đến từ những thói quen xấu trong repository: N+1 queries do thiếu eager loading, hoặc các truy vấn không được tối ưu. Bản thân sự trừu tượng hóa không thêm overhead đáng kể. Lợi ích về khả năng bảo trì và khả năng kiểm thử vượt xa chi phí nhỏ của việc resolve dependency.

### #516. Lời khuyên chính khi sử dụng Repository Pattern trong Laravel là gì?
**Mức độ:** `Senior`

Bắt đầu đơn giản với Eloquent trực tiếp, và chỉ áp dụng Repository Pattern khi xuất hiện nhu cầu thực sự (logic phức tạp, cần test cô lập, hoặc dự kiến thay đổi nguồn dữ liệu). YAGNI (You Aren't Gonna Need It): đừng tạo các lớp trừu tượng trước khi cần. Laravel Eloquent đã là một lớp trừu tượng tuyệt vời cho 90% trường hợp. Repository Pattern là một công cụ, không phải một giáo điều phải áp dụng một cách máy móc.
