# 08. Dependency Injection

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#139** (`Mid-level`) — Sự khác biệt chính giữa các lifetime Singleton, Scoped và Transient là gì?
- **#140** (`Mid-level`) — Nên dùng lifetime nào để đăng ký DbContext của Entity Framework Core?
- **#141** (`Mid-level`) — Làm thế nào để đăng ký một service với một interface và phần triển khai của nó?
- **#142** (`Mid-level`) — Trong trường hợp nào nên ưu tiên AddSingleton hơn AddScoped?
- **#143** (`Mid-level`) — Vai trò của IServiceProvider trong hệ thống DI là gì?
- **#144** (`Mid-level`) — Làm thế nào để phân giải một service theo cách thủ công từ IServiceProvider?
- **#145** (`Mid-level`) — Sự khác biệt giữa GetService và GetRequiredService là gì?
- **#146** (`Mid-level`) — Làm thế nào để đăng ký nhiều triển khai cho cùng một interface?
- **#147** (`Mid-level`) — Captive dependency là gì và tại sao nó là vấn đề?
- **#148** (`Mid-level`) — Làm thế nào để sử dụng IServiceScopeFactory trong một BackgroundService?
- **#149** (`Mid-level`) — Options Pattern là gì và làm thế nào để sử dụng nó với DI?
- **#150** (`Mid-level`) — Tại sao Service Locator được coi là một anti-pattern?
- **#151** (`Mid-level`) — Sự khác biệt giữa constructor injection và property injection là gì?
- **#152** (`Mid-level`) — Làm thế nào để tạo và sử dụng một scope thủ công để resolve các service Scoped?
- **#153** (`Mid-level`) — Điều gì xảy ra với các service IDisposable được đăng ký trong DI container?
- **#154** (`Mid-level`) — Làm thế nào để đăng ký một service bằng factory method?
- **#155** (`Mid-level`) — Điều gì xảy ra nếu một service Singleton phụ thuộc vào một service Transient?
- **#156** (`Mid-level`) — Làm thế nào để sử dụng ServiceDescriptor để tạo một registration tùy chỉnh?
- **#157** (`Mid-level`) — Service Provider Root là gì và tại sao nó quan trọng?
- **#158** (`Mid-level`) — Làm thế nào để kiểm thử mã sử dụng Dependency Injection?
- **#159** (`Mid-level`) — Sự khác biệt giữa TryAdd và Add khi đăng ký một dịch vụ là gì?
- **#160** (`Mid-level`) — Làm thế nào để thay thế một dịch vụ đã đăng ký trong container DI?
- **#161** (`Mid-level`) — Keyed Services được giới thiệu trong .NET 8 là gì?
- **#162** (`Mid-level`) — Làm thế nào để xử lý circular dependencies trong hệ thống DI?

---

## Câu hỏi & Câu trả lời nhanh

### #139. Sự khác biệt chính giữa các lifetime Singleton, Scoped và Transient là gì?
**Mức độ:** `Mid-level`

Singleton tạo một instance duy nhất cho toàn bộ lifetime của ứng dụng, Scoped tạo một instance cho mỗi request HTTP (hoặc scope), và Transient tạo một instance mới mỗi khi được inject. Các lifetime này xác định khi nào và bao nhiêu lần container DI khởi tạo một service. Dùng Singleton cho các service stateless được chia sẻ, Scoped cho các service gắn với request (như DbContext), và Transient cho các service nhẹ không có state.

### #140. Nên dùng lifetime nào để đăng ký DbContext của Entity Framework Core?
**Mức độ:** `Mid-level`

DbContext nên được đăng ký với lifetime Scoped vì nó không thread-safe và duy trì trạng thái tracking của các entity. Mỗi yêu cầu HTTP cần có instance DbContext riêng để tránh các vấn đề về đồng thời. Việc đăng ký được thực hiện bằng AddDbContext, vốn tự động cấu hình lifetime Scoped. Dùng Singleton sẽ gây lỗi đồng thời, còn Transient sẽ lãng phí tài nguyên do tạo ra quá nhiều instance.

### #141. Làm thế nào để đăng ký một service với một interface và phần triển khai của nó?
**Mức độ:** `Mid-level`

Việc đăng ký service được thực hiện bằng các phương thức AddSingleton, AddScoped hoặc AddTransient, chỉ định interface làm kiểu service và lớp cụ thể làm phần triển khai. Cú pháp là services.Add{Lifetime}<IInterface, Implementation>(). Cách tiếp cận này tuân theo nguyên tắc đảo ngược phụ thuộc và giúp việc kiểm thử dễ dàng hơn bằng cách cho phép thay thế phần triển khai. Container DI sẽ tự động phân giải phần triển khai cụ thể khi inject interface.

### #142. Trong trường hợp nào nên ưu tiên AddSingleton hơn AddScoped?
**Mức độ:** `Mid-level`

AddSingleton phù hợp cho các service không trạng thái được dùng chung trong toàn bộ ứng dụng (cấu hình, cache, logging) vì chúng được tạo một lần và chia sẻ giữa tất cả các yêu cầu. AddScoped thích hợp hơn cho các service duy trì trạng thái gắn với một yêu cầu cụ thể (DbContext, service nghiệp vụ có ngữ cảnh người dùng). Singleton cải thiện hiệu năng bằng cách tránh cấp phát lặp lại nhưng đòi hỏi service phải thread-safe. Tránh dùng Singleton cho các service có trạng thái thay đổi hoặc phụ thuộc vào các service Scoped.

### #143. Vai trò của IServiceProvider trong hệ thống DI là gì?
**Mức độ:** `Mid-level`

IServiceProvider là container service phân giải và cung cấp các instance của các service đã đăng ký. Nó cung cấp các phương thức GetService và GetRequiredService để lấy các instance. Container tự động quản lý việc tạo, vòng đời và dispose của service theo lifetime của chúng. Nó được dựng qua ServiceCollection.BuildServiceProvider() và được inject tự động vào các service cần đến nó. Tránh inject trực tiếp (anti-pattern Service Locator), trừ các trường hợp cụ thể như factory.

### #144. Làm thế nào để phân giải một service theo cách thủ công từ IServiceProvider?
**Mức độ:** `Mid-level`

Dùng GetService<T>() cho việc phân giải tùy chọn, trả về null nếu service không tồn tại, hoặc GetRequiredService<T>() vốn ném ra exception nếu không tìm thấy service. Việc phân giải thủ công không được khuyến khích trong các constructor (thay vào đó hãy dùng inject qua constructor) nhưng có thể chấp nhận trong các factory hoặc một số trường hợp cụ thể. Với các service Scoped, hãy tạo một scope bằng CreateScope() trước khi phân giải. Luôn ưu tiên inject qua constructor để tuân theo các thực hành tốt nhất của DI.

### #145. Sự khác biệt giữa GetService và GetRequiredService là gì?
**Mức độ:** `Mid-level`

GetService<T>() trả về null nếu service chưa được đăng ký, cho phép phân giải tùy chọn kèm xử lý null. GetRequiredService<T>() ném ra InvalidOperationException nếu không tìm thấy service, đảm bảo một instance không null. Dùng GetRequiredService cho các phụ thuộc bắt buộc quan trọng, và GetService cho các phụ thuộc tùy chọn. GetRequiredService tránh được null reference exception và ghi tài liệu rõ ràng cho các phụ thuộc bắt buộc. Trên thực tế, hãy ưu tiên GetRequiredService trừ khi có nhu cầu rõ ràng về phụ thuộc tùy chọn.

### #146. Làm thế nào để đăng ký nhiều triển khai cho cùng một interface?
**Mức độ:** `Mid-level`

Đăng ký từng triển khai riêng biệt bằng AddSingleton/Scoped/Transient. Để lấy tất cả các triển khai, hãy inject IEnumerable<IInterface> chứa tất cả các instance đã đăng ký. Nếu GetRequiredService được gọi với một Add duy nhất, chỉ triển khai được đăng ký cuối cùng sẽ được giải quyết. Mẫu này hữu ích cho plugin, nhiều chiến lược hoặc handler. Các triển khai được giải quyết theo thứ tự đăng ký.

### #147. Captive dependency là gì và tại sao nó là vấn đề?
**Mức độ:** `Mid-level`

Captive dependency xảy ra khi một service có lifetime dài (Singleton) phụ thuộc vào một service có lifetime ngắn hơn (Scoped hoặc Transient). Service Scoped trở thành "tù binh" của Singleton và tồn tại lâu như Singleton, mất đi hành vi lifetime của nó. Điều này gây ra các lỗi tinh vi như tái sử dụng DbContext qua nhiều request HTTP, dẫn đến lỗi đồng thời. Container DI của .NET có thể phát hiện vấn đề này khi khởi động khi bật ValidateOnBuild và ValidateScopes.

### #148. Làm thế nào để sử dụng IServiceScopeFactory trong một BackgroundService?
**Mức độ:** `Mid-level`

Trong một BackgroundService (Singleton), hãy inject IServiceScopeFactory thay vì inject trực tiếp các service Scoped để tránh captive dependencies. Tạo một scope bằng CreateScope() trong ExecuteAsync, sau đó resolve các service Scoped từ scope.ServiceProvider. Dispose scope sau khi sử dụng (using statement). Mẫu này đảm bảo mỗi vòng lặp của background worker nhận được instance mới của các service Scoped như DbContext. Nếu không có scope, các service Scoped sẽ trở thành captive của Singleton.

### #149. Options Pattern là gì và làm thế nào để sử dụng nó với DI?
**Mức độ:** `Mid-level`

Options Pattern cho phép inject cấu hình strongly typed từ appsettings.json. Cấu hình bằng services.Configure<MyOptions>(configuration.GetSection("MySection")), sau đó inject IOptions<MyOptions> vào các service để truy cập cấu hình thông qua thuộc tính Value. Sử dụng IOptionsSnapshot<T> cho các giá trị được làm mới theo từng scope (request HTTP), hoặc IOptionsMonitor<T> cho các thay đổi theo thời gian thực. Mẫu này cung cấp xác thực tự động, kiểu mạnh và khả năng kiểm thử tốt hơn so với việc dùng IConfiguration trực tiếp.

### #150. Tại sao Service Locator được coi là một anti-pattern?
**Mức độ:** `Mid-level`

Service Locator (inject IServiceProvider để resolve các service) che giấu các phụ thuộc thực sự của một lớp, khiến code khó kiểm thử và khó hiểu. Các phụ thuộc không hiển thị trong constructor, vi phạm nguyên tắc dependency inversion. Điều này có thể gây ra ngoại lệ khi runtime nếu một service chưa được đăng ký, trong khi constructor injection thất bại ngay khi khởi động. Hãy dùng constructor injection rõ ràng để tài liệu hóa các phụ thuộc một cách rõ ràng. Service Locator chỉ chấp nhận được trong các trường hợp cụ thể như factory hoặc plugin.

### #151. Sự khác biệt giữa constructor injection và property injection là gì?
**Mức độ:** `Mid-level`

Constructor injection truyền các phụ thuộc qua constructor, đảm bảo đối tượng luôn ở trạng thái hợp lệ với tất cả các phụ thuộc bắt buộc. Property injection thiết lập các phụ thuộc thông qua các thuộc tính public sau khi khởi tạo, được dùng cho các phụ thuộc tùy chọn. Container DI tiêu chuẩn của .NET không hỗ trợ property injection một cách native (không giống các framework khác). Constructor injection được khuyến nghị mạnh mẽ vì nó làm cho các phụ thuộc trở nên rõ ràng, cải thiện khả năng kiểm thử và đảm bảo tính bất biến.

### #152. Làm thế nào để tạo và sử dụng một scope thủ công để resolve các service Scoped?
**Mức độ:** `Mid-level`

Sử dụng IServiceScopeFactory.CreateScope() để tạo một scope mới, sau đó resolve các service từ scope.ServiceProvider.GetRequiredService. Dispose scope sau khi sử dụng bằng câu lệnh using để giải phóng tài nguyên và gọi Dispose trên các service Scoped. Mẫu này hữu ích trong BackgroundService, unit test hoặc bất kỳ mã nào chạy ngoài HTTP pipeline. Scope đảm bảo các service Scoped có vòng đời được cô lập và được dispose đúng cách.

### #153. Điều gì xảy ra với các service IDisposable được đăng ký trong DI container?
**Mức độ:** `Mid-level`

DI container tự động theo dõi tất cả các service IDisposable và gọi Dispose() khi scope hoặc service provider được dispose. Singleton được dispose khi ứng dụng dừng, Scoped vào cuối request HTTP, và Transient vào cuối scope đã tạo ra chúng. Tránh tạo các service IDisposable Transient vì chúng vẫn còn trong bộ nhớ cho đến khi scope gốc kết thúc. Container đảm bảo việc disposal theo thứ tự ngược với thứ tự tạo để tôn trọng các phụ thuộc.

### #154. Làm thế nào để đăng ký một service bằng factory method?
**Mức độ:** `Mid-level`

Sử dụng overload của AddSingleton/Scoped/Transient nhận một Func<IServiceProvider, T> làm factory. Factory nhận IServiceProvider để resolve các phụ thuộc và trả về instance của service. Hữu ích cho logic tạo phức tạp, khởi tạo có điều kiện hoặc resolve nhiều phụ thuộc. Factory được gọi theo lifetime đã cấu hình. Ví dụ: services.AddScoped<IMyService>(sp => new MyService(sp.GetRequiredService<IDep>(), "config")). Mẫu này cung cấp toàn quyền kiểm soát việc khởi tạo.

### #155. Điều gì xảy ra nếu một service Singleton phụ thuộc vào một service Transient?
**Mức độ:** `Mid-level`

Service Transient trở thành captive của Singleton và tồn tại lâu như Singleton thay vì được tạo lại mỗi lần inject. Điều này vi phạm hành vi mong đợi của Transient và có thể gây ra lỗi nếu Transient duy trì trạng thái. DI container có thể phát hiện vi phạm này khi bật ValidateOnBuild và ValidateScopes lúc khởi động, ném ra một exception. Để khắc phục, dùng IServiceScopeFactory trong Singleton để tạo một scope và resolve Transient khi cần. Tuyệt đối tránh inject các service có lifetime ngắn hơn vào các service có lifetime dài hơn.

### #156. Làm thế nào để sử dụng ServiceDescriptor để tạo một registration tùy chỉnh?
**Mức độ:** `Mid-level`

ServiceDescriptor là lớp cấp thấp để mô tả một service đã đăng ký. Tạo một descriptor bằng new ServiceDescriptor(serviceType, implementationType, lifetime) hoặc bằng một factory. Thêm descriptor bằng services.Add(descriptor). Hữu ích cho các registration có điều kiện, động hoặc dựa trên metadata. Các phương thức AddSingleton/Scoped/Transient sử dụng ServiceDescriptor nội bộ. Ví dụ: var descriptor = new ServiceDescriptor(typeof(IService), sp => CreateService(sp), ServiceLifetime.Scoped). Mẫu này cung cấp sự linh hoạt cao hơn so với các extension method tiêu chuẩn.

### #157. Service Provider Root là gì và tại sao nó quan trọng?
**Mức độ:** `Mid-level`

Service Provider Root là container gốc được tạo bởi BuildServiceProvider() tồn tại trong suốt vòng đời của ứng dụng. Nó chứa tất cả các service Singleton và theo dõi các service IDisposable Transient được tạo trong scope gốc, gây ra memory leak nếu nhiều Transient IDisposable được resolve trực tiếp từ root. Trong ASP.NET Core, mỗi request tạo một scope con để cô lập các service Scoped. Tránh resolve các service từ root provider ngoại trừ lúc khởi động ứng dụng. Dùng scope để quản lý vòng đời đúng cách.

### #158. Làm thế nào để kiểm thử mã sử dụng Dependency Injection?
**Mức độ:** `Mid-level`

Tạo một ServiceCollection dùng cho kiểm thử, đăng ký các phụ thuộc thực hoặc mock (Moq, NSubstitute), xây dựng ServiceProvider và phân giải dịch vụ cần kiểm thử. Đối với kiểm thử đơn vị, hãy tiêm mock trực tiếp vào constructor mà không dùng container DI. Đối với kiểm thử tích hợp ASP.NET Core, dùng WebApplicationFactory cung cấp một container DI đã được cấu hình sẵn với khả năng thay thế dịch vụ thông qua ConfigureTestServices. Constructor injection giúp việc kiểm thử dễ dàng vì các phụ thuộc rõ ràng và dễ thay thế.

### #159. Sự khác biệt giữa TryAdd và Add khi đăng ký một dịch vụ là gì?
**Mức độ:** `Mid-level`

TryAddSingleton/Scoped/Transient chỉ đăng ký dịch vụ nếu nó chưa tồn tại cho cùng một loại dịch vụ. Nếu một dịch vụ đã được đăng ký, TryAdd không làm gì cả. Add luôn đăng ký dịch vụ, có khả năng tạo ra nhiều đăng ký cho cùng một interface. TryAdd hữu ích cho các đăng ký mặc định có thể bị ghi đè, hoặc để tránh trùng lặp trong các module có thể tái sử dụng. Với GetRequiredService, chỉ đăng ký cuối cùng được phân giải. Với IEnumerable<T>, tất cả các đăng ký đều được trả về.

### #160. Làm thế nào để thay thế một dịch vụ đã đăng ký trong container DI?
**Mức độ:** `Mid-level`

Dùng services.Replace(ServiceDescriptor.Scoped<IService, NewImplementation>()) để thay thế đăng ký hiện có. Phương thức Replace tìm kiếm và thay thế dịch vụ đầu tiên thuộc loại được chỉ định. Ngoài ra, hãy gỡ bỏ đăng ký cũ bằng services.RemoveAll<IService>() rồi thêm đăng ký mới bằng Add. Trong ASP.NET Core, ConfigureTestServices trong WebApplicationFactory tự động thay thế dịch vụ cho việc kiểm thử. Việc thay thế hữu ích để thay đổi cách triển khai trong kiểm thử hoặc cấu hình các hành vi khác nhau tùy theo môi trường.

### #161. Keyed Services được giới thiệu trong .NET 8 là gì?
**Mức độ:** `Mid-level`

Keyed Services cho phép đăng ký nhiều cách triển khai của một interface với các khóa khác nhau. Đăng ký bằng services.AddKeyedSingleton<IService, Impl>("key") và phân giải bằng [FromKeyedServices("key")] IService hoặc GetKeyedService<IService>("key"). Hữu ích cho nhiều chiến lược (thanh toán bằng thẻ, PayPal), các HTTP client có tên hoặc cấu hình theo môi trường. Trước .NET 8, cần phải dùng factory hoặc wrapper. Keyed Services đơn giản hóa mẫu phổ biến này bằng cách cung cấp hỗ trợ gốc cho container DI.

### #162. Làm thế nào để xử lý circular dependencies trong hệ thống DI?
**Mức độ:** `Mid-level`

Circular dependencies (ServiceA phụ thuộc vào ServiceB mà ServiceB lại phụ thuộc vào ServiceA) gây ra ngoại lệ tại thời điểm chạy trong quá trình phân giải. Giải pháp: tái cấu trúc để loại bỏ tính tuần hoàn (tách logic chung ra một dịch vụ thứ ba), dùng một interface hoặc factory cho lazy loading, hoặc tiêm IServiceProvider để phân giải thủ công một phụ thuộc. Giải pháp tốt nhất luôn là tái cấu trúc kiến trúc để tránh các phụ thuộc tuần hoàn. Container DI của .NET phát hiện circular dependencies đơn giản nhưng không phải lúc nào cũng phát hiện được các chuỗi phức tạp.
