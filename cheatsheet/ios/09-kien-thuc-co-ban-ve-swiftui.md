# 09. Kiến thức cơ bản về SwiftUI

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#168** (`Mid-level`) — Điều gì chủ yếu đặc trưng cho cách tiếp cận khai báo của SwiftUI so với UIKit?
- **#169** (`Mid-level`) — Mọi view SwiftUI phải tuân theo protocol nào?
- **#170** (`Mid-level`) — Vai trò chính của modifier trong SwiftUI là gì?
- **#171** (`Mid-level`) — Property wrapper nào quản lý trạng thái cục bộ của một view?
- **#172** (`Mid-level`) — Container nào kết hợp nhiều view theo chiều ngang trong SwiftUI?
- **#173** (`Mid-level`) — Thành phần Spacer trong SwiftUI dùng để làm gì?
- **#174** (`Mid-level`) — Cần thành phần nào để hiển thị danh sách các phần tử động trong SwiftUI?
- **#175** (`Mid-level`) — Trường hợp sử dụng tốt nhất cho ZStack trong giao diện là gì?
- **#176** (`Mid-level`) — Làm thế nào để quản lý việc hiển thị một hình ảnh từ URL trong SwiftUI?
- **#177** (`Mid-level`) — Làm thế nào để truyền dữ liệu giữa view cha và view con trong SwiftUI?
- **#178** (`Mid-level`) — Modifier nào áp dụng padding xung quanh một view?
- **#179** (`Mid-level`) — Modifier nào kiểm soát kích thước của một view?
- **#180** (`Mid-level`) — Tạo một nút tương tác trong SwiftUI cần thành phần nào?
- **#181** (`Mid-level`) — Mục đích của PreviewProvider trong giao diện Xcode là gì?
- **#182** (`Mid-level`) — Làm thế nào để tối ưu hóa việc render các danh sách dài trong SwiftUI?
- **#183** (`Mid-level`) — Mẫu nào phù hợp để tái sử dụng mã bố cục phức tạp trong SwiftUI?
- **#184** (`Mid-level`) — Quản lý dữ liệu được chia sẻ giữa nhiều view cần mẫu nào?
- **#185** (`Mid-level`) — Khi nào nên dùng ViewBuilder thay vì các hàm đơn giản?

---

## Câu hỏi & Câu trả lời nhanh

### #168. Điều gì chủ yếu đặc trưng cho cách tiếp cận khai báo của SwiftUI so với UIKit?
**Mức độ:** `Mid-level`

SwiftUI sử dụng cách tiếp cận khai báo, trong đó bạn mô tả trạng thái mong muốn của giao diện thay vì triển khai các bước mệnh lệnh để thay đổi nó. Sự khác biệt cơ bản này cho phép đồng bộ hóa tự động giữa dữ liệu và hiển thị, giảm độ phức tạp và lỗi quản lý trạng thái.

### #169. Mọi view SwiftUI phải tuân theo protocol nào?
**Mức độ:** `Mid-level`

Protocol View là nền tảng của SwiftUI. Mọi thành phần giao diện đều phải tuân theo nó và cung cấp một thuộc tính 'body' trả về mô tả phân cấp của giao diện. Việc tuân thủ protocol này cho phép SwiftUI quản lý vòng đời và các cập nhật của view.

### #170. Vai trò chính của modifier trong SwiftUI là gì?
**Mức độ:** `Mid-level`

Modifier biến đổi và cấu hình view bằng cách áp dụng các thay đổi cho thuộc tính trực quan, hành vi hoặc bố cục của chúng. Chúng hoạt động theo chuỗi và trả về một view mới đã được sửa đổi thay vì thay đổi view gốc. Điều này giữ tính bất biến và tạo thuận lợi cho composition.

### #171. Property wrapper nào quản lý trạng thái cục bộ của một view?
**Mức độ:** `Mid-level`

@State là một property wrapper tạo ra nguồn chân lý duy nhất cho dữ liệu cục bộ của view. Khi @State thay đổi, SwiftUI tự động vẽ lại view. Nó được dùng cho dữ liệu đơn giản, có thể thay đổi và thuộc riêng về một view, khác với @ObservedObject phù hợp cho dữ liệu phức tạp được chia sẻ.

### #172. Container nào kết hợp nhiều view theo chiều ngang trong SwiftUI?
**Mức độ:** `Mid-level`

HStack (Horizontal Stack) đặt các view con cạnh nhau, mặc định từ trái sang phải. Khác với VStack xếp chồng theo chiều dọc, HStack quản lý khoảng cách và căn chỉnh theo chiều ngang. Có thể điều chỉnh spacing để kiểm soát khoảng cách giữa các phần tử.

### #173. Thành phần Spacer trong SwiftUI dùng để làm gì?
**Mức độ:** `Mid-level`

Spacer tạo ra một khoảng trống linh hoạt chiếm dụng không gian khả dụng trong container. Nó tự động thích ứng với kích thước còn lại, cho phép tạo bố cục responsive mà không cần định nghĩa kích thước rõ ràng. Đây là yếu tố thiết yếu để căn chỉnh các phần tử đúng cách trong HStack và VStack.

### #174. Cần thành phần nào để hiển thị danh sách các phần tử động trong SwiftUI?
**Mức độ:** `Mid-level`

List cung cấp giao diện gốc để hiển thị các bộ sưu tập phần tử với hỗ trợ cuộn và lựa chọn. Kết hợp với ForEach, nó tạo các hàng dựa trên dữ liệu một cách hiệu quả. List tự động tối ưu hóa việc render, lý tưởng cho danh sách lớn.

### #175. Trường hợp sử dụng tốt nhất cho ZStack trong giao diện là gì?
**Mức độ:** `Mid-level`

ZStack xếp chồng các view lên nhau theo chiều sâu (trục Z). Nó được dùng để tạo các lớp chồng, overlay và ảnh nền với nội dung phía trên. Lý tưởng cho thiết kế phân lớp và các phần tử nổi được định vị tuyệt đối.

### #176. Làm thế nào để quản lý việc hiển thị một hình ảnh từ URL trong SwiftUI?
**Mức độ:** `Mid-level`

AsyncImage là thành phần gốc tải và hiển thị hình ảnh từ URL một cách bất đồng bộ. Nó tự động xử lý trạng thái tải, lỗi và caching. Đây là cách tiếp cận tốt nhất để tránh chặn main thread khi tải xuống.

### #177. Làm thế nào để truyền dữ liệu giữa view cha và view con trong SwiftUI?
**Mức độ:** `Mid-level`

@Binding tạo một tham chiếu hai chiều đến trạng thái của view cha, cho phép view con đọc và sửa đổi giá trị. Khác với việc truyền trực tiếp một giá trị (tạo ra một bản sao), @Binding thiết lập một kết nối bền vững giữa cha và con.

### #178. Modifier nào áp dụng padding xung quanh một view?
**Mức độ:** `Mid-level`

padding() tạo khoảng cách bên trong xung quanh một view. Với tham số EdgeInsets, nó có thể nhắm đến các cạnh cụ thể (top, bottom, leading, trailing). Khác với spacing được dùng trong container cho khoảng cách giữa các phần tử.

### #179. Modifier nào kiểm soát kích thước của một view?
**Mức độ:** `Mid-level`

frame() đặt kích thước (chiều rộng/chiều cao) và căn chỉnh của một view. Nó nhận các tham số width và height cùng với alignment. Đây là modifier chính để kiểm soát kích thước một cách chính xác, khác với scaleEffect biến đổi mà không thay đổi không gian được sử dụng.

### #180. Tạo một nút tương tác trong SwiftUI cần thành phần nào?
**Mức độ:** `Mid-level`

Button đóng gói một hành động cùng với một label. Nó nhận một closure hành động và nội dung cho label (văn bản, hình ảnh, hoặc view tùy chỉnh). Button tự động xử lý khả năng truy cập và các tương tác chạm tiêu chuẩn.

### #181. Mục đích của PreviewProvider trong giao diện Xcode là gì?
**Mức độ:** `Mid-level`

PreviewProvider cho phép xem trước và kiểm thử một view trong trình soạn thảo Xcode mà không cần build và chạy ứng dụng. Điều này tăng tốc đáng kể quá trình phát triển bằng cách cung cấp phản hồi tức thì về các thay đổi thiết kế. Preview hỗ trợ nhiều thiết bị, hướng màn hình và nội dung khác nhau.

### #182. Làm thế nào để tối ưu hóa việc render các danh sách dài trong SwiftUI?
**Mức độ:** `Mid-level`

LazyVStack và LazyHStack tải view theo yêu cầu chỉ khi chúng hiển thị. Khác với VStack/HStack tạo tất cả phần tử con ngay lập tức, các phiên bản 'Lazy' trì hoãn việc tạo, cải thiện hiệu suất với hàng trăm phần tử.

### #183. Mẫu nào phù hợp để tái sử dụng mã bố cục phức tạp trong SwiftUI?
**Mức độ:** `Mid-level`

Tạo các custom view dưới dạng cấu trúc con tuân theo protocol View cho phép tái sử dụng các bố cục hoàn chỉnh và phức tạp. Cách này vượt trội hơn ViewModifier đối với nhiều logic giao diện phụ thuộc lẫn nhau.

### #184. Quản lý dữ liệu được chia sẻ giữa nhiều view cần mẫu nào?
**Mức độ:** `Mid-level`

@EnvironmentObject phân phối một model có thể quan sát qua hệ thống phân cấp view mà không cần truyền nó một cách rõ ràng đến từng cấp. Lý tưởng cho dữ liệu toàn cục của ứng dụng, khác với @State vốn cục bộ với một view.

### #185. Khi nào nên dùng ViewBuilder thay vì các hàm đơn giản?
**Mức độ:** `Mid-level`

@ViewBuilder cải thiện cú pháp bằng cách cho phép xây dựng view mà không cần tạo container một cách rõ ràng. Nó tạo thuận lợi cho các composition có điều kiện và việc liệt kê các phương án thay thế. Lý tưởng cho các mẫu trong đó nhiều nhánh mã trả về các view khác nhau.
