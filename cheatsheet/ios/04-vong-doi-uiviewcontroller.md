# 04. Vòng đời UIViewController

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#59** (`Junior`) — Phương thức loadView trong vòng đời của UIViewController là gì?
- **#60** (`Junior`) — viewDidLoad được gọi khi nào trong vòng đời?
- **#61** (`Junior`) — Vai trò của viewWillAppear trong vòng đời là gì?
- **#62** (`Junior`) — Sự khác biệt giữa viewWillAppear và viewDidAppear là gì?
- **#63** (`Junior`) — Mục đích của viewWillDisappear là gì?
- **#64** (`Junior`) — viewDidLayoutSubviews là gì?
- **#65** (`Junior`) — Khởi tạo các biến trạng thái bền vững của controller ở đâu?
- **#66** (`Junior`) — Khi nào dùng viewWillAppear thay vì viewDidLoad để làm mới dữ liệu?
- **#67** (`Junior`) — Thứ tự chính xác của các lệnh gọi phương thức khi hiển thị lần đầu là gì?
- **#68** (`Junior`) — Khởi chạy một yêu cầu mạng để điền vào bảng khi hiển thị lần đầu ở đâu?
- **#69** (`Junior`) — Làm thế nào để quản lý các subscription hoặc observer trong vòng đời?
- **#70** (`Junior`) — Tại sao không nên override loadView nếu view được tạo qua Interface Builder?
- **#71** (`Junior`) — didReceiveMemoryWarning được gọi khi nào và phản hồi như thế nào?
- **#72** (`Junior`) — Lỗi phổ biến nào hay mắc với viewWillLayoutSubviews?
- **#73** (`Junior`) — Làm thế nào để triển khai một chuyển cảnh mượt mà giữa hai controller?
- **#74** (`Junior`) — Vấn đề nào có thể xảy ra khi sửa đổi constraint trong viewDidLayoutSubviews?
- **#75** (`Junior`) — Làm thế nào để tránh rò rỉ bộ nhớ với timer trong vòng đời?
- **#76** (`Junior`) — Khi một UIViewController bị xóa khỏi navigation stack, thứ tự gọi là gì?
- **#77** (`Junior`) — Tại sao nên tránh các thao tác dài trong viewDidLoad?
- **#78** (`Junior`) — Làm thế nào để xử lý thay đổi hướng màn hình trong vòng đời?

---

## Câu hỏi & Câu trả lời nhanh

### #59. Phương thức loadView trong vòng đời của UIViewController là gì?
**Mức độ:** `Junior`

loadView được gọi để tạo root view của controller. Nó được gọi trước viewDidLoad và chỉ nên được override nếu view được tạo bằng code mà không dùng Interface Builder. Đây là giai đoạn đầu tiên của vòng đời, lý tưởng để xây dựng cây phân cấp root view. Không bao giờ gọi super.loadView() khi override vì điều đó sẽ tải xib/storyboard mặc định.

### #60. viewDidLoad được gọi khi nào trong vòng đời?
**Mức độ:** `Junior`

viewDidLoad được gọi một lần sau khi view đã được tải vào bộ nhớ, sau loadView. Đây là thời điểm lý tưởng để cấu hình IBOutlet và khởi tạo trạng thái nội bộ. Phương thức này không bao giờ được gọi lại trong suốt vòng đời của controller.

### #61. Vai trò của viewWillAppear trong vòng đời là gì?
**Mức độ:** `Junior`

viewWillAppear được gọi trước khi view được hiển thị trên màn hình. Nó có thể được gọi nhiều lần trong suốt vòng đời của controller. Đây là nơi thích hợp để thực hiện các thay đổi cần xảy ra mỗi khi view xuất hiện, chẳng hạn như làm mới dữ liệu.

### #62. Sự khác biệt giữa viewWillAppear và viewDidAppear là gì?
**Mức độ:** `Junior`

viewWillAppear được gọi trước khi view được hiển thị trực quan, trong khi viewDidAppear được gọi sau khi view hiển thị hoàn toàn. Dùng viewWillAppear cho các chuẩn bị trước khi hiển thị và viewDidAppear cho các animation hoặc thao tác yêu cầu view hiển thị đầy đủ.

### #63. Mục đích của viewWillDisappear là gì?
**Mức độ:** `Junior`

viewWillDisappear được gọi ngay trước khi view biến mất khỏi màn hình. Đây là thời điểm thích hợp để dừng animation, lưu trạng thái view hoặc dừng các trao đổi dữ liệu đang diễn ra. Nó có thể được gọi nhiều lần trong suốt vòng đời của controller.

### #64. viewDidLayoutSubviews là gì?
**Mức độ:** `Junior`

viewDidLayoutSubviews được gọi sau khi layout của các subview đã được hoàn tất. Nó chạy nhiều lần nếu constraint hoặc kích thước thay đổi, đặc biệt khi xoay màn hình. Đây là nơi thực hiện các thao tác phụ thuộc vào frame cuối cùng của view, như cập nhật gradient, shadow hoặc corner radius dựa trên kích thước. Cẩn thận không sửa đổi constraint ở đây vì sẽ tạo ra vòng lặp vô hạn.

### #65. Khởi tạo các biến trạng thái bền vững của controller ở đâu?
**Mức độ:** `Junior`

Các biến trạng thái bền vững nên được khởi tạo trong viewDidLoad, vì phương thức này chỉ được gọi một lần. viewWillAppear không phù hợp vì nó chạy mỗi khi view xuất hiện, điều này có thể đặt lại trạng thái. Dùng viewDidLoad đảm bảo khởi tạo một lần.

### #66. Khi nào dùng viewWillAppear thay vì viewDidLoad để làm mới dữ liệu?
**Mức độ:** `Junior`

Dùng viewWillAppear khi dữ liệu có thể thay đổi giữa mỗi lần hiển thị controller, ví dụ sau khi sửa đổi ở màn hình khác. viewDidLoad chỉ chạy một lần, nên dữ liệu sẽ không được làm mới khi quay lại. viewWillAppear chạy mỗi khi view xuất hiện.

### #67. Thứ tự chính xác của các lệnh gọi phương thức khi hiển thị lần đầu là gì?
**Mức độ:** `Junior`

Thứ tự là: loadView → viewDidLoad → viewWillAppear → viewDidAppear. loadView tạo view, viewDidLoad khởi tạo nó một lần, viewWillAppear chuẩn bị trước khi hiển thị và viewDidAppear xác nhận view đã hiển thị. Thứ tự này rất quan trọng để hiểu thời điểm và đặt mã khởi tạo đúng chỗ. Các phương thức Will/DidAppear có thể được gọi nhiều lần, không giống loadView và viewDidLoad.

### #68. Khởi chạy một yêu cầu mạng để điền vào bảng khi hiển thị lần đầu ở đâu?
**Mức độ:** `Junior`

Khởi chạy yêu cầu trong viewWillAppear hoặc viewDidAppear thay vì viewDidLoad giúp tránh chặn hiển thị ban đầu. viewDidAppear được ưu tiên hơn vì view đã hiển thị và người dùng thấy nội dung đang tải với một chỉ báo tải. viewDidLoad sẽ làm trễ việc hiển thị view. Dùng async/await hoặc closure để xử lý phản hồi mà không chặn main thread.

### #69. Làm thế nào để quản lý các subscription hoặc observer trong vòng đời?
**Mức độ:** `Junior`

Thêm các subscription trong viewDidAppear hoặc viewWillAppear và xóa chúng trong viewWillDisappear hoặc viewDidDisappear. Điều này ngăn rò rỉ bộ nhớ và các thông báo không cần thiết khi controller không hiển thị. Đảm bảo cân bằng giữa thêm và xóa.

### #70. Tại sao không nên override loadView nếu view được tạo qua Interface Builder?
**Mức độ:** `Junior`

Override loadView gây xung đột với cơ chế Interface Builder vốn sử dụng storyboard hoặc xib để tạo view. Chỉ override loadView cho các view được tạo bằng code. Với Interface Builder, hãy để loadView xử lý việc tải tự động. Nếu loadView bị override với Interface Builder, view của storyboard/xib sẽ không bao giờ được tải và IBOutlet sẽ vẫn là nil.

### #71. didReceiveMemoryWarning được gọi khi nào và phản hồi như thế nào?
**Mức độ:** `Junior`

didReceiveMemoryWarning được gọi khi hệ thống thiếu bộ nhớ và có nguy cơ chấm dứt ứng dụng. Giải phóng các tài nguyên không thiết yếu: hình ảnh trong cache, dữ liệu tạm thời, animation. Không giải phóng dữ liệu quan trọng cần cho hiển thị hiện tại. Gọi super.didReceiveMemoryWarning() là bắt buộc để các subview cũng có thể xử lý. Không phản hồi cảnh báo này có thể khiến hệ thống iOS làm sập ứng dụng.

### #72. Lỗi phổ biến nào hay mắc với viewWillLayoutSubviews?
**Mức độ:** `Junior`

Một lỗi phổ biến là thực hiện các sửa đổi tốn kém trong viewWillLayoutSubviews, vốn có thể được gọi thường xuyên khi thay đổi constraint hoặc xoay màn hình. Tránh các yêu cầu mạng hoặc các thao tác tính toán nặng. Thay vào đó hãy dùng viewDidLayoutSubviews với một flag boolean để chỉ thực thi một lần nếu cần, hoặc hoãn các thao tác tốn kém sang các phương thức bất đồng bộ.

### #73. Làm thế nào để triển khai một chuyển cảnh mượt mà giữa hai controller?
**Mức độ:** `Junior`

Khởi chạy animation trong viewDidAppear của controller mới thay vì viewWillAppear, vì view đã hiển thị. Đồng thời dừng các animation trước đó trong viewWillDisappear của controller cũ để tránh xung đột. Điều này đảm bảo một chuyển cảnh mượt mà không bị chặn.

### #74. Vấn đề nào có thể xảy ra khi sửa đổi constraint trong viewDidLayoutSubviews?
**Mức độ:** `Junior`

Sửa đổi constraint trong viewDidLayoutSubviews có thể tạo ra vòng lặp vô hạn vì việc sửa đổi constraint kích hoạt một layout mới, lại gọi viewDidLayoutSubviews. Dùng một biến flag boolean để chỉ sửa đổi một lần, hoặc đặt các sửa đổi constraint trong viewDidLoad hoặc viewWillAppear. Lỗi này có thể gây sập hoặc treo ứng dụng.

### #75. Làm thế nào để tránh rò rỉ bộ nhớ với timer trong vòng đời?
**Mức độ:** `Junior`

Tạo timer trong viewDidAppear và invalidate chúng một cách rõ ràng trong viewWillDisappear. Giữ một tham chiếu đến Timer và gọi invalidate() cho phép garbage collector giải phóng bộ nhớ. Quên invalidate Timer có thể giữ controller vô thời hạn và tạo ra retain cycle vì Timer giữ một tham chiếu mạnh đến target của nó. Luôn lưu timer trong một thuộc tính để có thể invalidate nó sau này.

### #76. Khi một UIViewController bị xóa khỏi navigation stack, thứ tự gọi là gì?
**Mức độ:** `Junior`

Thứ tự là: viewWillDisappear → viewDidDisappear → deinit. viewWillDisappear chạy khi view biến mất, viewDidDisappear xác nhận nó không còn hiển thị, và deinit giải phóng bộ nhớ của controller. Hiểu thứ tự này rất quan trọng cho việc dọn dẹp tài nguyên. Luôn invalidate timer và xóa observer trong viewWillDisappear để tránh rò rỉ bộ nhớ, trước khi deinit được gọi.

### #77. Tại sao nên tránh các thao tác dài trong viewDidLoad?
**Mức độ:** `Junior`

viewDidLoad chặn việc hiển thị view cho người dùng. Các thao tác dài làm trễ thời điểm view trở nên hiển thị, tạo ra trải nghiệm người dùng kém. Hoãn các tác vụ tốn kém sang viewDidAppear hoặc các thực thi bất đồng bộ với async/await cho phép người dùng thấy view nhanh chóng và cải thiện độ phản hồi. Quy tắc vàng: viewDidLoad nên thực thi trong dưới 16ms để có trải nghiệm mượt mà.

### #78. Làm thế nào để xử lý thay đổi hướng màn hình trong vòng đời?
**Mức độ:** `Junior`

Dùng viewWillLayoutSubviews hoặc viewDidLayoutSubviews để phản hồi các thay đổi constraint do xoay màn hình. NotificationCenter với UIDevice.orientationDidChangeNotification không còn được khuyến nghị kể từ iOS 8. Các constraint của Auto Layout tự động xử lý việc xoay, nhưng viewDidLayoutSubviews cho phép điều chỉnh tùy chỉnh cho các phần tử đồ họa phụ thuộc kích thước như gradient hoặc corner.
