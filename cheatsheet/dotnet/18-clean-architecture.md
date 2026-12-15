# 18. Clean Architecture

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#351** (`Mid-level`) — Nguyên tắc của Clean Architecture là gì?
- **#352** (`Mid-level`) — Các lớp chính của Clean Architecture là gì?
- **#353** (`Mid-level`) — Mẫu CQRS là gì?
- **#354** (`Mid-level`) — Vai trò của MediatR trong Clean Architecture là gì?
- **#355** (`Mid-level`) — Làm thế nào để định nghĩa một Command trong MediatR?
- **#356** (`Mid-level`) — Sự khác biệt giữa Command và Query trong CQRS là gì?
- **#357** (`Mid-level`) — Handler trong MediatR là gì?
- **#358** (`Mid-level`) — Repository Pattern là gì?
- **#359** (`Mid-level`) — Unit of Work Pattern là gì?
- **#360** (`Mid-level`) — Làm thế nào để đăng ký MediatR trong ASP.NET Core?
- **#361** (`Mid-level`) — Pipeline Behavior trong MediatR là gì?
- **#362** (`Mid-level`) — Làm thế nào để triển khai validation trong MediatR với FluentValidation?
- **#363** (`Mid-level`) — Sự khác biệt giữa Query với EF Core và Dapper trong CQRS là gì?
- **#364** (`Mid-level`) — Làm thế nào để quản lý transaction trong Clean Architecture với EF Core?
- **#365** (`Mid-level`) — Dependency Inversion Principle trong Clean Architecture là gì?
- **#366** (`Mid-level`) — Làm thế nào để kiểm thử một MediatR Handler với các repository được mock?
- **#367** (`Mid-level`) — Mục đích của DTO (Data Transfer Objects) trong Clean Architecture là gì?
- **#368** (`Mid-level`) — Làm thế nào để tổ chức các project trong một solution .NET theo Clean Architecture?
- **#369** (`Mid-level`) — Sự khác biệt giữa Application Service và Domain Service là gì?
- **#370** (`Mid-level`) — Khi nào nên sử dụng Clean Architecture và CQRS?

---

## Câu hỏi & Câu trả lời nhanh

### #351. Nguyên tắc của Clean Architecture là gì?
**Mức độ:** `Mid-level`

Clean Architecture tổ chức mã thành các lớp đồng tâm, trong đó các phụ thuộc chỉ hướng vào trong (về phía Domain). Lớp Domain (thực thể, quy tắc nghiệp vụ) không có phụ thuộc hạ tầng. Các lớp bên ngoài (UI, Database, API) phụ thuộc vào các abstraction của Domain thông qua Dependency Inversion. Điều này đảm bảo khả năng kiểm thử, sự độc lập với framework và khả năng bảo trì của mã.

### #352. Các lớp chính của Clean Architecture là gì?
**Mức độ:** `Mid-level`

Clean Architecture có 4 lớp chính: Domain (thực thể, quy tắc nghiệp vụ, interface của repository), Application (use case, DTO, logic ứng dụng), Infrastructure (triển khai repository, DbContext, dịch vụ bên ngoài) và Presentation (API controller, UI). Domain nằm ở trung tâm và không phụ thuộc vào gì cả. Application phụ thuộc vào Domain. Infrastructure và Presentation phụ thuộc vào Application và Domain.

### #353. Mẫu CQRS là gì?
**Mức độ:** `Mid-level`

CQRS (Command Query Responsibility Segregation) tách biệt các thao tác đọc (Queries) và ghi (Commands). Commands thay đổi trạng thái và trả về void hoặc một kết quả đơn giản. Queries trả về dữ liệu mà không thay đổi trạng thái. Sự tách biệt này cho phép tối ưu hóa độc lập các thao tác đọc (Dapper, view SQL) và ghi (EF Core, aggregate DDD), và mở rộng quy mô mỗi phía theo cách khác nhau.

### #354. Vai trò của MediatR trong Clean Architecture là gì?
**Mức độ:** `Mid-level`

MediatR triển khai mẫu Mediator để tách Controllers khỏi Handlers. Controllers gửi Commands/Queries thông qua IMediator.Send(), và MediatR tự động định tuyến đến đúng Handler (IRequestHandler). Điều này giảm sự ghép nối, tập trung logic ứng dụng vào Handlers, và cho phép thêm các behaviors cross-cutting (validation, logging, transactions) thông qua pipeline.

### #355. Làm thế nào để định nghĩa một Command trong MediatR?
**Mức độ:** `Mid-level`

Một Command triển khai IRequest<TResponse> trong đó TResponse là kiểu trả về (thường là bool, int hoặc void thông qua Unit). Command là một record hoặc class chứa dữ liệu cần thiết cho thao tác. Ví dụ: public record CreateOrderCommand(List<OrderItem> Items, string UserId) : IRequest<bool>. Handler tương ứng triển khai IRequestHandler<CreateOrderCommand, bool>.

### #356. Sự khác biệt giữa Command và Query trong CQRS là gì?
**Mức độ:** `Mid-level`

Một Command thay đổi trạng thái hệ thống (Create, Update, Delete) và thường trả về một kết quả đơn giản (bool, int, void). Một Query đọc dữ liệu mà không thay đổi trạng thái và trả về một DTO hoặc ViewModel. Sự tách biệt này tuân theo CQS (Command Query Separation): một method thay đổi HOẶC trả về dữ liệu, không bao giờ cả hai. Query có thể sử dụng các tối ưu hóa đọc (Dapper, view phi chuẩn hóa).

### #357. Handler trong MediatR là gì?
**Mức độ:** `Mid-level`

Một Handler triển khai IRequestHandler<TRequest, TResponse> và chứa logic ứng dụng để xử lý một Command hoặc Query. Nó nhận yêu cầu thông qua method Handle(), thực thi logic nghiệp vụ (validation, điều phối repository, domain events) và trả về kết quả. MediatR tự động phát hiện các Handler thông qua reflection khi đăng ký (AddMediatR()).

### #358. Repository Pattern là gì?
**Mức độ:** `Mid-level`

Repository Pattern trừu tượng hóa việc truy cập dữ liệu thông qua các interface được định nghĩa trong lớp Domain. Phần triển khai (với EF Core) nằm trong Infrastructure. Điều này tách biệt domain khỏi việc lưu trữ, cho phép thay đổi ORM mà không ảnh hưởng đến logic nghiệp vụ, và giúp việc kiểm thử đơn vị với các repository được mock dễ dàng hơn. Một repository expose các method nghiệp vụ (FindOrdersByUserId) thay vì CRUD chung chung.

### #359. Unit of Work Pattern là gì?
**Mức độ:** `Mid-level`

Unit of Work Pattern quản lý các transaction và điều phối việc lưu nhiều entity. Trong EF Core, DbContext đã triển khai pattern này: SaveChanges() lưu tất cả các thay đổi trong một transaction. Nó có thể được trừu tượng hóa thông qua IUnitOfWork để tách biệt khỏi DbContext, nhưng EF Core thường khiến lớp trừu tượng này trở nên dư thừa. Hữu ích để điều phối nhiều repository hoặc các ORM khác nhau.

### #360. Làm thế nào để đăng ký MediatR trong ASP.NET Core?
**Mức độ:** `Mid-level`

Cài đặt package MediatR và gọi builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(Program).Assembly)) trong Program.cs. MediatR tự động quét assembly để phát hiện tất cả các Handler (IRequestHandler) và đăng ký chúng. Có thể quét nhiều assembly nếu các Handler được phân tán (Application layer).

### #361. Pipeline Behavior trong MediatR là gì?
**Mức độ:** `Mid-level`

Pipeline Behavior triển khai IPipelineBehavior<TRequest, TResponse> và chặn tất cả Command/Query trước và sau khi được xử lý bởi Handler. Nó cho phép thêm các cross-cutting concerns: validation (FluentValidation), logging, quản lý transaction, giám sát hiệu năng. Các behavior thực thi theo thứ tự đăng ký và có thể ngắt mạch pipeline (ví dụ: khi validation thất bại).

### #362. Làm thế nào để triển khai validation trong MediatR với FluentValidation?
**Mức độ:** `Mid-level`

Tạo một ValidationBehavior triển khai IPipelineBehavior. Trong Handle(), lấy tất cả validator cho TRequest qua DI, thực thi Validate(), thu thập lỗi bằng SelectMany(). Nếu có lỗi, ném ValidationException. Nếu không, gọi next() để tiếp tục pipeline. Đăng ký behavior bằng builder.Services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>)).

### #363. Sự khác biệt giữa Query với EF Core và Dapper trong CQRS là gì?
**Mức độ:** `Mid-level`

EF Core sử dụng LINQ, change tracking và sinh ra SQL. Lý tưởng cho Command (ghi) với các aggregate DDD. Dapper là một micro-ORM thực thi SQL thô và ánh xạ kết quả trực tiếp. Lý tưởng cho Query (đọc) vì nhanh hơn (không tracking), cho phép các projection SQL được tối ưu và hỗ trợ các view phi chuẩn hóa. Trong CQRS, EF Core thường được dùng cho Command và Dapper cho Query.

### #364. Làm thế nào để quản lý transaction trong Clean Architecture với EF Core?
**Mức độ:** `Mid-level`

SaveChanges() tự động thực thi trong một transaction. Đối với transaction tường minh, dùng await using var transaction = await _context.Database.BeginTransactionAsync(), rồi await transaction.CommitAsync() khi thành công. Trong CQRS, một Pipeline Behavior có thể quản lý transaction: BeginTransaction() trước handler, CommitAsync() sau khi thành công, RollbackAsync() khi có exception. Điều này tránh việc lặp lại logic transaction trong từng handler.

### #365. Dependency Inversion Principle trong Clean Architecture là gì?
**Mức độ:** `Mid-level`

Dependency Inversion Principle (DIP, SOLID) phát biểu rằng các module cấp cao (Domain) không nên phụ thuộc vào các module cấp thấp (Infrastructure), mà cả hai đều nên phụ thuộc vào các abstraction (interface). Domain định nghĩa IOrderRepository, Infrastructure triển khai OrderRepository. DI tiêm phần triển khai cụ thể tại runtime. Điều này cho phép kiểm thử domain mà không phụ thuộc vào cơ sở dữ liệu.

### #366. Làm thế nào để kiểm thử một MediatR Handler với các repository được mock?
**Mức độ:** `Mid-level`

Sử dụng Moq để tạo mock cho các repository (Mock<IOrderRepository>). Cấu hình hành vi bằng Setup() (ví dụ: Setup(x => x.GetByIdAsync(1)).ReturnsAsync(order)). Khởi tạo Handler bằng cách truyền mock.Object. Thực thi Handle() với một command kiểm thử. Xác minh kết quả bằng assertions (FluentAssertions) và kiểm tra các lệnh gọi bằng Verify() (ví dụ: Verify(x => x.AddAsync(It.IsAny<Order>()), Times.Once)).

### #367. Mục đích của DTO (Data Transfer Objects) trong Clean Architecture là gì?
**Mức độ:** `Mid-level`

DTO tách lớp Presentation (API) khỏi Domain (entity). Các entity chứa logic nghiệp vụ và navigation properties (EF Core), không phù hợp để serialize JSON. DTO là các lớp đơn giản được tối ưu cho việc truyền tải (không có logic, không có navigation). Điều này tránh over-fetching (truy vấn N+1), cho phép kiểm soát chính xác dữ liệu được phơi bày, và bảo vệ domain model khỏi các thay đổi của API.

### #368. Làm thế nào để tổ chức các project trong một solution .NET theo Clean Architecture?
**Mức độ:** `Mid-level`

Tạo 4 project: Domain (entity, interface, không có dependency), Application (use case, DTO, MediatR handler, phụ thuộc Domain), Infrastructure (repository, DbContext, dịch vụ bên ngoài, phụ thuộc Application và Domain), và Presentation/API (controller, phụ thuộc Application). Startup project là API. Infrastructure và API tham chiếu Application qua DI. Domain vẫn độc lập với mọi framework.

### #369. Sự khác biệt giữa Application Service và Domain Service là gì?
**Mức độ:** `Mid-level`

Một Domain Service chứa logic nghiệp vụ không thuộc về một entity duy nhất (ví dụ: tính tổng giá với VAT đa quốc gia). Nó nằm trong Domain và không có dependency hạ tầng. Một Application Service (MediatR Handler) điều phối các use case: lấy entity qua repository, gọi domain service, lưu trữ, phát event. Nó điều phối nhưng không chứa logic nghiệp vụ thuần túy.

### #370. Khi nào nên sử dụng Clean Architecture và CQRS?
**Mức độ:** `Mid-level`

Sử dụng Clean Architecture cho các dự án phức tạp đòi hỏi khả năng bảo trì lâu dài, khả năng kiểm thử và độc lập với framework. CQRS hữu ích khi nhu cầu đọc (báo cáo, dashboard) khác với ghi (giao dịch nghiệp vụ), hoặc để tối ưu đọc/ghi một cách độc lập. Tránh dùng cho các dự án CRUD đơn giản nơi nó thêm sự phức tạp không cần thiết. Bắt đầu đơn giản và phát triển khi cần (YAGNI).
