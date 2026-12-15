# 08. Dependency Injection & Services

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#151** (`Mid-level`) — Vai trò chính của service container trong Symfony là gì?
- **#152** (`Mid-level`) — Autowiring trong Symfony là gì?
- **#153** (`Mid-level`) — Sự khác biệt giữa public service và private service trong Symfony là gì?
- **#154** (`Mid-level`) — Làm thế nào để inject một service vào controller Symfony bằng autowiring?
- **#155** (`Mid-level`) — Tùy chọn autoconfigure làm gì trong cấu hình service của Symfony?
- **#156** (`Mid-level`) — Tệp cấu hình nào chủ yếu được dùng để định nghĩa các service trong một ứng dụng Symfony?
- **#157** (`Mid-level`) — Service tag trong Symfony là gì và nó được dùng để làm gì?
- **#158** (`Mid-level`) — Làm thế nào để định nghĩa một alias service trong Symfony và khi nào nên dùng nó?
- **#159** (`Mid-level`) — Decoration của service trong Symfony là gì?
- **#160** (`Mid-level`) — Làm thế nào để cấu hình decoration của một service trong services.yaml?
- **#161** (`Mid-level`) — Compiler pass trong Symfony là gì?
- **#162** (`Mid-level`) — Cần triển khai interface nào để tạo một compiler pass tùy chỉnh?
- **#163** (`Mid-level`) — Làm thế nào để inject một tham số cấu hình vào một service Symfony?
- **#164** (`Mid-level`) — Hành vi mặc định cho việc khởi tạo service trong Symfony là gì?
- **#165** (`Mid-level`) — Làm thế nào để cấu hình một service được khởi tạo theo kiểu lazy?
- **#166** (`Mid-level`) — Làm thế nào để inject một tập hợp các tagged services vào một service khác?
- **#167** (`Mid-level`) — Làm thế nào để giải quyết sự mơ hồ của autowiring khi nhiều services cùng triển khai một interface?
- **#168** (`Mid-level`) — Sự khác biệt giữa service locator và tagged iterator là gì?
- **#169** (`Mid-level`) — Làm thế nào để dùng attribute #[AsAlias] trong PHP 8+ để định nghĩa một alias của service?
- **#170** (`Mid-level`) — Lệnh nào liệt kê tất cả các services có sẵn trong container Symfony?
- **#171** (`Mid-level`) — Làm thế nào để định nghĩa một factory để tạo một service trong Symfony?
- **#172** (`Mid-level`) — Thuộc tính #[Autowire] cho phép cấu hình điều gì trong PHP 8+?
- **#173** (`Mid-level`) — Làm thế nào để cấu hình một service được tạo một lần cho mỗi request thay vì là singleton?
- **#174** (`Mid-level`) — Ưu điểm chính của dependency injection qua constructor so với injection qua setter là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #151. Vai trò chính của service container trong Symfony là gì?
**Mức độ:** `Mid-level`

service container (hay Dependency Injection Container) chịu trách nhiệm tạo, cấu hình và quản lý vòng đời của tất cả các services trong ứng dụng. Nó cho phép tự động inject dependency vào các class, thúc đẩy loose coupling và giúp việc kiểm thử đơn vị dễ dàng hơn.

### #152. Autowiring trong Symfony là gì?
**Mức độ:** `Mid-level`

autowiring là một tính năng cho phép container tự động giải quyết các dependency của service bằng cách phân tích type-hint của các tham số constructor. Điều này tránh phải cấu hình thủ công từng dependency injection trong các file YAML hoặc PHP.

### #153. Sự khác biệt giữa public service và private service trong Symfony là gì?
**Mức độ:** `Mid-level`

public service có thể được lấy trực tiếp từ container thông qua get(), trong khi private service chỉ có thể được inject như một dependency của các services khác. Kể từ Symfony 4, các services mặc định là private để cải thiện hiệu năng và khuyến khích dependency injection thay vì truy cập container trực tiếp.

### #154. Làm thế nào để inject một service vào controller Symfony bằng autowiring?
**Mức độ:** `Mid-level`

Để inject một service qua autowiring, chỉ cần khai báo service như một tham số có type-hint trong constructor hoặc trực tiếp trong một action method. container tự động giải quyết dependency nhờ type-hint. Đây là phương pháp được khuyến nghị vì nó làm cho các dependency rõ ràng và giúp việc kiểm thử dễ dàng hơn.

### #155. Tùy chọn autoconfigure làm gì trong cấu hình service của Symfony?
**Mức độ:** `Mid-level`

Tùy chọn autoconfigure cho phép Symfony tự động áp dụng các tag và cấu hình cần thiết cho các service dựa trên các interface mà chúng triển khai. Ví dụ, một service triển khai EventSubscriberInterface sẽ tự động được gắn tag là kernel.event_subscriber mà không cần cấu hình thủ công.

### #156. Tệp cấu hình nào chủ yếu được dùng để định nghĩa các service trong một ứng dụng Symfony?
**Mức độ:** `Mid-level`

Tệp config/services.yaml là tệp chính cho việc cấu hình service trong Symfony. Nó định nghĩa các quy tắc autowiring, autoconfigure và cho phép khai báo các service tùy chỉnh. Các bundle có thể có tệp cấu hình riêng được nhập tự động.

### #157. Service tag trong Symfony là gì và nó được dùng để làm gì?
**Mức độ:** `Mid-level`

Tag là metadata được gắn vào một service, cho phép phân loại và nhóm nó với các service tương tự khác. Các compiler pass có thể thu thập tất cả các service có một tag cụ thể để xử lý chúng cùng nhau, chẳng hạn như thêm tất cả các event listener vào dispatcher hoặc tất cả các voter vào hệ thống bảo mật.

### #158. Làm thế nào để định nghĩa một alias service trong Symfony và khi nào nên dùng nó?
**Mức độ:** `Mid-level`

Một alias cho phép tạo một tên thay thế cho một service hiện có. Nó hữu ích để cho phép autowiring thông qua một interface (bằng cách tạo một alias từ interface đến implementation cụ thể) hoặc duy trì khả năng tương thích khi đổi tên một service. Alias trỏ đến service gốc mà không tạo ra một instance mới.

### #159. Decoration của service trong Symfony là gì?
**Mức độ:** `Mid-level`

Decoration của service cho phép bao bọc một service hiện có để thêm hoặc sửa đổi hành vi của nó mà không chạm vào mã gốc. Decorator nhận service gốc thông qua injection và có thể thêm logic trước hoặc sau các lệnh gọi phương thức, theo mẫu Decorator. Nó hữu ích để thêm logging, caching hoặc validation.

### #160. Làm thế nào để cấu hình decoration của một service trong services.yaml?
**Mức độ:** `Mid-level`

Để decorate một service, hãy dùng khóa decorates với tên của service cần decorate. Service gốc trở nên có thể truy cập thông qua một injection đặc biệt (mặc định là inner). Decorator phải triển khai cùng một interface với service gốc để có thể thay thế một cách trong suốt.

### #161. Compiler pass trong Symfony là gì?
**Mức độ:** `Mid-level`

Compiler pass là một lớp cho phép thao tác các định nghĩa service trong giai đoạn biên dịch container, trước khi nó được hoàn tất và lưu vào cache. Nó được dùng để thu thập các service được gắn tag, sửa đổi các định nghĩa hiện có, hoặc thêm logic phức tạp mà không thể biểu diễn bằng YAML.

### #162. Cần triển khai interface nào để tạo một compiler pass tùy chỉnh?
**Mức độ:** `Mid-level`

Để tạo một compiler pass, cần triển khai CompilerPassInterface vốn định nghĩa phương thức process(ContainerBuilder $container). Phương thức này nhận ContainerBuilder và cho phép thao tác các định nghĩa service. Sau đó, compiler pass phải được đăng ký trong Kernel hoặc Bundle.

### #163. Làm thế nào để inject một tham số cấu hình vào một service Symfony?
**Mức độ:** `Mid-level`

Các tham số được định nghĩa trong parameters có thể được inject bằng cú pháp %parameter_name% trong cấu hình YAML, hoặc qua thuộc tính #[Autowire('%parameter_name%')] trong PHP 8+. Các tham số môi trường sử dụng cú pháp %env(VAR_NAME)% để phân giải biến lúc runtime.

### #164. Hành vi mặc định cho việc khởi tạo service trong Symfony là gì?
**Mức độ:** `Mid-level`

Theo mặc định, các service Symfony là singleton: một instance duy nhất được tạo và tái sử dụng cho tất cả các injection. Điều này tối ưu hóa bộ nhớ và hiệu suất. Để có một instance mới ở mỗi lần injection, cần cấu hình service với shared: false.

### #165. Làm thế nào để cấu hình một service được khởi tạo theo kiểu lazy?
**Mức độ:** `Mid-level`

Để cấu hình một service lazy, hãy dùng tùy chọn lazy: true trong định nghĩa của nó. Symfony khi đó sinh ra một proxy giúp trì hoãn việc khởi tạo thực sự cho đến lần gọi phương thức đầu tiên. Điều này hữu ích cho các services tốn kém khi khởi tạo mà không phải lúc nào cũng được dùng đến.

### #166. Làm thế nào để inject một tập hợp các tagged services vào một service khác?
**Mức độ:** `Mid-level`

Để inject tất cả services có một tag cụ thể, hãy dùng tùy chọn !tagged_iterator hoặc !tagged_locator trong cấu hình YAML. tagged_iterator cung cấp một iterable của tất cả services, trong khi tagged_locator cho phép truy cập theo chỉ mục. Attribute #[TaggedIterator] cũng có thể được dùng trong PHP.

### #167. Làm thế nào để giải quyết sự mơ hồ của autowiring khi nhiều services cùng triển khai một interface?
**Mức độ:** `Mid-level`

Khi nhiều services cùng triển khai một interface, có thể giải quyết sự mơ hồ bằng cách tạo một alias từ interface tới triển khai mặc định, dùng attribute #[Autowire(service: 'service_id')] để chỉ định triển khai mong muốn, hoặc đặt tên tham số theo tên của service.

### #168. Sự khác biệt giữa service locator và tagged iterator là gì?
**Mức độ:** `Mid-level`

Một tagged iterator cung cấp một iterable khởi tạo ngay tất cả các tagged services trong quá trình lặp. Một service locator cho phép truy cập theo yêu cầu bằng identifier, chỉ khởi tạo từng service khi được yêu cầu một cách rõ ràng. Locator được ưu tiên khi không phải lúc nào cũng cần đến tất cả các services.

### #169. Làm thế nào để dùng attribute #[AsAlias] trong PHP 8+ để định nghĩa một alias của service?
**Mức độ:** `Mid-level`

Attribute #[AsAlias] cho phép khai báo trực tiếp trong lớp rằng nó nên là triển khai mặc định cho một interface nhất định. Điều này thay thế cấu hình alias bằng YAML và hoạt động với autoconfigure. Nó hữu ích để chỉ rõ triển khai chính của một interface.

### #170. Lệnh nào liệt kê tất cả các services có sẵn trong container Symfony?
**Mức độ:** `Mid-level`

Lệnh debug:container hiển thị danh sách tất cả các services đã đăng ký trong container. Nó chấp nhận các tùy chọn như --show-hidden để hiển thị services nội bộ, --tag để lọc theo tag, hoặc một đối số để tìm kiếm một service cụ thể. Đây là một công cụ debugging thiết yếu.

### #171. Làm thế nào để định nghĩa một factory để tạo một service trong Symfony?
**Mức độ:** `Mid-level`

Một factory cho phép ủy thác việc tạo service cho một phương thức cụ thể. Trong YAML, sử dụng khóa factory với factory service hoặc lớp và phương thức cần gọi. Nó hữu ích khi việc khởi tạo cần logic phức tạp hoặc khi tích hợp các thư viện bên thứ ba.

### #172. Thuộc tính #[Autowire] cho phép cấu hình điều gì trong PHP 8+?
**Mức độ:** `Mid-level`

Thuộc tính #[Autowire] cho phép tùy chỉnh việc inject một tham số cụ thể: inject một tham số cấu hình với %param%, chỉ định một service cụ thể với service:, inject một biểu thức với expr:, hoặc các giá trị môi trường. Nó cung cấp khả năng kiểm soát chi tiết mà không cần cấu hình YAML.

### #173. Làm thế nào để cấu hình một service được tạo một lần cho mỗi request thay vì là singleton?
**Mức độ:** `Mid-level`

Đối với một service có scope theo request, sử dụng mẫu service reset với ResetInterface hoặc cấu hình shared: false để có một instance mới ở mỗi lần inject. Kể từ Symfony 4.4, bạn cũng có thể sử dụng tag container.service_subscriber với một service locator để kiểm soát vòng đời chi tiết hơn.

### #174. Ưu điểm chính của dependency injection qua constructor so với injection qua setter là gì?
**Mức độ:** `Mid-level`

Constructor injection đảm bảo rằng tất cả các dependency bắt buộc đều có mặt ngay từ khi tạo đối tượng, đảm bảo trạng thái hợp lệ và nhất quán. Các dependency là bất biến sau khi khởi tạo, giúp việc suy luận và kiểm thử mã dễ dàng hơn. Setter injection được dành cho các dependency tùy chọn.
