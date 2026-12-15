# 11. API Platform

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#225** (`Mid-level`) — API Platform trong hệ sinh thái Symfony là gì?
- **#226** (`Mid-level`) — Làm thế nào để expose một entity Doctrine dưới dạng resource của API Platform?
- **#227** (`Mid-level`) — API Platform sử dụng định dạng dữ liệu nào theo mặc định cho các phản hồi REST?
- **#228** (`Mid-level`) — Làm thế nào để giới hạn các thao tác khả dụng trên một resource của API Platform?
- **#229** (`Mid-level`) — Mục đích của serialization groups trong API Platform là gì?
- **#230** (`Mid-level`) — Sự khác biệt giữa normalizationContext và denormalizationContext trong API Platform là gì?
- **#231** (`Mid-level`) — Làm thế nào để bật phân trang trên một collection của API Platform?
- **#232** (`Mid-level`) — Nên dùng loại filter nào để cho phép tìm kiếm văn bản trên nhiều thuộc tính?
- **#233** (`Mid-level`) — Làm thế nào để lọc một collection theo khoảng ngày trong API Platform?
- **#234** (`Mid-level`) — Chức năng của tham số order trong #[ApiFilter(OrderFilter::class)] là gì?
- **#235** (`Mid-level`) — Làm thế nào để tạo một custom operation trong API Platform?
- **#236** (`Mid-level`) — Vai trò của một State Provider trong API Platform 3.x là gì?
- **#237** (`Mid-level`) — Vai trò của một State Processor trong API Platform 3.x là gì?
- **#238** (`Mid-level`) — Làm thế nào để bảo mật một endpoint của API Platform bằng vai trò người dùng?
- **#239** (`Mid-level`) — Làm thế nào để tùy chỉnh tài liệu OpenAPI được tạo bởi API Platform?
- **#240** (`Mid-level`) — Làm thế nào để xử lý các mối quan hệ giữa các entity trong phản hồi của API Platform?
- **#241** (`Mid-level`) — Làm thế nào để triển khai xác thực tùy chỉnh trên một resource của API Platform?
- **#242** (`Mid-level`) — Sự khác biệt giữa một operation collection và một operation item trong API Platform là gì?
- **#243** (`Mid-level`) — Làm thế nào để sử dụng một DTO (Data Transfer Object) làm input hoặc output của một operation API Platform?
- **#244** (`Mid-level`) — Làm thế nào để triển khai versioning API với API Platform?
- **#245** (`Mid-level`) — Làm thế nào để xử lý các lỗi và exception tùy chỉnh trong API Platform?
- **#246** (`Mid-level`) — Làm thế nào để tối ưu hiệu năng của API Platform trong môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #225. API Platform trong hệ sinh thái Symfony là gì?
**Mức độ:** `Mid-level`

API Platform là một framework mã nguồn mở chuyên dùng để tạo các API REST và GraphQL. Nó tích hợp nguyên bản với Symfony và tự động tạo tài liệu OpenAPI, một giao diện quản trị và các endpoint CRUD từ các entity Doctrine. Cách tiếp cận này giảm đáng kể thời gian phát triển API.

### #226. Làm thế nào để expose một entity Doctrine dưới dạng resource của API Platform?
**Mức độ:** `Mid-level`

Để expose một entity dưới dạng resource của API Platform, chỉ cần thêm thuộc tính #[ApiResource] vào lớp entity. Thuộc tính này yêu cầu API Platform tự động tạo các endpoint CRUD (GET, POST, PUT, PATCH, DELETE) cho entity này. Không cần cấu hình route thủ công.

### #227. API Platform sử dụng định dạng dữ liệu nào theo mặc định cho các phản hồi REST?
**Mức độ:** `Mid-level`

API Platform sử dụng JSON-LD (JSON for Linked Data) theo mặc định. Định dạng này làm phong phú JSON với siêu dữ liệu ngữ nghĩa mô tả mối quan hệ giữa các resource, kiểu dữ liệu và các liên kết hypermedia. Điều này tạo thuận lợi cho khả năng tương tác và việc tự động khám phá API bởi các client.

### #228. Làm thế nào để giới hạn các thao tác khả dụng trên một resource của API Platform?
**Mức độ:** `Mid-level`

Thuộc tính #[ApiResource] chấp nhận một tham số operations cho phép định nghĩa rõ ràng các thao tác khả dụng. Ví dụ, operations: [new Get(), new GetCollection()] chỉ expose các thao tác đọc. Điều này cho phép kiểm soát chi tiết những hành động HTTP nào được phép trên mỗi resource.

### #229. Mục đích của serialization groups trong API Platform là gì?
**Mức độ:** `Mid-level`

Serialization groups cho phép kiểm soát những thuộc tính nào của một entity được hiển thị trong các ngữ cảnh khác nhau. Bằng cách dùng attribute #[Groups] trên các thuộc tính và normalizationContext/denormalizationContext trên #[ApiResource], có thể dùng các biểu diễn khác nhau cho việc đọc và ghi, hoặc tùy theo các operation.

### #230. Sự khác biệt giữa normalizationContext và denormalizationContext trong API Platform là gì?
**Mức độ:** `Mid-level`

normalizationContext áp dụng khi chuyển đổi một đối tượng thành dữ liệu đầu ra (phản hồi API - GET), trong khi denormalizationContext áp dụng khi chuyển đổi dữ liệu đầu vào thành đối tượng (yêu cầu API - POST/PUT/PATCH). Điều này cho phép có các thuộc tính khác nhau khi đọc và ghi.

### #231. Làm thế nào để bật phân trang trên một collection của API Platform?
**Mức độ:** `Mid-level`

Phân trang được bật mặc định trong API Platform với 30 mục mỗi trang. Hành vi này có thể được tùy chỉnh bằng paginationItemsPerPage trong #[ApiResource] hoặc tắt bằng paginationEnabled: false. Các tham số page và itemsPerPage cho phép client điều hướng qua các kết quả.

### #232. Nên dùng loại filter nào để cho phép tìm kiếm văn bản trên nhiều thuộc tính?
**Mức độ:** `Mid-level`

SearchFilter cho phép thực hiện tìm kiếm văn bản trên các thuộc tính của entity. Bằng cách cấu hình #[ApiFilter(SearchFilter::class, properties: ['title' => 'partial', 'description' => 'partial'])], client có thể tìm kiếm với khớp một phần. Các strategy có sẵn là exact, partial, start, end và word_start.

### #233. Làm thế nào để lọc một collection theo khoảng ngày trong API Platform?
**Mức độ:** `Mid-level`

DateFilter cho phép lọc theo khoảng ngày bằng các tham số before, after, strictly_before và strictly_after. Bằng cách cấu hình #[ApiFilter(DateFilter::class, properties: ['createdAt'])], client có thể lọc với các URL như /articles?createdAt[after]=2024-01-01&createdAt[before]=2024-12-31.

### #234. Chức năng của tham số order trong #[ApiFilter(OrderFilter::class)] là gì?
**Mức độ:** `Mid-level`

OrderFilter cho phép client sắp xếp kết quả của một collection theo các thuộc tính cụ thể. Bằng cách cấu hình #[ApiFilter(OrderFilter::class, properties: ['createdAt', 'title'])], client có thể sử dụng các tham số như ?order[createdAt]=desc&order[title]=asc để sắp xếp kết quả.

### #235. Làm thế nào để tạo một custom operation trong API Platform?
**Mức độ:** `Mid-level`

Để tạo một custom operation, hãy sử dụng các lớp operation như Get, Post, Patch với các tham số tùy chỉnh. Định nghĩa một controller hoặc processor tùy chỉnh, một uriTemplate cụ thể, và tùy chọn input/output khác nhau. Ví dụ: new Post(uriTemplate: '/books/{id}/publish', controller: PublishController::class).

### #236. Vai trò của một State Provider trong API Platform 3.x là gì?
**Mức độ:** `Mid-level`

Một State Provider chịu trách nhiệm lấy dữ liệu cho một operation. Nó thay thế cho Data Provider cũ của API Platform 2.x. Bằng cách triển khai ProviderInterface, việc lấy dữ liệu có thể được tùy chỉnh từ bất kỳ nguồn nào (cơ sở dữ liệu, API bên ngoài, cache). Đây là pattern được sử dụng cho các operation đọc.

### #237. Vai trò của một State Processor trong API Platform 3.x là gì?
**Mức độ:** `Mid-level`

Một State Processor chịu trách nhiệm lưu trữ hoặc xóa dữ liệu sau một operation ghi. Nó thay thế cho Data Persister cũ của API Platform 2.x. Bằng cách triển khai ProcessorInterface, logic lưu trữ có thể được tùy chỉnh, các event có thể được gửi, hoặc các service bên ngoài có thể được tích hợp sau khi sửa đổi dữ liệu.

### #238. Làm thế nào để bảo mật một endpoint của API Platform bằng vai trò người dùng?
**Mức độ:** `Mid-level`

API Platform tích hợp với hệ thống bảo mật của Symfony. Tham số security trong các operation cho phép định nghĩa các biểu thức bảo mật. Ví dụ: new Get(security: "is_granted('ROLE_ADMIN')") hạn chế quyền truy cập cho quản trị viên. Các biểu thức có thể dùng object để truy cập entity và user cho người dùng đang kết nối.

### #239. Làm thế nào để tùy chỉnh tài liệu OpenAPI được tạo bởi API Platform?
**Mức độ:** `Mid-level`

API Platform tự động tạo tài liệu OpenAPI. Nó có thể được tùy chỉnh thông qua tham số openapi trong #[ApiResource] hoặc các operation, bằng cách định nghĩa mô tả, ví dụ và tag. Một OpenApiFactory tùy chỉnh cho phép các sửa đổi nâng cao hơn. Tài liệu được truy cập tại /api/docs theo mặc định.

### #240. Làm thế nào để xử lý các mối quan hệ giữa các entity trong phản hồi của API Platform?
**Mức độ:** `Mid-level`

Theo mặc định, API Platform biểu diễn các mối quan hệ dưới dạng IRI (Internationalized Resource Identifier). Để nhúng dữ liệu liên quan, cần đưa các thuộc tính của mối quan hệ vào serialization group. Thuộc tính #[ApiProperty(readableLink: true)] buộc nhúng. Điều này giúp tránh vấn đề N+1 bằng cách kiểm soát chặt chẽ dữ liệu được trả về.

### #241. Làm thế nào để triển khai xác thực tùy chỉnh trên một resource của API Platform?
**Mức độ:** `Mid-level`

API Platform sử dụng thành phần Validator của Symfony. Các ràng buộc xác thực có thể được thêm thông qua các attribute PHP 8 như #[Assert\NotBlank], #[Assert\Email], hoặc các ràng buộc tùy chỉnh. Tham số validationContext trong các operation cho phép áp dụng các nhóm xác thực cụ thể tùy theo ngữ cảnh.

### #242. Sự khác biệt giữa một operation collection và một operation item trong API Platform là gì?
**Mức độ:** `Mid-level`

Các operation collection (GetCollection, Post) hoạt động trên toàn bộ tập hợp tài nguyên (/api/books), trong khi các operation item (Get, Put, Patch, Delete) hoạt động trên một tài nguyên cụ thể được xác định bằng IRI của nó (/api/books/1). Sự phân biệt này là nền tảng để hiểu routing và thiết kế API RESTful.

### #243. Làm thế nào để sử dụng một DTO (Data Transfer Object) làm input hoặc output của một operation API Platform?
**Mức độ:** `Mid-level`

Các tham số input và output trong các operation cho phép chỉ định các lớp DTO khác với entity. Ví dụ: new Post(input: CreateBookInput::class, output: BookOutput::class). Sau đó một State Processor chuyển đổi DTO thành entity. Điều này cho phép tách biểu diễn API khỏi cấu trúc nội bộ của entity.

### #244. Làm thế nào để triển khai versioning API với API Platform?
**Mức độ:** `Mid-level`

Có nhiều chiến lược versioning khả thi: URL prefix (/api/v1/books), header tùy chỉnh (Accept-Version), hoặc media type (Accept: application/vnd.api+json;version=1). API Platform khuyến nghị sử dụng các lớp resource khác nhau cho mỗi phiên bản hoặc serialization groups có điều kiện. routePrefix cho phép thêm tiền tố vào các URL.

### #245. Làm thế nào để xử lý các lỗi và exception tùy chỉnh trong API Platform?
**Mức độ:** `Mid-level`

API Platform sử dụng exception handler của Symfony và trả về các phản hồi JSON-LD có cấu trúc cho các lỗi. Các exception tùy chỉnh có thể triển khai HttpExceptionInterface để kiểm soát mã HTTP. Một ExceptionListener tùy chỉnh hoặc ErrorNormalizer cho phép định dạng lỗi theo nhu cầu cụ thể trong khi vẫn tuân thủ các tiêu chuẩn.

### #246. Làm thế nào để tối ưu hiệu năng của API Platform trong môi trường production?
**Mức độ:** `Mid-level`

Một số chiến lược tối ưu là cần thiết: bật HTTP cache với các header ETag và Cache-Control, sử dụng Varnish làm reverse proxy, tối ưu các truy vấn Doctrine bằng join (fetch join), tắt các tính năng không dùng đến (GraphQL, v.v.), và biên dịch service container. Symfony profiler giúp xác định các điểm nghẽn.
