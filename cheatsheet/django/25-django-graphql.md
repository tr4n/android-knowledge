# 25. Django & GraphQL

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#523** (`Senior`) — GraphQL là gì và sự khác biệt chính của nó so với REST là gì?
- **#524** (`Senior`) — Hai thư viện GraphQL chính có sẵn cho Django là gì?
- **#525** (`Senior`) — Làm thế nào để định nghĩa một type GraphQL đơn giản với Strawberry để biểu diễn một model User của Django?
- **#526** (`Senior`) — Resolver trong GraphQL là gì và vai trò của nó là gì?
- **#527** (`Senior`) — Sự khác biệt giữa Query và Mutation trong GraphQL là gì?
- **#528** (`Senior`) — Subscription trong GraphQL là gì và khi nào nên dùng nó?
- **#529** (`Senior`) — Làm thế nào để triển khai GraphQL Subscriptions trong một dự án Django?
- **#530** (`Senior`) — Vấn đề N+1 trong bối cảnh GraphQL với Django là gì và tại sao nó nghiêm trọng?
- **#531** (`Senior`) — DataLoader là gì và nó giải quyết vấn đề N+1 trong GraphQL như thế nào?
- **#532** (`Senior`) — Làm thế nào để tích hợp xác thực Django vào một API GraphQL với Strawberry?
- **#533** (`Senior`) — Sự khác biệt chính giữa Strawberry và Graphene-Django về cú pháp định nghĩa kiểu là gì?
- **#534** (`Senior`) — Làm thế nào để xử lý phân trang trong một API GraphQL với Django?
- **#535** (`Senior`) — Làm thế nào để xử lý lỗi trong một API GraphQL một cách phù hợp?
- **#536** (`Senior`) — Introspection trong GraphQL là gì và những rủi ro bảo mật liên quan là gì?
- **#537** (`Senior`) — Làm thế nào để triển khai một mutation tạo đối tượng có xác thực dữ liệu trong Strawberry?
- **#538** (`Senior`) — Input Type trong GraphQL là gì và tại sao nó khác với Object Type?
- **#539** (`Senior`) — Làm thế nào để kiểm thử một API GraphQL của Django một cách hiệu quả?
- **#540** (`Senior`) — Làm thế nào để dùng select_related và prefetch_related với GraphQL nhằm tối ưu các truy vấn Django ORM?
- **#541** (`Senior`) — Union Type trong GraphQL là gì và khi nào nên dùng?
- **#542** (`Senior`) — Làm thế nào để triển khai phân quyền ở cấp trường trong API GraphQL Django?
- **#543** (`Senior`) — Làm thế nào để bảo vệ API GraphQL khỏi tấn công kiểu Query Depth Attack hoặc Query Complexity Attack?
- **#544** (`Senior`) — Làm thế nào để triển khai mẫu Relay cho phân trang với Strawberry và Django?
- **#545** (`Senior`) — Làm thế nào để tích hợp tải lên tệp trong API GraphQL Django?
- **#546** (`Senior`) — Ưu điểm và nhược điểm của việc dùng GraphQL thay vì REST cho một API Django là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #523. GraphQL là gì và sự khác biệt chính của nó so với REST là gì?
**Mức độ:** `Senior`

GraphQL là một ngôn ngữ truy vấn cho API được phát triển bởi Facebook. Không giống như REST vốn cung cấp nhiều endpoint trả về các cấu trúc dữ liệu cố định, GraphQL sử dụng một endpoint duy nhất cho phép client chỉ định chính xác dữ liệu mà nó cần. Điều này giải quyết các vấn đề over-fetching (nhận quá nhiều dữ liệu) và under-fetching (phải thực hiện nhiều yêu cầu) thường gặp với REST.

### #524. Hai thư viện GraphQL chính có sẵn cho Django là gì?
**Mức độ:** `Senior`

Strawberry và Graphene-Django là hai thư viện GraphQL chính cho Django. Graphene-Django trưởng thành hơn và được sử dụng rộng rãi, dùng cú pháp dựa trên lớp. Strawberry hiện đại hơn, sử dụng type hints native của Python và tích hợp tốt hơn với các công cụ kiểm tra kiểu. Strawberry được khuyến nghị cho các dự án mới nhờ cú pháp pythonic hơn và hỗ trợ async native.

### #525. Làm thế nào để định nghĩa một type GraphQL đơn giản với Strawberry để biểu diễn một model User của Django?
**Mức độ:** `Senior`

Với Strawberry, decorator @strawberry.type được dùng trên một lớp dataclass để định nghĩa một type GraphQL. Các trường được khai báo bằng type hints chuẩn của Python (str, int, v.v.). Cách tiếp cận này tận dụng hệ thống kiểu native của Python, giúp mã dễ đọc hơn và tích hợp tốt hơn với các IDE cũng như các công cụ kiểm tra kiểu như mypy.

### #526. Resolver trong GraphQL là gì và vai trò của nó là gì?
**Mức độ:** `Senior`

Resolver là một hàm chịu trách nhiệm lấy dữ liệu cho một trường cụ thể trong schema GraphQL. Mỗi trường trong schema có thể có resolver riêng để quyết định cách lấy dữ liệu (từ cơ sở dữ liệu, một API bên ngoài, cache, v.v.). Resolver cho phép tách định nghĩa schema khỏi logic lấy dữ liệu.

### #527. Sự khác biệt giữa Query và Mutation trong GraphQL là gì?
**Mức độ:** `Senior`

Query được dùng để đọc dữ liệu (thao tác GET) và được kỳ vọng là idempotent, không có tác dụng phụ. Mutation được dùng để thay đổi dữ liệu (tạo, cập nhật, xóa). Mặc dù về mặt kỹ thuật một Query có thể thay đổi dữ liệu, quy ước của GraphQL là tôn trọng sự phân tách này để có một API dễ dự đoán. Mutation thực thi tuần tự, khác với Query có thể thực thi song song.

### #528. Subscription trong GraphQL là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

Subscription là loại thao tác GraphQL thứ ba, cho phép cập nhật theo thời gian thực qua WebSockets. Không giống như Query và Mutation theo mô hình yêu cầu-phản hồi, Subscription duy trì một kết nối mở và đẩy dữ liệu đến client khi có sự kiện xảy ra. Chúng lý tưởng cho thông báo, chat hoặc dashboard thời gian thực.

### #529. Làm thế nào để triển khai GraphQL Subscriptions trong một dự án Django?
**Mức độ:** `Senior`

GraphQL Subscriptions trong Django yêu cầu ASGI và Django Channels để xử lý các kết nối WebSocket. Strawberry cung cấp hỗ trợ Subscription gốc thông qua strawberry.subscription với async generators. Cần cấu hình routing ASGI để chuyển các yêu cầu WebSocket đến đúng consumer GraphQL, sau đó triển khai các resolver subscription dưới dạng async generators yield dữ liệu.

### #530. Vấn đề N+1 trong bối cảnh GraphQL với Django là gì và tại sao nó nghiêm trọng?
**Mức độ:** `Senior`

Vấn đề N+1 xảy ra khi một query GraphQL kích hoạt một truy vấn SQL cho danh sách chính (1), rồi một truy vấn bổ sung cho mỗi phần tử (N) khi truy cập các quan hệ. Với GraphQL, vấn đề này bị khuếch đại vì client có thể yêu cầu các trường lồng nhau sâu, có khả năng gây ra hàng trăm truy vấn SQL. Điều này làm suy giảm nghiêm trọng hiệu năng và khả năng mở rộng của API.

### #531. DataLoader là gì và nó giải quyết vấn đề N+1 trong GraphQL như thế nào?
**Mức độ:** `Senior`

DataLoader là một mẫu batching và caching nhóm các yêu cầu dữ liệu tương tự thành một thao tác duy nhất. Thay vì thực thi N truy vấn riêng lẻ, DataLoader thu thập tất cả các ID được yêu cầu trong một tick của event loop, rồi thực hiện một truy vấn batch duy nhất. Nó cũng duy trì một cache theo từng yêu cầu để tránh tải lại cùng một dữ liệu. Trong Python, thư viện aiodataloader cung cấp chức năng này.

### #532. Làm thế nào để tích hợp xác thực Django vào một API GraphQL với Strawberry?
**Mức độ:** `Senior`

Xác thực Django tích hợp với GraphQL thông qua context của yêu cầu. Strawberry cho phép truy cập request.user trong các resolver thông qua tham số info.context. Có thể tạo các extension hoặc decorator tùy chỉnh để xác minh xác thực, hoặc dùng strawberry-django-auth để tích hợp hoàn chỉnh. Các mutation login thường trả về một token JWT cho các yêu cầu tiếp theo.

### #533. Sự khác biệt chính giữa Strawberry và Graphene-Django về cú pháp định nghĩa kiểu là gì?
**Mức độ:** `Senior`

Strawberry sử dụng type hint gốc của Python và dataclass cùng với decorator @strawberry.type, cung cấp cú pháp hiện đại và tích hợp tốt hơn với các công cụ typing. Graphene-Django sử dụng cách tiếp cận dựa trên lớp kế thừa từ graphene.ObjectType với các trường được định nghĩa rõ ràng như graphene.String(), graphene.Int(). Cách tiếp cận của Strawberry ngắn gọn và mang tính idiomatic hơn trong Python hiện đại.

### #534. Làm thế nào để xử lý phân trang trong một API GraphQL với Django?
**Mức độ:** `Senior`

GraphQL chủ yếu cung cấp hai mẫu phân trang: offset-based (đơn giản với skip/limit) và cursor-based (kiểu Relay với edges/nodes/pageInfo). Phân trang Relay được khuyến nghị cho các tập dữ liệu lớn vì nó hiệu năng hơn và xử lý các thay đổi dữ liệu giữa các trang tốt hơn. Strawberry-django cung cấp các kiểu Connection sẵn dùng để triển khai phân trang Relay trên các QuerySet của Django.

### #535. Làm thế nào để xử lý lỗi trong một API GraphQL một cách phù hợp?
**Mức độ:** `Senior`

GraphQL luôn trả về trạng thái HTTP 200, ngay cả khi có lỗi. Lỗi được đưa vào một mảng 'errors' trong phản hồi JSON. Nên phân biệt lỗi người dùng (xác thực, quyền) được trả về dưới dạng dữ liệu trong payload của mutation, với lỗi hệ thống (ngoại lệ) nằm trong mảng errors. Extensions cho phép thêm metadata như mã lỗi tùy chỉnh.

### #536. Introspection trong GraphQL là gì và những rủi ro bảo mật liên quan là gì?
**Mức độ:** `Senior`

Introspection là một tính năng của GraphQL cho phép client khám phá toàn bộ schema thông qua các truy vấn đặc biệt (__schema, __type). Mặc dù hữu ích cho việc phát triển và các công cụ như GraphiQL, nó lại phơi bày toàn bộ cấu trúc API trong môi trường production. Rủi ro bao gồm việc phát hiện các trường nhạy cảm, endpoint ẩn hoặc cấu trúc nội bộ. Nên tắt introspection trong môi trường production.

### #537. Làm thế nào để triển khai một mutation tạo đối tượng có xác thực dữ liệu trong Strawberry?
**Mức độ:** `Senior`

Trong Strawberry, một mutation được định nghĩa bằng @strawberry.mutation trên một phương thức của kiểu Mutation. Các đối số đầu vào có thể được gán kiểu bằng @strawberry.input để nhóm các trường lại. Việc xác thực có thể dùng các validator của Django (Form, Serializer) hoặc các thư viện như Pydantic. Resolver tạo đối tượng thông qua Django ORM và trả về kiểu GraphQL tương ứng hoặc một union lỗi.

### #538. Input Type trong GraphQL là gì và tại sao nó khác với Object Type?
**Mức độ:** `Senior`

Input Type là các kiểu đặc biệt được dùng riêng cho các đối số của mutation và query (dữ liệu đầu vào). Khác với Object Type vốn có thể có resolver và trường được tính toán, Input Type là cấu trúc dữ liệu đơn giản không chứa logic. Sự tách biệt này đảm bảo đầu vào là các giá trị đơn giản, tránh tham chiếu vòng và đơn giản hóa việc xác thực phía máy chủ.

### #539. Làm thế nào để kiểm thử một API GraphQL của Django một cách hiệu quả?
**Mức độ:** `Senior`

Việc kiểm thử GraphQL trong Django có thể dùng test Client của Django với các yêu cầu POST đến endpoint GraphQL. Strawberry cũng cung cấp một test client gốc cho phép thực thi truy vấn trực tiếp lên schema mà không cần máy chủ HTTP. Nên kiểm thử các query và mutation với nhiều trường hợp khác nhau (thành công, lỗi xác thực, quyền), cũng như từng resolver riêng lẻ để cô lập logic nghiệp vụ.

### #540. Làm thế nào để dùng select_related và prefetch_related với GraphQL nhằm tối ưu các truy vấn Django ORM?
**Mức độ:** `Senior`

Trong GraphQL với Django, việc tối ưu ORM phải được áp dụng động dựa trên các trường được yêu cầu. Resolver có thể phân tích SelectionSet từ info.selected_fields để xác định những quan hệ nào cần thiết, sau đó áp dụng select_related (ForeignKey) hoặc prefetch_related (ManyToMany) tương ứng. Các thư viện như strawberry-django-optimizer tự động hóa việc phân tích SelectionSet này.

### #541. Union Type trong GraphQL là gì và khi nào nên dùng?
**Mức độ:** `Senior`

Union Type biểu diễn một kiểu có thể là một trong nhiều kiểu khả dĩ, không yêu cầu trường chung. Nó hữu ích cho kết quả mutation có thể trả về thành công hoặc các kiểu lỗi khác nhau, hoặc cho các tìm kiếm đa hình trả về các thực thể khác nhau. Client dùng inline fragment (...on TypeName) để truy cập các trường riêng của từng kiểu khả dĩ.

### #542. Làm thế nào để triển khai phân quyền ở cấp trường trong API GraphQL Django?
**Mức độ:** `Senior`

Phân quyền cấp trường có thể được triển khai thông qua decorator tùy chỉnh trên resolver, hoặc bằng cách kiểm tra quyền ngay trong resolver qua info.context. Strawberry cho phép tạo extension chạy trước mỗi resolver. Đối với các trường nhạy cảm, có thể trả về None hoặc ném ra exception tùy theo chính sách. Các thư viện như strawberry-django-permissions cung cấp tích hợp với hệ thống phân quyền của Django.

### #543. Làm thế nào để bảo vệ API GraphQL khỏi tấn công kiểu Query Depth Attack hoặc Query Complexity Attack?
**Mức độ:** `Senior`

Tấn công độ sâu khai thác các truy vấn lồng nhau để làm quá tải máy chủ. Các biện pháp bảo vệ bao gồm: giới hạn độ sâu tối đa của truy vấn, tính toán và giới hạn tổng độ phức tạp (mỗi trường có một chi phí), thiết lập timeout, giới hạn số trường được yêu cầu và triển khai rate limiting. Strawberry cung cấp các trình xác thực độ sâu và độ phức tạp có thể cấu hình trong schema.

### #544. Làm thế nào để triển khai mẫu Relay cho phân trang với Strawberry và Django?
**Mức độ:** `Senior`

Mẫu Relay sử dụng connection với edges, nodes và pageInfo cho phân trang dựa trên cursor mạnh mẽ. Strawberry-django cung cấp các helper như @strawberry.relay.node và Connection tự động tạo cấu trúc này. Cursor thường là các ID được mã hóa base64. Mẫu này xử lý việc chèn/xóa giữa các trang tốt hơn phân trang dựa trên offset truyền thống.

### #545. Làm thế nào để tích hợp tải lên tệp trong API GraphQL Django?
**Mức độ:** `Senior`

GraphQL không hỗ trợ tải lên tệp một cách tự nhiên, nhưng đặc tả GraphQL multipart request cho phép gửi tệp qua multipart/form-data. Strawberry hỗ trợ đặc tả này với kiểu Upload. Tệp có thể truy cập trong resolver như một đối tượng file Django tiêu chuẩn. Ngoài ra, có thể dùng URL đã ký (S3 presigned URLs) để tải lên trực tiếp và chỉ truyền URL cho GraphQL.

### #546. Ưu điểm và nhược điểm của việc dùng GraphQL thay vì REST cho một API Django là gì?
**Mức độ:** `Senior`

Ưu điểm của GraphQL: linh hoạt truy vấn (tránh over/under-fetching), định kiểu mạnh với introspection, tiến hóa API không cần versioning, một endpoint duy nhất. Nhược điểm: phức tạp hơn (N+1, không có HTTP caching native, bảo mật), đường cong học tập, ít phù hợp với các thao tác CRUD đơn giản, công cụ giám sát kém trưởng thành hơn. REST vẫn được ưa chuộng cho các API đơn giản với tài nguyên được định nghĩa rõ ràng và HTTP caching quan trọng.
