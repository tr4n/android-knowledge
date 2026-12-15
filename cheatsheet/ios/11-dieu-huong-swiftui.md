# 11. Điều hướng SwiftUI

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#208** (`Mid-level`) — Sự khác biệt chính giữa NavigationStack và NavigationView trong SwiftUI là gì?
- **#209** (`Mid-level`) — Mục đích của modifier navigationTitle trong SwiftUI là gì?
- **#210** (`Mid-level`) — Phương pháp đúng để tạo điều hướng đến một đích bằng NavigationLink là gì?
- **#211** (`Mid-level`) — Vai trò của modifier toolbar trong SwiftUI là gì?
- **#212** (`Mid-level`) — Cú pháp đúng để tạo một NavigationStack có state là gì?
- **#213** (`Mid-level`) — Phương pháp để kiểm soát giao diện của chevron điều hướng trên một NavigationLink là gì?
- **#214** (`Mid-level`) — Trong trường hợp nào nên ưu tiên sheet thay vì NavigationStack để hiển thị một view?
- **#215** (`Mid-level`) — Phương pháp để đóng một sheet từ view chứa bên trong nó trong SwiftUI là gì?
- **#216** (`Mid-level`) — Dùng modifier nào để hiển thị một alert xác nhận trong SwiftUI?
- **#217** (`Mid-level`) — Phương pháp để quản lý điều hướng theo chương trình với NavigationPath là gì?
- **#218** (`Mid-level`) — Sự khác biệt giữa sheet và fullScreenCover trong SwiftUI là gì?
- **#219** (`Mid-level`) — Phương pháp để truyền dữ liệu khi điều hướng với NavigationLink và navigationDestination là gì?
- **#220** (`Mid-level`) — Trường hợp sử dụng chính của confirmationDialog so với alert là gì?
- **#221** (`Mid-level`) — Phương pháp để triển khai điều hướng theo chương trình dựa trên deep linking trong SwiftUI là gì?
- **#222** (`Mid-level`) — Phương pháp để quản lý state điều hướng phức tạp với nhiều đường dẫn khả dĩ là gì?
- **#223** (`Mid-level`) — Phương pháp tốt nhất để khôi phục state điều hướng sau một gián đoạn trong SwiftUI là gì?
- **#224** (`Mid-level`) — Phương pháp để kết hợp điều hướng dựa trên stack với các trình bày modal trong cùng một view là gì?
- **#225** (`Mid-level`) — Phương pháp để quản lý các chuyển cảnh điều hướng có hoạt ảnh tùy chỉnh trong SwiftUI là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #208. Sự khác biệt chính giữa NavigationStack và NavigationView trong SwiftUI là gì?
**Mức độ:** `Mid-level`

NavigationStack (iOS 16+) thay thế NavigationView và cung cấp quản lý state rõ ràng hơn với NavigationPath. NavigationView sử dụng navigation stack ngầm định, trong khi NavigationStack cho phép kiểm soát điều hướng hoàn toàn theo chương trình thông qua state có thể bind.

### #209. Mục đích của modifier navigationTitle trong SwiftUI là gì?
**Mức độ:** `Mid-level`

Modifier navigationTitle thiết lập tiêu đề hiển thị trên navigation bar khi một view xuất hiện. Nó nhận một tham số displayMode để kiểm soát kiểu hiển thị của tiêu đề (inline, large). Đây là một thành phần quan trọng của giao diện điều hướng.

### #210. Phương pháp đúng để tạo điều hướng đến một đích bằng NavigationLink là gì?
**Mức độ:** `Mid-level`

NavigationLink nhận một label (view hiển thị) và một destination (view đích). Trong SwiftUI hiện đại, nên ưu tiên initializer với value và modifier navigationDestination để quản lý state tốt hơn. NavigationLink hiển thị biểu tượng chevron theo mặc định trên iOS.

### #211. Vai trò của modifier toolbar trong SwiftUI là gì?
**Mức độ:** `Mid-level`

Modifier toolbar cho phép thêm các phần tử tương tác (nút, menu) vào thanh công cụ. Nó dùng ToolbarItem hoặc ToolbarItemGroup để định vị các phần tử (.leading, .trailing, .principal). Đây là yếu tố thiết yếu cho các hành động điều hướng phụ.

### #212. Cú pháp đúng để tạo một NavigationStack có state là gì?
**Mức độ:** `Mid-level`

NavigationStack sử dụng @State NavigationPath để quản lý navigation stack theo chương trình. Nó nhận một binding tới path này làm tham số và chứa các NavigationLink làm nội dung. Điều này cho phép kiểm soát điều hướng hoàn toàn.

### #213. Phương pháp để kiểm soát giao diện của chevron điều hướng trên một NavigationLink là gì?
**Mức độ:** `Mid-level`

Sử dụng isDetail: false trong label của NavigationLink cho phép ẩn chevron mặc định. Ngoài ra, hãy tạo một style tùy chỉnh với ButtonStyle để kiểm soát toàn bộ giao diện. Chevron xuất hiện theo mặc định để cho biết một hành động điều hướng là khả thi.

### #214. Trong trường hợp nào nên ưu tiên sheet thay vì NavigationStack để hiển thị một view?
**Mức độ:** `Mid-level`

Dùng sheet khi view không phải là một đích của navigation stack mà là một trình bày modal tạm thời (biểu mẫu, hộp thoại). NavigationStack phù hợp với các đích phân cấp. Sheet cung cấp hành vi vuốt để đóng trên iOS.

### #215. Phương pháp để đóng một sheet từ view chứa bên trong nó trong SwiftUI là gì?
**Mức độ:** `Mid-level`

Sử dụng @Environment(\.dismiss) để truy cập hàm dismiss. Gọi dismiss() sẽ đóng sheet. Cách tiếp cận này được ưu tiên hơn @Environment(\.presentationMode) vốn đã lỗi thời. Đây là mẫu chuẩn để kiểm soát việc đóng modal.

### #216. Dùng modifier nào để hiển thị một alert xác nhận trong SwiftUI?
**Mức độ:** `Mid-level`

Dùng modifier alert với binding isPresented để hiển thị một alert đơn giản. Đối với confirmationDialog, dùng modifier confirmationDialog cung cấp nhiều nút và sự linh hoạt hơn. Alert phù hợp với cảnh báo đơn giản, còn confirmationDialog cho nhiều lựa chọn.

### #217. Phương pháp để quản lý điều hướng theo chương trình với NavigationPath là gì?
**Mức độ:** `Mid-level`

NavigationPath lưu trữ các đích theo kiểu dữ liệu xác định. Thêm phần tử bằng append() và các đích phản ứng thông qua navigationDestination. Đây là một mẫu mạnh mẽ cho điều hướng động. Dùng các giá trị Hashable và Codable để đảm bảo tương thích.

### #218. Sự khác biệt giữa sheet và fullScreenCover trong SwiftUI là gì?
**Mức độ:** `Mid-level`

Sheet hiển thị một trình bày modal có chừa khoảng trống cho view trước đó (cử chỉ vuốt). FullScreenCover chiếm toàn bộ màn hình, không cho truy cập view trước. Dùng fullScreenCover cho trải nghiệm đắm chìm hoặc các chuyển cảnh quan trọng.

### #219. Phương pháp để truyền dữ liệu khi điều hướng với NavigationLink và navigationDestination là gì?
**Mức độ:** `Mid-level`

Truyền một giá trị có kiểu thông qua NavigationLink(value:). Đích nhận giá trị này thông qua navigationDestination(for:). Mẫu type-safe này loại bỏ lỗi truy cập. Giá trị phải là Hashable để được lưu trong NavigationPath.

### #220. Trường hợp sử dụng chính của confirmationDialog so với alert là gì?
**Mức độ:** `Mid-level`

ConfirmationDialog cho phép nhiều nút hành động với các vai trò khác nhau (default, destructive, cancel). Alert bị giới hạn ở hai nút. Dùng confirmationDialog cho các lựa chọn phức tạp, thao tác xóa, và nhiều hành động với các mức ưu tiên khác nhau.

### #221. Phương pháp để triển khai điều hướng theo chương trình dựa trên deep linking trong SwiftUI là gì?
**Mức độ:** `Mid-level`

Dùng modifier onOpenURL để chặn các URL và phân tích tham số. Chuyển URL thành một đích có kiểu và gọi path.append(). Kết hợp với NavigationPath để xử lý nhất quán. Điều này cho phép truy cập trực tiếp vào bất kỳ view nào thông qua liên kết bên ngoài.

### #222. Phương pháp để quản lý state điều hướng phức tạp với nhiều đường dẫn khả dĩ là gì?
**Mức độ:** `Mid-level`

Tạo một cấu trúc dữ liệu tùy chỉnh để biểu diễn các state điều hướng khả dĩ. Dùng một enum với associated value cho các đích. Kết hợp với NavigationPath và navigationDestination để tạo một hệ thống nhất quán. Cân nhắc dùng một ViewModel để đóng gói logic.

### #223. Phương pháp tốt nhất để khôi phục state điều hướng sau một gián đoạn trong SwiftUI là gì?
**Mức độ:** `Mid-level`

Lưu NavigationPath bằng cách mã hóa các giá trị của nó (nếu là Codable) và khôi phục khi khởi chạy. Dùng Codable để tuần tự hóa state. Xử lý các trường hợp một đích đã lưu không còn tồn tại. Cân nhắc SceneStorage để khôi phục ở cấp độ Scene.

### #224. Phương pháp để kết hợp điều hướng dựa trên stack với các trình bày modal trong cùng một view là gì?
**Mức độ:** `Mid-level`

Dùng NavigationStack cho điều hướng phân cấp và sheet/fullScreenCover cho các modal. Cả hai có thể cùng tồn tại độc lập. Dùng các @State riêng biệt để quản lý isPresented của sheet và path của NavigationStack. Đây là mẫu phổ biến cho các ứng dụng phức tạp.

### #225. Phương pháp để quản lý các chuyển cảnh điều hướng có hoạt ảnh tùy chỉnh trong SwiftUI là gì?
**Mức độ:** `Mid-level`

Dùng modifier transition trên đích để định nghĩa các hoạt ảnh tùy chỉnh. Kết hợp với withAnimation để tạo hoạt ảnh cho việc thay đổi state. NavigationStack chấp nhận các hoạt ảnh tiêu chuẩn. Đối với các chuyển cảnh nâng cao, hãy cân nhắc matchedGeometryEffect hoặc thay đổi style thông qua các state trung gian.
