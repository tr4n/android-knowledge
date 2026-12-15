# 05. Nền tảng NestJS

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 23
- **Phân bố mức độ:** Junior: 23 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#91** (`Junior`) — Decorator nào được dùng để định nghĩa một controller trong NestJS?
- **#92** (`Junior`) — Provider trong NestJS là gì?
- **#93** (`Junior`) — Làm thế nào để tạo một dự án NestJS mới bằng CLI?
- **#94** (`Junior`) — Vai trò của decorator @Injectable() là gì?
- **#95** (`Junior`) — Trong NestJS, làm thế nào để inject một service vào một controller?
- **#96** (`Junior`) — Cấu trúc cơ bản của decorator @Module() là gì?
- **#97** (`Junior`) — Decorator nào được dùng để tạo một route GET?
- **#98** (`Junior`) — Làm thế nào để lấy các tham số route trong một controller NestJS?
- **#99** (`Junior`) — Lệnh CLI nào tạo ra một service mới?
- **#100** (`Junior`) — Tại sao nên dùng dependency injection thay vì tạo instance thủ công?
- **#101** (`Junior`) — Làm thế nào để lấy body của một yêu cầu POST trong controller?
- **#102** (`Junior`) — Phạm vi (scope) mặc định của các provider trong NestJS là gì?
- **#103** (`Junior`) — Làm thế nào để export một provider để nó khả dụng cho các module khác?
- **#104** (`Junior`) — Làm thế nào để định nghĩa một tiền tố route toàn cục cho một controller?
- **#105** (`Junior`) — Sự khác biệt giữa provider và controller trong một module là gì?
- **#106** (`Junior`) — Làm thế nào để lấy các query parameter từ một URL?
- **#107** (`Junior`) — Lệnh CLI nào tạo ra một module hoàn chỉnh với controller và service?
- **#108** (`Junior`) — Làm thế nào để trả về một mã trạng thái HTTP cụ thể trong controller?
- **#109** (`Junior`) — Trong kiến trúc NestJS, mẫu kiến trúc nào được sử dụng chủ yếu?
- **#110** (`Junior`) — Điều gì xảy ra nếu một dependency không thể được phân giải khi khởi động?
- **#111** (`Junior`) — Làm thế nào để import một module vào một module khác?
- **#112** (`Junior`) — Chức năng của tệp main.ts trong một ứng dụng NestJS là gì?
- **#113** (`Junior`) — Lợi thế của việc dùng decorator thay vì cấu hình bằng tệp JSON là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #91. Decorator nào được dùng để định nghĩa một controller trong NestJS?
**Mức độ:** `Junior`

Decorator @Controller() đánh dấu một class là controller và tùy chọn nhận một tiền tố route. Các controller xử lý các yêu cầu HTTP đến và trả về phản hồi cho client. Chúng sử dụng các decorator như @Get(), @Post() để định nghĩa các route.

### #92. Provider trong NestJS là gì?
**Mức độ:** `Junior`

Provider là một class có thể được inject như một dependency thông qua hệ thống dependency injection của NestJS. Service, repository, factory và helper là các provider. Chúng được chú thích bằng @Injectable() và khai báo trong mảng providers của một module.

### #93. Làm thế nào để tạo một dự án NestJS mới bằng CLI?
**Mức độ:** `Junior`

Lệnh 'nest new project-name' tạo một dự án NestJS mới với cấu trúc chuẩn bao gồm src/, test/ và các tệp cấu hình. CLI đề nghị chọn trình quản lý gói (npm, yarn, pnpm) và tự động tạo mã khởi tạo với module gốc và một controller cơ bản.

### #94. Vai trò của decorator @Injectable() là gì?
**Mức độ:** `Junior`

Decorator @Injectable() đánh dấu một class là provider có thể được quản lý bởi container dependency injection của NestJS. Nó cho phép class được inject vào các class khác thông qua constructor. Không có decorator này, class không thể tham gia vào hệ thống DI.

### #95. Trong NestJS, làm thế nào để inject một service vào một controller?
**Mức độ:** `Junior`

Việc inject được thực hiện thông qua constructor của controller bằng cách khai báo service như một tham số. NestJS tự động phân giải dependency và cung cấp instance của service. Service phải được khai báo trong mảng providers của cùng module hoặc được export từ một module đã import.

### #96. Cấu trúc cơ bản của decorator @Module() là gì?
**Mức độ:** `Junior`

Decorator @Module() nhận một đối tượng với imports (các module được import), controllers (các controller của module), providers (các service và provider) và exports (các provider được cung cấp cho các module khác). Cấu trúc này cho phép đóng gói và tổ chức các tính năng của ứng dụng.

### #97. Decorator nào được dùng để tạo một route GET?
**Mức độ:** `Junior`

Decorator @Get() định nghĩa một phương thức của controller phản hồi các yêu cầu HTTP GET. Nó có thể nhận một tham số tùy chọn để chỉ định đường dẫn route. Nếu không có đường dẫn nào được cung cấp, phương thức sẽ phản hồi các yêu cầu tại gốc của controller.

### #98. Làm thế nào để lấy các tham số route trong một controller NestJS?
**Mức độ:** `Junior`

Decorator @Param() cho phép trích xuất các tham số route. Nó có thể được dùng mà không có đối số để lấy tất cả các tham số hoặc với tên tham số để lấy một tham số cụ thể. Các tham số được định nghĩa trong đường dẫn route với cú pháp :paramName.

### #99. Lệnh CLI nào tạo ra một service mới?
**Mức độ:** `Junior`

Lệnh 'nest generate service name' hoặc 'nest g s name' tạo một service mới với decorator @Injectable() và tệp test của nó. Service được tự động thêm vào mảng providers của module gần nhất. Lệnh này tuân theo các quy ước của NestJS về cấu trúc tệp.

### #100. Tại sao nên dùng dependency injection thay vì tạo instance thủ công?
**Mức độ:** `Junior`

Dependency injection cải thiện khả năng kiểm thử bằng cách cho phép mock các dependency, tạo điều kiện cho việc quản lý vòng đời đối tượng (singleton theo mặc định), giảm sự phụ thuộc giữa các class và cho phép cấu hình tập trung. Điều này giúp mã dễ bảo trì và mô-đun hóa hơn so với việc khởi tạo thủ công bằng new.

### #101. Làm thế nào để lấy body của một yêu cầu POST trong controller?
**Mức độ:** `Junior`

Decorator @Body() trích xuất body của yêu cầu HTTP. Nó có thể được dùng mà không có đối số để lấy toàn bộ body, hoặc với một khóa cụ thể để trích xuất một thuộc tính cụ thể. Body được NestJS tự động phân tích thành JSON thông qua Express hoặc Fastify.

### #102. Phạm vi (scope) mặc định của các provider trong NestJS là gì?
**Mức độ:** `Junior`

Các provider mặc định là singleton, nghĩa là một instance duy nhất được tạo và chia sẻ trên toàn bộ ứng dụng. Điều này tối ưu hóa hiệu suất và bộ nhớ. Các phạm vi khác có sẵn là REQUEST (một instance mỗi yêu cầu) và TRANSIENT (instance mới mỗi lần inject), nhưng chúng phải được cấu hình rõ ràng.

### #103. Làm thế nào để export một provider để nó khả dụng cho các module khác?
**Mức độ:** `Junior`

Provider phải được thêm vào mảng exports của decorator @Module(). Các module import module này sau đó sẽ có quyền truy cập vào các provider đã export. Không có export này, các provider vẫn ở chế độ riêng tư trong module và không thể được inject ở nơi khác.

### #104. Làm thế nào để định nghĩa một tiền tố route toàn cục cho một controller?
**Mức độ:** `Junior`

Tiền tố được định nghĩa trong decorator @Controller('prefix'). Tất cả các route của controller sẽ được thêm tiền tố bằng đường dẫn này. Ví dụ, @Controller('users') sẽ làm cho tất cả các route có thể truy cập dưới /users. Điều này cho phép tổ chức API một cách mạch lạc và phân cấp.

### #105. Sự khác biệt giữa provider và controller trong một module là gì?
**Mức độ:** `Junior`

Các controller xử lý các yêu cầu HTTP đến, định nghĩa các route và trả về phản hồi. Các provider đóng gói logic nghiệp vụ, truy cập dữ liệu và cung cấp các service có thể tái sử dụng. Các controller gọi các provider để thực thi logic nghiệp vụ, đảm bảo sự tách biệt các mối quan tâm.

### #106. Làm thế nào để lấy các query parameter từ một URL?
**Mức độ:** `Junior`

Decorator @Query() trích xuất các query parameter từ URL. Nó có thể được dùng mà không có đối số để lấy tất cả query param dưới dạng một đối tượng, hoặc với một khóa cụ thể để trích xuất một tham số cụ thể. Ví dụ, với /users?role=admin, @Query('role') trả về 'admin'.

### #107. Lệnh CLI nào tạo ra một module hoàn chỉnh với controller và service?
**Mức độ:** `Junior`

Lệnh 'nest generate resource name' hoặc 'nest g res name' tạo một module hoàn chỉnh với module, controller, service, DTO và các tệp test. Nó cũng đề nghị tạo các endpoint CRUD và chọn lớp transport (REST, GraphQL, v.v.). Đây là cách nhanh nhất để tạo một tính năng hoàn chỉnh.

### #108. Làm thế nào để trả về một mã trạng thái HTTP cụ thể trong controller?
**Mức độ:** `Junior`

Decorator @HttpCode() cho phép định nghĩa mã trạng thái HTTP được trả về bởi một route. Nó được đặt phía trên phương thức của controller cùng với mã mong muốn. Ví dụ, @HttpCode(204) để trả về No Content. Không có decorator này, NestJS tự động trả về 200 cho GET/PUT/PATCH/DELETE và 201 cho POST.

### #109. Trong kiến trúc NestJS, mẫu kiến trúc nào được sử dụng chủ yếu?
**Mức độ:** `Junior`

NestJS sử dụng mẫu MVC (Model-View-Controller) được điều chỉnh cho các API. Các controller xử lý các yêu cầu HTTP, các service/provider chứa logic nghiệp vụ (tương đương với Model), và các DTO định nghĩa cấu trúc dữ liệu. Kiến trúc này thúc đẩy sự tách biệt các mối quan tâm và khả năng bảo trì mã.

### #110. Điều gì xảy ra nếu một dependency không thể được phân giải khi khởi động?
**Mức độ:** `Junior`

NestJS ném ra một lỗi khi khởi động và ứng dụng không khởi động. Việc xác thực sớm này ngăn ngừa lỗi trong môi trường production và đảm bảo tất cả các dependency được cấu hình đúng. Lỗi chỉ rõ provider nào bị thiếu và trong module nào, giúp việc gỡ lỗi dễ dàng hơn.

### #111. Làm thế nào để import một module vào một module khác?
**Mức độ:** `Junior`

Module cần import phải được thêm vào mảng imports của decorator @Module(). Điều này làm cho tất cả các provider được export bởi module đã import trở nên khả dụng. Đây là cách NestJS cho phép kết hợp và tái sử dụng các tính năng giữa các module.

### #112. Chức năng của tệp main.ts trong một ứng dụng NestJS là gì?
**Mức độ:** `Junior`

Tệp main.ts là điểm vào của ứng dụng. Nó tạo instance NestJS bằng NestFactory.create(), cấu hình ứng dụng (CORS, pipe, tiền tố, v.v.) và khởi động máy chủ HTTP bằng app.listen(). Đây là nơi duy nhất ứng dụng được bootstrap và các cấu hình toàn cục được áp dụng.

### #113. Lợi thế của việc dùng decorator thay vì cấu hình bằng tệp JSON là gì?
**Mức độ:** `Junior`

Decorator cung cấp cấu hình khai báo trực tiếp trong mã, cho phép xác thực TypeScript tại thời điểm biên dịch, cải thiện khả năng đọc bằng cách giữ cấu hình và mã cùng nhau, và tạo điều kiện cho việc tái cấu trúc bằng các công cụ IDE. Chúng làm cho mã tự tài liệu hóa và giảm lỗi cấu hình so với các tệp JSON riêng biệt.
