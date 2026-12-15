# 12. Module và DI trong NestJS

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#229** (`Mid-level`) — Module trong NestJS là gì?
- **#230** (`Mid-level`) — Vai trò của thuộc tính 'providers' trong decorator @Module() là gì?
- **#231** (`Mid-level`) — Làm thế nào để một provider khả dụng cho các module khác?
- **#232** (`Mid-level`) — Sự khác biệt giữa 'imports' và 'exports' trong một module là gì?
- **#233** (`Mid-level`) — Dependency Injection (DI) trong NestJS là gì?
- **#234** (`Mid-level`) — Làm thế nào để inject một service vào controller NestJS?
- **#235** (`Mid-level`) — Mục đích của decorator @Global() trên một module là gì?
- **#236** (`Mid-level`) — Sự khác biệt giữa forRoot() và forFeature() trong dynamic module là gì?
- **#237** (`Mid-level`) — Dynamic module trong NestJS là gì?
- **#238** (`Mid-level`) — Làm thế nào để tạo một phương thức tĩnh register() cho dynamic module?
- **#239** (`Mid-level`) — Scope mặc định của một provider trong NestJS là gì?
- **#240** (`Mid-level`) — Làm thế nào để đổi scope của một provider sang REQUEST scope?
- **#241** (`Mid-level`) — Làm thế nào để giải quyết phụ thuộc vòng tròn giữa hai provider?
- **#242** (`Mid-level`) — Sự khác biệt giữa @Inject() và inject qua constructor thông thường là gì?
- **#243** (`Mid-level`) — Làm thế nào để inject một giá trị cấu hình vào service?
- **#244** (`Mid-level`) — Sự khác biệt giữa useClass, useValue và useFactory trong một provider là gì?
- **#245** (`Mid-level`) — Làm thế nào để tạo một provider bất đồng bộ với useFactory?
- **#246** (`Mid-level`) — Tại sao nên tránh lạm dụng module toàn cục trong một ứng dụng?
- **#247** (`Mid-level`) — Phương thức registerAsync() trả về gì trong một dynamic module?
- **#248** (`Mid-level`) — Lợi ích chính của kiến trúc module hóa với NestJS là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #229. Module trong NestJS là gì?
**Mức độ:** `Mid-level`

Module là một class được chú thích bằng decorator @Module() để tổ chức code một cách mạch lạc. Nó đóng gói một tập hợp các provider, controller và các module khác, cho phép cấu trúc ứng dụng thành các thành phần module hóa. Mỗi ứng dụng NestJS có ít nhất một root module đóng vai trò là điểm khởi đầu.

### #230. Vai trò của thuộc tính 'providers' trong decorator @Module() là gì?
**Mức độ:** `Mid-level`

Thuộc tính providers khai báo các service và class khác có thể được inject bởi hệ thống Dependency Injection. Các provider này được khởi tạo bởi container của NestJS và có thể được chia sẻ trong phạm vi module. Chúng đại diện cho business logic của ứng dụng và có thể truy cập thông qua dependency injection.

### #231. Làm thế nào để một provider khả dụng cho các module khác?
**Mức độ:** `Mid-level`

Để một provider có thể truy cập được từ các module khác, nó phải được thêm vào mảng exports của decorator @Module(). Chỉ các provider được export mới có thể được inject vào các module khác import module này. Điều này cho phép kiểm soát chính xác public API của module và đóng gói phần triển khai nội bộ.

### #232. Sự khác biệt giữa 'imports' và 'exports' trong một module là gì?
**Mức độ:** `Mid-level`

Thuộc tính imports cho phép sử dụng các provider được export bởi các module khác trong module hiện tại, trong khi exports làm cho các provider của module hiện tại khả dụng cho các module khác. Imports tiêu thụ các phụ thuộc bên ngoài, exports chia sẻ chức năng nội bộ. Sự phân tách này đảm bảo đóng gói rõ ràng và quản lý phụ thuộc theo module.

### #233. Dependency Injection (DI) trong NestJS là gì?
**Mức độ:** `Mid-level`

Dependency Injection là một design pattern trong đó framework tự động cung cấp các phụ thuộc cần thiết cho một class thông qua constructor của nó. NestJS sử dụng một IoC container quản lý việc khởi tạo và inject provider, loại bỏ nhu cầu tạo phụ thuộc thủ công. Điều này cải thiện khả năng kiểm thử, khả năng bảo trì và giảm sự phụ thuộc lẫn nhau của code.

### #234. Làm thế nào để inject một service vào controller NestJS?
**Mức độ:** `Mid-level`

Để inject một service vào controller, chỉ cần khai báo nó như một tham số constructor cùng với kiểu của nó. NestJS tự động giải quyết phụ thuộc và inject instance của service. Service phải được khai báo trong providers của module để khả dụng cho việc inject. Cách tiếp cận này thúc đẩy sự liên kết lỏng lẻo và giúp dễ dàng kiểm thử đơn vị.

### #235. Mục đích của decorator @Global() trên một module là gì?
**Mức độ:** `Mid-level`

Decorator @Global() làm cho các exports của một module khả dụng ở mọi nơi trong ứng dụng mà không cần import tường minh. Các module toàn cục hữu ích để chia sẻ các tiện ích chung như cấu hình hoặc logging. Tuy nhiên, lạm dụng module toàn cục có thể làm giảm khả năng đọc và tăng sự liên kết. Hãy dùng tiết kiệm cho các service thực sự xuyên suốt (cross-cutting).

### #236. Sự khác biệt giữa forRoot() và forFeature() trong dynamic module là gì?
**Mức độ:** `Mid-level`

Phương thức forRoot() được gọi một lần trong root module để cấu hình module một cách toàn cục với các tham số được chia sẻ trên toàn ứng dụng. forFeature() được dùng trong các feature module để đăng ký các cấu hình theo ngữ cảnh. Ví dụ, TypeOrmModule.forRoot() cấu hình kết nối DB toàn cục, trong khi TypeOrmModule.forFeature() đăng ký các entity riêng cho một module.

### #237. Dynamic module trong NestJS là gì?
**Mức độ:** `Mid-level`

Dynamic module là một module có cấu hình có thể được tùy chỉnh tại thời điểm import bằng cách truyền các tùy chọn. Nó trả về một đối tượng DynamicModule chứa metadata của module (providers, exports, imports). Dynamic module được tạo qua các phương thức tĩnh như forRoot() hoặc register(), cho phép tái sử dụng cùng một module với các cấu hình khác nhau trong các ngữ cảnh khác nhau.

### #238. Làm thế nào để tạo một phương thức tĩnh register() cho dynamic module?
**Mức độ:** `Mid-level`

Phương thức register() là một phương thức tĩnh nhận các tùy chọn cấu hình và trả về một đối tượng DynamicModule chứa module (class), providers, exports và imports. Phương thức này cho phép tùy chỉnh provider dựa trên các tùy chọn được truyền vào. Theo quy ước, register() được dùng cho cấu hình đồng bộ, trong khi registerAsync() xử lý cấu hình bất đồng bộ với các factory hoặc service hiện có.

### #239. Scope mặc định của một provider trong NestJS là gì?
**Mức độ:** `Mid-level`

Scope mặc định của một provider là SINGLETON, nghĩa là một instance duy nhất được tạo và chia sẻ trên toàn ứng dụng. Hành vi này cải thiện hiệu năng và quản lý bộ nhớ. NestJS cũng cung cấp REQUEST scope (instance mới cho mỗi request HTTP) và TRANSIENT scope (instance mới cho mỗi lần inject), nhưng các chế độ này ảnh hưởng đến hiệu năng và nên được dùng một cách thận trọng.

### #240. Làm thế nào để đổi scope của một provider sang REQUEST scope?
**Mức độ:** `Mid-level`

Để đổi scope của một provider sang REQUEST, hãy thêm thuộc tính scope: Scope.REQUEST trong decorator @Injectable() hoặc trong định nghĩa provider trong mảng providers. Với REQUEST scope, một instance mới của provider được tạo cho mỗi request HTTP đến. Lưu ý: dùng REQUEST scope có thể ảnh hưởng đến hiệu năng và yêu cầu tất cả các provider phụ thuộc cũng phải ở REQUEST scope.

### #241. Làm thế nào để giải quyết phụ thuộc vòng tròn giữa hai provider?
**Mức độ:** `Mid-level`

Để giải quyết phụ thuộc vòng tròn, hãy dùng forwardRef() cho phép tham chiếu một class trước khi nó được định nghĩa hoàn chỉnh. Bọc tham chiếu vòng tròn bằng forwardRef(() => ServiceA) khi inject. NestJS sau đó giải quyết phụ thuộc theo cách trì hoãn. Lý tưởng nhất, nên tránh phụ thuộc vòng tròn bằng cách refactor code để tách logic chung ra một service thứ ba.

### #242. Sự khác biệt giữa @Inject() và inject qua constructor thông thường là gì?
**Mức độ:** `Mid-level`

Inject qua constructor thông thường sử dụng kiểu TypeScript của tham số để giải quyết phụ thuộc, trong khi @Inject() cho phép inject một provider qua một token tùy chỉnh (string hoặc symbol). @Inject() là bắt buộc để inject các giá trị không phải class như cấu hình, hằng số, hoặc provider với token tùy chỉnh. Inject dựa trên kiểu được ưa chuộng vì sự đơn giản và an toàn kiểu.

### #243. Làm thế nào để inject một giá trị cấu hình vào service?
**Mức độ:** `Mid-level`

Để inject một cấu hình, hãy tạo một provider với useValue và một token tùy chỉnh trong module, sau đó dùng @Inject(TOKEN) trong service. Ngoài ra, ConfigModule của NestJS cho phép inject ConfigService để truy cập các biến môi trường theo cách an toàn kiểu. Với các cấu hình phức tạp, nên dùng provider với useFactory để tính toán giá trị một cách động.

### #244. Sự khác biệt giữa useClass, useValue và useFactory trong một provider là gì?
**Mức độ:** `Mid-level`

useClass khởi tạo một class và inject nó, useValue inject trực tiếp một giá trị tĩnh (object, string, number), và useFactory thực thi một hàm để tạo giá trị của provider một cách động. useClass hữu ích cho các triển khai thay thế, useValue cho hằng số, và useFactory cho các cấu hình phức tạp cần các phụ thuộc được inject khác.

### #245. Làm thế nào để tạo một provider bất đồng bộ với useFactory?
**Mức độ:** `Mid-level`

Để tạo một provider bất đồng bộ, hãy định nghĩa một factory trả về một Promise và thêm inject để chỉ định các phụ thuộc cần thiết. NestJS tự động chờ Promise được giải quyết trước khi khởi tạo ứng dụng. Cách tiếp cận này phổ biến để khởi tạo kết nối cơ sở dữ liệu, tải cấu hình từ xa, hoặc thiết lập kết nối đến các service bên ngoài khi khởi động.

### #246. Tại sao nên tránh lạm dụng module toàn cục trong một ứng dụng?
**Mức độ:** `Mid-level`

Lạm dụng module toàn cục làm giảm khả năng đọc code bằng cách che giấu các phụ thuộc thực sự giữa các module. Điều này làm tăng sự liên kết ngầm và khiến code khó kiểm thử và bảo trì hơn. Các import tường minh ghi lại rõ ràng các phụ thuộc, giúp dễ hiểu kiến trúc và cho phép tree-shaking tốt hơn khi build. Module toàn cục nên được dành riêng cho các tiện ích thực sự xuyên suốt (cross-cutting).

### #247. Phương thức registerAsync() trả về gì trong một dynamic module?
**Mức độ:** `Mid-level`

Phương thức registerAsync() trả về một đối tượng DynamicModule chứa cấu hình module với các provider được tạo bất đồng bộ. Nó thường nhận các tùy chọn với useFactory, useClass, hoặc useExisting để cho phép inject phụ thuộc bất đồng bộ. Cách tiếp cận này thiết yếu cho các module cần cấu hình được tải từ các nguồn bên ngoài như cơ sở dữ liệu hoặc API.

### #248. Lợi ích chính của kiến trúc module hóa với NestJS là gì?
**Mức độ:** `Mid-level`

Kiến trúc module hóa thúc đẩy việc phân tách mối quan tâm bằng cách tổ chức code thành các module gắn kết và liên kết lỏng lẻo. Điều này cải thiện khả năng bảo trì, khả năng kiểm thử và khả năng tái sử dụng code. Các module có thể được phát triển, kiểm thử và triển khai độc lập, giúp dễ dàng làm việc nhóm và phát triển ứng dụng. Việc đóng gói rõ ràng các trách nhiệm làm giảm độ phức tạp và cho phép khả năng mở rộng tốt hơn.
