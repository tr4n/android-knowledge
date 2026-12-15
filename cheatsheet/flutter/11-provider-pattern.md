# 11. Provider Pattern

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#212** (`Mid-level`) — Vai trò chính của package Provider trong Flutter là gì?
- **#213** (`Mid-level`) — Lớp nào phải được kế thừa để tạo một mô hình dữ liệu reactive với Provider?
- **#214** (`Mid-level`) — Làm thế nào để truy cập một instance Provider từ một widget con?
- **#215** (`Mid-level`) — Sự khác biệt giữa context.read<T>() và context.watch<T>() là gì?
- **#216** (`Mid-level`) — Nên dùng widget Provider nào để cung cấp nhiều Provider cho cây widget?
- **#217** (`Mid-level`) — Ưu điểm chính của widget Consumer so với Provider.of() là gì?
- **#218** (`Mid-level`) — Widget Selector trong Provider dùng để làm gì?
- **#219** (`Mid-level`) — Khi nào nên dùng ProxyProvider trong một ứng dụng Flutter?
- **#220** (`Mid-level`) — Điều gì xảy ra nếu notifyListeners() được gọi trong một ChangeNotifier sau khi nó đã dispose?
- **#221** (`Mid-level`) — Sự khác biệt giữa ChangeNotifierProvider và ChangeNotifierProvider.value là gì?
- **#222** (`Mid-level`) — Tại sao nên tránh gọi context.read() trong phương thức build()?
- **#223** (`Mid-level`) — Consumer2 khác với Consumer tiêu chuẩn như thế nào?
- **#224** (`Mid-level`) — Nên dùng Provider nào để cung cấp một giá trị không bao giờ thay đổi?
- **#225** (`Mid-level`) — Làm thế nào để kiểm thử một widget sử dụng Provider?
- **#226** (`Mid-level`) — Lỗi phổ biến nào liên quan đến việc dùng Provider.of() trong initState()?
- **#227** (`Mid-level`) — Ưu điểm của context.select<T, R>() so với context.watch<T>() là gì?
- **#228** (`Mid-level`) — Thực hành tốt nhất để tổ chức các Provider trong một ứng dụng Flutter lớn là gì?
- **#229** (`Mid-level`) — FutureProvider khác với ChangeNotifierProvider như thế nào trong việc xử lý dữ liệu bất đồng bộ?

---

## Câu hỏi & Câu trả lời nhanh

### #212. Vai trò chính của package Provider trong Flutter là gì?
**Mức độ:** `Mid-level`

Provider là một wrapper bao quanh InheritedWidget giúp đơn giản hóa việc quản lý state trong Flutter. Nó cho phép truyền dữ liệu qua cây widget một cách hiệu quả mà không cần truyền dữ liệu thủ công qua từng widget. Provider tự động xử lý việc rebuild các widget phụ thuộc vào dữ liệu đã thay đổi.

### #213. Lớp nào phải được kế thừa để tạo một mô hình dữ liệu reactive với Provider?
**Mức độ:** `Mid-level`

ChangeNotifier là lớp cơ sở để tạo các mô hình dữ liệu reactive với Provider. Nó cung cấp phương thức notifyListeners() để thông báo cho tất cả các widget đã đăng ký khi dữ liệu thay đổi. Các widget lắng nghe ChangeNotifier này sẽ được rebuild tự động.

### #214. Làm thế nào để truy cập một instance Provider từ một widget con?
**Mức độ:** `Mid-level`

Provider.of<T>(context) cho phép truy cập instance Provider kiểu T từ bất kỳ widget con nào. Theo mặc định, phương thức này tạo ra một dependency kích hoạt việc rebuild widget khi có thay đổi. Đây là cách trực tiếp nhất để truy cập dữ liệu Provider.

### #215. Sự khác biệt giữa context.read<T>() và context.watch<T>() là gì?
**Mức độ:** `Mid-level`

context.watch<T>() lắng nghe các thay đổi và rebuild widget tự động khi Provider thay đổi, trong khi context.read<T>() truy cập giá trị một lần mà không tạo subscription. Dùng read() trong các callback và watch() trong phương thức build() để tối ưu hiệu năng.

### #216. Nên dùng widget Provider nào để cung cấp nhiều Provider cho cây widget?
**Mức độ:** `Mid-level`

MultiProvider cho phép tổ chức nhiều Provider gọn gàng bằng cách tránh lồng nhau quá mức (pyramid of doom). Nó nhận một danh sách các Provider và một widget con. Tất cả Provider trong danh sách đều có thể truy cập bởi các widget con, giúp cải thiện khả năng đọc code.

### #217. Ưu điểm chính của widget Consumer so với Provider.of() là gì?
**Mức độ:** `Mid-level`

Consumer cho phép giới hạn việc rebuild ở một phần cụ thể của cây widget thay vì rebuild toàn bộ widget cha. Nó nhận một builder nhận context, giá trị Provider và một child tùy chọn không bị rebuild. Điều này tối ưu hiệu năng bằng cách tránh các lần rebuild không cần thiết.

### #218. Widget Selector trong Provider dùng để làm gì?
**Mức độ:** `Mid-level`

Selector cho phép chọn một phần cụ thể của dữ liệu Provider và chỉ rebuild widget nếu phần đó thay đổi. Điều này tránh các lần rebuild không cần thiết khi các thuộc tính khác của model thay đổi nhưng không phải thuộc tính mà widget quan tâm. Đây là một tối ưu hiệu năng thiết yếu.

### #219. Khi nào nên dùng ProxyProvider trong một ứng dụng Flutter?
**Mức độ:** `Mid-level`

ProxyProvider được dùng khi một Provider phụ thuộc vào giá trị của một Provider khác. Nó cho phép tạo hoặc cập nhật một giá trị dựa trên các Provider khác. Ví dụ, một dịch vụ xác thực phụ thuộc vào một HTTP client. ProxyProvider tự động cập nhật khi các dependency của nó thay đổi.

### #220. Điều gì xảy ra nếu notifyListeners() được gọi trong một ChangeNotifier sau khi nó đã dispose?
**Mức độ:** `Mid-level`

Gọi notifyListeners() sau dispose() sẽ ném ra một FlutterError vì ChangeNotifier không còn hợp lệ. Đây là một lỗi phổ biến trong các tác vụ bất đồng bộ hoàn thành sau khi widget đã bị xóa. Luôn kiểm tra mounted hoặc dùng một flag để tránh lỗi này.

### #221. Sự khác biệt giữa ChangeNotifierProvider và ChangeNotifierProvider.value là gì?
**Mức độ:** `Mid-level`

ChangeNotifierProvider tạo một instance mới thông qua tham số create và tự động quản lý việc dispose của nó. ChangeNotifierProvider.value cung cấp một instance đã tồn tại mà không tạo hoặc dispose nó. Dùng .value khi instance đã được tạo ở nơi khác, chẳng hạn khi truyền giữa các trang.

### #222. Tại sao nên tránh gọi context.read() trong phương thức build()?
**Mức độ:** `Mid-level`

context.read() không tạo subscription tới các thay đổi, vì vậy widget sẽ không rebuild khi dữ liệu thay đổi. Trong build(), dùng context.watch() hoặc Consumer để phản ứng với các cập nhật. read() được thiết kế cho các callback và event handler nơi không cần rebuild.

### #223. Consumer2 khác với Consumer tiêu chuẩn như thế nào?
**Mức độ:** `Mid-level`

Consumer2 cho phép lắng nghe hai Provider đồng thời trong một widget duy nhất, với một builder nhận cả hai giá trị. Cũng có Consumer3, Consumer4, v.v. cho đến Consumer6. Điều này tránh việc lồng nhiều widget Consumer và cải thiện khả năng đọc code khi một widget phụ thuộc vào nhiều nguồn dữ liệu.

### #224. Nên dùng Provider nào để cung cấp một giá trị không bao giờ thay đổi?
**Mức độ:** `Mid-level`

Provider (không có tiền tố) được dùng để cung cấp các giá trị bất biến hoặc các dịch vụ không thay đổi. Nó nhẹ hơn ChangeNotifierProvider vì không quản lý các thông báo thay đổi. Lý tưởng cho các dịch vụ, cấu hình hoặc instance repository giữ nguyên trong suốt vòng đời của ứng dụng.

### #225. Làm thế nào để kiểm thử một widget sử dụng Provider?
**Mức độ:** `Mid-level`

Để kiểm thử một widget sử dụng Provider, hãy bọc nó trong Provider thích hợp trong quá trình kiểm thử. Tạo một instance mock hoặc thực của model và cung cấp nó qua ChangeNotifierProvider.value hoặc Provider.value. Điều này cho phép kiểm soát state trong quá trình kiểm thử và xác minh hành vi của widget.

### #226. Lỗi phổ biến nào liên quan đến việc dùng Provider.of() trong initState()?
**Mức độ:** `Mid-level`

Gọi Provider.of(context) với listen: true (mặc định) trong initState() sẽ ném ra lỗi vì không thể tạo subscription trong quá trình khởi tạo. Dùng Provider.of(context, listen: false) trong initState() hoặc didChangeDependencies() để truy cập dữ liệu mà không tạo subscription.

### #227. Ưu điểm của context.select<T, R>() so với context.watch<T>() là gì?
**Mức độ:** `Mid-level`

context.select() cho phép chọn một thuộc tính cụ thể từ Provider và chỉ rebuild widget nếu thuộc tính đó thay đổi. Không giống watch() rebuild trên mọi thay đổi của model, select() cung cấp độ chi tiết cao để tối ưu hiệu năng bằng cách tránh các lần rebuild không cần thiết.

### #228. Thực hành tốt nhất để tổ chức các Provider trong một ứng dụng Flutter lớn là gì?
**Mức độ:** `Mid-level`

Các Provider nên được đặt ở mức thấp nhất có thể trong cây nơi chúng cần thiết, không phải tất cả ở mức root. Dùng MultiProvider để nhóm các Provider một cách hợp lý theo tính năng hoặc module. Điều này cải thiện tính mô-đun, tạo thuận lợi cho việc kiểm thử và tránh các dependency không cần thiết giữa các tính năng.

### #229. FutureProvider khác với ChangeNotifierProvider như thế nào trong việc xử lý dữ liệu bất đồng bộ?
**Mức độ:** `Mid-level`

FutureProvider cung cấp trực tiếp kết quả của một Future và tự động xử lý các trạng thái loading/error/data thông qua AsyncValue. ChangeNotifierProvider yêu cầu quản lý thủ công các trạng thái này trong model. FutureProvider lý tưởng cho dữ liệu được tải một lần, trong khi ChangeNotifierProvider phù hợp với dữ liệu thay đổi thường xuyên.
