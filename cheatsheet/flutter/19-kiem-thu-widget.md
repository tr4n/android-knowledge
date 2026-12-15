# 19. Kiểm thử widget

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#370** (`Mid-level`) — Nên sử dụng package nào để viết kiểm thử widget trong Flutter?
- **#371** (`Mid-level`) — Nên sử dụng hàm nào để định nghĩa một kiểm thử widget trong Flutter?
- **#372** (`Mid-level`) — Làm thế nào để tìm một widget theo văn bản của nó trong kiểm thử Flutter?
- **#373** (`Mid-level`) — Sự khác biệt giữa pump() và pumpAndSettle() trong kiểm thử widget là gì?
- **#374** (`Mid-level`) — Làm thế nào để mô phỏng một thao tác tap lên nút trong kiểm thử widget Flutter?
- **#375** (`Mid-level`) — Làm thế nào để render một widget để kiểm thử bằng WidgetTester?
- **#376** (`Mid-level`) — Nên sử dụng assertion nào để xác minh rằng một widget tồn tại đúng một lần?
- **#377** (`Mid-level`) — Golden test trong ngữ cảnh Flutter là gì?
- **#378** (`Mid-level`) — Làm thế nào để nhập văn bản vào một TextField trong khi kiểm thử widget?
- **#379** (`Mid-level`) — Làm thế nào để tìm một widget theo Key của nó trong kiểm thử Flutter?
- **#380** (`Mid-level`) — Sự khác biệt chính giữa kiểm thử widget và kiểm thử tích hợp là gì?
- **#381** (`Mid-level`) — Tại sao phải bọc một widget trong MaterialApp khi kiểm thử widget?
- **#382** (`Mid-level`) — Làm thế nào để xác minh rằng nhiều widget cùng loại tồn tại trong cây?
- **#383** (`Mid-level`) — Làm thế nào để mô phỏng cuộn trong một ListView khi kiểm thử widget?
- **#384** (`Mid-level`) — Làm thế nào để chạy một golden test và cập nhật ảnh tham chiếu?
- **#385** (`Mid-level`) — Làm thế nào để truy cập các thuộc tính của một widget được tìm thấy trong kiểm thử?
- **#386** (`Mid-level`) — Làm thế nào để cấu hình một kích thước màn hình cụ thể cho kiểm thử widget?
- **#387** (`Mid-level`) — Làm thế nào để kiểm thử một widget sử dụng Timer hoặc hoạt ảnh có độ trễ?

---

## Câu hỏi & Câu trả lời nhanh

### #370. Nên sử dụng package nào để viết kiểm thử widget trong Flutter?
**Mức độ:** `Mid-level`

Package flutter_test là package chính thức để viết kiểm thử widget trong Flutter. Nó được bao gồm tự động trong Flutter SDK và cung cấp tất cả các hàm và lớp cần thiết để kiểm thử widget, chẳng hạn như testWidgets, find, pump và WidgetTester. Package này mở rộng package test của Dart với các tính năng riêng cho Flutter.

### #371. Nên sử dụng hàm nào để định nghĩa một kiểm thử widget trong Flutter?
**Mức độ:** `Mid-level`

Hàm testWidgets được thiết kế riêng để kiểm thử các widget Flutter. Nó cung cấp một WidgetTester làm tham số cho callback, cho phép tương tác với widget đang được kiểm thử. Khác với test() dùng cho unit test, testWidgets tự động quản lý framework binding cần thiết để render widget và tương tác với chúng.

### #372. Làm thế nào để tìm một widget theo văn bản của nó trong kiểm thử Flutter?
**Mức độ:** `Mid-level`

Lớp find cung cấp nhiều phương thức để định vị widget, bao gồm find.text() tìm kiếm một widget chứa chính xác văn bản đã chỉ định. Đây là một trong những finder được dùng nhiều nhất vì nó cho phép dễ dàng kiểm tra sự hiện diện của văn bản trên màn hình. Các finder phổ biến khác gồm find.byType(), find.byKey() và find.byIcon().

### #373. Sự khác biệt giữa pump() và pumpAndSettle() trong kiểm thử widget là gì?
**Mức độ:** `Mid-level`

pump() kích hoạt một frame render duy nhất và cho phép chỉ định một khoảng thời gian tùy chọn để tua thời gian ảo. pumpAndSettle() lặp lại việc pumping cho đến khi không còn hoạt ảnh hay frame nào đang chờ, điều này hữu ích để chờ các hoạt ảnh hoặc chuyển cảnh hoàn tất. Với các kiểm thử có hoạt ảnh vô hạn, nên dùng pump() kèm khoảng thời gian.

### #374. Làm thế nào để mô phỏng một thao tác tap lên nút trong kiểm thử widget Flutter?
**Mức độ:** `Mid-level`

Để mô phỏng một thao tác tap, ta dùng phương thức tester.tap() bằng cách truyền vào một Finder định vị widget mục tiêu. Sau khi tap, phải gọi pump() để kích hoạt việc rebuild widget và thấy được hiệu ứng của tap. Nếu không có pump(), kiểm thử sẽ không phát hiện các thay đổi state do tương tác của người dùng.

### #375. Làm thế nào để render một widget để kiểm thử bằng WidgetTester?
**Mức độ:** `Mid-level`

Phương thức pumpWidget() của WidgetTester được dùng để dựng và render một widget trong môi trường kiểm thử. Nó khởi tạo cây widget và kích hoạt frame render đầu tiên. Widget được truyền vào thường được bọc trong MaterialApp hoặc CupertinoApp để cung cấp ngữ cảnh cần thiết cho các widget Material hoặc Cupertino.

### #376. Nên sử dụng assertion nào để xác minh rằng một widget tồn tại đúng một lần?
**Mức độ:** `Mid-level`

Matcher findsOneWidget xác minh rằng đúng một widget khớp với finder đã chỉ định. Đây là matcher phổ biến nhất vì nó đảm bảo cả sự hiện diện và tính duy nhất của widget. Các matcher hữu ích khác gồm findsNothing (không khớp), findsWidgets (ít nhất một) và findsNWidgets(n) (đúng n).

### #377. Golden test trong ngữ cảnh Flutter là gì?
**Mức độ:** `Mid-level`

Golden test so sánh kết quả render của một widget với một ảnh tham chiếu đã được lưu trước đó (golden file). Điều này giúp phát hiện các hồi quy về mặt hình ảnh. Hàm expectLater kết hợp matchesGoldenFile so sánh widget hiện tại với ảnh đã lưu. Để cập nhật ảnh tham chiếu, dùng cờ --update-goldens khi chạy kiểm thử.

### #378. Làm thế nào để nhập văn bản vào một TextField trong khi kiểm thử widget?
**Mức độ:** `Mid-level`

Phương thức enterText() của WidgetTester mô phỏng việc nhập văn bản vào một trường biểu mẫu. Nó nhận một Finder để định vị TextField và văn bản cần nhập làm tham số. Trước tiên cần đảm bảo TextField đang được focus, điều này có thể thực hiện bằng tester.tap() lên trường đó trước khi nhập văn bản.

### #379. Làm thế nào để tìm một widget theo Key của nó trong kiểm thử Flutter?
**Mức độ:** `Mid-level`

Phương thức find.byKey() định vị một widget theo Key của nó. Việc thêm Key tường minh cho các widget quan trọng để dễ nhận diện trong kiểm thử là cách làm được khuyến nghị. Bạn có thể dùng ValueKey, ObjectKey hoặc GlobalKey tùy nhu cầu. Điều này giúp kiểm thử bền vững hơn vì chúng không phụ thuộc vào cấu trúc chính xác của cây widget.

### #380. Sự khác biệt chính giữa kiểm thử widget và kiểm thử tích hợp là gì?
**Mức độ:** `Mid-level`

Kiểm thử widget chạy trong môi trường mô phỏng không có thiết bị thật và kiểm thử các widget riêng lẻ hoặc những phần nhỏ của UI. Kiểm thử tích hợp chạy trên thiết bị thật hoặc trình giả lập, kiểm thử toàn bộ ứng dụng với điều hướng và tương tác thực tế. Kiểm thử widget nhanh (mili giây) trong khi kiểm thử tích hợp mất nhiều thời gian hơn.

### #381. Tại sao phải bọc một widget trong MaterialApp khi kiểm thử widget?
**Mức độ:** `Mid-level`

MaterialApp cung cấp ngữ cảnh cần thiết cho nhiều widget Material như Scaffold, AppBar, Navigator và các theme. Nếu không có lớp bọc này, các widget Material sẽ ném ra ngoại lệ vì chúng không tìm thấy các widget tổ tiên cần thiết. Tương tự, CupertinoApp cần thiết để kiểm thử các widget kiểu iOS.

### #382. Làm thế nào để xác minh rằng nhiều widget cùng loại tồn tại trong cây?
**Mức độ:** `Mid-level`

Matcher findsNWidgets(n) xác minh rằng đúng n widget khớp với finder. Điều này hữu ích để xác minh một danh sách phần tử hoặc các widget lặp lại. Để chỉ xác minh có ít nhất một widget tồn tại mà không quan tâm đến số lượng chính xác, có thể dùng findsWidgets.

### #383. Làm thế nào để mô phỏng cuộn trong một ListView khi kiểm thử widget?
**Mức độ:** `Mid-level`

Phương thức tester.drag() mô phỏng cử chỉ cuộn bằng cách chỉ định widget có thể cuộn và một offset dịch chuyển. Offset y âm mô phỏng việc cuộn xuống. Sau khi drag, phải gọi pump() hoặc pumpAndSettle() để các phần tử mới được render sau khi cuộn.

### #384. Làm thế nào để chạy một golden test và cập nhật ảnh tham chiếu?
**Mức độ:** `Mid-level`

Để tạo hoặc cập nhật ảnh golden, cần thêm cờ --update-goldens vào lệnh flutter test. Nếu không có cờ này, kiểm thử so sánh kết quả render hiện tại với ảnh hiện có và thất bại nếu chúng khác nhau. Các tệp golden thường được lưu trong thư mục goldens/ bên cạnh các tệp kiểm thử.

### #385. Làm thế nào để truy cập các thuộc tính của một widget được tìm thấy trong kiểm thử?
**Mức độ:** `Mid-level`

Phương thức tester.widget<T>() lấy instance của widget khớp với finder và cho phép truy cập các thuộc tính của nó. Nó là generic và yêu cầu chỉ định kiểu widget để truy cập các thuộc tính cụ thể. Điều này cho phép kiểm tra các giá trị như văn bản của một Text hoặc màu của một Container.

### #386. Làm thế nào để cấu hình một kích thước màn hình cụ thể cho kiểm thử widget?
**Mức độ:** `Mid-level`

Phương thức tester.view.physicalSize hoặc tester.binding.window cho phép thiết lập kích thước màn hình ảo cho kiểm thử. Điều này quan trọng để kiểm thử thiết kế responsive. Cần gọi addTearDown để khôi phục kích thước gốc sau kiểm thử nhằm tránh ảnh hưởng đến các kiểm thử khác.

### #387. Làm thế nào để kiểm thử một widget sử dụng Timer hoặc hoạt ảnh có độ trễ?
**Mức độ:** `Mid-level`

Kiểm thử widget sử dụng thời gian ảo được điều khiển bởi pump(). Để tua thời gian mà không thực sự phải chờ, dùng pump(Duration(seconds: 1)) để tua thời gian ảo theo khoảng thời gian đã chỉ định và kích hoạt một frame. Điều này cho phép kiểm thử Timer, hoạt ảnh hoặc độ trễ mà không làm chậm các kiểm thử.
