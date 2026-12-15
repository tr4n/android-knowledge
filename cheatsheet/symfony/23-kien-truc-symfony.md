# 23. Kiến trúc Symfony

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#455** (`Senior`) — Trong hexagonal architecture, vai trò chính của ports là gì?
- **#456** (`Senior`) — Adapter trong hexagonal architecture của Symfony là gì?
- **#457** (`Senior`) — Trong Domain-Driven Design, đặc điểm chính của một Value Object là gì?
- **#458** (`Senior`) — Vai trò của một Aggregate Root trong DDD là gì?
- **#459** (`Senior`) — DTO (Data Transfer Object) là gì và khi nào sử dụng nó trong Symfony?
- **#460** (`Senior`) — Trong CQRS, sự khác biệt cơ bản giữa Command và Query là gì?
- **#461** (`Senior`) — Bounded Context trong Domain-Driven Design là gì?
- **#462** (`Senior`) — Làm thế nào để triển khai pattern Repository trong hexagonal architecture với Symfony?
- **#463** (`Senior`) — Lợi ích chính của việc sử dụng Domain Events trong DDD là gì?
- **#464** (`Senior`) — Làm thế nào để cấu trúc các thư mục trong một dự án Symfony theo hexagonal architecture?
- **#465** (`Senior`) — Sự khác biệt giữa Domain Service và Application Service là gì?
- **#466** (`Senior`) — Làm thế nào để xử lý giao tiếp giữa các Bounded Contexts trong một ứng dụng Symfony?
- **#467** (`Senior`) — Anti-Corruption Layer (ACL) là gì và khi nào nên sử dụng nó?
- **#468** (`Senior`) — Làm thế nào để triển khai CQRS với Symfony Messenger?
- **#469** (`Senior`) — Dependency Inversion Principle (DIP) trong hexagonal architecture là gì?
- **#470** (`Senior`) — Làm thế nào để kiểm thử một Use Case trong hexagonal architecture mà không phụ thuộc vào infrastructure?
- **#471** (`Senior`) — Pattern Specification trong DDD là gì và sử dụng nó như thế nào?
- **#472** (`Senior`) — Làm thế nào để xử lý business validation trong kiến trúc DDD với Symfony?
- **#473** (`Senior`) — Pattern Factory trong DDD là gì và khi nào dùng nó để tạo aggregates?
- **#474** (`Senior`) — Làm thế nào để ánh xạ Value Objects của Doctrine bằng Embeddables?
- **#475** (`Senior`) — Sự khác biệt giữa Event Sourcing và lưu trữ trạng thái truyền thống là gì?
- **#476** (`Senior`) — Làm thế nào để xử lý các transaction trong một kiến trúc CQRS với nhiều aggregates?
- **#477** (`Senior`) — Ubiquitous language trong DDD là gì?
- **#478** (`Senior`) — Khi nào nên dùng pattern Read Model (Projection) trong CQRS?

---

## Câu hỏi & Câu trả lời nhanh

### #455. Trong hexagonal architecture, vai trò chính của ports là gì?
**Mức độ:** `Senior`

Ports là các interface định nghĩa hợp đồng giữa business domain và thế giới bên ngoài. Primary ports (hay driving ports) cho phép các tác nhân bên ngoài kích hoạt các hành động trong domain, trong khi secondary ports (hay driven ports) cho phép domain tương tác với hạ tầng bên ngoài như cơ sở dữ liệu hoặc dịch vụ bên thứ ba. Sự trừu tượng này cho phép thay đổi cách triển khai mà không ảnh hưởng đến business domain.

### #456. Adapter trong hexagonal architecture của Symfony là gì?
**Mức độ:** `Senior`

Adapter là một triển khai cụ thể của một port, làm cầu nối giữa thế giới bên ngoài và domain. Ví dụ, DoctrineUserRepository là một adapter triển khai port UserRepositoryInterface. Ở phía primary, một controller Symfony là một adapter chuyển đổi các request HTTP thành các use case của domain. Sự tách biệt này cho phép kiểm thử domain độc lập với infrastructure.

### #457. Trong Domain-Driven Design, đặc điểm chính của một Value Object là gì?
**Mức độ:** `Senior`

Một Value Object được định nghĩa bằng các thuộc tính của nó, không phải bằng một định danh. Hai Value Object có cùng giá trị được coi là bằng nhau. Chúng là bất biến: bất kỳ thay đổi nào cũng tạo ra một instance mới. Ví dụ, một đối tượng Email hoặc Money là các Value Object điển hình. Tính bất biến này đảm bảo tính nhất quán của dữ liệu và giúp suy luận về mã dễ dàng hơn trong các hệ thống phức tạp.

### #458. Vai trò của một Aggregate Root trong DDD là gì?
**Mức độ:** `Senior`

Aggregate Root là entity chính của một aggregate, đảm bảo tính nhất quán của các bất biến nghiệp vụ. Mọi thay đổi đối với các entity nội bộ của aggregate đều phải đi qua Aggregate Root. Đây là điểm vào duy nhất có thể truy cập từ bên ngoài aggregate. Ví dụ, một Order là Aggregate Root kiểm soát các OrderLines của nó. Các repositories chỉ làm việc với các Aggregate Roots.

### #459. DTO (Data Transfer Object) là gì và khi nào sử dụng nó trong Symfony?
**Mức độ:** `Senior`

DTO là một đối tượng đơn giản không có business logic, được dùng để truyền dữ liệu giữa các tầng. Nó tách biệt cách biểu diễn dữ liệu bên ngoài khỏi cấu trúc nội bộ của domain. Trong Symfony, DTO được dùng cho form, request API và response. Chúng bảo vệ domain bằng cách tránh phơi bày trực tiếp các entity và cho phép kiểm tra dữ liệu đầu vào trước khi chuyển vào domain.

### #460. Trong CQRS, sự khác biệt cơ bản giữa Command và Query là gì?
**Mức độ:** `Senior`

Trong CQRS (Command Query Responsibility Segregation), một Command thay đổi trạng thái hệ thống mà không trả về dữ liệu đáng kể, trong khi một Query đọc dữ liệu mà không thay đổi trạng thái. Sự tách biệt này cho phép tối ưu hóa độc lập các mô hình đọc và ghi. Command thường bất đồng bộ và đi qua một message bus, trong khi Query có thể dùng các projection được tối ưu cho việc đọc.

### #461. Bounded Context trong Domain-Driven Design là gì?
**Mức độ:** `Senior`

Bounded Context là một ranh giới rõ ràng trong đó một domain model cụ thể được áp dụng. Mỗi Bounded Context có ubiquitous language và các entity riêng của nó. Ví dụ, khái niệm Customer có thể có các thuộc tính khác nhau trong ngữ cảnh Sales và ngữ cảnh Billing. Sự tách biệt này ngăn chặn việc làm ô nhiễm mô hình và cho phép mỗi nhóm làm việc độc lập trên ngữ cảnh của mình.

### #462. Làm thế nào để triển khai pattern Repository trong hexagonal architecture với Symfony?
**Mức độ:** `Senior`

Repository trong hexagonal architecture được chia thành hai phần: một interface (port) trong domain định nghĩa hợp đồng, và một triển khai cụ thể (adapter) trong infrastructure sử dụng Doctrine. Interface thuộc về domain và không phụ thuộc vào bất kỳ công nghệ nào. Triển khai Doctrine được inject thông qua service container của Symfony. Cách tiếp cận này cho phép kiểm thử domain bằng các repository in-memory.

### #463. Lợi ích chính của việc sử dụng Domain Events trong DDD là gì?
**Mức độ:** `Senior`

Domain Events cho phép tách rời (decouple) các phần khác nhau của hệ thống bằng cách báo hiệu rằng một sự kiện nghiệp vụ quan trọng đã xảy ra. Ví dụ, UserRegistered hoặc OrderPlaced. Các bounded context khác có thể phản ứng với các sự kiện này mà không cần ràng buộc trực tiếp. Điều này thúc đẩy khả năng mở rộng: thêm hành vi mới chỉ cần tạo một listener mới mà không sửa đổi mã hiện có. Với Symfony Messenger, các sự kiện này có thể được xử lý bất đồng bộ.

### #464. Làm thế nào để cấu trúc các thư mục trong một dự án Symfony theo hexagonal architecture?
**Mức độ:** `Senior`

Hexagonal architecture tổ chức code thành ba tầng chính: Domain (các entity, value objects, ports, domain services), Application (use cases, commands, queries, handlers) và Infrastructure (các adapter Doctrine, controllers, cấu hình Symfony). Domain nằm ở trung tâm và không phụ thuộc vào bất kỳ thứ gì. Application điều phối domain. Infrastructure cung cấp các triển khai cụ thể. Cấu trúc này có thể được tổ chức theo bounded context đối với các dự án phức tạp.

### #465. Sự khác biệt giữa Domain Service và Application Service là gì?
**Mức độ:** `Senior`

Một Domain Service chứa business logic không thuộc về một cách tự nhiên cho bất kỳ entity cụ thể nào. Ví dụ, một dịch vụ tính toán giá liên quan đến nhiều entity. Một Application Service (hay Use Case) điều phối các thao tác của domain để đáp ứng một use case cụ thể. Nó quản lý các transaction, gọi các Repository và điều phối các domain services. Application Service không chứa business logic, nó ủy thác cho domain.

### #466. Làm thế nào để xử lý giao tiếp giữa các Bounded Contexts trong một ứng dụng Symfony?
**Mức độ:** `Senior`

Giao tiếp giữa các Bounded Contexts sử dụng các cơ chế tách rời: Domain Events cho giao tiếp bất đồng bộ, Anti-Corruption Layer để dịch các mô hình giữa các context, hoặc Shared Kernel cho các khái niệm thực sự được chia sẻ. Symfony Messenger giúp việc phát hành và tiêu thụ event trở nên dễ dàng. Mỗi context duy trì mô hình riêng của mình và dịch dữ liệu nhận được từ các context khác thông qua các adapter chuyên dụng.

### #467. Anti-Corruption Layer (ACL) là gì và khi nào nên sử dụng nó?
**Mức độ:** `Senior`

Anti-Corruption Layer là một lớp chuyển đổi bảo vệ một bounded context khỏi bị ô nhiễm bởi một mô hình bên ngoài. Nó chuyển đổi các khái niệm, cấu trúc và dữ liệu từ một hệ thống bên ngoài sang mô hình domain cục bộ. Hữu ích khi tích hợp với các API bên thứ ba, hệ thống legacy hoặc các bounded context khác. ACL cô lập domain khỏi các thay đổi bên ngoài và duy trì sự thuần khiết của mô hình nghiệp vụ nội bộ.

### #468. Làm thế nào để triển khai CQRS với Symfony Messenger?
**Mức độ:** `Senior`

Với Symfony Messenger, CQRS được triển khai bằng cách tạo hai bus riêng biệt: một CommandBus cho các Command (thay đổi) và một QueryBus cho các Query (đọc). Mỗi Command hoặc Query là một đối tượng PHP đơn giản (message) với Handler tương ứng. Các Command có thể được định tuyến tới các transport bất đồng bộ (RabbitMQ, Redis). Các Query vẫn đồng bộ để trả về dữ liệu ngay lập tức. Cấu hình được thực hiện trong messenger.yaml.

### #469. Dependency Inversion Principle (DIP) trong hexagonal architecture là gì?
**Mức độ:** `Senior`

DIP nêu rằng các module cấp cao (domain) không nên phụ thuộc vào các module cấp thấp (infrastructure), mà cả hai nên phụ thuộc vào các abstraction. Trong hexagonal architecture, domain định nghĩa các interface (ports) và infrastructure cung cấp các implementation (adapters). Luồng phụ thuộc đi từ infrastructure tới domain, không bao giờ ngược lại. Symfony giúp việc này dễ dàng thông qua autowiring, tự động inject các implementation cụ thể.

### #470. Làm thế nào để kiểm thử một Use Case trong hexagonal architecture mà không phụ thuộc vào infrastructure?
**Mức độ:** `Senior`

Unit test cho Use Case sử dụng test double (mock, stub, fake) cho các port. Ví dụ, một InMemoryUserRepository triển khai UserRepositoryInterface. Use Case được kiểm thử một cách cô lập mà không cần cơ sở dữ liệu hay dịch vụ bên ngoài. Các assertion xác minh hành vi nghiệp vụ và các side effect mong đợi. PHPUnit cùng với Prophecy hoặc Mockery giúp dễ dàng tạo các double này. Cách tiếp cận này đảm bảo các bài kiểm thử nhanh và xác định.

### #471. Pattern Specification trong DDD là gì và sử dụng nó như thế nào?
**Mức độ:** `Senior`

Pattern Specification đóng gói một quy tắc nghiệp vụ trong một đối tượng có thể tái sử dụng, có thể kết hợp với các specification khác thông qua các toán tử logic (and, or, not). Ví dụ, IsActiveUserSpecification và HasPremiumSubscriptionSpecification. Các specification có thể lọc các collection in-memory hoặc được chuyển đổi thành tiêu chí truy vấn cho repository. Điều này tránh việc trùng lặp logic nghiệp vụ giữa domain và các truy vấn.

### #472. Làm thế nào để xử lý business validation trong kiến trúc DDD với Symfony?
**Mức độ:** `Senior`

Business validation trong DDD diễn ra ở nhiều cấp độ: Value Objects xác thực tính nhất quán của chính chúng khi khởi tạo (email hợp lệ, số tiền dương), các entity bảo vệ bất biến của chúng thông qua các phương thức business, và Domain Services xác thực các quy tắc liên quan đến nhiều aggregates. Việc xác thực kỹ thuật (định dạng, kiểu) vẫn nằm trong các DTOs với Symfony Validator. Domain ném ra các business exception rõ ràng thay vì trả về boolean.

### #473. Pattern Factory trong DDD là gì và khi nào dùng nó để tạo aggregates?
**Mức độ:** `Senior`

Pattern Factory trong DDD đóng gói logic tạo aggregate phức tạp. Một Factory được dùng khi việc tạo bao gồm nhiều bước, các business validation, hoặc sự phối hợp của nhiều đối tượng. Ví dụ, OrderFactory tạo một Order cùng với các OrderLines của nó trong khi bảo đảm các bất biến. Factory có thể là một phương thức tĩnh trên aggregate, một lớp chuyên dụng, hoặc một Domain Service. Nó tách biệt độ phức tạp của việc xây dựng khỏi phần còn lại của mã.

### #474. Làm thế nào để ánh xạ Value Objects của Doctrine bằng Embeddables?
**Mức độ:** `Senior`

Doctrine Embeddables cho phép ánh xạ Value Objects như các thành phần được nhúng bên trong một entity. Thuộc tính Embedded trên property của entity cho biết các cột của Value Object sẽ được thêm vào bảng của entity. Value Object sử dụng thuộc tính Embeddable. Ví dụ, một entity User với một Value Object Address có các property street, city, zipCode trở thành các cột của bảng user. Điều này giữ nguyên tính bất biến và ngữ nghĩa của Value Object.

### #475. Sự khác biệt giữa Event Sourcing và lưu trữ trạng thái truyền thống là gì?
**Mức độ:** `Senior`

Event Sourcing lưu trữ tất cả các sự kiện đã thay đổi một aggregate thay vì trạng thái cuối cùng của nó. Trạng thái hiện tại được tái tạo bằng cách phát lại các sự kiện. Ưu điểm: audit trail đầy đủ, khả năng xây dựng lại trạng thái tại bất kỳ thời điểm nào, dễ debug. Nhược điểm: độ phức tạp tăng, hiệu năng đọc (dùng các projection CQRS). Lưu trữ truyền thống chỉ giữ trạng thái cuối cùng, làm mất lịch sử thay đổi và lý do của chúng.

### #476. Làm thế nào để xử lý các transaction trong một kiến trúc CQRS với nhiều aggregates?
**Mức độ:** `Senior`

Trong CQRS, một Command chỉ nên sửa đổi một aggregate cho mỗi transaction để đảm bảo tính nhất quán. Nếu phải sửa đổi nhiều aggregates, hãy dùng eventual consistency thông qua Domain Events. Aggregate đầu tiên được sửa đổi và phát ra một event. Các aggregates khác phản ứng một cách bất đồng bộ. Đối với các trường hợp quan trọng đòi hỏi tính nguyên tử nghiêm ngặt, hãy xem xét lại ranh giới của aggregate hoặc dùng mẫu Saga để điều phối các transaction phân tán.

### #477. Ubiquitous language trong DDD là gì?
**Mức độ:** `Senior`

Ubiquitous language là một bộ từ vựng chung được chia sẻ giữa các lập trình viên và các chuyên gia nghiệp vụ trong một Bounded Context. Nó được phản ánh trực tiếp trong code: tên lớp, phương thức, biến. Ví dụ, dùng Order, Ship, Cancel thay vì các thuật ngữ kỹ thuật chung chung. Ngôn ngữ này loại bỏ sự mơ hồ và tạo điều kiện cho giao tiếp. Nó tiến hóa cùng với sự hiểu biết về domain và phải được nhóm tài liệu hóa cũng như duy trì một cách tích cực.

### #478. Khi nào nên dùng pattern Read Model (Projection) trong CQRS?
**Mức độ:** `Senior`

Read Model hay Projection là các view được tối ưu cho các truy vấn đọc trong CQRS. Chúng được xây dựng từ Domain Events và lưu ở định dạng phi chuẩn hóa phù hợp với nhu cầu hiển thị. Ví dụ, một projection OrderSummaryView chứa tất cả dữ liệu cần thiết trong một truy vấn duy nhất. Chúng tránh các phép join phức tạp và cải thiện hiệu năng đọc. Các projection có thể dùng công nghệ khác với Write Model (Elasticsearch, Redis).
