# 10. Quản lý trạng thái SwiftUI

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#186** (`Mid-level`) — Nên dùng property wrapper nào để quản lý trạng thái cục bộ của một view SwiftUI?
- **#187** (`Mid-level`) — Property wrapper @Binding trong SwiftUI dùng để làm gì?
- **#188** (`Mid-level`) — Vai trò của @Published trong quản lý trạng thái SwiftUI là gì?
- **#189** (`Mid-level`) — Làm thế nào để truy cập thuộc tính @State của view cha từ view con?
- **#190** (`Mid-level`) — Khi nào nên dùng @AppStorage thay vì @State?
- **#191** (`Mid-level`) — Nên dùng property wrapper nào để quản lý trạng thái riêng của một scene?
- **#192** (`Mid-level`) — Sự khác nhau giữa value type và reference type trong trạng thái SwiftUI là gì?
- **#193** (`Mid-level`) — Vấn đề thường gặp của @ObservedObject so với @StateObject là gì?
- **#194** (`Mid-level`) — Khi nào thì việc truyền một ObservableObject cho view con là phù hợp?
- **#195** (`Mid-level`) — Làm thế nào để dùng @EnvironmentObject chia sẻ một model giữa nhiều view?
- **#196** (`Mid-level`) — Một trường hợp sử dụng điển hình của @EnvironmentObject là gì?
- **#197** (`Mid-level`) — Làm thế nào để kết hợp @State và @Binding cho một kiến trúc cha-con gọn gàng?
- **#198** (`Mid-level`) — Vấn đề gì xảy ra khi dùng @ObservedObject mà không có nguồn đáng tin cậy?
- **#199** (`Mid-level`) — Làm thế nào để khởi tạo một @StateObject với các dependency?
- **#200** (`Mid-level`) — Khi nào nên kết hợp @StateObject và @EnvironmentObject trong cùng một kiến trúc?
- **#201** (`Mid-level`) — @Observable được giới thiệu trong iOS 17 mang lại lợi ích gì?
- **#202** (`Mid-level`) — Làm thế nào để dùng @Observable theo dõi thay đổi thuộc tính một cách có chọn lọc?
- **#203** (`Mid-level`) — Single source of truth trong kiến trúc SwiftUI là gì?
- **#204** (`Mid-level`) — Làm thế nào để tránh prop drilling trong SwiftUI?
- **#205** (`Mid-level`) — Nên dùng pattern nào để quản lý trạng thái phức tạp đa cấp?
- **#206** (`Mid-level`) — Khi nào và tại sao nên dùng computed property trong một ViewModel được quan sát?
- **#207** (`Mid-level`) — Làm thế nào để debug các vấn đề vẽ lại không cần thiết trong SwiftUI?

---

## Câu hỏi & Câu trả lời nhanh

### #186. Nên dùng property wrapper nào để quản lý trạng thái cục bộ của một view SwiftUI?
**Mức độ:** `Mid-level`

@State tạo ra một nguồn chân lý (source of truth) cho dữ liệu có thể thay đổi bên trong một view. SwiftUI tự động quản lý vòng đời và vẽ lại view khi giá trị thay đổi. Đây là cơ chế cơ bản cho việc thay đổi trạng thái cục bộ trong một view đơn lẻ.

### #187. Property wrapper @Binding trong SwiftUI dùng để làm gì?
**Mức độ:** `Mid-level`

@Binding tạo một tham chiếu hai chiều tới một source of truth đã tồn tại. Nó cho phép một view con thay đổi dữ liệu của view cha mà không sở hữu chính source đó. Điều này thiết yếu cho giao tiếp cha-con trong khi vẫn duy trì một nguồn thẩm quyền duy nhất.

### #188. Vai trò của @Published trong quản lý trạng thái SwiftUI là gì?
**Mức độ:** `Mid-level`

@Published đánh dấu các thuộc tính của một lớp ObservableObject là có thể quan sát được. Khi một thuộc tính @Published thay đổi, lớp đó thông báo cho tất cả observer, kích hoạt việc vẽ lại view. Nó là cầu nối giữa các lớp và hệ thống phản ứng (reactive) của SwiftUI.

### #189. Làm thế nào để truy cập thuộc tính @State của view cha từ view con?
**Mức độ:** `Mid-level`

Cách làm tốt nhất là truyền một @Binding cho view con thay vì chính @State. Điều này giữ được tính đóng gói: view con không cần biết source of truth, chỉ cần thay đổi được nó. Truyền @State trực tiếp sẽ phá vỡ kiến trúc phản ứng (reactive).

### #190. Khi nào nên dùng @AppStorage thay vì @State?
**Mức độ:** `Mid-level`

@AppStorage tự động lưu dữ liệu bền vững trong UserDefaults và khôi phục nó ở lần khởi chạy tiếp theo. Dùng @AppStorage khi dữ liệu phải tồn tại sau khi khởi động lại ứng dụng. @State chỉ phù hợp cho trạng thái tạm thời trong phiên làm việc.

### #191. Nên dùng property wrapper nào để quản lý trạng thái riêng của một scene?
**Mức độ:** `Mid-level`

@SceneStorage lưu trạng thái theo từng scene và khôi phục nó khi scene quay lại. Khác với @AppStorage mang tính toàn cục, @SceneStorage tách biệt trạng thái theo từng scene trên iPad hoặc Split View. Lý tưởng để ghi nhớ vị trí cuộn hoặc tab đang hoạt động cho mỗi scene.

### #192. Sự khác nhau giữa value type và reference type trong trạng thái SwiftUI là gì?
**Mức độ:** `Mid-level`

@State quản lý trực tiếp value type (struct), trong khi @ObservedObject/ObservableObject quản lý reference type (class). Value type được sao chép (cô lập), reference type được chia sẻ. Việc chọn đúng kiểu ảnh hưởng đến cách các thay đổi lan truyền.

### #193. Vấn đề thường gặp của @ObservedObject so với @StateObject là gì?
**Mức độ:** `Mid-level`

@ObservedObject không đảm bảo instance được giữ nguyên qua các lần vẽ lại của view cha. Nếu view cha vẽ lại, một instance mới có thể được tạo, làm mất trạng thái. @StateObject đảm bảo tính bền vững. Điều này quan trọng với các đối tượng giữ trạng thái bền vững.

### #194. Khi nào thì việc truyền một ObservableObject cho view con là phù hợp?
**Mức độ:** `Mid-level`

Truyền một ObservableObject cho view con là phù hợp khi view con cần truy cập logic dùng chung hoặc trạng thái phức tạp mà không chịu trách nhiệm tạo ra nó. View con quan sát thay đổi nhưng không sở hữu instance. Lý tưởng cho các mô hình dữ liệu xuyên suốt (cross-cutting).

### #195. Làm thế nào để dùng @EnvironmentObject chia sẻ một model giữa nhiều view?
**Mức độ:** `Mid-level`

@EnvironmentObject tiêm một ObservableObject vào environment, có thể truy cập từ mọi view con mà không cần truyền tường minh. Dùng cho dữ liệu toàn cục như xác thực hoặc cài đặt. Instance phải được thêm qua .environmentObject() trên một view cha.

### #196. Một trường hợp sử dụng điển hình của @EnvironmentObject là gì?
**Mức độ:** `Mid-level`

Xác thực người dùng là một trường hợp sử dụng kinh điển: tạo một AuthViewModel observable chứa trạng thái đăng nhập, tiêm ở cấp App và truy cập từ bất kỳ view sâu nào mà không cần prop drilling. Tương tự cho cài đặt toàn cục, theme hoặc xử lý lỗi.

### #197. Làm thế nào để kết hợp @State và @Binding cho một kiến trúc cha-con gọn gàng?
**Mức độ:** `Mid-level`

View cha tạo source of truth bằng @State, view con nhận một @Binding qua initializer. Việc chỉnh sửa ở con cập nhật trực tiếp view cha mà không cần thông báo. Điều này duy trì một nguồn thẩm quyền duy nhất và phân cấp rõ ràng: cha sở hữu, con chỉnh sửa.

### #198. Vấn đề gì xảy ra khi dùng @ObservedObject mà không có nguồn đáng tin cậy?
**Mức độ:** `Mid-level`

Nguy cơ rò rỉ bộ nhớ hoặc mất trạng thái: nếu instance ObservableObject được tạo cục bộ hoặc truyền đi mà không đảm bảo tính bền vững, nó có thể bị giải phóng khỏi bộ nhớ bất ngờ. SwiftUI không giữ tham chiếu, gây ra crash hoặc trạng thái không nhất quán.

### #199. Làm thế nào để khởi tạo một @StateObject với các dependency?
**Mức độ:** `Mid-level`

Dùng initializer của @StateObject với một closure: .init(wrappedValue: MyModel(dependency)). Điều này đảm bảo instance được tạo một lần với đúng các dependency khi view khởi động và được giữ nguyên dù view cha vẽ lại.

### #200. Khi nào nên kết hợp @StateObject và @EnvironmentObject trong cùng một kiến trúc?
**Mức độ:** `Mid-level`

Dùng @StateObject để sở hữu và tạo instance ở cấp phù hợp (thường là App), sau đó dùng @EnvironmentObject để chia sẻ nó. Ví dụ: tạo AuthViewModel bằng @StateObject trong App, tiêm bằng .environmentObject(), và truy cập qua @EnvironmentObject ở các view con cháu.

### #201. @Observable được giới thiệu trong iOS 17 mang lại lợi ích gì?
**Mức độ:** `Mid-level`

@Observable đơn giản hóa cú pháp: đánh dấu một lớp là @Observable khiến mọi thuộc tính tự động trở nên có thể quan sát mà không cần @Published. Việc binding trực quan và hiệu quả hơn, tránh việc vẽ lại toàn bộ view không cần thiết khi chỉ một số thuộc tính thay đổi.

### #202. Làm thế nào để dùng @Observable theo dõi thay đổi thuộc tính một cách có chọn lọc?
**Mức độ:** `Mid-level`

Với @Observable, SwiftUI chỉ vẽ lại các view đọc một thuộc tính cụ thể đã thay đổi, chứ không phải toàn bộ view. Dùng @ObservationIgnored để đánh dấu các thuộc tính không nên kích hoạt việc vẽ lại. Hiệu quả hơn @Published vốn vẽ lại toàn bộ view.

### #203. Single source of truth trong kiến trúc SwiftUI là gì?
**Mức độ:** `Mid-level`

Nguyên tắc cốt lõi: mỗi dữ liệu bị thay đổi phải có một chủ sở hữu/vị trí duy nhất. Điều này ngăn việc đồng bộ giữa các bản sao phân kỳ và sự thiếu nhất quán. Ví dụ: view sở hữu qua @State, ViewModel sở hữu qua @StateObject, không bao giờ có hai nguồn cho cùng một dữ liệu.

### #204. Làm thế nào để tránh prop drilling trong SwiftUI?
**Mức độ:** `Mid-level`

Prop drilling: truyền dữ liệu qua nhiều cấp view trung gian. Giải pháp: dùng @EnvironmentObject cho dữ liệu toàn cục, giảm độ sâu phân cấp bằng cách bố cục thông minh, hoặc dùng @StateObject ở cấp phù hợp. @EnvironmentObject là giải pháp tốt nhất cho dữ liệu được chia sẻ sâu.

### #205. Nên dùng pattern nào để quản lý trạng thái phức tạp đa cấp?
**Mức độ:** `Mid-level`

Dùng phân cấp ViewModel: mỗi cấp sở hữu dữ liệu của mình qua @StateObject và chia sẻ qua @EnvironmentObject hoặc truyền tham chiếu. Tách biệt mối quan tâm: trạng thái toàn cục (App), trạng thái tính năng (Feature), trạng thái view (View). Mỗi cấp tạo và quản lý source of truth riêng của nó.

### #206. Khi nào và tại sao nên dùng computed property trong một ViewModel được quan sát?
**Mức độ:** `Mid-level`

Dùng computed property để suy ra dữ liệu mà không cần tạo các thuộc tính @Published mới. Ví dụ: fullName từ firstName+lastName. Lợi ích: giảm số thuộc tính @Published, tránh nguy cơ mất đồng bộ, tính toán phản ứng (reactive). Các view tự động đọc mà không cần phát hiện thay đổi bổ sung.

### #207. Làm thế nào để debug các vấn đề vẽ lại không cần thiết trong SwiftUI?
**Mức độ:** `Mid-level`

Dùng cờ trình biên dịch -Xfrontend -debug-time-function-bodies hoặc các công cụ như View Debug Hierarchy của Xcode. Kiểm tra: 1) Các thuộc tính được quan sát có bị thay đổi không? 2) Định danh của value type có thay đổi không? 3) @State có ở sai cấp không? Dùng @Observable để tăng độ chi tiết, giảm thiểu @Published trong ObservableObject.
