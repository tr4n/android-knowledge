# 27. .NET Design Patterns

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#535** (`Senior`) — Vấn đề chính của pattern Singleton trong .NET hiện đại với Dependency Injection là gì?
- **#536** (`Senior`) — Trong pattern Factory Method, sự khác biệt giữa Factory Method và Abstract Factory trong .NET là gì?
- **#537** (`Senior`) — Ưu điểm chính của pattern Builder trong .NET khi tạo các đối tượng phức tạp với nhiều tham số tùy chọn là gì?
- **#538** (`Senior`) — Single Responsibility Principle (SRP) trong SOLID là gì và áp dụng nó trong .NET như thế nào?
- **#539** (`Senior`) — Nguyên lý Open/Closed (OCP) trong SOLID là gì và làm thế nào để triển khai nó với interface trong .NET?
- **#540** (`Senior`) — Nguyên lý Thay thế Liskov (LSP) trong SOLID là gì và tại sao nó quan trọng đối với tính đa hình trong .NET?
- **#541** (`Senior`) — Nguyên lý Phân tách Interface (ISP) trong SOLID là gì và làm thế nào để tránh các interface quá rộng trong .NET?
- **#542** (`Senior`) — Nguyên lý Đảo ngược Phụ thuộc (DIP) trong SOLID là gì và làm thế nào để triển khai nó với ASP.NET Core DI?
- **#543** (`Senior`) — Mục đích của pattern Strategy trong .NET là gì và khi nào nên dùng nó thay vì một loạt if/else?
- **#544** (`Senior`) — Làm thế nào để triển khai pattern Strategy với Dependency Injection trong ASP.NET Core để chọn một strategy động?
- **#545** (`Senior`) — Mục đích của pattern Decorator trong .NET là gì và làm thế nào để sử dụng nó với middleware pipeline của ASP.NET Core?
- **#546** (`Senior`) — Làm thế nào để triển khai một Decorator nhằm thêm logging vào một service hiện có trong .NET mà không sửa đổi service gốc?
- **#547** (`Senior`) — Vai trò của pattern Repository trong .NET là gì và tại sao nên sử dụng nó với Entity Framework Core?
- **#548** (`Senior`) — Khi nào KHÔNG nên sử dụng pattern Repository với Entity Framework Core trong .NET?
- **#549** (`Senior`) — Vai trò của mẫu Unit of Work trong .NET là gì và DbContext của Entity Framework Core triển khai nó một cách tự nhiên như thế nào?
- **#550** (`Senior`) — Làm thế nào để kết hợp các mẫu Repository và Unit of Work trong .NET để quản lý nhiều repository trong cùng một giao dịch?
- **#551** (`Senior`) — Vấn đề của anti-pattern Generic Repository trong .NET phơi bày IQueryable là gì?
- **#552** (`Senior`) — Làm thế nào để triển khai mẫu Observer trong .NET với event và delegate của C#?
- **#553** (`Senior`) — Sự khác biệt giữa mẫu Adapter và mẫu Facade trong .NET là gì?
- **#554** (`Senior`) — Làm thế nào để triển khai pattern Command trong .NET với MediatR để xử lý các thao tác nghiệp vụ?
- **#555** (`Senior`) — Lợi ích chính của pattern Template Method trong .NET với các lớp abstract và phương thức virtual là gì?
- **#556** (`Senior`) — Làm thế nào để triển khai pattern Chain of Responsibility trong .NET để xử lý middleware pipeline của ASP.NET Core?
- **#557** (`Senior`) — Vai trò của Options pattern trong ASP.NET Core là gì và nó tuân thủ các nguyên tắc SOLID như thế nào?
- **#558** (`Senior`) — Làm thế nào để kết hợp nhiều design pattern (Repository, Unit of Work, CQRS, MediatR) trong một Clean Architecture trong .NET?

---

## Câu hỏi & Câu trả lời nhanh

### #535. Vấn đề chính của pattern Singleton trong .NET hiện đại với Dependency Injection là gì?
**Mức độ:** `Senior`

Pattern Singleton cổ điển (instance tĩnh) xung đột với dependency injection vì nó tạo ra sự ràng buộc chặt chẽ và khiến việc kiểm thử trở nên khó khăn. Trong .NET hiện đại, tốt hơn nên dùng service lifetime 'Singleton' qua DI (services.AddSingleton), vốn cung cấp cùng đảm bảo về instance duy nhất đồng thời cho phép injection, mocking và khả năng kiểm thử. Singleton tĩnh bỏ qua DI container và tạo ra các phụ thuộc ẩn.

### #536. Trong pattern Factory Method, sự khác biệt giữa Factory Method và Abstract Factory trong .NET là gì?
**Mức độ:** `Senior`

Factory Method định nghĩa một phương thức ảo để tạo một loại đối tượng duy nhất (ví dụ: CreateLogger), cho phép các lớp con quyết định lớp cụ thể nào được khởi tạo. Abstract Factory định nghĩa một interface để tạo các họ đối tượng liên quan (ví dụ: IUIFactory với CreateButton, CreateTextBox), cho phép tạo nhiều sản phẩm nhất quán cùng nhau. Factory Method tập trung vào một sản phẩm duy nhất với tính đa hình, còn Abstract Factory quản lý nhiều sản phẩm thuộc cùng một họ.

### #537. Ưu điểm chính của pattern Builder trong .NET khi tạo các đối tượng phức tạp với nhiều tham số tùy chọn là gì?
**Mức độ:** `Senior`

Pattern Builder tránh các constructor telescoping (nhiều overload với các tổ hợp tham số khác nhau) bằng cách cung cấp một interface fluent để xây dựng đối tượng từng bước. Nó cho phép tạo các đối tượng phức tạp với tham số tùy chọn theo cách dễ đọc và dễ bảo trì, không như các constructor có hơn 10 tham số. Trong C# hiện đại, init properties và record có thể thay thế Builder cho các trường hợp đơn giản, nhưng Builder vẫn hữu ích cho việc kiểm tra phức tạp hoặc xây dựng nhiều bước.

### #538. Single Responsibility Principle (SRP) trong SOLID là gì và áp dụng nó trong .NET như thế nào?
**Mức độ:** `Senior`

SRP nêu rằng một lớp chỉ nên có một lý do duy nhất để thay đổi, tức là một trách nhiệm duy nhất. Trong .NET, điều này nghĩa là tách biệt các mối quan tâm: một Controller không nên chứa logic nghiệp vụ (dùng service), một lớp không nên xử lý cả persistence và validation (tách thành Repository và Validator). Vi phạm SRP tạo ra các lớp khó kiểm thử, bảo trì và tái sử dụng. Ví dụ, tách UserService (logic nghiệp vụ) và UserRepository (truy cập dữ liệu).

### #539. Nguyên lý Open/Closed (OCP) trong SOLID là gì và làm thế nào để triển khai nó với interface trong .NET?
**Mức độ:** `Senior`

Nguyên lý Open/Closed phát biểu rằng một lớp nên mở cho việc mở rộng nhưng đóng cho việc sửa đổi. Trong .NET, điều này được triển khai thông qua interface và dependency injection: thay vì sửa đổi một lớp hiện có để thêm hành vi, hãy tạo một triển khai mới của interface. Ví dụ, để thêm một loại logger mới, hãy tạo một lớp mới triển khai ILogger thay vì sửa đổi lớp Logger hiện có. Điều này giảm hồi quy và cải thiện khả năng bảo trì.

### #540. Nguyên lý Thay thế Liskov (LSP) trong SOLID là gì và tại sao nó quan trọng đối với tính đa hình trong .NET?
**Mức độ:** `Senior`

LSP phát biểu rằng các đối tượng của lớp dẫn xuất phải có thể thay thế các đối tượng của lớp cơ sở mà không làm thay đổi hành vi của chương trình. Trong .NET, điều này có nghĩa là các lớp con không được vi phạm các hợp đồng của lớp cơ sở (tiền điều kiện, hậu điều kiện, bất biến). Ví dụ, nếu Bird có phương thức Fly, việc tạo một lớp con Penguin ném ngoại lệ trong Fly sẽ vi phạm LSP. Hãy ưu tiên composition hoặc các interface cụ thể hơn (IFlyable) để tôn trọng LSP.

### #541. Nguyên lý Phân tách Interface (ISP) trong SOLID là gì và làm thế nào để tránh các interface quá rộng trong .NET?
**Mức độ:** `Senior`

ISP phát biểu rằng không có client nào nên bị buộc phụ thuộc vào các phương thức mà nó không sử dụng. Trong .NET, điều này có nghĩa là ưu tiên nhiều interface nhỏ và cụ thể hơn là một interface chung lớn. Ví dụ, thay vì một interface IRepository với 15 phương thức, hãy tạo IReadRepository, IWriteRepository, ISearchRepository. Điều này cho phép các lớp chỉ triển khai những gì chúng cần và cải thiện khả năng kiểm thử bằng cách giảm các phụ thuộc không cần thiết.

### #542. Nguyên lý Đảo ngược Phụ thuộc (DIP) trong SOLID là gì và làm thế nào để triển khai nó với ASP.NET Core DI?
**Mức độ:** `Senior`

DIP phát biểu rằng các module cấp cao không nên phụ thuộc vào các module cấp thấp; cả hai nên phụ thuộc vào các abstraction (interface). Trong ASP.NET Core, điều này được triển khai bằng cách tiêm các interface vào constructor thay vì các lớp cụ thể. Ví dụ, tiêm IEmailService thay vì SmtpEmailService cho phép thay đổi triển khai mà không sửa đổi mã client. Container DI tự động giải quyết các phụ thuộc, và các bài kiểm thử có thể dễ dàng tiêm mock.

### #543. Mục đích của pattern Strategy trong .NET là gì và khi nào nên dùng nó thay vì một loạt if/else?
**Mức độ:** `Senior`

Pattern Strategy đóng gói các thuật toán có thể hoán đổi vào các lớp riêng biệt cùng triển khai một interface chung, cho phép chọn thuật toán tại thời điểm chạy. Trong .NET, hãy dùng Strategy thay vì if/else khi bạn có nhiều thuật toán cho cùng một nhiệm vụ (ví dụ: các chiến lược pricing, sorting, compression khác nhau). Điều này tôn trọng Open/Closed Principle bằng cách cho phép thêm thuật toán mới mà không sửa đổi mã hiện có. Kết hợp với DI để tiêm chiến lược phù hợp.

### #544. Làm thế nào để triển khai pattern Strategy với Dependency Injection trong ASP.NET Core để chọn một strategy động?
**Mức độ:** `Senior`

Trong ASP.NET Core, hãy đăng ký tất cả các triển khai của strategy interface vào DI container, sau đó inject IEnumerable<IStrategy> vào client. Client khi đó có thể chọn strategy phù hợp thông qua một thuộc tính phân biệt (ví dụ: strategy.Type). Hoặc, sử dụng factory pattern để resolve strategy từ một tham số. Với các kịch bản phức tạp, hãy kết hợp với pattern Chain of Responsibility hoặc dùng các service được đặt tên thông qua dictionary được inject.

### #545. Mục đích của pattern Decorator trong .NET là gì và làm thế nào để sử dụng nó với middleware pipeline của ASP.NET Core?
**Mức độ:** `Senior`

Pattern Decorator bổ sung trách nhiệm một cách động cho một đối tượng mà không sửa đổi mã của nó, bằng cách bọc nó trong một lớp decorator. Middleware pipeline của ASP.NET Core là một ví dụ hoàn hảo: mỗi middleware trang trí cho middleware kế tiếp bằng cách thêm hành vi (logging, xác thực, nén) trong khi ủy quyền cho middleware kế tiếp qua next(). Điều này tôn trọng Open/Closed Principle và cho phép kết hợp hành vi một cách linh hoạt. Cũng có thể dùng để trang trí service qua DI với Scrutor.

### #546. Làm thế nào để triển khai một Decorator nhằm thêm logging vào một service hiện có trong .NET mà không sửa đổi service gốc?
**Mức độ:** `Senior`

Tạo một lớp decorator triển khai cùng interface với service, inject service gốc vào constructor của nó và ủy quyền các lời gọi trong khi thêm logging trước/sau. Trong ASP.NET Core, đăng ký decorator vào DI bằng services.Decorate<IService, LoggingServiceDecorator>() (qua Scrutor) hoặc thủ công. Decorator tôn trọng Open/Closed Principle bằng cách thêm hành vi mà không động đến mã của service. Hữu ích cho logging, caching, retry logic và xác thực.

### #547. Vai trò của pattern Repository trong .NET là gì và tại sao nên sử dụng nó với Entity Framework Core?
**Mức độ:** `Senior`

Pattern Repository trừu tượng hóa tầng truy cập dữ liệu bằng cách cung cấp một interface cho các thao tác CRUD, cô lập logic nghiệp vụ khỏi việc triển khai lưu trữ (EF Core). Điều này cho phép dễ dàng thay đổi ORM, thuận tiện cho việc test với các repository in-memory và tập trung hóa các truy vấn phức tạp. Mặc dù DbContext của EF Core đã hoạt động như một Repository, việc tạo một tầng Repository tường minh giúp tôn trọng Domain-Driven Design và hạn chế việc lộ các chi tiết của EF Core (tracking, migration) ra tầng nghiệp vụ.

### #548. Khi nào KHÔNG nên sử dụng pattern Repository với Entity Framework Core trong .NET?
**Mức độ:** `Senior`

Đừng dùng Repository nếu ứng dụng đơn giản và DbContext đã đủ, vì nó thêm sự phức tạp không cần thiết (over-engineering). DbContext đã triển khai Unit of Work và DbSet hoạt động như một Repository. Với các truy vấn CRUD đơn giản, việc phơi bày trực tiếp DbContext qua service có thể thực tế hơn. Repository trở nên hữu ích cho các ứng dụng phức tạp với Domain-Driven Design, nhiều nguồn dữ liệu, hoặc nhu cầu trừu tượng hóa mạnh. Tránh anti-pattern Generic Repository làm lộ IQueryable và rò rỉ các chi tiết của EF Core.

### #549. Vai trò của mẫu Unit of Work trong .NET là gì và DbContext của Entity Framework Core triển khai nó một cách tự nhiên như thế nào?
**Mức độ:** `Senior`

Mẫu Unit of Work duy trì một danh sách các thay đổi (thêm, xóa, cập nhật) và commit chúng trong một giao dịch duy nhất. DbContext triển khai mẫu này một cách tự nhiên: nó theo dõi các thay đổi qua ChangeTracker và SaveChanges commit tất cả các thay đổi trong một giao dịch tự động. Điều này đảm bảo tính nhất quán của dữ liệu (tất cả các thay đổi cùng thành công hoặc cùng thất bại). Đối với các kịch bản phức tạp có nhiều repository, việc tạo một lớp UnitOfWork rõ ràng đóng gói DbContext và phơi bày nhiều repository có thể cải thiện sự phân tách mối quan tâm.

### #550. Làm thế nào để kết hợp các mẫu Repository và Unit of Work trong .NET để quản lý nhiều repository trong cùng một giao dịch?
**Mức độ:** `Senior`

Tạo một interface IUnitOfWork phơi bày nhiều thuộc tính repository (ví dụ: Users, Orders, Products) và một phương thức SaveChangesAsync. Phần triển khai đóng gói một DbContext dùng chung và truyền DbContext này cho tất cả các repository. Điều này đảm bảo tất cả các repository làm việc trong cùng một giao dịch. Đăng ký IUnitOfWork là scoped trong DI để có một instance cho mỗi yêu cầu HTTP. Mẫu này hữu ích cho các thao tác đa thực thể phức tạp trong đó nhiều repository phải phối hợp một cách nhất quán.

### #551. Vấn đề của anti-pattern Generic Repository trong .NET phơi bày IQueryable là gì?
**Mức độ:** `Senior`

Việc phơi bày IQueryable trong một Generic Repository làm rò rỉ chi tiết triển khai EF Core sang tầng nghiệp vụ, vi phạm tính đóng gói và khiến việc thay đổi ORM trở nên bất khả thi. IQueryable cho phép tầng nghiệp vụ xây dựng các truy vấn phức tạp (Include, Where, OrderBy) được EF Core thực thi, tạo ra sự ràng buộc chặt chẽ. Nên ưu tiên các phương thức cụ thể trong repository (GetUserWithOrders, SearchActiveUsers) trả về các thực thể hoặc các collection đã được hiện thực hóa. Điều này tôn trọng nguyên tắc trừu tượng hóa và tạo thuận lợi cho việc kiểm thử.

### #552. Làm thế nào để triển khai mẫu Observer trong .NET với event và delegate của C#?
**Mức độ:** `Senior`

Mẫu Observer trong C# được triển khai một cách tự nhiên với event và delegate. Định nghĩa một event trong lớp observable (ví dụ: public event EventHandler<OrderCreatedEventArgs> OrderCreated), và các observer đăng ký bằng += (ví dụ: orderService.OrderCreated += OnOrderCreated). Khi sự kiện xảy ra, gọi event (OrderCreated?.Invoke(this, eventArgs)). Đối với các kịch bản phức tạp, sử dụng IObservable/IObserver (.NET Reactive Extensions) hoặc message broker (MediatR, MassTransit) để tách hoàn toàn publisher và subscriber.

### #553. Sự khác biệt giữa mẫu Adapter và mẫu Facade trong .NET là gì?
**Mức độ:** `Senior`

Adapter chuyển đổi interface của một lớp hiện có sang một interface khác mà client mong đợi (ví dụ: điều chỉnh một API bên ngoài để khớp với một interface cục bộ). Facade cung cấp một interface đơn giản hóa cho một hệ thống con phức tạp (ví dụ: lớp PaymentFacade ẩn đi sự phức tạp của nhiều API thanh toán). Adapter tập trung vào tính tương thích của interface, Facade tập trung vào sự đơn giản hóa. Trong .NET, sử dụng Adapter để tích hợp các thư viện bên thứ ba, Facade để đơn giản hóa việc sử dụng các hệ thống phức tạp trong tầng nghiệp vụ.

### #554. Làm thế nào để triển khai pattern Command trong .NET với MediatR để xử lý các thao tác nghiệp vụ?
**Mức độ:** `Senior`

Pattern Command đóng gói một request thành một đối tượng, cho phép tham số hóa các client với những request khác nhau, đưa chúng vào hàng đợi hoặc ghi log. MediatR triển khai pattern này: tạo các lớp command (ví dụ CreateOrderCommand) implement IRequest<T>, và các handler (CreateOrderCommandHandler) implement IRequestHandler<CreateOrderCommand, T>. MediatR tách rời nơi gửi command khỏi handler, giúp dễ dàng logging, validation và retry. Kết hợp với CQRS để tách command (write) khỏi query (read).

### #555. Lợi ích chính của pattern Template Method trong .NET với các lớp abstract và phương thức virtual là gì?
**Mức độ:** `Senior`

Pattern Template Method định nghĩa bộ khung của một thuật toán trong lớp cơ sở với các phương thức abstract hoặc virtual mà các lớp con override. Điều này cho phép tái sử dụng luồng chung (ví dụ: kết nối, xử lý, đóng) đồng thời cho phép các biến thể cụ thể. Trong .NET, dùng abstract cho các bước bắt buộc và virtual cho các bước tùy chọn. Ví dụ: lớp abstract ReportGenerator với GenerateHeader (virtual), GenerateBody (abstract), GenerateFooter (virtual). Điều này tuân theo DRY principle và giúp dễ dàng thêm các loại báo cáo mới.

### #556. Làm thế nào để triển khai pattern Chain of Responsibility trong .NET để xử lý middleware pipeline của ASP.NET Core?
**Mức độ:** `Senior`

Pattern Chain of Responsibility chuyển một request dọc theo một chuỗi handler cho đến khi có một handler xử lý nó. Middleware pipeline của ASP.NET Core triển khai pattern này: mỗi middleware có thể xử lý request hoặc gọi next() để chuyển sang middleware tiếp theo. Tạo middleware tùy chỉnh bằng cách triển khai một lớp có InvokeAsync(HttpContext context, RequestDelegate next), đăng ký bằng app.UseMiddleware<T>(). Thứ tự quan trọng: các middleware chạy theo thứ tự đăng ký (ví dụ: Authentication trước Authorization). Dùng cho logging, validation, error handling.

### #557. Vai trò của Options pattern trong ASP.NET Core là gì và nó tuân thủ các nguyên tắc SOLID như thế nào?
**Mức độ:** `Senior`

Options pattern trong ASP.NET Core cho phép inject các cấu hình strongly-typed thông qua các lớp POCO thay vì dùng IConfiguration trực tiếp. Đăng ký bằng services.Configure<T>(configuration.GetSection()), rồi inject IOptions<T>, IOptionsSnapshot<T> hoặc IOptionsMonitor<T>. Điều này tuân thủ Dependency Inversion Principle (phụ thuộc vào abstraction), Single Responsibility Principle (lớp cấu hình tách biệt) và giúp dễ kiểm thử bằng cách cho phép inject các cấu hình được mock. Dùng IOptionsSnapshot cho cấu hình scoped, IOptionsMonitor cho thay đổi nóng.

### #558. Làm thế nào để kết hợp nhiều design pattern (Repository, Unit of Work, CQRS, MediatR) trong một Clean Architecture trong .NET?
**Mức độ:** `Senior`

Trong Clean Architecture .NET: tầng Domain định nghĩa các entity, tầng Application chứa các command/query MediatR (CQRS) và các interface Repository (DIP), tầng Infrastructure triển khai các repository và Unit of Work với EF Core. Các controller ASP.NET Core ở tầng Presentation inject IMediator và gửi command/query. Điều này tuân thủ tất cả các nguyên tắc SOLID: SRP (tách tầng), OCP (mở rộng qua handler mới), LSP (interface), ISP (interface nhỏ), DIP (phụ thuộc vào abstraction). Unit test mock các repository, integration test dùng DbContext thật.
