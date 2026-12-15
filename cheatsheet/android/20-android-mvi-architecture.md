# 20. Android MVI Architecture

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 17
- **Phân bố mức độ:** Junior: 0 | Mid-level: 17 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#448** (`Mid-level`) — Mẫu MVI (Model-View-Intent) là gì?
- **#449** (`Mid-level`) — 3 thành phần chính của mẫu MVI là gì?
- **#450** (`Mid-level`) — Intent trong mẫu MVI là gì?
- **#451** (`Mid-level`) — Model trong mẫu MVI là gì?
- **#452** (`Mid-level`) — Ưu điểm chính của mẫu MVI so với MVVM là gì?
- **#453** (`Mid-level`) — Sự khác biệt chính giữa MVI, MVP và MVVM là gì?
- **#454** (`Mid-level`) — Reducer trong kiến trúc MVI (ví dụ: Redux) là gì?
- **#455** (`Mid-level`) — Actions trong kiến trúc MVI (ví dụ: Redux) là gì?
- **#456** (`Mid-level`) — Unidirectional Data Flow (luồng dữ liệu đơn chiều) là gì?
- **#457** (`Mid-level`) — Các cách tiếp cận State Management là gì?
- **#458** (`Mid-level`) — Tại sao tính bất biến quan trọng trong MVI?
- **#459** (`Mid-level`) — Làm thế nào để xử lý Side Effects trong MVI?
- **#460** (`Mid-level`) — Trong trường hợp nào nên ưu tiên MVI hơn MVVM?
- **#461** (`Mid-level`) — Làm thế nào để kiểm thử kiến trúc MVI một cách hiệu quả?
- **#462** (`Mid-level`) — Tiêu chí nào để chọn kiến trúc Android?
- **#463** (`Mid-level`) — Làm thế nào để triển khai MVI với Jetpack Compose?
- **#464** (`Mid-level`) — Làm thế nào để mô hình hóa trạng thái phức tạp với sealed class trong MVI?

---

## Câu hỏi & Câu trả lời nhanh

### #448. Mẫu MVI (Model-View-Intent) là gì?
**Mức độ:** `Mid-level`

MVI là một mẫu kiến trúc quản lý trạng thái ứng dụng theo hướng đơn chiều. Intent đại diện cho hành động của người dùng, Model là trạng thái bất biến của ứng dụng, và View quan sát và hiển thị trạng thái này.

### #449. 3 thành phần chính của mẫu MVI là gì?
**Mức độ:** `Mid-level`

MVI bao gồm: Model (trạng thái bất biến), View (giao diện người dùng quan sát trạng thái) và Intent (đại diện cho hành động/ý định của người dùng).

### #450. Intent trong mẫu MVI là gì?
**Mức độ:** `Mid-level`

Trong MVI, Intent đại diện cho ý định hoặc hành động của người dùng (ví dụ: nhấn nút, nhập văn bản). Nó được gửi đến ViewModel/Processor để tạo ra trạng thái mới. Không nên nhầm lẫn với Android Intent dùng cho điều hướng.

### #451. Model trong mẫu MVI là gì?
**Mức độ:** `Mid-level`

Trong MVI, Model đại diện cho trạng thái UI. Đó là một cấu trúc dữ liệu bất biến chứa tất cả thông tin cần thiết để render View. Mỗi thay đổi tạo ra một Model mới.

### #452. Ưu điểm chính của mẫu MVI so với MVVM là gì?
**Mức độ:** `Mid-level`

MVI cung cấp khả năng dự đoán và theo dõi tốt hơn thông qua trạng thái bất biến và luồng đơn chiều. Mỗi thay đổi trạng thái đều rõ ràng và có thể dễ dàng kiểm thử hoặc gỡ lỗi, không giống MVVM nơi trạng thái có thể bị thay đổi ở nhiều nơi.

### #453. Sự khác biệt chính giữa MVI, MVP và MVVM là gì?
**Mức độ:** `Mid-level`

MVP: Presenter xử lý logic và cập nhật View thụ động. MVVM: ViewModel cung cấp dữ liệu observable và View đăng ký theo dõi (data binding). MVI: View gửi intent, Model tạo ra trạng thái mới mỗi lần, thực thi luồng dữ liệu đơn chiều.

### #454. Reducer trong kiến trúc MVI (ví dụ: Redux) là gì?
**Mức độ:** `Mid-level`

Trong kiến trúc MVI lấy cảm hứng từ Redux, Reducer là một hàm thuần túy nhận trạng thái hiện tại và một Action, sau đó trả về trạng thái bất biến mới. Nó không được có tác dụng phụ và phải luôn tạo ra cùng một kết quả cho cùng một đầu vào.

### #455. Actions trong kiến trúc MVI (ví dụ: Redux) là gì?
**Mức độ:** `Mid-level`

Trong kiến trúc MVI lấy cảm hứng từ Redux, Actions là các đối tượng đơn giản đại diện cho sự kiện của người dùng hoặc ý định thay đổi trạng thái. Chúng thường chứa trường type bắt buộc và payload tùy chọn với dữ liệu cần thiết.

### #456. Unidirectional Data Flow (luồng dữ liệu đơn chiều) là gì?
**Mức độ:** `Mid-level`

Luồng đơn chiều có nghĩa là dữ liệu chảy theo một hướng: Action → Reducer → State → View. View không thể trực tiếp thay đổi trạng thái, mà phải phát ra Actions. Điều này giúp ứng dụng dễ dự đoán hơn.

### #457. Các cách tiếp cận State Management là gì?
**Mức độ:** `Mid-level`

Có nhiều cách tiếp cận: State Management tập trung (Redux, single store), phân tán (nhiều ViewModel), cục bộ (Component state) và kết hợp. Lựa chọn phụ thuộc vào độ phức tạp và nhu cầu chia sẻ trạng thái.

### #458. Tại sao tính bất biến quan trọng trong MVI?
**Mức độ:** `Mid-level`

Tính bất biến đảm bảo trạng thái không thể bị thay đổi một cách vô tình. Mỗi thay đổi tạo ra một trạng thái mới, giúp việc gỡ lỗi, time-travel debugging dễ dàng hơn và tránh lỗi từ các thay đổi đồng thời.

### #459. Làm thế nào để xử lý Side Effects trong MVI?
**Mức độ:** `Mid-level`

Side Effects (điều hướng, toast, yêu cầu mạng) được xử lý riêng biệt khỏi trạng thái UI. Thường sử dụng kênh sự kiện (SingleLiveEvent, Channel, SharedFlow) để phát ra các hiệu ứng một lần không phải là một phần của trạng thái.

### #460. Trong trường hợp nào nên ưu tiên MVI hơn MVVM?
**Mức độ:** `Mid-level`

MVI và MVVM đều là các kiến trúc hợp lệ. MVI nổi bật khi bạn cần quản lý trạng thái có thể dự đoán, khả năng theo dõi thay đổi rõ ràng (time-travel debugging) hoặc luồng sự kiện phức tạp. MVVM thường đơn giản hơn và phù hợp hơn cho ứng dụng có logic trạng thái ít phức tạp.

### #461. Làm thế nào để kiểm thử kiến trúc MVI một cách hiệu quả?
**Mức độ:** `Mid-level`

MVI đặc biệt phù hợp cho việc kiểm thử vì nó dựa trên các hàm thuần túy và trạng thái bất biến. Kiểm thử đơn vị thường tập trung vào: 1) reducer (state + action → new state), 2) tạo action từ intent, và 3) trạng thái UI được tạo ra. Các kiểm thử này mang tính xác định và thường không yêu cầu mock phức tạp.

### #462. Tiêu chí nào để chọn kiến trúc Android?
**Mức độ:** `Mid-level`

Cần xem xét: 1) Độ phức tạp của ứng dụng (đơn giản → MVVM, phức tạp → MVI/Clean), 2) Quy mô đội ngũ, 3) Nhu cầu theo dõi, 4) Kinh nghiệm đội ngũ, 5) Yêu cầu khả năng kiểm thử, 6) Khả năng bảo trì lâu dài.

### #463. Làm thế nào để triển khai MVI với Jetpack Compose?
**Mức độ:** `Mid-level`

Với Compose, sử dụng ViewModel cung cấp StateFlow<UiState>. Composable View thu thập trạng thái và phát ra Intent thông qua callback. ViewModel xử lý Intent và tạo ra trạng thái bất biến mới.

### #464. Làm thế nào để mô hình hóa trạng thái phức tạp với sealed class trong MVI?
**Mức độ:** `Mid-level`

Sealed class cho phép mô hình hóa rõ ràng Loading, Success, Error. Định nghĩa sealed interface UiState với data class cho mỗi trạng thái. when đầy đủ đảm bảo tất cả các trường hợp được xử lý. An toàn hơn so với boolean isLoading/hasError.
