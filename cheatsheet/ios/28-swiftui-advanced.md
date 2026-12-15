# 28. SwiftUI Advanced

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#554** (`Senior`) — Giao thức Layout trong SwiftUI là gì?
- **#555** (`Senior`) — Làm thế nào để triển khai một layout tùy chỉnh bằng cách tuân thủ protocol Layout?
- **#556** (`Senior`) — Lợi thế chính của việc sử dụng protocol Layout so với GeometryReader là gì?
- **#557** (`Senior`) — Làm thế nào để truyền các tham số cấu hình vào một layout tùy chỉnh?
- **#558** (`Senior`) — Khi nào nên dùng GeometryReader thay vì giao thức Layout?
- **#559** (`Senior`) — Làm thế nào để xử lý spacing và căn chỉnh trong một giao thức Layout tùy chỉnh?
- **#560** (`Senior`) — Vai trò của phương thức sizeThatFits trong một layout tùy chỉnh là gì?
- **#561** (`Senior`) — Làm thế nào để điều chỉnh layout theo hướng của thiết bị?
- **#562** (`Senior`) — Preference key trong SwiftUI là gì?
- **#563** (`Senior`) — Làm thế nào để tạo một preference key tùy chỉnh?
- **#564** (`Senior`) — Sự khác biệt giữa preference và environment trong SwiftUI là gì?
- **#565** (`Senior`) — Làm thế nào để sử dụng preference để thu thập dữ liệu từ các subview?
- **#566** (`Senior`) — Anchor preference là gì và khi nào dùng nó?
- **#567** (`Senior`) — Làm thế nào để sử dụng anchorPreference để lấy vị trí của các view con?
- **#568** (`Senior`) — matchedGeometryEffect trong SwiftUI là gì?
- **#569** (`Senior`) — Làm thế nào để sử dụng matchedGeometryEffect để tạo hoạt ảnh chuyển tiếp mượt mà?
- **#570** (`Senior`) — Làm thế nào để tạo một Transition tùy chỉnh trong SwiftUI?
- **#571** (`Senior`) — Lợi ích của việc kết hợp nhiều transition với AnyTransition.asymmetric() là gì?
- **#572** (`Senior`) — ViewBuilder là gì và vai trò của nó trong SwiftUI?
- **#573** (`Senior`) — Làm thế nào để tạo một result builder tùy chỉnh trong Swift?
- **#574** (`Senior`) — Làm thế nào để tối ưu hiệu năng trong các view SwiftUI phức tạp?
- **#575** (`Senior`) — Làm thế nào để quản lý identity và vòng đời của view trong SwiftUI nâng cao?

---

## Câu hỏi & Câu trả lời nhanh

### #554. Giao thức Layout trong SwiftUI là gì?
**Mức độ:** `Senior`

Giao thức Layout cho phép tạo các container view tùy chỉnh bằng cách định nghĩa cách các subview được định vị và định kích thước. Nó thay thế các cách tiếp cận GeometryReader thủ công cho các layout phức tạp, cung cấp một API khai báo và có thể kết hợp để xây dựng các sắp xếp view tinh vi.

### #555. Làm thế nào để triển khai một layout tùy chỉnh bằng cách tuân thủ protocol Layout?
**Mức độ:** `Senior`

Việc triển khai Layout đòi hỏi định nghĩa hai phương thức chính: sizeThatFits trả về tổng kích thước của container, và placeSubviews định vị từng subview bằng các đề xuất vị trí. Các phương thức này phối hợp với nhau để tạo ra một hệ thống layout nhất quán và có thể dự đoán được.

### #556. Lợi thế chính của việc sử dụng protocol Layout so với GeometryReader là gì?
**Mức độ:** `Senior`

Protocol Layout cung cấp cách tiếp cận có thể kết hợp và tái sử dụng cho các layout, trong khi GeometryReader thường yêu cầu mã mệnh lệnh trong mỗi view. Layout tách logic định vị khỏi logic render, cải thiện khả năng kiểm thử và bảo trì của các thành phần.

### #557. Làm thế nào để truyền các tham số cấu hình vào một layout tùy chỉnh?
**Mức độ:** `Senior`

Một layout tùy chỉnh thường là một struct chứa các tham số cấu hình dưới dạng stored property. Các tham số này có thể được dùng trong sizeThatFits và placeSubviews để điều chỉnh hành vi của layout. Cách tiếp cận này cho phép tạo ra các layout linh hoạt và có thể tái sử dụng.

### #558. Khi nào nên dùng GeometryReader thay vì giao thức Layout?
**Mức độ:** `Senior`

GeometryReader phù hợp cho các trường hợp dùng một lần khi cần biết kích thước chính xác của container tại thời điểm render, chẳng hạn như các điều chỉnh dựa trên màn hình. Giao thức Layout phù hợp hơn với các container có thể tái sử dụng. GeometryReader cũng có thể được lồng bên trong một layout.

### #559. Làm thế nào để xử lý spacing và căn chỉnh trong một giao thức Layout tùy chỉnh?
**Mức độ:** `Senior`

Giao thức Layout dùng các tham số như spacing để kiểm soát khoảng cách giữa các subview và các đường dẫn căn chỉnh để căn các view theo những mốc tham chiếu chung. Phương thức placeSubviews truy cập thông tin này thông qua các đề xuất sắp đặt, cho phép kiểm soát layout một cách chính xác.

### #560. Vai trò của phương thức sizeThatFits trong một layout tùy chỉnh là gì?
**Mức độ:** `Senior`

sizeThatFits tính toán kích thước tối thiểu cần thiết để chứa tất cả subview dựa trên kích thước container được đề xuất. Nó nhận một ProposedViewSize và trả về một CGSize. SwiftUI gọi phương thức này để xác định cách phân bổ không gian cho layout.

### #561. Làm thế nào để điều chỉnh layout theo hướng của thiết bị?
**Mức độ:** `Senior`

Việc điều chỉnh layout theo hướng yêu cầu truy cập environment bằng Environment hoặc EnvironmentObject để lấy Size class. ProposedViewSize trong sizeThatFits cũng phản ánh các kích thước khả dụng. Sửa đổi các phép tính bố trí dựa trên những giá trị này cho phép tạo layout phản hồi linh hoạt.

### #562. Preference key trong SwiftUI là gì?
**Mức độ:** `Senior`

Preference key là một kiểu tuân theo PreferenceKey, định nghĩa cách các preferences được thu thập và hợp nhất từ dưới lên trên cây phân cấp view. Nó chỉ định một default value và một phương thức reduce để kết hợp nhiều giá trị, cho phép các view con giao tiếp với view cha.

### #563. Làm thế nào để tạo một preference key tùy chỉnh?
**Mức độ:** `Senior`

Việc tạo một preference key yêu cầu định nghĩa một struct tuân theo PreferenceKey với thuộc tính defaultValue và phương thức class reduce. Phương thức reduce nhận giá trị hiện tại và các giá trị mới, và phải trả về giá trị đã hợp nhất. Struct này định nghĩa kiểu preference và hành vi hợp nhất.

### #564. Sự khác biệt giữa preference và environment trong SwiftUI là gì?
**Mức độ:** `Senior`

Preferences truyền dữ liệu từ dưới lên trên trong phân cấp (bottom-up), trong khi environment truyền dữ liệu từ trên xuống dưới (top-down). Preferences cho phép các view con giao tiếp với view cha, còn environment cho phép view cha cung cấp dữ liệu cho view con.

### #565. Làm thế nào để sử dụng preference để thu thập dữ liệu từ các subview?
**Mức độ:** `Senior`

Việc sử dụng preference gồm ba bước: định nghĩa một preference key, dùng preference() trên các subview để đặt giá trị, và dùng onPreferenceChange() hoặc preference(_:) trên view cha để truy cập giá trị đã thu thập. SwiftUI tự động hợp nhất các giá trị theo logic reduce.

### #566. Anchor preference là gì và khi nào dùng nó?
**Mức độ:** `Senior`

Anchor preference lưu trữ các anchor hình học (vị trí và kích thước) của các view thay vì giá trị thô. Nó cho phép lấy thông tin layout từ view con để sử dụng trong view cha hoặc nơi khác. Anchor preference là thiết yếu cho các animation matched geometry.

### #567. Làm thế nào để sử dụng anchorPreference để lấy vị trí của các view con?
**Mức độ:** `Senior`

Sử dụng anchorPreference bao gồm việc bọc một subview bằng anchorPreference(key:value:), chỉ định kiểu preference key và một closure trả về một Anchor. Trong view cha, truy cập giá trị bằng onPreferenceChange() sẽ cung cấp các anchor, có thể được chuyển đổi thành giá trị CGPoint bằng GeometryReader.

### #568. matchedGeometryEffect trong SwiftUI là gì?
**Mức độ:** `Senior`

matchedGeometryEffect là một modifier đồng bộ hóa các hoạt ảnh hình học giữa hai view. Nó liên kết hai view có cùng identifier và namespace, cho phép SwiftUI tạo hoạt ảnh chuyển tiếp mượt mà từ view này sang view khác. Nó rất cần thiết cho các hoạt ảnh phần tử dùng chung.

### #569. Làm thế nào để sử dụng matchedGeometryEffect để tạo hoạt ảnh chuyển tiếp mượt mà?
**Mức độ:** `Senior`

Sử dụng matchedGeometryEffect cần một Namespace.ID được tạo bằng @Namespace, sau đó áp dụng modifier cho hai view có cùng identifier. Khi các view thay đổi khả năng hiển thị bằng withAnimation, SwiftUI tự động nội suy vị trí, kích thước và xoay. Hiệu ứng hoạt động tốt nhất với các hình dạng tương tự nhau.

### #570. Làm thế nào để tạo một Transition tùy chỉnh trong SwiftUI?
**Mức độ:** `Senior`

Việc tạo một Transition tùy chỉnh bao gồm việc tạo một struct tuân theo Transition với các method active và identity. Method active trả về một modified view cho trạng thái xuất hiện, identity cho trạng thái biến mất. Dùng .transition() để áp dụng. Các Transition có thể kết hợp các thay đổi về scale, opacity, offset và những thứ khác.

### #571. Lợi ích của việc kết hợp nhiều transition với AnyTransition.asymmetric() là gì?
**Mức độ:** `Senior`

asymmetric() cho phép định nghĩa các transition khác nhau cho việc xuất hiện và biến mất. Nó hữu ích để tạo ra trải nghiệm người dùng tự nhiên hơn, trong đó hoạt ảnh vào có thể mượt mà còn hoạt ảnh ra thì nhanh. Điều này cải thiện trải nghiệm bằng cách cung cấp ngữ cảnh về hướng.

### #572. ViewBuilder là gì và vai trò của nó trong SwiftUI?
**Mức độ:** `Senior`

ViewBuilder là một result builder dùng để xây dựng các phân cấp view theo cách khai báo. Nó cho phép các closure trả về nhiều view mà không cần bọc chúng trong một container. SwiftUI sử dụng nó một cách tự động cho tham số content của VStack, HStack và các modifier tùy chỉnh.

### #573. Làm thế nào để tạo một result builder tùy chỉnh trong Swift?
**Mức độ:** `Senior`

Việc tạo một result builder bao gồm chú thích một struct bằng @resultBuilder và triển khai các phương thức buildBlock, buildOptional, buildEither để xử lý các trường hợp khác nhau. Sử dụng @_functionBuilder hoặc @resultBuilder tùy theo phiên bản Swift. Result builder chuyển đổi cú pháp khai báo thành các lời gọi hàm.

### #574. Làm thế nào để tối ưu hiệu năng trong các view SwiftUI phức tạp?
**Mức độ:** `Senior`

Tối ưu SwiftUI bao gồm nhiều chiến lược: sử dụng @State cho trạng thái cục bộ thay vì ObservableObject khi có thể, tránh render không cần thiết bằng .id(), chia các view phức tạp thành các subview, sử dụng .equatable() để ngăn re-render, và profiling bằng Instruments. Mỗi state change sẽ kích hoạt một re-render.

### #575. Làm thế nào để quản lý identity và vòng đời của view trong SwiftUI nâng cao?
**Mức độ:** `Senior`

Quản lý identity của view đòi hỏi hiểu rằng SwiftUI sử dụng kiểu và vị trí trong phân cấp để nhận diện các view. Sử dụng .id() buộc tạo một identity mới. Hiểu rằng @State gắn liền với identity của view cha là điều rất quan trọng. Các chuyển tiếp view sẽ kích hoạt onAppear và onDisappear.
