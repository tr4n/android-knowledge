# 16. Service Container & DI

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#313** (`Mid-level`) — Service Container trong Laravel là gì?
- **#314** (`Mid-level`) — Lợi ích chính của dependency injection so với việc khởi tạo trực tiếp là gì?
- **#315** (`Mid-level`) — Làm thế nào để inject một dependency vào constructor của controller Laravel?
- **#316** (`Mid-level`) — Sự khác biệt giữa bind() và singleton() trong Service Container là gì?
- **#317** (`Mid-level`) — Phương thức app()->make(UserRepository::class) làm gì?
- **#318** (`Mid-level`) — Đăng ký các binding tùy chỉnh ở đâu trong ứng dụng Laravel?
- **#319** (`Mid-level`) — Sự khác biệt giữa phương thức register() và boot() của một Service Provider là gì?
- **#320** (`Mid-level`) — Facade trong Laravel là gì?
- **#321** (`Mid-level`) — Làm thế nào để tạo một Facade tùy chỉnh trong Laravel?
- **#322** (`Mid-level`) — Nhược điểm chính của Facade so với dependency injection là gì?
- **#323** (`Mid-level`) — Làm thế nào để phân giải một dependency có tham số nguyên thủy (primitive) trong Service Container?
- **#324** (`Mid-level`) — Contextual binding trong Service Container là gì?
- **#325** (`Mid-level`) — Làm thế nào để inject một dependency vào một method của controller (method injection)?
- **#326** (`Mid-level`) — Phương thức app()->instance() làm gì trong Service Container?
- **#327** (`Mid-level`) — Khi nào dùng app()->makeWith() thay vì app()->make()?
- **#328** (`Mid-level`) — Tagging trong Service Container là gì?
- **#329** (`Mid-level`) — Làm thế nào để phát hiện một binding đã tồn tại trong Service Container hay chưa?
- **#330** (`Mid-level`) — Phương thức app()->extend() cho phép làm gì?
- **#331** (`Mid-level`) — Sự khác biệt giữa app()->make() và resolve() là gì?
- **#332** (`Mid-level`) — Khi nào nên dùng mẫu Repository với Service Container?

---

## Câu hỏi & Câu trả lời nhanh

### #313. Service Container trong Laravel là gì?
**Mức độ:** `Mid-level`

Service Container là một công cụ mạnh mẽ để quản lý dependency của class và thực hiện dependency injection. Nó tự động phân giải các dependency bằng cách kiểm tra type-hint của constructor. Sử dụng Service Container cải thiện khả năng kiểm thử và sự tách rời bằng cách tránh khởi tạo dependency trực tiếp.

### #314. Lợi ích chính của dependency injection so với việc khởi tạo trực tiếp là gì?
**Mức độ:** `Mid-level`

Dependency injection cải thiện khả năng kiểm thử bằng cách cho phép dễ dàng thay thế các dependency bằng mock hoặc stub trong quá trình test. Nó cũng thúc đẩy sự tách rời bằng cách ngăn các class bị ràng buộc chặt chẽ với các dependency cụ thể. Điều này giúp code dễ bảo trì và linh hoạt hơn trước các thay đổi.

### #315. Làm thế nào để inject một dependency vào constructor của controller Laravel?
**Mức độ:** `Mid-level`

Thêm type-hint cho dependency vào constructor cho phép Service Container tự động phân giải dependency này. Laravel kiểm tra các tham số của constructor và inject các instance phù hợp mà không cần cấu hình thêm. Cách tiếp cận này là đơn giản và phổ biến nhất cho dependency injection trong controller.

### #316. Sự khác biệt giữa bind() và singleton() trong Service Container là gì?
**Mức độ:** `Mid-level`

bind() tạo một instance mới mỗi lần phân giải, trong khi singleton() tạo một instance duy nhất được chia sẻ trong toàn bộ ứng dụng. Sử dụng singleton() phù hợp cho các service stateless hoặc tốn kém để khởi tạo, như kết nối API bên ngoài. bind() phù hợp cho các service stateful hoặc cần instance mới mỗi lần sử dụng.

### #317. Phương thức app()->make(UserRepository::class) làm gì?
**Mức độ:** `Mid-level`

Phương thức make() phân giải một class từ Service Container bằng cách khởi tạo nó và tự động inject các dependency của nó. Nó cho phép lấy một instance mà không cần lưu vào biến toàn cục. Nếu không có binding nào tồn tại, Container sẽ cố gắng tự động xây dựng class bằng cách kiểm tra constructor của nó.

### #318. Đăng ký các binding tùy chỉnh ở đâu trong ứng dụng Laravel?
**Mức độ:** `Mid-level`

Các binding tùy chỉnh nên được đăng ký trong phương thức register() của một Service Provider. Phương thức này được gọi khi khởi động ứng dụng và cho phép cấu hình Service Container. AppServiceProvider là lựa chọn mặc định, nhưng nên tạo các Service Provider riêng cho từng miền chức năng cụ thể để cải thiện tổ chức.

### #319. Sự khác biệt giữa phương thức register() và boot() của một Service Provider là gì?
**Mức độ:** `Mid-level`

register() chỉ dùng để đăng ký binding trong Service Container, trong khi boot() được thực thi sau khi tất cả provider đã được đăng ký và có thể sử dụng các service đã đăng ký. Dùng register() cho binding và boot() cho cấu hình phụ thuộc vào các service khác, như đăng ký route hoặc publish view.

### #320. Facade trong Laravel là gì?
**Mức độ:** `Mid-level`

Một Facade cung cấp một interface tĩnh tới các class có sẵn trong Service Container. Nó cho phép truy cập các service một cách ngắn gọn mà không cần khởi tạo thủ công. Facade sử dụng các magic method để ủy thác lời gọi tĩnh tới các instance bên dưới, mang lại cú pháp gọn gàng đồng thời giữ khả năng kiểm thử nhờ các phương thức shouldReceive() của Mockery.

### #321. Làm thế nào để tạo một Facade tùy chỉnh trong Laravel?
**Mức độ:** `Mid-level`

Tạo một class kế thừa Illuminate\Support\Facades\Facade và triển khai phương thức getFacadeAccessor() trả về khóa binding trong Service Container. Đăng ký binding tương ứng trong một Service Provider. Tùy chọn, thêm một alias trong config/app.php để sử dụng đơn giản hơn. Cách tiếp cận này cho phép phơi bày bất kỳ service nào thông qua một interface tĩnh thanh lịch.

### #322. Nhược điểm chính của Facade so với dependency injection là gì?
**Mức độ:** `Mid-level`

Facade có thể che giấu các dependency của một class vì chúng được gọi tĩnh trong thân các method thay vì được khai báo trong constructor. Điều này khiến các dependency kém rõ ràng hơn và có thể làm giảm khả năng đọc code. Dependency injection qua constructor làm cho các dependency hiển thị ngay trong signature của class, giúp dễ hiểu và bảo trì hơn.

### #323. Làm thế nào để phân giải một dependency có tham số nguyên thủy (primitive) trong Service Container?
**Mức độ:** `Mid-level`

Sử dụng một closure trong bind() hoặc singleton() cho phép xây dựng instance thủ công bằng cách truyền các tham số nguyên thủy cần thiết. Service Container không thể tự động phân giải các tham số nguyên thủy như string hoặc integer vì chúng không có type-hint của class. Cách tiếp cận này mang lại sự linh hoạt hoàn toàn để xây dựng các instance phức tạp.

### #324. Contextual binding trong Service Container là gì?
**Mức độ:** `Mid-level`

Contextual binding cho phép phân giải một interface khác nhau tùy theo class yêu cầu nó. Ví dụ, một controller có thể nhận một triển khai API trong khi một job nhận một triển khai database. Sử dụng when()->needs()->give() cho phép định nghĩa các phân giải theo ngữ cảnh này, mang lại sự linh hoạt lớn mà không cần tạo nhiều interface.

### #325. Làm thế nào để inject một dependency vào một method của controller (method injection)?
**Mức độ:** `Mid-level`

Thêm type-hint cho dependency vào các tham số của method cho phép Service Container tự động phân giải nó. Cách tiếp cận này hữu ích khi một dependency chỉ cần cho một method cụ thể thay vì toàn bộ controller. Laravel tự động phân giải các dependency sau các tham số route, mang lại sự linh hoạt lớn.

### #326. Phương thức app()->instance() làm gì trong Service Container?
**Mức độ:** `Mid-level`

instance() đăng ký một instance đã được tạo như một singleton trong Service Container. Khác với singleton() tạo instance khi phân giải lần đầu, instance() lưu trực tiếp một instance hiện có. Phương thức này hữu ích để đăng ký các đối tượng được cấu hình thủ công hoặc các đối tượng được tạo bởi thư viện bên thứ ba tự quản lý việc khởi tạo của chúng.

### #327. Khi nào dùng app()->makeWith() thay vì app()->make()?
**Mức độ:** `Mid-level`

makeWith() cho phép truyền các tham số bổ sung khi phân giải một class, hữu ích khi một số tham số constructor không thể được phân giải tự động. Ví dụ, để truyền một ID người dùng hoặc một cấu hình cụ thể. Phương thức này mang lại sự phân giải linh hoạt trong khi vẫn duy trì việc inject tự động các dependency khác.

### #328. Tagging trong Service Container là gì?
**Mức độ:** `Mid-level`

Tagging cho phép nhóm nhiều binding dưới cùng một tag để phân giải chúng cùng lúc với app()->tagged(). Ví dụ, gắn tag tất cả các báo cáo dưới 'reports' để lấy chúng cùng nhau. Tính năng này hữu ích để triển khai các mẫu như plugin system hoặc chain of responsibility, nơi nhiều service phải được xử lý theo nhóm.

### #329. Làm thế nào để phát hiện một binding đã tồn tại trong Service Container hay chưa?
**Mức độ:** `Mid-level`

Phương thức app()->bound() trả về true nếu một binding tồn tại cho khóa đã cho, ngược lại trả về false. Việc kiểm tra này hữu ích để tránh vô tình ghi đè một binding hiện có hoặc để triển khai các binding có điều kiện. Ví dụ, chỉ nạp một binding mặc định nếu nó chưa được định nghĩa ở nơi khác.

### #330. Phương thức app()->extend() cho phép làm gì?
**Mức độ:** `Mid-level`

extend() cho phép sửa đổi hoặc trang trí một instance sau khi nó được phân giải bởi Service Container. Ví dụ, thêm middleware vào một service hoặc cấu hình các tùy chọn bổ sung. Phương thức này hữu ích để tùy chỉnh các service được đăng ký bởi các package bên thứ ba mà không cần sửa đổi binding gốc của chúng, theo nguyên tắc open/closed của SOLID.

### #331. Sự khác biệt giữa app()->make() và resolve() là gì?
**Mức độ:** `Mid-level`

resolve() là một hàm helper gọi app()->make() bên trong, mang lại cú pháp ngắn gọn hơn. Cả hai phương thức đều giống nhau về mặt chức năng và phân giải một class từ Service Container. Sử dụng resolve() cải thiện khả năng đọc code, trong khi app()->make() hữu ích trong các ngữ cảnh mà facade App không khả dụng.

### #332. Khi nào nên dùng mẫu Repository với Service Container?
**Mức độ:** `Mid-level`

Sử dụng mẫu Repository khi logic truy cập dữ liệu phức tạp, yêu cầu các trừu tượng có thể kiểm thử hoặc phải hỗ trợ nhiều nguồn dữ liệu. Binding một interface RepositoryInterface với một triển khai cụ thể trong Service Container cho phép dễ dàng thay đổi triển khai mà không cần sửa đổi các bên sử dụng. Tuy nhiên, đối với các ứng dụng CRUD đơn giản, chỉ Eloquent thường là đủ và Repository có thể là sự trừu tượng hóa quá mức.
