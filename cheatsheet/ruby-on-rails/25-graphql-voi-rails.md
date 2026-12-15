# 25. GraphQL với Rails

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#511** (`Senior`) — Gem nào được sử dụng phổ biến nhất để triển khai GraphQL trong một ứng dụng Rails?
- **#512** (`Senior`) — Làm thế nào để định nghĩa một type Object trong graphql-ruby để biểu diễn một model User?
- **#513** (`Senior`) — Sự khác biệt chính giữa một Query và một Mutation trong GraphQL là gì?
- **#514** (`Senior`) — Làm thế nào để khai báo một field với các argument trong một type Query của graphql-ruby?
- **#515** (`Senior`) — Vấn đề hiệu năng lớn nào thường xuyên xảy ra với GraphQL và các association của ActiveRecord?
- **#516** (`Senior`) — Giải pháp native nào của graphql-ruby cho phép giải quyết vấn đề N+1 thông qua batching?
- **#517** (`Senior`) — Làm thế nào để truy cập context của request (người dùng hiện tại, v.v.) trong một resolver graphql-ruby?
- **#518** (`Senior`) — Làm thế nào để triển khai phân quyền ở cấp độ field trong graphql-ruby?
- **#519** (`Senior`) — Nên dùng kiểu GraphQL nào để biểu diễn một field có thể có nhiều kiểu cụ thể khác nhau?
- **#520** (`Senior`) — Làm thế nào để định nghĩa một Interface trong graphql-ruby để chia sẻ các field giữa nhiều type?
- **#521** (`Senior`) — Làm thế nào để trả về lỗi người dùng trong một mutation graphql-ruby mà không raise exception?
- **#522** (`Senior`) — Vai trò của một Input type trong graphql-ruby là gì?
- **#523** (`Senior`) — Làm thế nào để cấu hình endpoint GraphQL trong một ứng dụng Rails?
- **#524** (`Senior`) — Làm thế nào để triển khai phân trang trong một API GraphQL Rails theo các thực hành tốt nhất?
- **#525** (`Senior`) — Làm thế nào để tách logic nghiệp vụ phức tạp từ một field GraphQL vào một class chuyên dụng?
- **#526** (`Senior`) — Nên dùng cách tiếp cận nào để quản lý phiên bản cho một API GraphQL Rails?
- **#527** (`Senior`) — Làm thế nào để triển khai subscription thời gian thực trong graphql-ruby?
- **#528** (`Senior`) — Sự khác biệt giữa graphql-batch và GraphQL::Dataloader để giải quyết vấn đề N+1 là gì?
- **#529** (`Senior`) — Làm thế nào để giới hạn độ phức tạp của truy vấn GraphQL nhằm ngăn chặn các cuộc tấn công từ chối dịch vụ?
- **#530** (`Senior`) — Làm thế nào để kiểm thử một mutation GraphQL trong ứng dụng Rails với RSpec?

---

## Câu hỏi & Câu trả lời nhanh

### #511. Gem nào được sử dụng phổ biến nhất để triển khai GraphQL trong một ứng dụng Rails?
**Mức độ:** `Senior`

Gem graphql-ruby (thường được gọi đơn giản là graphql) là giải pháp tham chiếu để triển khai GraphQL trong Rails. Nó cung cấp một Ruby DSL biểu cảm để định nghĩa types, queries và mutations, cùng với tích hợp native với Rails thông qua routes và controllers. Được Robert Mosolgo duy trì tích cực, nó được các công ty như GitHub và Shopify sử dụng trong môi trường production.

### #512. Làm thế nào để định nghĩa một type Object trong graphql-ruby để biểu diễn một model User?
**Mức độ:** `Senior`

Một type Object trong graphql-ruby kế thừa từ Types::BaseObject và phơi bày các field thông qua phương thức field. Mỗi field chỉ định tên, kiểu GraphQL (String, Int, ID, v.v.) và tính nullable của nó. Cách tiếp cận khai báo này cho phép kiểm soát chính xác dữ liệu nào của model được phơi bày qua API GraphQL, đảm bảo sự tách biệt rõ ràng giữa model ActiveRecord và biểu diễn GraphQL của nó.

### #513. Sự khác biệt chính giữa một Query và một Mutation trong GraphQL là gì?
**Mức độ:** `Senior`

Queries được dùng để đọc dữ liệu (thao tác GET) trong khi Mutations được dùng để sửa đổi dữ liệu (tạo, cập nhật, xóa). Theo quy ước GraphQL, queries là idempotent và có thể được thực thi song song, trong khi mutations được thực thi tuần tự để đảm bảo thứ tự của các tác dụng phụ. Sự phân biệt này là nền tảng cho một API GraphQL được thiết kế tốt.

### #514. Làm thế nào để khai báo một field với các argument trong một type Query của graphql-ruby?
**Mức độ:** `Senior`

Trong graphql-ruby, các argument của một field được khai báo bằng phương thức argument bên trong khối field. Mỗi argument chỉ định tên, kiểu GraphQL và tính nullable của nó thông qua tùy chọn required. Các argument sau đó có thể được truy cập trong phương thức resolver. Cách tiếp cận này cho phép tạo các query có thể lọc và phân trang một cách khai báo.

### #515. Vấn đề hiệu năng lớn nào thường xuyên xảy ra với GraphQL và các association của ActiveRecord?
**Mức độ:** `Senior`

Vấn đề N+1 đặc biệt nghiêm trọng với GraphQL vì client có thể yêu cầu các quan hệ lồng nhau sâu tùy ý. Nếu không tối ưu hóa, mỗi object được resolve sẽ kích hoạt một truy vấn SQL riêng cho các association của nó. Ví dụ, lấy 100 posts cùng với tác giả của chúng tạo ra 101 truy vấn: 1 cho posts và 100 cho mỗi tác giả. Các giải pháp bao gồm GraphQL::Dataloader, graphql-batch hoặc preloading thủ công.

### #516. Giải pháp native nào của graphql-ruby cho phép giải quyết vấn đề N+1 thông qua batching?
**Mức độ:** `Senior`

GraphQL::Dataloader là giải pháp native được tích hợp vào graphql-ruby từ phiên bản 1.12. Nó cho phép nhóm các yêu cầu dữ liệu tương tự và thực thi chúng theo batch thay vì riêng lẻ. Nó sử dụng pattern Source để định nghĩa cách tải dữ liệu theo batch. Cách tiếp cận này lấy cảm hứng từ DataLoader của Facebook và tích hợp liền mạch với việc thực thi truy vấn GraphQL.

### #517. Làm thế nào để truy cập context của request (người dùng hiện tại, v.v.) trong một resolver graphql-ruby?
**Mức độ:** `Senior`

Context được truyền trong quá trình thực thi schema thông qua tham số context trong MySchema.execute. Hash này sau đó có thể được truy cập trong tất cả các resolver thông qua phương thức context. Theo quy ước, người dùng hiện tại (context[:current_user]), request HTTP và các dữ liệu session khác được đặt trong đó. Điều này cho phép triển khai xác thực và phân quyền trong các resolver.

### #518. Làm thế nào để triển khai phân quyền ở cấp độ field trong graphql-ruby?
**Mức độ:** `Senior`

graphql-ruby cung cấp một số cơ chế phân quyền: phương thức authorized? trong type/resolver trả về true/false, các policy object tích hợp với Pundit, hoặc cấu hình pundit_policy_class. Bạn cũng có thể raise GraphQL::ExecutionError để từ chối truy cập kèm một thông báo. Mức độ chi tiết này cho phép kiểm soát quyền truy cập vào từng field riêng lẻ dựa trên quyền của người dùng.

### #519. Nên dùng kiểu GraphQL nào để biểu diễn một field có thể có nhiều kiểu cụ thể khác nhau?
**Mức độ:** `Senior`

Các kiểu Union cho phép một field trả về một trong nhiều kiểu object có thể có. Ví dụ, SearchResult có thể là một User, Post hoặc Comment. Client phải sử dụng inline fragment (...on User) để truy cập các field cụ thể của mỗi kiểu. Khác với Interface định nghĩa các field chung, Union không yêu cầu bất kỳ field chung nào giữa các kiểu thành viên.

### #520. Làm thế nào để định nghĩa một Interface trong graphql-ruby để chia sẻ các field giữa nhiều type?
**Mức độ:** `Senior`

Một Interface trong graphql-ruby được tạo bằng cách kế thừa từ Types::BaseInterface và định nghĩa các field bắt buộc. Các type triển khai interface sử dụng implements InterfaceName và phải cung cấp tất cả các field đã khai báo. Interface hữu ích cho các pattern như Node (với một field id) hoặc Timestampable (với created_at, updated_at). Chúng cho phép các truy vấn đa hình trong khi đảm bảo các field chung.

### #521. Làm thế nào để trả về lỗi người dùng trong một mutation graphql-ruby mà không raise exception?
**Mức độ:** `Senior`

Quy ước GraphQL khuyến nghị trả về các lỗi nghiệp vụ (xác thực, phân quyền) trong payload của mutation thay vì thông qua exception. Thông thường, một field errors (mảng UserError) được định nghĩa trong kiểu trả về của mutation. Điều này cho phép client xử lý lỗi một cách có cấu trúc và nhận dữ liệu một phần khi thành công một phần. Exception được dành riêng cho các lỗi hệ thống không mong muốn.

### #522. Vai trò của một Input type trong graphql-ruby là gì?
**Mức độ:** `Senior`

Các Input type (kế thừa từ Types::BaseInputObject) được dùng để cấu trúc các argument phức tạp được truyền vào mutation và query. Khác với Object type biểu diễn dữ liệu đầu ra, Input type định nghĩa cấu trúc của dữ liệu đầu vào. Chúng cho phép nhóm nhiều argument liên quan (như các thuộc tính của một form) và xác thực chúng một cách nhất quán.

### #523. Làm thế nào để cấu hình endpoint GraphQL trong một ứng dụng Rails?
**Mức độ:** `Senior`

Endpoint GraphQL được cấu hình thông qua một controller Rails (thường là GraphqlController) với một action execute gọi MySchema.execute kèm query, các biến và context. Route được định nghĩa trong routes.rb (thường là POST /graphql). Generator của graphql-ruby tự động tạo cấu trúc này bằng lệnh rails generate graphql:install.

### #524. Làm thế nào để triển khai phân trang trong một API GraphQL Rails theo các thực hành tốt nhất?
**Mức độ:** `Senior`

Đặc tả Relay Connection là phương pháp được khuyến nghị cho phân trang GraphQL. Nó sử dụng các cursor mờ (edges với cursor) thay vì offset số, giải quyết các vấn đề về dữ liệu thay đổi giữa các trang. graphql-ruby cung cấp helper connection_type và các class như GraphQL::Pagination::Connections để triển khai pattern này. Các argument first, last, before, after được chuẩn hóa.

### #525. Làm thế nào để tách logic nghiệp vụ phức tạp từ một field GraphQL vào một class chuyên dụng?
**Mức độ:** `Senior`

Các Resolver class (kế thừa từ Resolvers::Base hoặc GraphQL::Schema::Resolver) cho phép đóng gói logic resolve của một field. Chúng khai báo các argument và kiểu trả về, đồng thời triển khai một phương thức resolve. Điều này cải thiện khả năng kiểm thử và tái sử dụng mã. Chúng có thể được liên kết với một field bằng tùy chọn resolver: MyResolver trong phần khai báo field.

### #526. Nên dùng cách tiếp cận nào để quản lý phiên bản cho một API GraphQL Rails?
**Mức độ:** `Senior`

Khác với các API REST, GraphQL ưa chuộng sự tiến hóa schema liên tục thay vì versioning truyền thống. Các field lỗi thời được đánh dấu bằng directive @deprecated (field :old_field, deprecation_reason: '...'), các field mới được thêm vào mà không phá vỡ những field hiện có, và các field deprecated được xóa sau một giai đoạn chuyển tiếp. Cách tiếp cận này duy trì tính tương thích ngược trong khi cho phép API tiến hóa.

### #527. Làm thế nào để triển khai subscription thời gian thực trong graphql-ruby?
**Mức độ:** `Senior`

Subscription GraphQL cho phép máy chủ đẩy dữ liệu đến client theo thời gian thực. Trong graphql-ruby, một type Subscription được định nghĩa với các field lắng nghe sự kiện. Tích hợp với ActionCable của Rails là phổ biến nhất: schema dùng use GraphQL::Subscriptions::ActionCableSubscriptions và các sự kiện được kích hoạt qua MySchema.subscriptions.trigger. Redis thường được dùng để lưu trữ các subscription.

### #528. Sự khác biệt giữa graphql-batch và GraphQL::Dataloader để giải quyết vấn đề N+1 là gì?
**Mức độ:** `Senior`

graphql-batch là một gem bên ngoài (của Shopify) sử dụng promise để batching, trong khi GraphQL::Dataloader được tích hợp native vào graphql-ruby từ phiên bản 1.12. Dataloader sử dụng pattern Source và đơn giản hơn để cấu hình. graphql-batch cung cấp sự linh hoạt hơn cho các trường hợp phức tạp nhưng yêu cầu một phụ thuộc bổ sung. Đối với các dự án mới, Dataloader thường được khuyến nghị.

### #529. Làm thế nào để giới hạn độ phức tạp của truy vấn GraphQL nhằm ngăn chặn các cuộc tấn công từ chối dịch vụ?
**Mức độ:** `Senior`

graphql-ruby cung cấp một số cơ chế bảo vệ: max_complexity giới hạn tổng điểm độ phức tạp của một truy vấn (mỗi field có một chi phí), max_depth giới hạn độ sâu lồng nhau của các selection, và timeout làm gián đoạn các truy vấn chạy lâu. Có thể định nghĩa chi phí tùy chỉnh cho mỗi field bằng complexity: ->(...). Các biện pháp bảo vệ này ngăn các truy vấn sâu hoặc tốn kém một cách độc hại làm quá tải máy chủ.

### #530. Làm thế nào để kiểm thử một mutation GraphQL trong ứng dụng Rails với RSpec?
**Mức độ:** `Senior`

Để kiểm thử các mutation GraphQL với RSpec, nên gọi trực tiếp MySchema.execute với chuỗi query, các biến và một context giả lập. Điều này cho phép kiểm thử logic resolve mà không cần đi qua HTTP. Sau đó kiểm tra dữ liệu trả về và các tác dụng phụ (tạo bản ghi trong cơ sở dữ liệu, v.v.). Đối với kiểm thử tích hợp đầy đủ, có thể dùng request spec với POST /graphql và body phù hợp.
