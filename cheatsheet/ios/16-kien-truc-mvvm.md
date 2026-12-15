# 16. Kiến trúc MVVM

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#308** (`Mid-level`) — ViewModel trong kiến trúc MVVM là gì?
- **#309** (`Mid-level`) — Trách nhiệm chính của Model trong MVVM là gì?
- **#310** (`Mid-level`) — Vai trò chính của View trong kiến trúc MVVM là gì?
- **#311** (`Mid-level`) — Data binding trong ngữ cảnh MVVM là gì?
- **#312** (`Mid-level`) — Sự khác biệt giữa @Published và @ObservedObject trong SwiftUI là gì?
- **#313** (`Mid-level`) — ObservableObject trong SwiftUI là gì?
- **#314** (`Mid-level`) — Tại sao nên ưu tiên @StateObject hơn @ObservedObject để khởi tạo một ViewModel trong SwiftUI?
- **#315** (`Mid-level`) — Làm thế nào để triển khai data binding trong UIKit với Combine?
- **#316** (`Mid-level`) — Ưu điểm của mẫu Input/Output trong ViewModel MVVM là gì?
- **#317** (`Mid-level`) — Làm thế nào để xử lý điều hướng trong kiến trúc MVVM mà không gắn kết ViewModel với View?
- **#318** (`Mid-level`) — Dependency injection trong ngữ cảnh MVVM là gì?
- **#319** (`Mid-level`) — Ưu điểm chính về khả năng kiểm thử của MVVM là gì?
- **#320** (`Mid-level`) — Những nhược điểm chính của MVVM so với MVC là gì?
- **#321** (`Mid-level`) — Làm thế nào để xử lý retain cycle trong MVVM với Combine?
- **#322** (`Mid-level`) — Vai trò của mẫu Coordinator trong kiến trúc MVVM là gì?
- **#323** (`Mid-level`) — Cách tốt nhất để quản lý trạng thái ViewModel khi xoay màn hình là gì?
- **#324** (`Mid-level`) — Làm thế nào để tránh đặt logic nghiệp vụ trong View hoặc ViewController?
- **#325** (`Mid-level`) — Cạm bẫy phổ biến khi sử dụng @ObservedObject trong danh sách SwiftUI là gì?
- **#326** (`Mid-level`) — Làm thế nào để cấu trúc một ViewModel phức tạp với nhiều phần trạng thái?
- **#327** (`Mid-level`) — Cách tiếp cận tốt nhất để xử lý nhiều lệnh gọi API trong một ViewModel là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #308. ViewModel trong kiến trúc MVVM là gì?
**Mức độ:** `Mid-level`

ViewModel đóng gói logic nghiệp vụ và quản lý trạng thái view một cách độc lập với UIKit hoặc SwiftUI. Nó làm cầu nối giữa các lớp Model và View đồng thời duy trì sự phân tách trách nhiệm rõ ràng. Kiến trúc này cho phép unit testing và cải thiện khả năng bảo trì cũng như tái sử dụng mã.

### #309. Trách nhiệm chính của Model trong MVVM là gì?
**Mức độ:** `Mid-level`

Model đại diện cho dữ liệu và logic nghiệp vụ của ứng dụng. Nó định nghĩa các cấu trúc dữ liệu, thực thi các quy tắc nghiệp vụ và độc lập với các lớp View và ViewModel. Sự độc lập của Model với framework UI đảm bảo khả năng tái sử dụng và kiểm thử. Nó đóng vai trò là nguồn chân lý duy nhất cho dữ liệu ứng dụng.

### #310. Vai trò chính của View trong kiến trúc MVVM là gì?
**Mức độ:** `Mid-level`

View chịu trách nhiệm hiển thị dữ liệu và ghi nhận tương tác người dùng. Nó chỉ nên chứa mã trình bày và tránh logic nghiệp vụ. View liên kết với ViewModel thông qua data binding để giữ đơn giản và có thể kiểm thử. Trong SwiftUI, dùng @ObservedObject hoặc @StateObject để quan sát ViewModel. Trong UIKit, dùng Combine để đăng ký các thay đổi.

### #311. Data binding trong ngữ cảnh MVVM là gì?
**Mức độ:** `Mid-level`

Data binding tạo kết nối tự động giữa dữ liệu ViewModel và phần trình bày View. Mọi thay đổi trong ViewModel tự động cập nhật View, và tương tác người dùng kích hoạt các hành động của ViewModel. Đây là cơ chế chính duy trì sự đồng bộ giữa các lớp.

### #312. Sự khác biệt giữa @Published và @ObservedObject trong SwiftUI là gì?
**Mức độ:** `Mid-level`

@Published là một property wrapper được dùng trong ViewModel để đánh dấu các thuộc tính tự động phát ra thay đổi. @ObservedObject là một property wrapper được dùng trong View để quan sát một ObservableObject bên ngoài. @Published thuộc về ViewModel còn @ObservedObject thuộc về View đang quan sát. Sự phân tách này cho phép data binding MVVM.

### #313. ObservableObject trong SwiftUI là gì?
**Mức độ:** `Mid-level`

ObservableObject là một protocol của SwiftUI khai báo một đối tượng là observable. Các thuộc tính được đánh dấu @Published tự động thông báo cho các View khi thay đổi. Điều này cho phép đồng bộ phản ứng giữa trạng thái ViewModel và UI mà không cần mã bổ sung.

### #314. Tại sao nên ưu tiên @StateObject hơn @ObservedObject để khởi tạo một ViewModel trong SwiftUI?
**Mức độ:** `Mid-level`

@StateObject tạo một instance duy nhất tồn tại miễn là View còn tồn tại, trong khi @ObservedObject có thể tạo lại instance trong quá trình vẽ lại. Dùng @StateObject cho ViewModel gốc ngăn việc khởi tạo lại ngoài ý muốn và đảm bảo instance duy nhất. @ObservedObject phù hợp hơn để truyền các ViewModel hiện có cho các view con.

### #315. Làm thế nào để triển khai data binding trong UIKit với Combine?
**Mức độ:** `Mid-level`

Dùng Combine để tạo các publisher @Published trong ViewModel và đăng ký các thay đổi của chúng từ UIViewController. Các thuộc tính @Published tự động phát ra sự kiện khi thay đổi. UIViewController lưu trữ các đăng ký trong AnyCancellable và cập nhật các điều khiển UI để phản hồi thay đổi. Cách tiếp cận này mang lại tính phản ứng của SwiftUI cho UIKit mà không cần framework bổ sung.

### #316. Ưu điểm của mẫu Input/Output trong ViewModel MVVM là gì?
**Mức độ:** `Mid-level`

Mẫu Input/Output tạo một ViewModel với hai cấu trúc: Input (hành động người dùng) và Output (dữ liệu observable). Điều này làm cho luồng dữ liệu rõ ràng và có thể kiểm thử. Input nhận các hành động, output phát ra dữ liệu. Mẫu này làm rõ hợp đồng của ViewModel và đơn giản hóa việc kiểm thử bằng cách tách input khỏi output.

### #317. Làm thế nào để xử lý điều hướng trong kiến trúc MVVM mà không gắn kết ViewModel với View?
**Mức độ:** `Mid-level`

Dùng mẫu Coordinator hoặc NavigationState observable để tách điều hướng khỏi ViewModel. ViewModel phát ra sự kiện điều hướng qua publisher, và View hoặc Coordinator quan sát các sự kiện này để kích hoạt chuyển cảnh. ViewModel hoàn toàn độc lập với các cơ chế điều hướng của UIKit hoặc SwiftUI. Sự phân tách này giúp kiểm thử dễ dàng và cho phép thay đổi điều hướng mà không sửa đổi logic nghiệp vụ.

### #318. Dependency injection trong ngữ cảnh MVVM là gì?
**Mức độ:** `Mid-level`

Dependency injection cung cấp các phụ thuộc của ViewModel (services, repositories) thông qua initializer thay vì tạo chúng bên trong. Điều này tách ViewModel khỏi các triển khai cụ thể và cho phép sử dụng mock cho việc kiểm thử. Việc tiêm làm cho mã linh hoạt và cho phép thay đổi triển khai mà không sửa đổi ViewModel. Đây là một thực hành thiết yếu cho khả năng kiểm thử và bảo trì mã MVVM.

### #319. Ưu điểm chính về khả năng kiểm thử của MVVM là gì?
**Mức độ:** `Mid-level`

Vì ViewModel được tách khỏi View và các framework UI, nó có thể được kiểm thử đơn vị mà không phụ thuộc vào UIKit hay SwiftUI. Các bài kiểm thử có thể tiêm các phụ thuộc mock, xác minh thay đổi trạng thái và xác thực logic nghiệp vụ một cách độc lập. Sự phân tách này làm cho việc kiểm thử nhanh, đáng tin cậy và độc lập với phần trình bày UI.

### #320. Những nhược điểm chính của MVVM so với MVC là gì?
**Mức độ:** `Mid-level`

MVVM làm tăng độ phức tạp ban đầu với nhiều lớp hơn và các cơ chế data binding. Đối với các dự án nhỏ, MVVM có thể là thiết kế quá mức. Data binding tăng thêm chi phí và làm cho việc gỡ lỗi khó hơn. MVC nhanh hơn để triển khai cho các giao diện đơn giản. MVVM vượt trội trong các ứng dụng phức tạp với nhiều trạng thái.

### #321. Làm thế nào để xử lý retain cycle trong MVVM với Combine?
**Mức độ:** `Mid-level`

Dùng [weak self] hoặc [unowned self] trong các closure đăng ký Combine để ngăn tham chiếu vòng. Cũng nên lưu AnyCancellable trong ViewModel hoặc View để quản lý vòng đời đăng ký. Các publisher bắt giữ self có thể tạo chu trình bộ nhớ nếu không được quản lý. Luôn dọn dẹp các đăng ký khi hủy.

### #322. Vai trò của mẫu Coordinator trong kiến trúc MVVM là gì?
**Mức độ:** `Mid-level`

Coordinator quản lý điều hướng và điều phối các ViewController mà không gắn kết ViewModel với điều hướng. Nó tạo các ViewController, tiêm các phụ thuộc và quyết định các chuyển cảnh. Điều này giúp ViewModel tập trung vào logic nghiệp vụ và View vào phần trình bày. Coordinator tập trung hóa việc quản lý luồng ứng dụng.

### #323. Cách tốt nhất để quản lý trạng thái ViewModel khi xoay màn hình là gì?
**Mức độ:** `Mid-level`

Dùng @StateObject trong SwiftUI vốn tự động tồn tại trong quá trình xoay. Trong UIKit, giữ ViewModel trong một biến instance của UIViewController. Tránh tạo ViewModel mới mỗi lần xoay vì nó sẽ đặt lại trạng thái. Nếu cần, hãy triển khai cơ chế lưu trữ cho dữ liệu quan trọng. ViewModel phải tồn tại qua các thay đổi cấu hình của View.

### #324. Làm thế nào để tránh đặt logic nghiệp vụ trong View hoặc ViewController?
**Mức độ:** `Mid-level`

Trích xuất toàn bộ logic nghiệp vụ sang ViewModel hoặc một service chuyên dụng. Việc định dạng dữ liệu phức tạp, xác thực và tính toán thuộc về ViewModel. View nhận dữ liệu đã được định dạng sẵn sàng để hiển thị. UIViewController trong UIKit phải ủy thác toàn bộ logic cho ViewModel và tránh các điều kiện nghiệp vụ. Dùng observer để phản ứng với thay đổi mà không cần logic trong View. Quy tắc: nếu nó chứa logic điều kiện nghiệp vụ, nó không thuộc về View.

### #325. Cạm bẫy phổ biến khi sử dụng @ObservedObject trong danh sách SwiftUI là gì?
**Mức độ:** `Mid-level`

@ObservedObject có thể khởi tạo lại instance ở mỗi lần render danh sách vì nó không sở hữu đối tượng được quan sát. Dùng @StateObject trong các ô danh sách để tạo một danh tính bền vững thực sự cho từng phần tử. Danh sách SwiftUI thường xuyên tạo lại các view con, và @ObservedObject có thể mất trạng thái trong quá trình vẽ lại. Luôn ưu tiên @StateObject cho các ViewModel được tạo cục bộ trong các view con.

### #326. Làm thế nào để cấu trúc một ViewModel phức tạp với nhiều phần trạng thái?
**Mức độ:** `Mid-level`

Chia trạng thái ViewModel thành các cấu trúc con logic hoặc dùng enum State với các case cho mỗi phần. Tránh ViewModel nguyên khối với hàng chục thuộc tính @Published. Tạo các ViewModel con cho các phần con hoặc dùng các publisher kết hợp. Điều này cải thiện sự rõ ràng, khả năng kiểm thử và khả năng tái sử dụng thành phần.

### #327. Cách tiếp cận tốt nhất để xử lý nhiều lệnh gọi API trong một ViewModel là gì?
**Mức độ:** `Mid-level`

Dùng các operator Combine như combineLatest, merge hoặc flatMap để điều phối nhiều lệnh gọi API. Tránh các kim tự tháp callback hoặc các lệnh gọi tuần tự gây chặn. Ghi nhận trạng thái tải và lỗi cho từng yêu cầu. Dùng các publisher riêng biệt giúp kiểm thử dễ dàng và cho phép tái sử dụng dữ liệu một phần. Triển khai các toán tử cancel hoặc debounce để ngăn yêu cầu dư thừa và cải thiện hiệu năng. Xử lý lỗi riêng lẻ để có UX bền vững.
