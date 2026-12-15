# 03. Kiến thức cơ bản về Flutter

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#41** (`Junior`) — Widget trong Flutter là gì?
- **#42** (`Junior`) — Sự khác biệt chính giữa StatelessWidget và StatefulWidget là gì?
- **#43** (`Junior`) — Phương thức nào phải được triển khai trong mọi widget để xác định giao diện người dùng của nó?
- **#44** (`Junior`) — Widget tree trong Flutter là gì?
- **#45** (`Junior`) — Sự khác biệt giữa hot reload và hot restart trong Flutter là gì?
- **#46** (`Junior`) — BuildContext trong Flutter là gì?
- **#47** (`Junior`) — Tại sao các widget Flutter là bất biến?
- **#48** (`Junior`) — Phương thức nào phải được triển khai trong một StatefulWidget để tạo đối tượng State của nó?
- **#49** (`Junior`) — Vai trò của setState() trong một StatefulWidget là gì?
- **#50** (`Junior`) — Khi nào nên dùng StatelessWidget thay vì StatefulWidget?
- **#51** (`Junior`) — Element tree trong Flutter là gì và nó liên quan đến widget tree như thế nào?
- **#52** (`Junior`) — Lợi ích chính của hot reload đối với việc phát triển Flutter là gì?
- **#53** (`Junior`) — Trong trường hợp nào hot reload không hoạt động và cần hot restart?
- **#54** (`Junior`) — Flutter xác định một widget có nên được dựng lại hay không bằng cách nào?
- **#55** (`Junior`) — Widget Flutter nào thường được dùng làm điểm vào của ứng dụng?
- **#56** (`Junior`) — Vai trò của constructor const trong các widget Flutter là gì?
- **#57** (`Junior`) — Mối quan hệ giữa một StatefulWidget và đối tượng State của nó là gì?
- **#58** (`Junior`) — Tại sao nên giữ cho phương thức build() nhẹ và không có tác dụng phụ?

---

## Câu hỏi & Câu trả lời nhanh

### #41. Widget trong Flutter là gì?
**Mức độ:** `Junior`

Trong Flutter, mọi thứ đều là widget. Widget là một mô tả bất biến về một phần của giao diện người dùng. Widget mô tả giao diện của chúng sẽ trông như thế nào dựa trên cấu hình và state hiện tại. Flutter sử dụng các mô tả này để xây dựng element tree quản lý việc render trên màn hình.

### #42. Sự khác biệt chính giữa StatelessWidget và StatefulWidget là gì?
**Mức độ:** `Junior`

StatelessWidget là bất biến và không thể thay đổi sau khi được tạo. Nó được sử dụng cho các phần tử UI không thay đổi một cách động. StatefulWidget có thể duy trì state có thể thay đổi thông qua một đối tượng State liên kết, cho phép UI được dựng lại để phản hồi các thay đổi state.

### #43. Phương thức nào phải được triển khai trong mọi widget để xác định giao diện người dùng của nó?
**Mức độ:** `Junior`

Phương thức build() là bắt buộc trong tất cả các widget Flutter. Nó nhận một BuildContext làm tham số và trả về một Widget mô tả giao diện người dùng. Phương thức này được gọi mỗi khi framework cần dựng lại widget, ví dụ sau một lệnh gọi setState() trong StatefulWidget.

### #44. Widget tree trong Flutter là gì?
**Mức độ:** `Junior`

Widget tree là một cấu trúc phân cấp đại diện cho tất cả các widget trong ứng dụng. Mỗi widget có thể chứa các widget khác làm con, từ đó tạo thành một cây. Cấu trúc này cho phép Flutter quản lý hiệu quả các cập nhật UI bằng cách chỉ dựng lại những phần cần thiết của cây.

### #45. Sự khác biệt giữa hot reload và hot restart trong Flutter là gì?
**Mức độ:** `Junior`

Hot reload đưa mã đã sửa đổi vào Dart VM mà không làm mất state hiện tại của ứng dụng. Nó nhanh (thường dưới một giây) và giữ nguyên state. Hot restart biên dịch lại toàn bộ ứng dụng và đặt lại state về 0, điều này mất nhiều thời gian hơn nhưng cần thiết cho một số thay đổi như sửa đổi biến tĩnh.

### #46. BuildContext trong Flutter là gì?
**Mức độ:** `Junior`

BuildContext là một tham chiếu đến vị trí của một widget trong widget tree. Nó cho phép truy cập dữ liệu được kế thừa (InheritedWidget), theme, MediaQuery và các thông tin ngữ cảnh khác. Mỗi widget nhận được BuildContext riêng đại diện cho vị trí của nó trong phân cấp.

### #47. Tại sao các widget Flutter là bất biến?
**Mức độ:** `Junior`

Widget là bất biến vì lý do hiệu suất và khả năng dự đoán. Flutter có thể so sánh các widget một cách hiệu quả để xác định xem có cần dựng lại hay không. Thay vì sửa đổi một widget, một widget mới được tạo với các giá trị đã cập nhật, điều này đơn giản hóa hệ thống render và tránh các tác dụng phụ.

### #48. Phương thức nào phải được triển khai trong một StatefulWidget để tạo đối tượng State của nó?
**Mức độ:** `Junior`

Phương thức createState() là bắt buộc trong một StatefulWidget. Nó trả về một instance của lớp State liên kết với widget. Phương thức này chỉ được framework gọi một lần khi widget được chèn vào cây. Đối tượng State được tạo vẫn tồn tại ngay cả khi widget được dựng lại.

### #49. Vai trò của setState() trong một StatefulWidget là gì?
**Mức độ:** `Junior`

setState() thông báo cho framework rằng state nội bộ của widget đã thay đổi và cần dựng lại. Các thay đổi state nên được đặt bên trong callback của setState(). Sau đó framework lên lịch gọi build() để cập nhật giao diện. Việc gọi setState() bên ngoài vòng đời đang hoạt động sẽ gây ra lỗi.

### #50. Khi nào nên dùng StatelessWidget thay vì StatefulWidget?
**Mức độ:** `Junior`

Sử dụng StatelessWidget khi widget hiển thị dữ liệu không thay đổi sau khi được tạo, chẳng hạn như văn bản tĩnh, một biểu tượng hoặc một phần tử bố cục. Nếu widget cần phản hồi các tương tác của người dùng hoặc cập nhật hiển thị một cách động, StatefulWidget sẽ phù hợp hơn.

### #51. Element tree trong Flutter là gì và nó liên quan đến widget tree như thế nào?
**Mức độ:** `Junior`

Element tree là biểu diễn lúc chạy của các widget. Khi một widget được tạo, Flutter tạo một element tương ứng để quản lý vòng đời và giữ một tham chiếu đến widget. Widget là bất biến và nhẹ, trong khi element là có thể thay đổi và tồn tại qua các lần dựng lại, tối ưu hóa hiệu suất.

### #52. Lợi ích chính của hot reload đối với việc phát triển Flutter là gì?
**Mức độ:** `Junior`

Hot reload cho phép xem các thay đổi mã ngay lập tức mà không làm mất state hiện tại của ứng dụng. Điều này tăng tốc đáng kể chu kỳ phát triển vì không cần khởi động lại ứng dụng hoặc điều hướng đến màn hình đang được sửa đổi. Thời gian hot reload thường dưới một giây.

### #53. Trong trường hợp nào hot reload không hoạt động và cần hot restart?
**Mức độ:** `Junior`

Hot reload không hoạt động đối với các sửa đổi biến tĩnh, thay đổi trong initState(), sửa đổi mã native (Android/iOS), hoặc thay đổi trong main(). Những trường hợp này yêu cầu hot restart để đặt lại hoàn toàn state của ứng dụng nhằm áp dụng các thay đổi.

### #54. Flutter xác định một widget có nên được dựng lại hay không bằng cách nào?
**Mức độ:** `Junior`

Flutter so sánh widget mới với widget cũ bằng cách sử dụng kiểu của widget và key của nó. Nếu kiểu và key giống nhau, Flutter tái sử dụng element hiện có và cập nhật các thuộc tính của nó. Ngược lại, element cũ bị xóa và một element mới được tạo. Đây là lý do tại sao widget là bất biến và việc so sánh diễn ra nhanh chóng.

### #55. Widget Flutter nào thường được dùng làm điểm vào của ứng dụng?
**Mức độ:** `Junior`

MaterialApp hoặc CupertinoApp thường được dùng làm widget gốc. MaterialApp cấu hình theme Material Design, điều hướng, bản địa hóa và các thiết lập toàn cục khác. Nó thường bao bọc toàn bộ ứng dụng và cung cấp ngữ cảnh cần thiết để các widget con truy cập Navigator và Theme.

### #56. Vai trò của constructor const trong các widget Flutter là gì?
**Mức độ:** `Junior`

Constructor const cho phép tạo widget tại thời điểm biên dịch thay vì lúc chạy. Các widget này được lưu vào bộ nhớ đệm và tái sử dụng, cải thiện hiệu suất bằng cách tránh các lần dựng lại không cần thiết. Flutter có thể phát hiện widget không thay đổi và bỏ qua hoàn toàn việc dựng lại nó.

### #57. Mối quan hệ giữa một StatefulWidget và đối tượng State của nó là gì?
**Mức độ:** `Junior`

StatefulWidget là bất biến và tạo một đối tượng State thông qua createState(). Đối tượng State là có thể thay đổi và tồn tại ngay cả khi widget được dựng lại. State giữ một tham chiếu đến widget thông qua thuộc tính widget. Khi widget cha dựng lại StatefulWidget, cùng một State được tái sử dụng với widget mới.

### #58. Tại sao nên giữ cho phương thức build() nhẹ và không có tác dụng phụ?
**Mức độ:** `Junior`

Phương thức build() có thể được gọi rất thường xuyên (60 lần mỗi giây trong khi có animation). Nó phải thuần túy và chỉ trả về một widget mà không sửa đổi state bên ngoài. Các thao tác tốn kém như lệnh gọi mạng hoặc tính toán phức tạp nên được thực hiện ở nơi khác, ví dụ trong initState() hoặc thông qua các callback.
