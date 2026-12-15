# 10. Quản lý State cơ bản

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#190** (`Mid-level`) — Mục đích chính của setState trong một StatefulWidget là gì?
- **#191** (`Mid-level`) — Điều gì xảy ra nếu một biến trạng thái được sửa đổi mà không gọi setState?
- **#192** (`Mid-level`) — Các sửa đổi nên được thực hiện theo thứ tự nào khi gọi setState?
- **#193** (`Mid-level`) — Tại sao không nên gọi setState trong initState?
- **#194** (`Mid-level`) — Vai trò chính của InheritedWidget trong Flutter là gì?
- **#195** (`Mid-level`) — Một widget con cháu truy cập dữ liệu từ InheritedWidget như thế nào?
- **#196** (`Mid-level`) — Phương thức nào phải được triển khai trong InheritedWidget để kiểm soát việc xây dựng lại?
- **#197** (`Mid-level`) — Sự khác biệt giữa dependOnInheritedWidgetOfExactType và getInheritedWidgetOfExactType là gì?
- **#198** (`Mid-level`) — Nguyên tắc của mẫu Lifting State Up trong Flutter là gì?
- **#199** (`Mid-level`) — Provider giải quyết nhược điểm lớn nào của mẫu Lifting State Up?
- **#200** (`Mid-level`) — Vai trò của package Provider trong Flutter là gì?
- **#201** (`Mid-level`) — ChangeNotifier hoạt động với Provider như thế nào?
- **#202** (`Mid-level`) — Sự khác biệt giữa context.read và context.watch trong Provider là gì?
- **#203** (`Mid-level`) — Tại sao việc gọi dispose trên một ChangeNotifier lại quan trọng?
- **#204** (`Mid-level`) — Scoped state là gì và khi nào nên dùng nó?
- **#205** (`Mid-level`) — Làm thế nào để sử dụng Provider.of với tham số listen?
- **#206** (`Mid-level`) — Sử dụng widget nào để chỉ xây dựng lại một phần của UI với Provider?
- **#207** (`Mid-level`) — Lợi thế của widget Selector so với Consumer là gì?
- **#208** (`Mid-level`) — Lỗi nào xảy ra nếu một widget cố gắng truy cập một Provider không có trong cây?
- **#209** (`Mid-level`) — Làm thế nào để chia sẻ trạng thái giữa nhiều route trong một ứng dụng Flutter?
- **#210** (`Mid-level`) — Khi nào nên dùng setState cục bộ thay vì một giải pháp quản lý state?
- **#211** (`Mid-level`) — Làm thế nào để tránh các lần xây dựng lại không cần thiết khi sử dụng setState?

---

## Câu hỏi & Câu trả lời nhanh

### #190. Mục đích chính của setState trong một StatefulWidget là gì?
**Mức độ:** `Mid-level`

setState thông báo cho framework Flutter rằng trạng thái nội bộ của widget đã thay đổi và nó cần xây dựng lại widget. Khi setState được gọi, Flutter lên lịch xây dựng lại widget để phản ánh các giá trị trạng thái mới. Nếu không gọi setState, các thay đổi đối với biến trạng thái sẽ không kích hoạt cập nhật trực quan.

### #191. Điều gì xảy ra nếu một biến trạng thái được sửa đổi mà không gọi setState?
**Mức độ:** `Mid-level`

Nếu không gọi setState, Flutter không được thông báo về thay đổi và không lên lịch xây dựng lại. Biến được sửa đổi trong bộ nhớ nhưng giao diện người dùng vẫn không thay đổi cho đến lần xây dựng lại tiếp theo được kích hoạt bởi nguyên nhân khác. Đây là lỗi phổ biến của người mới bắt đầu dẫn đến các lỗi khó xác định.

### #192. Các sửa đổi nên được thực hiện theo thứ tự nào khi gọi setState?
**Mức độ:** `Mid-level`

Việc sửa đổi trạng thái nên được thực hiện bên trong callback của setState. Điều này cho phép Flutter theo dõi các thay đổi và lên lịch xây dựng lại một cách đồng bộ. Mặc dù sửa đổi trước hoặc sau về mặt kỹ thuật vẫn hoạt động, quy ước là sửa đổi bên trong để mã rõ ràng và dễ theo dõi các thay đổi.

### #193. Tại sao không nên gọi setState trong initState?
**Mức độ:** `Mid-level`

Trong initState, widget chưa được gắn hoàn toàn vào cây widget. Việc gọi setState tại thời điểm này là không cần thiết vì dù sao một build cũng sẽ được gọi ngay sau đó. Ngoài ra, nó có thể tạo ra các hành vi không mong muốn. Đối với các thao tác bất đồng bộ, tốt hơn nên dùng addPostFrameCallback hoặc xử lý trạng thái ban đầu trực tiếp.

### #194. Vai trò chính của InheritedWidget trong Flutter là gì?
**Mức độ:** `Mid-level`

InheritedWidget cho phép truyền dữ liệu xuống cây widget một cách hiệu quả mà không cần truyền thủ công qua hàm tạo của từng widget trung gian. Các widget con cháu có thể truy cập dữ liệu thông qua BuildContext, giúp dễ dàng chia sẻ trạng thái trong một nhánh của cây.

### #195. Một widget con cháu truy cập dữ liệu từ InheritedWidget như thế nào?
**Mức độ:** `Mid-level`

Một widget con cháu sử dụng phương thức dependOnInheritedWidgetOfExactType hoặc một phương thức tĩnh of(context) tùy chỉnh để truy cập dữ liệu. Phương thức này duyệt cây lên trên cho đến khi tìm thấy InheritedWidget phù hợp. Việc dùng dependOn cũng đăng ký widget như một thành phần phụ thuộc để xây dựng lại.

### #196. Phương thức nào phải được triển khai trong InheritedWidget để kiểm soát việc xây dựng lại?
**Mức độ:** `Mid-level`

Phương thức updateShouldNotify xác định liệu các widget phụ thuộc có nên được xây dựng lại khi InheritedWidget được thay thế bằng một thể hiện mới hay không. Nó so sánh thể hiện cũ và mới để quyết định xem dữ liệu đã thay đổi đáng kể chưa. Trả về true sẽ kích hoạt việc xây dựng lại các thành phần phụ thuộc.

### #197. Sự khác biệt giữa dependOnInheritedWidgetOfExactType và getInheritedWidgetOfExactType là gì?
**Mức độ:** `Mid-level`

dependOnInheritedWidgetOfExactType tạo một thành phần phụ thuộc kích hoạt việc xây dựng lại tự động của widget gọi khi InheritedWidget thay đổi. getInheritedWidgetOfExactType truy cập dữ liệu mà không tạo phụ thuộc, hữu ích trong initState hoặc dispose nơi không mong muốn việc xây dựng lại.

### #198. Nguyên tắc của mẫu Lifting State Up trong Flutter là gì?
**Mức độ:** `Mid-level`

Mẫu Lifting State Up bao gồm việc di chuyển trạng thái dùng chung lên tổ tiên chung gần nhất của các widget cần trạng thái đó. Widget cha trở thành chủ sở hữu của trạng thái và truyền nó cho các widget con thông qua hàm tạo của chúng. Các widget con thông báo các thay đổi thông qua callback do widget cha cung cấp.

### #199. Provider giải quyết nhược điểm lớn nào của mẫu Lifting State Up?
**Mức độ:** `Mid-level`

Provider giải quyết vấn đề prop drilling, nơi trạng thái phải được truyền thủ công qua nhiều cấp widget trung gian không trực tiếp sử dụng dữ liệu đó. Với Provider, các widget tiêu thụ truy cập dữ liệu trực tiếp mà không cần các widget trung gian tham gia.

### #200. Vai trò của package Provider trong Flutter là gì?
**Mức độ:** `Mid-level`

Provider là một lớp bao bọc xung quanh InheritedWidget giúp đơn giản hóa việc quản lý trạng thái. Nó cung cấp một API trực quan hơn để hiển thị các giá trị trong cây widget và cho phép các widget đọc các giá trị này theo cách được tối ưu hóa. Provider tự động quản lý vòng đời của đối tượng và tối ưu hóa việc xây dựng lại.

### #201. ChangeNotifier hoạt động với Provider như thế nào?
**Mức độ:** `Mid-level`

ChangeNotifier là một lớp mixin triển khai mẫu Observer. Nó duy trì một danh sách các listener và thông báo cho chúng qua notifyListeners khi trạng thái thay đổi. ChangeNotifierProvider lắng nghe các thông báo này và kích hoạt việc xây dựng lại các widget phụ thuộc vào ChangeNotifier này.

### #202. Sự khác biệt giữa context.read và context.watch trong Provider là gì?
**Mức độ:** `Mid-level`

context.watch tạo một phụ thuộc và kích hoạt việc xây dựng lại khi provider thay đổi, được dùng trong phương thức build. context.read truy cập giá trị mà không tạo phụ thuộc, được dùng trong callback hoặc sự kiện nơi không mong muốn việc xây dựng lại. Dùng watch trong callback có thể gây ra lỗi.

### #203. Tại sao việc gọi dispose trên một ChangeNotifier lại quan trọng?
**Mức độ:** `Mid-level`

Phương thức dispose giải phóng tài nguyên và xóa tất cả các listener đã đăng ký để ngăn rò rỉ bộ nhớ. ChangeNotifierProvider tự động gọi dispose khi provider bị xóa khỏi cây. Không dispose đúng cách có thể giữ lại các tham chiếu trong bộ nhớ và gây ra vấn đề về hiệu suất.

### #204. Scoped state là gì và khi nào nên dùng nó?
**Mức độ:** `Mid-level`

Scoped state là trạng thái bị giới hạn trong một phần cụ thể của cây widget thay vì có thể truy cập toàn cục. Nó hữu ích khi trạng thái chỉ liên quan đến một tính năng hoặc màn hình cụ thể. Điều này cải thiện việc phân tách trách nhiệm và ngăn tất cả các widget truy cập vào các trạng thái không liên quan đến chúng.

### #205. Làm thế nào để sử dụng Provider.of với tham số listen?
**Mức độ:** `Mid-level`

Provider.of<T>(context, listen: true) tương đương với context.watch và tạo một phụ thuộc để xây dựng lại. Provider.of<T>(context, listen: false) tương đương với context.read và không lắng nghe các thay đổi. Theo mặc định listen là true, nhưng sử dụng nó một cách rõ ràng làm rõ ý định của nhà phát triển.

### #206. Sử dụng widget nào để chỉ xây dựng lại một phần của UI với Provider?
**Mức độ:** `Mid-level`

Consumer là một widget chỉ xây dựng lại các widget con của nó khi provider thay đổi, mà không ảnh hưởng đến phần còn lại của cây. Nó cô lập việc xây dựng lại vào một khu vực cụ thể của UI, cải thiện hiệu suất. Consumer được ưu tiên hơn context.watch khi chỉ một phần nhỏ của widget phụ thuộc vào provider.

### #207. Lợi thế của widget Selector so với Consumer là gì?
**Mức độ:** `Mid-level`

Selector cho phép chọn một thuộc tính cụ thể của provider và chỉ xây dựng lại nếu thuộc tính đó thay đổi. Consumer xây dựng lại mỗi khi gọi notifyListeners, ngay cả khi dữ liệu được sử dụng không thay đổi. Selector hiệu quả hơn khi provider có nhiều thuộc tính nhưng widget chỉ sử dụng một.

### #208. Lỗi nào xảy ra nếu một widget cố gắng truy cập một Provider không có trong cây?
**Mức độ:** `Mid-level`

Flutter ném ra một ProviderNotFoundException cho biết provider được yêu cầu không tồn tại phía trên widget trong cây. Thông báo lỗi đề xuất kiểm tra xem provider có được khai báo trong một tổ tiên hay không. Lỗi này thường xảy ra khi provider được khai báo quá thấp hoặc ở một nhánh khác của cây.

### #209. Làm thế nào để chia sẻ trạng thái giữa nhiều route trong một ứng dụng Flutter?
**Mức độ:** `Mid-level`

Để chia sẻ trạng thái giữa các route, hãy đặt provider phía trên Navigator, thường là trong MaterialApp hoặc một widget gốc. Provider tồn tại miễn là ứng dụng còn hoạt động, cho phép tất cả các route trong cây Navigator truy cập nó. Giải pháp thay thế là sử dụng quản lý trạng thái toàn cục như Riverpod.

### #210. Khi nào nên dùng setState cục bộ thay vì một giải pháp quản lý state?
**Mức độ:** `Mid-level`

setState phù hợp cho trạng thái thuần túy cục bộ chỉ liên quan đến một widget duy nhất và không cần được chia sẻ. Ví dụ: trạng thái form, animation cục bộ, toggle UI. Sử dụng Provider cho trạng thái đơn giản sẽ thêm độ phức tạp không cần thiết. Quy tắc chung là bắt đầu đơn giản với setState và phát triển khi cần.

### #211. Làm thế nào để tránh các lần xây dựng lại không cần thiết khi sử dụng setState?
**Mức độ:** `Mid-level`

Để tối ưu hóa setState, chỉ gọi setState khi dữ liệu thực sự thay đổi bằng cách so sánh các giá trị cũ và mới. Việc tách các widget con thay đổi thường xuyên thành các StatefulWidget riêng biệt sẽ cô lập các lần xây dựng lại. Sử dụng const constructor cho các widget không thay đổi giúp tránh việc tái tạo không cần thiết.
