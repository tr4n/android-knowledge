# 29. Kiến trúc ứng dụng Flutter

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#584** (`Senior`) — Ba lớp chính của Clean Architecture trong một ứng dụng Flutter là gì?
- **#585** (`Senior`) — Vai trò chính của lớp Domain trong Clean Architecture là gì?
- **#586** (`Senior`) — Tại sao Repository pattern lại thiết yếu trong một kiến trúc Flutter có cấu trúc tốt?
- **#587** (`Senior`) — Sự khác biệt giữa Entity và Model trong Flutter Clean Architecture là gì?
- **#588** (`Senior`) — Use Case (hay Interactor) trong Clean Architecture là gì?
- **#589** (`Senior`) — Quy tắc phụ thuộc cơ bản trong Clean Architecture là gì?
- **#590** (`Senior`) — Trong kiến trúc feature-based, các thư mục của ứng dụng nên được tổ chức như thế nào?
- **#591** (`Senior`) — Lợi ích chính của dependency injection (DI) trong một ứng dụng Flutter là gì?
- **#592** (`Senior`) — Sự khác biệt giữa DataSource cục bộ và DataSource từ xa trong lớp Data là gì?
- **#593** (`Senior`) — Tại sao nên dùng Either<Failure, Success> thay vì throw/catch để xử lý lỗi trong Clean Architecture?
- **#594** (`Senior`) — Nguyên tắc Single Responsibility (SRP) áp dụng cho Use Case như thế nào?
- **#595** (`Senior`) — Package Flutter nào thường được dùng làm Service Locator cho dependency injection?
- **#596** (`Senior`) — Mapper trong bối cảnh Flutter Clean Architecture là gì?
- **#597** (`Senior`) — Nên áp dụng chiến lược nào cho các phụ thuộc được chia sẻ giữa nhiều feature trong một kiến trúc mô-đun?
- **#598** (`Senior`) — Làm thế nào để kiểm thử một Use Case phụ thuộc vào Repository trong Clean Architecture?
- **#599** (`Senior`) — Sự khác biệt giữa Singleton và Factory trong bối cảnh dependency injection là gì?
- **#600** (`Senior`) — Làm thế nào để xử lý các phụ thuộc bất đồng bộ (như cơ sở dữ liệu) với get_it?
- **#601** (`Senior`) — Vai trò của lớp Presentation trong Flutter Clean Architecture là gì?
- **#602** (`Senior`) — Tại sao nên định nghĩa interface Repository trong lớp Domain thay vì trong lớp Data?
- **#603** (`Senior`) — Làm thế nào để cấu trúc việc xử lý lỗi xuyên suốt các lớp khác nhau của kiến trúc?
- **#604** (`Senior`) — Lợi ích của việc tạo các package Dart nội bộ để mô-đun hóa một ứng dụng lớn là gì?
- **#605** (`Senior`) — Làm thế nào để đảm bảo khả năng mở rộng của kiến trúc Flutter khi nhóm và codebase phát triển?

---

## Câu hỏi & Câu trả lời nhanh

### #584. Ba lớp chính của Clean Architecture trong một ứng dụng Flutter là gì?
**Mức độ:** `Senior`

Clean Architecture chia ứng dụng thành ba lớp riêng biệt: Domain (entity và use case), Data (repository và data source) và Presentation (UI và state management). Sự phân tách này đảm bảo logic nghiệp vụ luôn độc lập với các chi tiết triển khai như framework UI hay cơ sở dữ liệu. Lớp Domain không phụ thuộc vào bất kỳ lớp nào khác, điều này giúp việc kiểm thử và bảo trì dễ dàng hơn.

### #585. Vai trò chính của lớp Domain trong Clean Architecture là gì?
**Mức độ:** `Senior`

Lớp Domain chứa logic nghiệp vụ thuần túy của ứng dụng, bao gồm các entity (đối tượng nghiệp vụ) và use case. Lớp này hoàn toàn độc lập với framework, cơ sở dữ liệu và UI. Nó định nghĩa các quy tắc nghiệp vụ và hợp đồng (interface) mà các lớp khác phải triển khai, qua đó đảm bảo lõi của ứng dụng luôn ổn định trước các thay đổi kỹ thuật.

### #586. Tại sao Repository pattern lại thiết yếu trong một kiến trúc Flutter có cấu trúc tốt?
**Mức độ:** `Senior`

Repository pattern hoạt động như một lớp trừu tượng giữa logic nghiệp vụ và các nguồn dữ liệu. Nó cho phép lớp Domain truy cập dữ liệu mà không cần biết nguồn gốc của nó (API, cache cục bộ, cơ sở dữ liệu). Sự trừu tượng này giúp dễ dàng thay đổi nguồn dữ liệu, kiểm thử đơn vị với mock và quản lý các chiến lược cache phức tạp trong khi vẫn giữ code nghiệp vụ gọn gàng.

### #587. Sự khác biệt giữa Entity và Model trong Flutter Clean Architecture là gì?
**Mức độ:** `Senior`

Một Entity thuộc lớp Domain và đại diện cho một đối tượng nghiệp vụ thuần túy không có logic tuần tự hóa. Một Model thuộc lớp Data và bao gồm logic chuyển đổi JSON (fromJson/toJson) để giao tiếp với các API hoặc cơ sở dữ liệu. Các Model có thể được chuyển đổi thành Entity và ngược lại thông qua mapper, qua đó duy trì sự phân tách trách nhiệm.

### #588. Use Case (hay Interactor) trong Clean Architecture là gì?
**Mức độ:** `Senior`

Một Use Case đóng gói một hành động nghiệp vụ cụ thể của ứng dụng, như 'GetUserProfile' hoặc 'PlaceOrder'. Nó điều phối các entity và gọi các repository để thực thi một thao tác nghiệp vụ hoàn chỉnh. Mỗi Use Case có một trách nhiệm duy nhất và thường cung cấp một phương thức call() hoặc execute(). Cách tiếp cận này làm cho logic nghiệp vụ rõ ràng, có thể kiểm thử và tái sử dụng.

### #589. Quy tắc phụ thuộc cơ bản trong Clean Architecture là gì?
**Mức độ:** `Senior`

Quy tắc phụ thuộc quy định rằng các phụ thuộc phải hướng vào trong, tức là về phía các lớp ổn định nhất. Lớp Domain (trung tâm) không phụ thuộc vào gì cả, lớp Data phụ thuộc vào Domain, và Presentation phụ thuộc vào Domain. Sự đảo ngược phụ thuộc này bảo vệ logic nghiệp vụ khỏi những thay đổi ở các lớp bên ngoài như UI hay nguồn dữ liệu.

### #590. Trong kiến trúc feature-based, các thư mục của ứng dụng nên được tổ chức như thế nào?
**Mức độ:** `Senior`

Kiến trúc feature-based tổ chức code theo chức năng thay vì theo loại kỹ thuật. Mỗi feature chứa các lớp riêng của nó (data, domain, presentation). Cách tiếp cận này cải thiện tính mô-đun vì một feature có thể được phát triển, kiểm thử và có khả năng tách ra độc lập. Nó cũng giúp dễ dàng điều hướng trong code vì mọi thứ liên quan đến một feature được nhóm lại với nhau.

### #591. Lợi ích chính của dependency injection (DI) trong một ứng dụng Flutter là gì?
**Mức độ:** `Senior`

Dependency injection cho phép cung cấp các phụ thuộc của một lớp từ bên ngoài thay vì tạo chúng bên trong. Điều này giúp dễ kiểm thử vì có thể tiêm mock, cải thiện tính linh hoạt bằng cách cho phép thay đổi cách triển khai mà không cần sửa code client, và làm cho các phụ thuộc trở nên rõ ràng. Các package như get_it hoặc injectable đơn giản hóa cách làm này trong Flutter.

### #592. Sự khác biệt giữa DataSource cục bộ và DataSource từ xa trong lớp Data là gì?
**Mức độ:** `Senior`

DataSource cục bộ quản lý việc lưu trữ dữ liệu trên thiết bị (SharedPreferences, SQLite, Hive) trong khi DataSource từ xa giao tiếp với các dịch vụ bên ngoài (REST API, GraphQL, Firebase). Repository điều phối hai nguồn này để triển khai các chiến lược cache, fallback hoặc đồng bộ hóa. Sự phân tách này cho phép kiểm thử từng nguồn một cách độc lập.

### #593. Tại sao nên dùng Either<Failure, Success> thay vì throw/catch để xử lý lỗi trong Clean Architecture?
**Mức độ:** `Senior`

Either (từ package dartz hoặc fpdart) làm cho lỗi trở nên rõ ràng trong chữ ký phương thức, buộc code gọi phải xử lý chúng. Không giống như exception có thể bị bỏ quên, Either đảm bảo tại thời điểm biên dịch rằng mọi trường hợp lỗi đều được xử lý. Điều này cải thiện tính dự đoán của code, giúp dễ dàng pattern matching và ngăn các sự cố bất ngờ do exception không được bắt.

### #594. Nguyên tắc Single Responsibility (SRP) áp dụng cho Use Case như thế nào?
**Mức độ:** `Senior`

Mỗi Use Case chỉ nên có một lý do để thay đổi, nghĩa là nó đóng gói một hành động nghiệp vụ duy nhất. Ví dụ, GetUserUseCase lấy một người dùng, UpdateUserUseCase chỉnh sửa người dùng đó. Mức độ chi tiết này giúp dễ kiểm thử đơn vị, tái sử dụng và bảo trì. Một Use Case làm quá nhiều việc vi phạm SRP và nên được tách thành nhiều Use Case nhỏ hơn.

### #595. Package Flutter nào thường được dùng làm Service Locator cho dependency injection?
**Mức độ:** `Senior`

get_it là package Service Locator phổ biến nhất trong Flutter. Nó cho phép đăng ký các phụ thuộc (singleton, factory, lazy singleton) và truy xuất chúng ở bất kỳ đâu trong ứng dụng. Thường được kết hợp với injectable để sinh code, get_it cung cấp quyền truy cập toàn cục vào các phụ thuộc mà không làm rối constructor bằng danh sách tham số dài.

### #596. Mapper trong bối cảnh Flutter Clean Architecture là gì?
**Mức độ:** `Senior`

Mapper là một lớp chịu trách nhiệm chuyển đổi giữa các kiểu dữ liệu khác nhau, thường là giữa Model (lớp Data) và Entity (lớp Domain). Sự phân tách này tránh làm rối các entity nghiệp vụ với logic tuần tự hóa và duy trì tính độc lập của lớp Domain. Mapper có thể là các lớp riêng biệt hoặc extension method tùy theo sở thích.

### #597. Nên áp dụng chiến lược nào cho các phụ thuộc được chia sẻ giữa nhiều feature trong một kiến trúc mô-đun?
**Mức độ:** `Senior`

Các phụ thuộc được chia sẻ (entity chung, tiện ích, dịch vụ xuyên suốt) nên được đặt trong một mô-đun core hoặc shared riêng. Mô-đun này được import bởi các feature cần đến nó, tránh trùng lặp code. Core nên giữ ở mức tối thiểu và ổn định vì các thay đổi ảnh hưởng đến tất cả các feature phụ thuộc. Một giải pháp thay thế là dùng các package Dart nội bộ.

### #598. Làm thế nào để kiểm thử một Use Case phụ thuộc vào Repository trong Clean Architecture?
**Mức độ:** `Senior`

Để kiểm thử một Use Case, cần tiêm một mock của Repository. Vì lớp Domain định nghĩa các interface trừu tượng mà lớp Data triển khai, ta có thể tạo một mock tuân theo interface này. Với mockito, các phản hồi của Repository được giả lập, cho phép kiểm thử logic Use Case một cách độc lập mà không phụ thuộc vào nguồn dữ liệu thực.

### #599. Sự khác biệt giữa Singleton và Factory trong bối cảnh dependency injection là gì?
**Mức độ:** `Senior`

Một Singleton luôn trả về cùng một instance trong suốt vòng đời ứng dụng, lý tưởng cho các dịch vụ stateless như HTTP client hoặc repository. Một Factory tạo một instance mới mỗi khi được yêu cầu, hữu ích cho các đối tượng có trạng thái hoặc gắn với một ngữ cảnh cụ thể. Với get_it, dùng registerSingleton hay registerFactory tùy theo nhu cầu.

### #600. Làm thế nào để xử lý các phụ thuộc bất đồng bộ (như cơ sở dữ liệu) với get_it?
**Mức độ:** `Senior`

get_it cung cấp registerSingletonAsync để đăng ký các phụ thuộc cần khởi tạo bất đồng bộ. Sau đó dùng getIt.allReady() hoặc isReady<T>() để chờ tất cả các phụ thuộc async sẵn sàng trước khi khởi động ứng dụng. Điều này cho phép khởi tạo cơ sở dữ liệu, kết nối mạng hoặc cấu hình yêu cầu các thao tác async.

### #601. Vai trò của lớp Presentation trong Flutter Clean Architecture là gì?
**Mức độ:** `Senior`

Lớp Presentation chịu trách nhiệm về giao diện người dùng và state management. Nó chứa các widget, trang, BLoC/Cubit/ViewModel và xử lý các tương tác của người dùng. Lớp này gọi các Use Case của Domain để thực thi các hành động nghiệp vụ và chuyển kết quả thành các trạng thái UI có thể hiển thị. Nó không chứa logic nghiệp vụ phức tạp nào.

### #602. Tại sao nên định nghĩa interface Repository trong lớp Domain thay vì trong lớp Data?
**Mức độ:** `Senior`

Định nghĩa interface trong lớp Domain áp dụng nguyên tắc đảo ngược phụ thuộc (DIP). Domain vẫn độc lập với các chi tiết triển khai vì nó chỉ biết về phần trừu tượng. Lớp Data triển khai các interface này, qua đó đảo ngược phụ thuộc: thay vì Domain phụ thuộc vào Data, thì Data phụ thuộc vào Domain. Điều này giúp dễ kiểm thử và thay đổi cách triển khai.

### #603. Làm thế nào để cấu trúc việc xử lý lỗi xuyên suốt các lớp khác nhau của kiến trúc?
**Mức độ:** `Senior`

Mỗi lớp xử lý các exception của riêng mình rồi chuyển chúng thành các kiểu lỗi phù hợp cho lớp trên. Lớp Data bắt các exception mạng/cơ sở dữ liệu và chuyển chúng thành Failure của Domain. Các Use Case lan truyền các Failure này qua Either. Lớp Presentation ánh xạ các Failure thành thông báo UI. Cách tiếp cận này ngăn các exception không được xử lý và cung cấp thông báo người dùng nhất quán.

### #604. Lợi ích của việc tạo các package Dart nội bộ để mô-đun hóa một ứng dụng lớn là gì?
**Mức độ:** `Senior`

Các package Dart nội bộ (qua path dependency trong pubspec.yaml) cho phép cô lập mô-đun thực sự với các API công khai rõ ràng. Chúng cải thiện thời gian biên dịch nhờ build tăng dần, buộc phải phân tách trách nhiệm rõ ràng và cho phép tái sử dụng mô-đun giữa các ứng dụng. Cách tiếp cận này đặc biệt hữu ích cho các nhóm lớn làm việc trên cùng một codebase.

### #605. Làm thế nào để đảm bảo khả năng mở rộng của kiến trúc Flutter khi nhóm và codebase phát triển?
**Mức độ:** `Senior`

Để có một kiến trúc có khả năng mở rộng, hãy kết hợp nhiều phương pháp: cấu trúc feature-based cho công việc song song của các nhóm, package Dart nội bộ để cô lập mạnh, dependency injection để giảm kết dính, quy ước đặt tên nghiêm ngặt và tài liệu hóa các pattern. Tự động hóa việc kiểm tra với linter tùy chỉnh và kiểm thử kiến trúc. Tránh phụ thuộc vòng tròn và giữ core ở mức tối thiểu.
